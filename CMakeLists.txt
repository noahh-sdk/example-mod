cmake_minimum_required(VERSION 3.21)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if ("${CMAKE_SYSTEM_NAME}" STREQUAL "iOS" OR IOS)
    set(CMAKE_OSX_ARCHITECTURES "arm64")
else()
    set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64")
endif()
set(CMAKE_CXX_VISIBILITY_PRESET hidden)

project(Template VERSION 1.0.0)

# Add all source files inside src (recursively)
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS src/*.cpp)

# Set up the mod binary
add_library(${PROJECT_NAME} SHARED ${SOURCES})

if (NOT DEFINED ENV{NOAHH_SDK})
    message(FATAL_ERROR "Unable to find Noahh SDK! Please define NOAHH_SDK environment variable to point to Noahh")
else()
    message(STATUS "Found Noahh: $ENV{NOAHH_SDK}")
endif()

add_subdirectory($ENV{NOAHH_SDK} ${CMAKE_CURRENT_BINARY_DIR}/noahh)

# Set up dependencies, resources, and link Noahh.
setup_noahh_mod(${PROJECT_NAME})