cmake_minimum_required(VERSION 3.21)
project(omle_server LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# Any translation unit that pulls in <windows.h> gets min and max as
# function-like macros unless NOMINMAX is set. gRPC's headers are what surface
# this: grpc/event_engine/memory_request.h declares
#
#     size_t min() const { return min_; }
#
# and `min()` with no arguments does not expand, so MSVC reports
# "C2059: syntax error: ')'" inside a gRPC header that is perfectly valid.
# The parse then derails mid-namespace and grpc_event_engine is never closed,
# so every later include lands inside it — which is why the follow-on errors
# name types like grpc_event_engine::absl::lts_20260107::Status and look like
# an Abseil problem rather than a preprocessor one.
#
# Set before add_subdirectory below so the tests inherit it too. omle-runtime's
# CMakeLists sets the same pair for its own targets; directory scope does not
# carry upward, so this is not redundant.
if(MSVC)
    add_compile_definitions(NOMINMAX WIN32_LEAN_AND_MEAN)
endif()

# -march=native is deliberately absent: it bakes the build machine's ISA into
# the binary, so a server image built on one host can fault on another. There is
# no hand-written SIMD in this project to keep alive either -- the intrinsics
# live in omle-runtime, whose own CMakeLists sets an explicit AVX2+FMA baseline
# on x86. That matters here because this file calls add_compile_options before
# add_subdirectory below, so anything set here is inherited by the runtime
# subproject and would override its baseline.
if(CMAKE_BUILD_TYPE STREQUAL "Release")
    if(CMAKE_CXX_COMPILER_ID MATCHES "Clang|GNU")
        add_compile_options(-O3 -DNDEBUG)
    elseif(MSVC)
        add_compile_options(/O2 /DNDEBUG)
    endif()
endif()

# ── Self-contained build (opt-in) ──────────────────────────────────────────
# A default build links 112 shared libraries — 79 of them Abseil, arriving
# transitively through gRPC — so the binary only runs where all of them are
# installed at the same versions, and the deployment unit is a container image.
# With this ON every dependency is compiled from pinned source as a static
# archive and folded into one executable that can simply be copied.
#
# Off by default: it builds gRPC (with protobuf, Abseil, BoringSSL, re2,
# c-ares, zlib) and Drogon from source, which takes far longer than finding
# them with find_package.
option(OMLE_SERVER_BUNDLE_DEPS
    "Build every dependency from source and link one self-contained binary" OFF)

# Deps come first in bundled mode: gRPC's superbuild defines protobuf and the
# absl:: targets, and omle-runtime below reuses them rather than calling
# find_package(Protobuf) and pulling in a second, system copy.
if(OMLE_SERVER_BUNDLE_DEPS)
    include(cmake/bundled_deps.cmake)
endif()

# Configure the bundled dependencies and nothing else, so they can be built
# before omle-runtime and the server sources exist. docker/Dockerfile builds
# them in a layer of their own this way, which a change to either then leaves
# cached; it reconfigures the same build tree with this OFF afterwards.
option(OMLE_SERVER_DEPS_ONLY
    "Configure only the bundled dependencies (needs OMLE_SERVER_BUNDLE_DEPS)" OFF)
if(OMLE_SERVER_DEPS_ONLY)
    if(NOT OMLE_SERVER_BUNDLE_DEPS)
        message(FATAL_ERROR "OMLE_SERVER_DEPS_ONLY needs OMLE_SERVER_BUNDLE_DEPS=ON")
    endif()
    message(STATUS "Dependencies only  : omle-runtime and the server not configured")
    return()
endif()

# ── omle-runtime ───────────────────────────────────────────────────────────
set(OMLE_RUNTIME_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../omle-runtime"
    CACHE PATH "Path to omle-runtime source directory")

# Disable sub-projects we don't need
set(BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(BUILD_PYTHON OFF CACHE BOOL "" FORCE)
add_subdirectory("${OMLE_RUNTIME_DIR}" omle_runtime_build EXCLUDE_FROM_ALL)

# ── Third-party deps ──────────────────────────────────────────────────────────
if(NOT OMLE_SERVER_BUNDLE_DEPS)
    include(cmake/deps.cmake)
endif()

# ── Proto code generation ─────────────────────────────────────────────────────
set(PROTO_FILE  "${CMAKE_CURRENT_SOURCE_DIR}/proto/open_inference_grpc.proto")
set(PROTO_DIR   "${CMAKE_CURRENT_SOURCE_DIR}/proto")
set(GRPC_GENDIR "${CMAKE_CURRENT_BINARY_DIR}/grpc_gen")
file(MAKE_DIRECTORY "${GRPC_GENDIR}")

add_custom_command(
    OUTPUT
        "${GRPC_GENDIR}/open_inference_grpc.pb.cc"
        "${GRPC_GENDIR}/open_inference_grpc.pb.h"
        "${GRPC_GENDIR}/open_inference_grpc.grpc.pb.cc"
        "${GRPC_GENDIR}/open_inference_grpc.grpc.pb.h"
    COMMAND "${Protobuf_PROTOC_EXECUTABLE}"
        "--proto_path=${PROTO_DIR}"
        "--cpp_out=${GRPC_GENDIR}"
        "--grpc_out=${GRPC_GENDIR}"
        "--plugin=protoc-gen-grpc=${GRPC_CPP_PLUGIN_EXECUTABLE}"
        "${PROTO_FILE}"
    DEPENDS "${PROTO_FILE}"
    COMMENT "Generating OIP gRPC C++ stubs"
    VERBATIM
)

add_library(oip_proto STATIC
    "${GRPC_GENDIR}/open_inference_grpc.pb.cc"
    "${GRPC_GENDIR}/open_inference_grpc.grpc.pb.cc"
)
target_include_directories(oip_proto PUBLIC "${GRPC_GENDIR}")
target_link_libraries(oip_proto PUBLIC gRPC::grpc++ protobuf::libprotobuf)

# ── omle-server executable ─────────────────────────────────────────────────
# ── Build provenance ─────────────────────────────────────────────────────────
# The sibling refs this binary is compiled against, surfaced by
# `omle-server --version`.
#
# A generated header rather than target_compile_definitions with quoted strings:
# passing a string define through /D on MSVC and -D elsewhere needs different
# escaping, and a stray quote turns into a compile error in CI on one platform
# only. configure_file() sidesteps the whole question.
set(OMLE_SERVER_OMLE_RUNTIME_REF "unknown" CACHE STRING
    "omle-runtime ref this binary is built against, for --version")
set(OMLE_SERVER_OMLE_REF "unknown" CACHE STRING
    "omle ref this binary is built against, for --version")

# The server's own version, from the git tag as setuptools-scm takes the wheel's:
# "v0.6.0" reads as 0.6.0, a later commit as 0.6.0-3-gabc1234, and a tree with
# no tag as 0.0.0+unknown. Never a literal here, which would drift from the tag.
# -DOMLE_SERVER_VERSION=... overrides it.
set(OMLE_SERVER_VERSION "" CACHE STRING
    "Version omle-server reports; empty = from git describe")
if(OMLE_SERVER_VERSION)
  set(OMLE_SERVER_VERSION_STRING "${OMLE_SERVER_VERSION}")
else()
  execute_process(
    COMMAND git describe --tags --match "v[0-9]*" --dirty
    WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
    OUTPUT_VARIABLE _omle_server_describe
    OUTPUT_STRIP_TRAILING_WHITESPACE
    RESULT_VARIABLE _omle_server_describe_rc
    ERROR_QUIET)
  if(_omle_server_describe_rc EQUAL 0 AND _omle_server_describe MATCHES "^v[0-9]")
    string(REGEX REPLACE "^v" "" OMLE_SERVER_VERSION_STRING "${_omle_server_describe}")
  else()
    set(OMLE_SERVER_VERSION_STRING "0.0.0+unknown")
  endif()
endif()
message(STATUS "omle-server version: ${OMLE_SERVER_VERSION_STRING}")

configure_file(
    "${CMAKE_CURRENT_SOURCE_DIR}/cmake/build_info.h.in"
    "${CMAKE_CURRENT_BINARY_DIR}/generated/omle_server/build_info.h"
    @ONLY)

add_executable(omle_server
    src/main.cpp
    src/model_registry.cpp
    src/oip_codec.cpp
    src/batcher.cpp
    src/metrics.cpp
    src/rest/handlers.cpp
    src/grpc/inference_service.cpp
)

target_include_directories(omle_server PRIVATE
    "${CMAKE_CURRENT_BINARY_DIR}/generated"
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
    "${CMAKE_CURRENT_SOURCE_DIR}/src"
)

# omle_runtime_static, always. omle-runtime defines both an `omle_runtime`
# SHARED and an `omle_runtime_static` STATIC target; linking the former leaves
# a libomleruntime.dylib/.so that has to travel beside the executable, which
# defeats the point of shipping one self-contained binary.
#
# This used to be conditional on OMLE_SERVER_BUNDLE_DEPS, which was right while
# bundling was the only way to get a self-contained build. It is not any more:
# the Conan rows link prebuilt static archives with BUNDLE_DEPS=OFF and are
# just as self-contained, but took the shared branch and produced a binary
# carrying @rpath/libomleruntime.dylib — caught by publish.yml's "links nothing
# it should have absorbed" assert.
#
# Where the dependencies come from and how omle-runtime is linked are separate
# questions, so they no longer share a condition.
set(OMLE_RUNTIME_LINK_TARGET omle_runtime_static)

target_link_libraries(omle_server PRIVATE
    ${OMLE_RUNTIME_LINK_TARGET}
    oip_proto
    Drogon::Drogon
    $<$<PLATFORM_ID:Windows>:ws2_32>
    simdjson::simdjson
    nlohmann_json::nlohmann_json
)

# MSVC does not understand the GCC/Clang warning flags.
target_compile_options(omle_server PRIVATE
    $<$<CXX_COMPILER_ID:MSVC>:/W3>
    $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall;-Wextra;-Wno-unused-parameter>)

# ── Tests (optional) ──────────────────────────────────────────────────────────
option(BUILD_SERVER_TESTS "Build omle-server unit tests" OFF)
if(BUILD_SERVER_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()

message(STATUS "Build type         : ${CMAKE_BUILD_TYPE}")
message(STATUS "omle-runtime    : ${OMLE_RUNTIME_DIR}")
