cmake_minimum_required(VERSION 3.27.8)
project(CGLAB3)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -static-libstdc++ -static-libgcc")

find_package(OpenGL REQUIRED)

add_executable(CGLAB3 main.cpp Button.h
        Character.h)

include_directories(${OPENGL_INCLUDE_DIRS})
target_link_libraries(lb3 ${OPENGL_LIBRARIES} winmm)

# Copy DLLs to the output directory
add_custom_command(TARGET CGLAB3 POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
        "C:\\Program Files\\CodeBlocks\\libwinpthread-1.dll"
        $<TARGET_FILE_DIR:CGLAB3>
)
