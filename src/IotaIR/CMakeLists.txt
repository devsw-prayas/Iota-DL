cmake_minimum_required(VERSION 3.20)
project(IotaIR LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaIR_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaIR_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaIR_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaIR SHARED
    ${IotaIR_HEADERS}
    ${IotaIR_SOURCE}
    ${IotaIR_INL}
)
target_compile_definitions(IotaIR PRIVATE IotaIR_EXPORTS)

target_include_directories(IotaIR PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaIR PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaIR.h)
