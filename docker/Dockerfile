# omle-server — OIP inference server
#
# Two stages: a builder that compiles the dependencies from pinned source, and
# a runtime that carries the resulting executable and almost nothing else.
#
# Build from the repository root, not from this directory — the context has to
# contain the sources this copies:
#
#   docker build -f docker/Dockerfile -t omle-server .
#
# .dockerignore stays at the root for the same reason: the classic builder reads
# it from the context directory, so a copy placed beside this file is ignored.
#
# The build needs three repositories side by side. omle-server's CMakeLists
# adds omle-runtime as a subproject, and omle-runtime generates omle.pb.cc from
# the schema in omle, so both are fetched here, at the refs passed in. Use
# their latest releases, as CI and publish.yml do:
#
#   docker build -f docker/Dockerfile \
#       --build-arg OMLE_RUNTIME_REF=v0.6.0 --build-arg OMLE_REF=v0.6.0 \
#       -t omle-server .
#
# The latest tags: git ls-remote --tags --refs --sort=-v:refname \
#   https://github.com/openmle/omle-runtime.git 'v*' | head -1
#
# Debian rather than Alpine: the bundled build links the system OpenSSL, and
# Alpine's musl would also mean rebuilding every dependency against a libc the
# project does not otherwise test.

# ── builder ──────────────────────────────────────────────────────────────────
FROM debian:12-slim AS builder

# Only the toolchain and the three libraries the bundled build resolves against
# the system. gRPC, Abseil, protobuf, Drogon, jsoncpp and simdjson are compiled
# from pinned source by cmake/bundled_deps.cmake and must NOT be installed:
# finding a system copy is the failure that build exists to prevent.
#
# OpenSSL is external by design — a vendored libssl stops receiving the
# distribution's security updates. uuid and zlib are Drogon's: its CMakeLists
# calls find_package on both even when built from source.
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential cmake ninja-build git ca-certificates \
        libssl-dev uuid-dev zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src/omle-server

# The bundled dependencies (gRPC with protobuf and Abseil, Drogon, simdjson),
# in a layer of their own: they take most of the build's time and change only
# with cmake/ or this CMakeLists, so a change to the server sources or a moved
# sibling leaves them cached. OMLE_SERVER_DEPS_ONLY configures them without
# omle-runtime or the server sources, which are not here yet; the build below
# reconfigures this same tree with it OFF, and Ninja finds them up to date.
#
# Before every ARG below on purpose: a changed ARG value is a cache miss for
# every RUN after its declaration, used or not, so the sibling refs declared
# above this layer would rebuild it for every new sibling release.
COPY CMakeLists.txt /src/omle-server/
COPY cmake/ /src/omle-server/cmake/
RUN cmake -S . -B build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DOMLE_SERVER_BUNDLE_DEPS=ON \
        -DOMLE_SERVER_DEPS_ONLY=ON \
 && cmake --build build -j "$(nproc)" \
        --target grpc++ protoc grpc_cpp_plugin drogon simdjson

WORKDIR /src

# The sibling refs, required: their latest releases (see the top of this file).
# No default, because a Dockerfile cannot look a release up, and a fixed one
# would go stale. test.yml and publish.yml resolve the latest releases once and
# pass them, and checkouts at the same refs, so CI tests what is released.
#
# A tag never moves, so the fetch below is cached exactly until the refs change.
# A branch name would not be: the layer would keep whatever commit it first
# fetched, which is how the server once failed to compile against a cached
# omle-runtime older than a function it called.
#
# Whatever is used ends up in the binary: these are forwarded to CMake below and
# reported by `omle-server --version`, so a running container can say what it
# was built against.
ARG OMLE_RUNTIME_REF
ARG OMLE_REF

# Shallow fetches of the two siblings. Before the server sources so a change
# to this repository does not invalidate them.
RUN [ -n "${OMLE_RUNTIME_REF}" ] && [ -n "${OMLE_REF}" ] || { \
        echo "Pass --build-arg OMLE_RUNTIME_REF=<tag> --build-arg OMLE_REF=<tag>:" \
             "the siblings' latest releases (see the top of docker/Dockerfile)"; \
        exit 1; } \
 && fetch() { \
        git init -q "$1" \
     && git -C "$1" fetch -q --depth 1 "https://github.com/openmle/$1.git" "$2" \
     && git -C "$1" checkout -q --detach FETCH_HEAD \
     && echo "$1: $2 -> $(git -C "$1" rev-parse --short HEAD)"; \
    } \
 && fetch omle-runtime "${OMLE_RUNTIME_REF}" \
 && fetch omle "${OMLE_REF}"

COPY . /src/omle-server

WORKDIR /src/omle-server

# OMLE_SERVER_BUNDLE_DEPS=ON links every dependency statically, leaving only
# OpenSSL and system libraries external. Without it the binary would need gRPC,
# Abseil, protobuf and Drogon installed at matching versions in the runtime
# image — 112 shared libraries — which defeats the point of a small final stage.
RUN cmake -S . -B build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DOMLE_SERVER_BUNDLE_DEPS=ON \
        -DOMLE_SERVER_DEPS_ONLY=OFF \
        -DOMLE_SERVER_OMLE_RUNTIME_REF="${OMLE_RUNTIME_REF}" \
        -DOMLE_SERVER_OMLE_REF="${OMLE_REF}" \
 && cmake --build build --target omle_server -j "$(nproc)"

# A binary still naming gRPC, Abseil, protobuf or Drogon means the bundled build
# silently found a system copy. Such an image starts and only fails on a host
# without those libraries, so it is caught here instead.
RUN LEAKED=$(ldd build/omle_server \
        | grep -ciE 'grpc|absl|protobuf|drogon|trantor|simdjson|omleruntime' || true) \
 && if [ "$LEAKED" -ne 0 ]; then \
        echo "build/omle_server links $LEAKED libraries it should have absorbed"; \
        ldd build/omle_server; exit 1; \
    fi \
 && echo "omle_server absorbed its dependencies"

# ── runtime ──────────────────────────────────────────────────────────────────
FROM debian:12-slim

# libssl3 and libuuid1 are what the executable still resolves at load time;
# zlib1g and libstdc++6 come with the base image. curl is here only for the
# HEALTHCHECK below.
RUN apt-get update && apt-get install -y --no-install-recommends \
        libssl3 libuuid1 curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /src/omle-server/build/omle_server /usr/local/bin/omle-server

# Unprivileged: the server binds 8080/8081, both above 1024, so nothing here
# needs root. /models is owned by the same user so a mounted volume stays
# readable after `docker run --user`.
RUN useradd --system --create-home --uid 10001 omle \
 && mkdir -p /models \
 && chown omle:omle /models
USER omle

# Defaults, all overridable — by environment, or by flags after the image name:
#   docker run -v ./models:/models -p 8080:8080 omle-server
#   docker run ... omle-server --rest-port 9000 --batching
ENV OMLE_MODEL_DIR=/models \
    OMLE_REST_PORT=8080 \
    OMLE_GRPC_PORT=8081

VOLUME ["/models"]
EXPOSE 8080 8081

# /v2/health/ready, which currently answers 200 as soon as the HTTP listener is
# up: the handler does not consult the model registry, so a container pointed at
# an empty or unreadable model directory reports healthy while serving nothing.
# That is worth knowing when reading this check — it proves the process is
# listening, not that it can answer an inference request. Asserting a loaded
# model would mean probing /v2/models/<name>/ready, which needs a model name this
# image cannot know.
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD curl -fsS "http://127.0.0.1:${OMLE_REST_PORT}/v2/health/ready" || exit 1

ENTRYPOINT ["/usr/local/bin/omle-server"]
CMD ["serve"]
