cmake_minimum_required(VERSION 4.0.0)

# Target specific architectures for macOS and iOS, enable dual builds both for arm64 and amd64 architectures
# According to the documentation:
#   The value of this variable should be set prior to the first project() or enable_language() command
#   invocation because it may influence configuration of the toolchain and flags
if (APPLE AND NOT DEFINED CMAKE_OSX_ARCHITECTURES)
    set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64" CACHE STRING "Target architectures for Apple platforms" FORCE)
endif()

# Nothing pins this otherwise and clang then defaults to the build host's version, which lets the
# runner image decide the minimum macOS of a published artifact. Same guard as above, so a local
# build can still override it with -D.
if (APPLE AND NOT DEFINED CMAKE_OSX_DEPLOYMENT_TARGET)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "14.0" CACHE STRING "Minimum macOS version for Apple platforms" FORCE)
endif()

project(quantlib_for_maven VERSION 1.44 LANGUAGES CXX)

# set the Boost and Swig versions we want to use
# to ensure compatibility across linux, macos and windows builds
set(QL_MVN_BOOST_VERSION "1.93.0" CACHE STRING "Boost version we want to use to ensure compatibility")
set(QL_MVN_SWIG_VERSION "4.5.1" CACHE STRING "Swig version we want to use to ensure compatibility")

# set the QuantLib options the way we need them.
# So, they do not need to be provided in the presets or as a cmake -D cache entry.
set(QL_ENABLE_THREAD_SAFE_OBSERVER_PATTERN ON CACHE BOOL "Needed for java's garbage collector" FORCE)
set(QL_THROW_IN_CYCLES ON CACHE BOOL "Throw an exception when a notification loop is detected")
set(QL_FASTER_LAZY_OBJECTS OFF CACHE BOOL "Cause lazy objects to forward just the first notification instead of every one")

# Make the `./mvnw clean verify` build step optional
option(QL_MVN_BUILD_JAVA "Build Java artifacts after native build" ON)

# paths needed throughout the build
cmake_path(SET QL_MVN_QUANTLIB_ROOT external/QuantLib)

cmake_path(SET QL_MVN_QUANTLIB_ROOT_DIR ${CMAKE_SOURCE_DIR}/${QL_MVN_QUANTLIB_ROOT})
cmake_path(SET QL_MVN_QUANTLIB_GENERATED_HEADERS_DIR ${CMAKE_BINARY_DIR}/${QL_MVN_QUANTLIB_ROOT})

cmake_path(SET QL_MVN_QUANTLIB_SWIG_ROOT_DIR ${CMAKE_SOURCE_DIR}/external/QuantLib-SWIG/SWIG)

cmake_path(SET QL_MVN_SWIG_ROOT swig)
cmake_path(SET QL_MVN_ENTRYPOINT_I_FILE ${CMAKE_SOURCE_DIR}/${QL_MVN_SWIG_ROOT}/QuantLibEntrypoint.i)

cmake_path(SET QL_MVN_SWIG_CPP_DIR ${CMAKE_BINARY_DIR}/cpp)

cmake_path(SET QL_MVN_SWIG_JAVA_DIR ${CMAKE_SOURCE_DIR}/java)
cmake_path(SET QL_MVN_SWIG_JAVA_TARGET_DIR ${QL_MVN_SWIG_JAVA_DIR}/target)
cmake_path(SET QL_MVN_SWIG_JAVA_PACKAGE_DIR ${QL_MVN_SWIG_JAVA_TARGET_DIR}/generated-sources/swig/org/quantlib)
cmake_path(SET QL_MVN_SWIG_JAVA_RESOURCES_DIR ${QL_MVN_SWIG_JAVA_TARGET_DIR}/generated-resources/swig)

# Path for package-local cmake modules (use CURRENT_LIST_DIR for superbuild friendliness)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_LIST_DIR}/cmake")
list(APPEND CMAKE_MODULE_PATH "${QL_MVN_QUANTLIB_ROOT_DIR}/cmake")

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_CXX_STANDARD 17)

# we need a static QuantLib library to link against
set(BUILD_SHARED_LIBS OFF)

# Boost setup
include(Boost)

# Link the C runtime statically, so the DLL does not depend on the one the JDK or system provides.
# WIN32 rather than MSVC, which is false for clang++ on Windows.
if (WIN32)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
elseif (APPLE)
    # On APPLE arch arm64, Boost warning are not suppressed, we try it here
    add_compile_options(-isystem ${Boost_INCLUDE_DIRS})
endif ()

add_subdirectory(${QL_MVN_QUANTLIB_ROOT})
add_subdirectory(${QL_MVN_SWIG_ROOT})
