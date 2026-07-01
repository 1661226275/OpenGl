# glad —— OpenGL 函数加载器
# 它本身不自带 CMake 工程，这里把 glad.c 编成一个静态库，
# 并用 PUBLIC 暴露头文件目录，谁链接 glad 谁就能 #include <glad/glad.h>。
add_library(glad STATIC
    src/glad.c
)

target_include_directories(glad PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)
