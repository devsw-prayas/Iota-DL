cmake_minimum_required(VERSION 3.20)
project(IotaGpuRuntime LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaGpuRuntime_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaGpuRuntime_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaGpuRuntime_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaGpuRuntime SHARED
    ${IotaGpuRuntime_HEADERS}
    ${IotaGpuRuntime_SOURCE}
    ${IotaGpuRuntime_INL}
)
target_compile_definitions(IotaGpuRuntime PRIVATE IotaGpuRuntime_EXPORTS)

target_include_directories(IotaGpuRuntime PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaGpuRuntime PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaGpuRuntime.h)
