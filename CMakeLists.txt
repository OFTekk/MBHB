# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(PICO_DEOPTIMIZED_DEBUG 1)

if(NOT DEFINED PICO_3RD_TOOLCHAIN_DIR)
    set(PICO_3RD_TOOLCHAIN_DIR "/opt")
endif()

set(pico3rdInit ${PROJECT_SOURCE_DIR}/3rdPico_init.cmake)
if (EXISTS ${pico3rdInit})
    include(${pico3rdInit})
endif()

if(NOT DEFINED PICO_BOARD)
    set(PICO_BOARD pico CACHE STRING "Board type")
endif()

cmake_minimum_required(VERSION 3.12)

# Pull in SDK (must be before project)
include(pico_sdk_import.cmake)
include(pico_extras_import_optional.cmake)

project(MBHB C CXX ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 23)

if (PICO_SDK_VERSION_STRING VERSION_LESS "2.3.0")
    message(FATAL_ERROR "Raspberry Pi Pico SDK version 2.3.0 (or later) required. Your version is ${PICO_SDK_VERSION_STRING}")
endif()

set(PICO_EXAMPLES_PATH ${PROJECT_SOURCE_DIR})

# If you want debug output from USB (pass -DPICO_STDIO_USB=1) this ensures you don't lose any debug output while USB is set up
if (NOT DEFINED PICO_STDIO_USB_CONNECT_WAIT_TIMEOUT_MS)
    set(PICO_STDIO_USB_CONNECT_WAIT_TIMEOUT_MS 3000)
endif()

# Allow using the example keys, as this is the examples repository
if (NOT DEFINED PICO_ALLOW_EXAMPLE_KEYS)
    set(PICO_ALLOW_EXAMPLE_KEYS 1)
endif()

# Initialize the SDK
pico_sdk_init()

if (NOT FREERTOS_KERNEL_PATH AND NOT DEFINED ENV{FREERTOS_KERNEL_PATH})
    message(FATAL_ERROR "FreeRTOS kernel source path needed as FREERTOS_KERNEL_PATH.")
endif()

include(FreeRTOS_Kernel_import.cmake)

add_executable(MBHB main.cpp)
target_link_libraries(MBHB PRIVATE
        pico_async_context_freertos
        FreeRTOS-Kernel-Heap4
        pico_stdlib
)

if (PICO_CYW43_SUPPORTED)
    target_link_libraries(MBHB PRIVATE pico_cyw43_arch_none)
endif()

target_include_directories(MBHB PUBLIC ./)

# create map/bin/hex file etc.
pico_add_extra_outputs(MBHB)
