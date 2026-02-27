cmake_minimum_required(VERSION 3.20)
project(IotaIrForge LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaIrForge_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaIrForge_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaIrForge_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaIrForge SHARED
    ${IotaIrForge_HEADERS}
    ${IotaIrForge_SOURCE}
    ${IotaIrForge_INL}
)
target_compile_definitions(IotaIrForge PRIVATE IotaIrForge_EXPORTS)

target_include_directories(IotaIrForge PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaIrForge PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaIrForge.h)

