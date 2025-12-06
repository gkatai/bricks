cmake_minimum_required(VERSION 3.10)

project(bricks C)
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)

option(BUILD_RELEASE_TARGET "Enable building the release executable" OFF)

set(SOURCES
    src/main.c
)

# Debug target with symbols and no optimizations
add_executable(bricks_debug ${SOURCES})
target_compile_definitions(bricks_debug PRIVATE BUILD_DEBUG=1)
target_compile_options(bricks_debug PRIVATE -O0 -g -fsanitize=address)
target_link_options(bricks_debug PRIVATE -fsanitize=address)

if(BUILD_RELEASE_TARGET)
    # Release target with optimizations
    add_executable(bricks_release ${SOURCES})
    target_compile_definitions(bricks_release PRIVATE BUILD_RELEASE=1)
    target_compile_options(bricks_release PRIVATE -O3)
endif()
