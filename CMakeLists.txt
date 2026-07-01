cmake_minimum_required(VERSION 3.15)
project(OpenGLApp LANGUAGES C CXX)

# ---------------------------------------------------------------------------
# 全局设置
# ---------------------------------------------------------------------------
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 把可执行文件统一输出到 build/bin，方便找、也方便放运行时资源
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Visual Studio：把本工程设为“启动项目”，打开后直接 F5
set_property(DIRECTORY PROPERTY VS_STARTUP_PROJECT ${PROJECT_NAME})

# ---------------------------------------------------------------------------
# 第三方依赖（源码随仓库，跨平台从源码编译）
# ---------------------------------------------------------------------------

# GLFW：从源码编译，关掉示例/测试/文档以加快首次构建
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS    OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_DOCS     OFF CACHE BOOL "" FORCE)
add_subdirectory(external/glfw)

# glad：只是一个 .c + 头文件，单独用一个 CMakeLists 编成静态库
add_subdirectory(external/glad)

# 系统 OpenGL（跨平台查找：Windows->opengl32, Linux->libGL, macOS->framework）
find_package(OpenGL REQUIRED)

# ---------------------------------------------------------------------------
# 你自己的程序
# ---------------------------------------------------------------------------
add_executable(${PROJECT_NAME}
    src/main.cpp
)

target_link_libraries(${PROJECT_NAME} PRIVATE
    glfw
    glad
    OpenGL::GL
)
