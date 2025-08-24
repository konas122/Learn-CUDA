
# find_package(BLAS REQUIRED)

add_executable(reduce_0 reduce_0.cu)
target_link_libraries(reduce_0 PRIVATE CUDA::cudart ${CUDA_cublas_LIBRARY})
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(reduce_0 PRIVATE $<$<COMPILE_LANGUAGE:CUDA>:-G>)
endif()


add_executable(reduce_1 reduce_1.cu)
target_link_libraries(reduce_1 PRIVATE CUDA::cudart ${CUDA_cublas_LIBRARY})
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(reduce_1 PRIVATE $<$<COMPILE_LANGUAGE:CUDA>:-G>)
endif()


add_executable(reduce_2 reduce_2.cu)
target_link_libraries(reduce_2 PRIVATE CUDA::cudart ${CUDA_cublas_LIBRARY})
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(reduce_2 PRIVATE $<$<COMPILE_LANGUAGE:CUDA>:-G>)
endif()


add_executable(reduce_3 reduce_3.cu)
target_link_libraries(reduce_3 PRIVATE CUDA::cudart ${CUDA_cublas_LIBRARY})
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(reduce_3 PRIVATE $<$<COMPILE_LANGUAGE:CUDA>:-G>)
endif()

add_executable(reduce_4 reduce_4.cu)
target_link_libraries(reduce_4 PRIVATE CUDA::cudart ${CUDA_cublas_LIBRARY})
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(reduce_4 PRIVATE $<$<COMPILE_LANGUAGE:CUDA>:-G>)
endif()
