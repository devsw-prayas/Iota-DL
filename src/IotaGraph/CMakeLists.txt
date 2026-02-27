cmake_minimum_required(VERSION 3.20)
project(IotaGraph LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaGraph_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaGraph_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaGraph_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaGraph SHARED
    ${IotaGraph_HEADERS}
    ${IotaGraph_SOURCE}
    ${IotaGraph_INL}
)
target_compile_definitions(IotaGraph PRIVATE IotaGraph_EXPORTS)

target_include_directories(IotaGraph PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaGraph PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaGraph.h)
