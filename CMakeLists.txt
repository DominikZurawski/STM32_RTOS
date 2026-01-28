cmake_minimum_required(VERSION 3.22)

set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)
#
# This file is generated only once,
# and is not re-generated if converter is called multiple times.
#
# User is free to modify the file as much as necessary
#

# Setup compiler settings
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)


# Define the build type
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

# Set the project name
set(CMAKE_PROJECT_NAME FreeRTOS_Projects)

# Enable compile command to ease indexing with e.g. clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS TRUE)

# Core project settings
# project(${CMAKE_PROJECT_NAME})
project(${CMAKE_PROJECT_NAME} C ASM)
message("Build type: " ${CMAKE_BUILD_TYPE})

# Definicje CPU dla STM32L476RG (Cortex-M4F)
add_compile_options(
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
)

add_link_options(
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
)


# Dodajemy flagi do kompilatora C, ASM i Linkera
add_compile_options(${MCU_FLAGS})
add_link_options(${MCU_FLAGS})

# (Opcjonalnie) Definiujemy makra, które mogą być potrzebne
add_compile_definitions(STM32L476xx USE_HAL_DRIVER)

# Enable CMake support for ASM and C languages
enable_language(C ASM)

# Create an executable object type
add_executable(${CMAKE_PROJECT_NAME})

# target_link_options(${PROJECT_NAME} PRIVATE 
#     --specs=nosys.specs 
#     -lc -lrdimon
# )


# Add STM32CubeMX generated sources
add_subdirectory(cmake/stm32cubemx)

# Wyklucz sysmem.c z listy źródeł 
set_source_files_properties(
    "${CMAKE_SOURCE_DIR}/Core/Src/sysmem.c" 
    PROPERTIES HEADER_FILE_ONLY TRUE
)

# Wyklucz syscalls.c z listy źródeł
# set_source_files_properties(
#     "${CMAKE_SOURCE_DIR}/Core/Src/syscalls.c" 
#     PROPERTIES HEADER_FILE_ONLY TRUE
# )

# Link directories setup
target_link_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined library search paths
)

# Add sources to executable
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user sources here
)

# Add include paths
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined include paths
)

# Add project symbols (macros)
target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE
    # Add user defined symbols
)

# Remove wrong libob.a library dependency when using cpp files
list(REMOVE_ITEM CMAKE_C_IMPLICIT_LINK_LIBRARIES ob)

# Wskaż plik skryptu linkera
set(LINKER_SCRIPT "${CMAKE_SOURCE_DIR}/STM32L476XX_FLASH.ld")

target_link_options(${CMAKE_PROJECT_NAME} PRIVATE
    # -T${LINKER_SCRIPT} 
    -Wl,-Map=${CMAKE_PROJECT_NAME}.map 
    -Wl,--gc-sections
    --specs=nosys.specs
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
)


# Add linked libraries
target_link_libraries(${CMAKE_PROJECT_NAME}
    stm32cubemx

    # Add user defined libraries
)

# 1. Definiujemy ścieżki do FreeRTOS 
set(FREERTOS_ROOT "${CMAKE_SOURCE_DIR}/ThirdParty/FreeRTOS")
set(FREERTOS_PORT "${FREERTOS_ROOT}/portable/GCC/ARM_CM4F")

# 2. Tworzymy listę plików źródłowych FreeRTOS 
set(FREERTOS_SOURCES
    "${FREERTOS_ROOT}/tasks.c"
    "${FREERTOS_ROOT}/queue.c"
    "${FREERTOS_ROOT}/list.c"
    "${FREERTOS_ROOT}/timers.c"       # Opcjonalne
    "${FREERTOS_ROOT}/event_groups.c" # Opcjonalne
    "${FREERTOS_PORT}/port.c"         # Port dla STM32L4
    "${FREERTOS_ROOT}/portable/MemMang/heap_4.c" # Wybrany menedżer pamięci
)

# 3. Dodajemy te pliki do Twojego głównego celu
target_sources(${CMAKE_PROJECT_NAME} PRIVATE
    ${FREERTOS_SOURCES}
)

# 4. Dodajemy ścieżki do nagłówków (.h)
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    "${FREERTOS_ROOT}/include"
    "${FREERTOS_PORT}"
)

# 5. Ścieżki do SEGGER
target_include_directories(${PROJECT_NAME} PRIVATE
    "ThirdParty/Segger/Config"
    "ThirdParty/Segger/OS"
    "ThirdParty/Segger/SEGGER"
    "ThirdParty/Segger/Rec" 
)

target_sources(${PROJECT_NAME} PRIVATE
    "ThirdParty/Segger/Config/SEGGER_SYSVIEW_Conf.c"
    "ThirdParty/Segger/OS/SEGGER_SYSVIEW_FreeRTOS.c"
    "ThirdParty/Segger/SEGGER/SEGGER_SYSVIEW.c"
    "ThirdParty/Segger/SEGGER/SEGGER_RTT.c"
    "ThirdParty/Segger/Rec/segger_uart.c"
    # Opcjonalnie, jeśli używamy ASM (szybsze):
    "ThirdParty/Segger/SEGGER/SEGGER_RTT_ASM_ARMv7M.S" 
)
