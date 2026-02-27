cmake_minimum_required(VERSION 3.20)
project(IotaCore LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaCore_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaCore_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaCore_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaCore SHARED
    ${IotaCore_HEADERS}
    ${IotaCore_SOURCE}
    ${IotaCore_INL}
)
target_compile_definitions(IotaCore PRIVATE IotaCore_EXPORTS)

target_include_directories(IotaCore PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaCore PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaCore.h)