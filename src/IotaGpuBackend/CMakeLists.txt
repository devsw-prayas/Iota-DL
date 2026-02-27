cmake_minimum_required(VERSION 3.20)
project(IotaGpuBackend LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaGpuBackend_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaGpuBackend_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaGpuBackend_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaGpuBackend SHARED
    ${IotaGpuBackend_HEADERS}
    ${IotaGpuBackend_SOURCE}
    ${IotaGpuBackend_INL}
)
target_compile_definitions(IotaGpuBackend PRIVATE IotaGpuBackend_EXPORTS)

target_include_directories(IotaGpuBackend PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaGpuBackend PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaGpuBackend.h)
