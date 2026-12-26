# Hive as a threaded WCLAP
cmake_minimum_required(VERSION 3.25)
project(hive-wclap VERSION 0.1.1 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")
set(CIRCUIT_FORGE_EXCEPTIONS OFF CACHE BOOL "Built without exceptions, as the original is")
include("${CIRCUIT_FORGE}/cmake/circuit-forge.cmake")

set(ROOT "${CMAKE_CURRENT_LIST_DIR}/..")
set(BUNDLE "${CMAKE_BINARY_DIR}/hive.wclap")
add_executable(plugin_module "${ROOT}/plugin/hive.cpp")
target_include_directories(plugin_module PRIVATE "${CIRCUIT_FORGE_CLAP}" "${ROOT}/modules/opendaw-clap")
circuit_forge_module(plugin_module BUNDLE "${BUNDLE}")
add_custom_command(TARGET plugin_module POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy "${ROOT}/page/index.html" "${BUNDLE}/index.html"
    COMMAND ${CMAKE_COMMAND} -E make_directory "${BUNDLE}/fonts" "${BUNDLE}/opendaw-page"
    COMMAND ${CMAKE_COMMAND} -E copy "${ROOT}/page/fonts/Rubik-300.woff2" "${ROOT}/page/fonts/Rubik-400.woff2" "${BUNDLE}/fonts"
    COMMAND ${CMAKE_COMMAND} -E copy "${ROOT}/modules/opendaw-page/panel.css" "${ROOT}/modules/opendaw-page/panel.js" "${BUNDLE}/opendaw-page"
    VERBATIM)
