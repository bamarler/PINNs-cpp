cmake_minimum_required(VERSION 3.16)
project(PINNcpp VERSION 0.1.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Find packages
find_package(Eigen3 3.3 REQUIRED NO_MODULE)

# Include directories
include_directories(include)

# Glob source files (for development convenience)
file(GLOB_RECURSE SOURCES "src/*.cpp")

# Add library
add_library(pinn_core ${SOURCES})
target_link_libraries(pinn_core Eigen3::Eigen)

# Add executable
add_executable(pinn_example examples/simple_example.cpp)
target_link_libraries(pinn_example pinn_core Eigen3::Eigen)

# Enable testing
enable_testing()
add_subdirectory(tests)