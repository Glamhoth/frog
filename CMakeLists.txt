cmake_minimum_required(VERSION 3.29 FATAL_ERROR)

# Disable modules support
cmake_policy(SET CMP0155 OLD)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_EXTENSIONS OFF)

project(
    frog
    VERSION 0.0.1
    DESCRIPTION "Framework for Role-playing Oldschool Games"
    LANGUAGES CXX)

set(CMAKE_CXX_VISIBILITY_PRESET hidden)

# target_compile_features(frog_options INTERFACE cxx_std_${CMAKE_CXX_STANDARD})

add_subdirectory(src)
