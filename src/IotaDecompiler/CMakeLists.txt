cmake_minimum_required(VERSION 3.20)
project(IotaDecompiler LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaDecompiler_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaDecompiler_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaDecompiler_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaDecompiler SHARED
    ${IotaDecompiler_HEADERS}
    ${IotaDecompiler_SOURCE}
    ${IotaDecompiler_INL}
)
target_compile_definitions(IotaDecompiler PRIVATE IotaDecompiler_EXPORTS)

target_include_directories(IotaDecompiler PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaDecompiler PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaDecompiler.h)