cmake_minimum_required(VERSION 3.20)
project(IotaModels LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaModels_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaModels_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaModels_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaModels SHARED
    ${IotaModels_HEADERS}
    ${IotaModels_SOURCE}
    ${IotaModels_INL}
)
target_compile_definitions(IotaModels PRIVATE IotaModels_EXPORTS)

target_include_directories(IotaModels PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaModels PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaModels.h)
