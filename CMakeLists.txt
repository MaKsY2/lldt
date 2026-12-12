cmake_minimum_required(VERSION 3.20)
project(lldt LANGUAGES CXX)

set(CMAKE_CXX_STANDART 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(lldt src/main.cpp)