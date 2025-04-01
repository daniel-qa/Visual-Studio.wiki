# VSCode C# 設定中斷點

**在 Visual Studio Code 中调试 C# 程序并设置断点，你需要完成以下几个步骤：**

## 1. 安装必需的扩展

首先，确保你**安装了 C# 的扩展**。你可以通过以下步骤安装：

打开 VS Code。

在侧边栏点击扩展图标（或按 Ctrl + Shift + X）。

搜索 C# 并安装由 Microsoft 提供的 [C# for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) 扩展。

## 2. 设置调试环境

在你的 C# 项目中，确保你已经**初始化了 launch.json 和 tasks.json 配置文件**。

你可以通过以下步骤生成这些文件：

打开你的 C# 项目文件夹。

**按下 F5，VS Code 会提示你选择一个调试环境，选择 .NET Core，这会自动为你创建 launch.json 文件。**

## 3. 设置断点

在代码中，你可以在需要调试的行前点击行号的左侧，添加一个断点。断点位置会显示为红点。

## 4. 开始调试

你可以按下 F5 键，或者点击调试侧边栏中的绿色播放按钮来启动调试。

调试过程中，如果代码执行到断点位置，程序会暂停，允许你检查变量、堆栈等调试信息。

5. 调试控制
在调试过程中，你可以使用调试面板上的工具来进行：

步进操作（Step Over、Step Into、Step Out）。

查看变量（Watch、Locals）。

查看调用栈（Call Stack）。

这些步骤将帮助你在 VS Code 中顺利地设置断点并调试 C# 程序。