# XFileTransit

## 快速开始

[编译环境搭建视频](https://b23.tv/YJRrY3s)

## windows环境搭建教程

### 1.下载必要软件包

1. [git](https://git-scm.com/install/windows)
2. [Qt](https://www.qt.io/)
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
