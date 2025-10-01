cmake_minimum_required(VERSION 4.0) # please chose the right one.
project(app)
# 关键：指定 exe 输出目录（例如：项目根目录下的 bin 文件夹）
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/../output) # 这可以在src的上一个文件夹的output文件夹中输出
add_executable(app add1.cpp main.cpp) # 根据自己的文件在后面添加cpp或者c文件
