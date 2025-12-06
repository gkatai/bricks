cmake_minimum_required(VERSION 3.20)

project(bricks LANGUAGES C)

set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(INDEX_HTML_TEMPLATE "${CMAKE_CURRENT_SOURCE_DIR}/index.html.in")
configure_file("${INDEX_HTML_TEMPLATE}" "${CMAKE_CURRENT_BINARY_DIR}/index.html" @ONLY)

if(NOT CMAKE_SYSTEM_NAME STREQUAL "Emscripten")
    message(FATAL_ERROR "This project must be configured with emcmake (Emscripten toolchain).")
endif()

add_subdirectory(libs/flecs)

add_executable(${PROJECT_NAME}
    src/main.c
)

target_include_directories(${PROJECT_NAME} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/libs/flecs/include"
)

target_link_libraries(${PROJECT_NAME} PRIVATE flecs::flecs_static)

set(EMSCRIPTEN_COMMON_OPTIONS
    "-sALLOW_MEMORY_GROWTH=1"
    "-sSTACK_SIZE=1mb"
    "-sEXPORTED_RUNTIME_METHODS=cwrap"
    "-sMODULARIZE=1"
    "-sEXPORT_ES6=1"
    "-sEXPORT_NAME=\"my_app\""
)

target_link_options(${PROJECT_NAME} PRIVATE ${EMSCRIPTEN_COMMON_OPTIONS})

target_compile_options(${PROJECT_NAME} PRIVATE
    $<$<CONFIG:Debug>:-fsanitize=address>
    $<$<CONFIG:Debug>:-g>
)

target_link_options(${PROJECT_NAME} PRIVATE
    $<$<CONFIG:Debug>:-fsanitize=address>
    $<$<CONFIG:Debug>:-gsource-map>
    $<$<CONFIG:Debug>:-gseparate-dwarf>
)

add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            "${CMAKE_SOURCE_DIR}/src"
            "${CMAKE_CURRENT_BINARY_DIR}/src"
    COMMENT "Copying source files for browser debugging"
)

find_program(EMRUN_EXECUTABLE emrun)
if(EMRUN_EXECUTABLE)
    add_custom_target(run
        COMMAND ${EMRUN_EXECUTABLE}
                --no_browser
                --serve_root "${CMAKE_CURRENT_BINARY_DIR}"
                "${CMAKE_CURRENT_BINARY_DIR}/index.html"
        DEPENDS ${PROJECT_NAME}
        WORKING_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}"
        COMMENT "Starting application with emrun"
        USES_TERMINAL
    )
else()
    message(WARNING "emrun executable not found; 'run' target will not be available.")
endif()
