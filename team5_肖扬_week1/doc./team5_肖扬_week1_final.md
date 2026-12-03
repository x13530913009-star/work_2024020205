# Week1 实验报告
https://github.com/x13530913009-star/work_2024020205/tree/e65d574ccbcc33841d02e85189a583dfc08de4ca/team5_%E8%82%96%E6%89%AC_week1/doc.
## 1. 实验任务
本次实验完成三项必做任务：
1. 完成Ubuntu20.04 系统安装，实现双系统启动切换，保存对应实验截图。
2. 在Ubuntu中安装配置VSCode，配置C++开发环境，编写并运行C++ Hello World程序。
3. 学习Git基础命令完成代码版本管理，使用Markdown撰写本次实验报告。

实验学习目标：
- 下载vmware虚拟机
- 掌握VSCode安装、插件配置、C++编译调试基础
- 掌握Ubuntu换源、基础开发工具安装
- 掌握Git基础仓库初始化、提交、推送整套流程
- 熟练使用Markdown语法完成实验文档撰写

## 2. 实现过程(含主要步骤与截图)


### 2.1Ubuntu20.04 系统安装
1. **前期准备**
- 前往博通官网下载vmware
![](/img/f39aa35b895272cd3fc476c8beee0982.png)
- 下载ubuntu20.04
2. **安装配置ubuntu系统**
![](/img/1ca33da21f3d16cb2424cda9b03b4789.png)

### 2.2下载并配置完成vs code
1. 上vscode官网选择macos下载
![](/img/7fa47880b4402c7ecbcb5483ca4e6c1f.png)
2. 配置vscode
![](/img/4d6398c17addbe109e0e1338bb81a0b0.png)
3. hello world编写
![](/img/2262a698b0e865e5c7f55dd91b6c3c0f.png)



### 2.3 Ubuntu基础配置
1. **更换国内软件源（清华/中科大源）**
编辑`/etc/apt/sources.list`，替换为国内镜像源，执行更新命令：
```bash
sudo apt update
sudo apt upgrade