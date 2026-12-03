cmake_minimum_required(VERSION 3.20)

project(OpenSea
    VERSION 0.0.1
    LANGUAGES CXX
)

# Set C++ standard
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Create executable
add_executable(OpenSea
    src/main.cpp
)
