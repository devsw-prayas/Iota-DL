cmake_minimum_required(VERSION 3.20)
project(IotaEngine LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaEngine_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaEngine_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaEngine_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaEngine SHARED
    ${IotaEngine_HEADERS}
    ${IotaEngine_SOURCE}
    ${IotaEngine_INL}
)
target_compile_definitions(IotaEngine PRIVATE IotaEngine_EXPORTS)

target_include_directories(IotaEngine PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaEngine PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaEngine.h)