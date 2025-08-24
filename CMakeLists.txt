cmake_minimum_required(VERSION 3.20.0)
project(Learn_CUDA VERSION 0.1 LANGUAGES CUDA CXX C)

find_package(CUDAToolkit)

add_subdirectory(1_Reduce)
