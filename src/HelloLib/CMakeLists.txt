cmake_minimum_required(VERSION 3.29 FATAL_ERROR)

project(HelloLib
    VERSION 0.0.1
    DESCRIPTION "Hello Library"
    LANGUAGES CXX)

add_library(HelloLib STATIC)
target_sources(HelloLib
    PRIVATE     src/lib.cc
    PUBLIC      include/HelloLib/lib.hh)
target_include_directories(HelloLib
    PUBLIC      ${CMAKE_CURRENT_SOURCE_DIR}/include)
# target_link_libraries(hello_lib PRIVATE frog_options frog_warnings)
target_compile_features(HelloLib
    PUBLIC      cxx_std_${CMAKE_CXX_STANDARD})

set_target_properties(
    HelloLib
    PROPERTIES  VERSION ${PROJECT_VERSION}
                CXX_VISIBILITY_PRESET hidden
                VISIBILITY_INLINES_HIDDEN YES)

add_library(frog::HelloLib ALIAS HelloLib)
