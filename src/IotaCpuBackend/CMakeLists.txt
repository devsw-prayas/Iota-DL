cmake_minimum_required(VERSION 3.20)
project(IotaCpuBackend LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaCpuBackend_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaCpuBackend_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaCpuBackend_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaCpuBackend SHARED
    ${IotaCpuBackend_HEADERS}
    ${IotaCpuBackend_SOURCE}
    ${IotaCpuBackend_INL}
)
target_compile_definitions(IotaCpuBackend PRIVATE IotaCpuBackend_EXPORTS)

target_include_directories(IotaCpuBackend PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaCpuBackend PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaCpuBackend.h)
