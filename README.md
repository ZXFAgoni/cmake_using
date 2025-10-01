# cmake_using
don't want to learn cmake ,just use cmake to build C++project.maybe it can help you.


English:
I provide two methods to create a C++ project (please ensure you have installed the corresponding compiler and added it to the environment variables first).
The following commands run in a Windows environment; for Linux, replace them with corresponding commands.
Remember to modify the corresponding filenames in CMakeLists.txt when using.
Project Directory Structure
plaintext
project_root/  # Assume this is your "current directory" (e.g., the "1 folder" you mentioned)  
├─ src/        # Stores all source files (.cpp/.h) and CMakeLists.txt  
│  ├─ main.cpp  
│  ├─ add1.cpp  
│  ├─ add1.h  
│  └─ CMakeLists.txt  # Key: CMake configuration file is here  
└─ build/      # Build directory (stores temporary files, Makefile, etc., created automatically)  
Method 1: Operate in the build folder
Other code files are placed in src.
1. mkdir build # Create the build folder (skip if it already exists)
2. cd build # Enter the build directory
3. cmake -G "MinGW Makefiles" ../src # src refers to the location of CMakeLists.txt. For the compiler, you can choose your own; I use MinGW, a common C++ compiler.
4. cmake --build . # Note the dot (.) here, which refers to the current folder
5. ./output/app.exe
Method 2: Regular Operation
We are in the current project_root folder, and our code files are placed in src.
Run the command: 
1. cmake -S ./src -B build -G "MinGW Makefiles" # -S specifies the source directory (src, relative path); -B specifies the build directory (project_root/build, relative path)
2. cmake --build ./build # Build the project in the build folder
3. ./output/app.exe # Run the executable
Generated Files Structure
plaintext
project_root/          
├─ src/              # Source files (unchanged)  
│  ├─ main.cpp       
│  ├─ add1.cpp       
│  ├─ add1.h         
│  └─ CMakeLists.txt 
├─ build/            # Build directory (created automatically)  
│  ├─ CMakeCache.txt # CMake cache file  
│  ├─ CMakeFiles/    # Intermediate compilation files (.obj, etc.)  
│  ├─ Makefile       # Build rule file  
│  └─ cmake_install.cmake # Installation configuration  
└─ output/           # Executable output directory (specified in CMakeLists.txt)  
   └─ app.exe       # Generated executable file  


Chinese:
 我提供了两种创建c++ project 的方法（请先确保自己安装了相对应的编译器并且将其设置在环境变量中）
 以下的代码是在windows环境下运行的，如果使用Linux则替换相对应的指令就可以
 在使用的时候记得在CMakeLists.txt中修改相对应的文件名
 项目根目录/  # 假设你操作时的“当前目录”（例如你说的“1的文件夹”）

├─ src/       # 存放所有源文件（.cpp/.h）和 CMakeLists.txt
│  ├─ main.cpp
│  ├─ add1.cpp
│  ├─ add1.h
│  └─ CMakeLists.txt  # 关键：CMake 配置文件在这里
└─ build/     # 构建目录（存放临时文件、Makefile等，自动创建）

处理一：该处理是在build文件夹中运行的，其他部分的代码都放在src
1. mkdir build  # 创建 build 文件夹（若已存在可跳过）
2. cd build     # 进入 build 目录
3. cmake -G "MinGW Makefiles" ../src # src是指的是CMakeLists.txt所处的文件位置，至于编译器的话，可以选择自己的编译器，我选择的是MinGW，比较常见的C++编译器
4. cmake --build . # 注意这个点不要忘记，指的是当前文件夹
5. ./output/app.exe


常规处理：
1. 我们在目前1的文件夹中，我们的相关代码放在src中,
2. 运行指令 cmake -S . -B build -G "MinGW Makefiles" ./src   # -S 源码目录（文件1，相对路径）；-B 构建目录（文件1/build，相对路径）
3. cmake --build ./build # 在build文件夹中构建任务
4. ./output/app.exe # 运行app.exe


生成后的文件Like:
项目根目录/          
├─ src/              # 源文件（不变）
│  ├─ main.cpp       
│  ├─ add1.cpp       
│  ├─ add1.h         
│  └─ CMakeLists.txt 
├─ build/            # 构建目录（自动生成）
│  ├─ CMakeCache.txt # CMake 缓存文件
│  ├─ CMakeFiles/    # 中间编译文件（.obj 等）
│  ├─ Makefile       # 构建规则文件
│  └─ cmake_install.cmake # 安装配置
└─ output/           # 可执行文件输出目录（由 CMakeLists.txt 指定）
   └─ app.exe       # 生成的可执行文件