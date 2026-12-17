cmake_minimum_required(VERSION 3.10)
project(os_Lab2)

add_executable(parent src/parent.c.cpp)
add_executable(child src/child.c.cpp)

set_target_properties(parent PROPERTIES OUTPUT_NAME "parent.c")
set_target_properties(child PROPERTIES OUTPUT_NAME "child.c")

add_dependencies(parent child)

add_custom_command(TARGET parent POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
    "${CMAKE_CURRENT_SOURCE_DIR}/src/input.txt"
    "$<TARGET_FILE_DIR:parent>/input.txt"
)