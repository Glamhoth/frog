cmake_minimum_required(VERSION 3.29 FATAL_ERROR)

project(HelloGame
    VERSION 0.0.1
    DESCRIPTION "Hello Game"
    LANGUAGES CXX
)

add_executable(HelloGame)
target_sources(HelloGame
    PRIVATE     app.cc
                main.cc
                app.hh)
target_include_directories(HelloGame
    PRIVATE     ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(HelloGame
    PRIVATE     frog::HelloLib)
