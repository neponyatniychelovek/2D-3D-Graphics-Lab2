cmake_minimum_required(VERSION 3.10)

project(ObjectDetector)

# 1. Path to OpenCV (Same as before)
set(OpenCV_DIR "${CMAKE_SOURCE_DIR}/opencv/build/x64/vc16/lib")

find_package(OpenCV REQUIRED)
include_directories(${OpenCV_INCLUDE_DIRS})

# Create Executable
add_executable(Detector main.cpp)
target_link_libraries(Detector ${OpenCV_LIBS})

# --- AUTO-COPY FILES (PORTABLE MODE) ---

# 2. Copy DLL
add_custom_command(TARGET Detector POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
    "${CMAKE_SOURCE_DIR}/opencv/build/x64/vc16/bin/opencv_world4120d.dll"
    $<TARGET_FILE_DIR:Detector>
)

# 3. Copy Image (Ensure your file is named circles.jpg)
add_custom_command(TARGET Detector POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
    "${CMAKE_SOURCE_DIR}/coins.jpg"
    $<TARGET_FILE_DIR:Detector>
)