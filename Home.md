# XFileTransit

## 快速开始

[编译环境搭建视频](https://b23.tv/YJRrY3s)

## windows环境搭建教程

### 1.下载必要软件包

1. [git](https://git-scm.com/install/windows)
2. [Qt6.8.3](https://www.qt.io/)
3. [openSSL](https://slproweb.com/products/Win32OpenSSL.html)
4. [vscode](https://code.visualstudio.com/)(可选)

#### Qt安装讲解
记住你的Qt安装路径，推荐直接填写D:\Qt6.8，这样后续不需要改脚本路径。
组件选择自定义。
<img width="846" height="570" alt="image" src="https://github.com/user-attachments/assets/7c74d66e-b8a4-4dd0-82a9-0aab6a956a18" />

组件选择，选择Qt6.8.3中的MinGW和Build Tool中的CMake即可。
<img width="574" height="501" alt="image" src="https://github.com/user-attachments/assets/32081f2c-cf06-4632-9033-622eeddfbfa0" />

#### OpenSSL安装
推荐使用默认路径，即C:\Program Files\OpenSSL-Win64，这样后续不需要改CMakeLists.txt中的路径

### 2.下载代码
```bash
git clone https://github.com/XQQYT/XFileTransit.git
//进入项目目录
cd XFileTransit
```

### 3.修改工具链文件
打开项目根目录中的mingw-toolchain.cmake
修改以下变量的路径为你刚才安装Qt的路径， 若你的路径设置的就是D:\Qt6.8则不需要修改

<img width="607" height="357" alt="image" src="https://github.com/user-attachments/assets/ce97c0f1-3394-4bf8-995e-f6efce654e62" />

打开根目录下src/source/driver/CMakeLists.txt
修改以下路径为你刚才安装openssl的路径,若你安装openSSL使用的默认路径，即C:\Program Files\OpenSSL-Win64则不需要修改

<img width="726" height="685" alt="image" src="https://github.com/user-attachments/assets/eecd9a14-08d6-412f-9341-ab3396d98060" />

### 4.重命名mingw32-make为make
进入到Qt中MinGW的bin目录，以我为例进入D:\Qt6.8\Tools\mingw1310_64\bin
找到mingw32-make.exe，将其复制一份并将复制品重命名为make.exe，如图
<img width="695" height="394" alt="image" src="https://github.com/user-attachments/assets/001a87e3-2a12-4ebf-9d6b-cb78e0e414b4" />

### 5.开始构建
双击或在命令行中执行项目根目录下的buildWindow.bat脚本

### 6.输出路径
构建脚本将输出到项目根目录中的build-Window-Debug和build-Window-Release中
后续编译只需进入到对应的build目录中，执行make即可




## Linux环境搭建教程

