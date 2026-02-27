cmake_minimum_required(VERSION 3.20)
project(IotaPlatformRuntime LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

file(GLOB_RECURSE IotaPlatformRuntime_HEADERS  CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.h")
file(GLOB_RECURSE IotaPlatformRuntime_SOURCE   CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Private/*.cpp")
file(GLOB_RECURSE IotaPlatformRuntime_INL      CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/Public/*.inl")

add_library(IotaPlatformRuntime SHARED
    ${IotaPlatformRuntime_HEADERS}
    ${IotaPlatformRuntime_SOURCE}
    ${IotaPlatformRuntime_INL}
)
target_compile_definitions(IotaPlatformRuntime PRIVATE IotaPlatformRuntime_EXPORTS)

target_include_directories(IotaPlatformRuntime PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src/Public
)

target_precompile_headers(IotaPlatformRuntime PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src/Public/IotaPlatformRuntime.h)

