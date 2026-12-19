cmake_minimum_required(VERSION 3.21)
project(Chess LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# SDL3 / SDL3_image locations. Override on the command line or in
# CMakeUserPresets.json if they live somewhere else on your machine.
set(SDL3_DIR "C:/SDL3-devel-3.2.24-VC/SDL3-3.2.24/cmake" CACHE PATH "Folder containing SDL3Config.cmake")
set(SDL3_image_DIR "C:/SDL3_image-devel-3.2.4-VC/SDL3_image-3.2.4/cmake" CACHE PATH "Folder containing SDL3_imageConfig.cmake")

find_package(SDL3 REQUIRED CONFIG)
find_package(SDL3_image REQUIRED CONFIG)

add_executable(Chess
    Chess/main.cpp
    Chess/board.cpp
    Chess/attacks.cpp
    Chess/board.h
    Chess/bitboard.h
    Chess/attacks.h
)

target_link_libraries(Chess PRIVATE SDL3::SDL3 SDL3_image::SDL3_image)

if(MSVC)
    target_compile_options(Chess PRIVATE /W3 /permissive- /sdl)
else()
    target_compile_options(Chess PRIVATE -Wall -Wextra)
endif()

# Copy SDL DLLs and the resources folder next to the executable
add_custom_command(TARGET Chess POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different $<TARGET_RUNTIME_DLLS:Chess> $<TARGET_FILE_DIR:Chess>
    COMMAND ${CMAKE_COMMAND} -E copy_directory ${CMAKE_CURRENT_SOURCE_DIR}/Chess/resources $<TARGET_FILE_DIR:Chess>/resources
    COMMAND_EXPAND_LISTS
)
