cmake_minimum_required(VERSION 3.20)

# Automatically search MSYS2 clangarm64 for glfw3, glm, slangc, etc.
if(EXISTS "C:/msys64/clangarm64")
    list(PREPEND CMAKE_PREFIX_PATH "C:/msys64/clangarm64")
    list(PREPEND CMAKE_PROGRAM_PATH "C:/msys64/clangarm64/bin")
endif()

project(Advent-of-Shaders LANGUAGES CXX)

# ------------------------------------------------------------------------------
# C++ configuration
# ------------------------------------------------------------------------------

# ------------------------------------------------------------------------------
# Dependencies
# ------------------------------------------------------------------------------

find_package(Vulkan REQUIRED)
find_package(glfw3 CONFIG REQUIRED)
find_package(glm CONFIG REQUIRED)

# ------------------------------------------------------------------------------
# Slang compiler
# ------------------------------------------------------------------------------

find_program(SLANGC_EXECUTABLE slangc
        HINTS
        "$ENV{VULKAN_SDK}/Bin"
        "C:/Users/MukherR/VulkanSDK/1.4.363.0/Bin"
        REQUIRED
)

# ------------------------------------------------------------------------------
# Shader paths
# ------------------------------------------------------------------------------

set(SHADER_SOURCE
        ${CMAKE_CURRENT_SOURCE_DIR}/shaders/shader.slang
)

set(SHADER_OUTPUT_DIR
        ${CMAKE_BINARY_DIR}/shaders
)

set(SHADER_OUTPUT
        ${SHADER_OUTPUT_DIR}/slang.spv
)

# ------------------------------------------------------------------------------
# Compile Slang -> SPIR-V
# ------------------------------------------------------------------------------

add_custom_command(
        OUTPUT ${SHADER_OUTPUT}

        COMMAND ${CMAKE_COMMAND} -E make_directory
        ${SHADER_OUTPUT_DIR}

        COMMAND ${SLANGC_EXECUTABLE}
        ${SHADER_SOURCE}
        -target spirv
        -profile spirv_1_4
        -emit-spirv-directly
        -fvk-use-entrypoint-name
        -entry vertMain
        -entry fragMain
        -o ${SHADER_OUTPUT}

        DEPENDS ${SHADER_SOURCE}

        COMMENT "Compiling Slang shaders"
        VERBATIM
)

add_custom_target(shaders
        DEPENDS ${SHADER_OUTPUT}
)

# ------------------------------------------------------------------------------
# Main executable
# ------------------------------------------------------------------------------

add_executable(${PROJECT_NAME}
        src/main.cpp
)
target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_20)

target_link_libraries(${PROJECT_NAME} PRIVATE
        Vulkan::Vulkan
        glfw
        glm::glm
)

# Ensure shaders build before executable
add_dependencies(${PROJECT_NAME} shaders)

# ------------------------------------------------------------------------------
# Shader output directory
# ------------------------------------------------------------------------------

target_compile_definitions(${PROJECT_NAME} PRIVATE
        SHADER_OUTPUT_DIR="${SHADER_OUTPUT_DIR}"
)

# ------------------------------------------------------------------------------
# GLFW runtime DLL
# ------------------------------------------------------------------------------

if(WIN32)
    add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "C:/msys64/clangarm64/bin/glfw3.dll"
            "$<TARGET_FILE_DIR:${PROJECT_NAME}>"
            COMMENT "Copying GLFW runtime DLL"
    )
endif()