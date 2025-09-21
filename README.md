# IR框架 (Integrated Runtime) - 完整开发者文档包

## 🎯 项目概述

IR框架是一个创新的模块化程序开发平台，专为Windows桌面应用开发设计。它采用独特的脚本驱动架构，通过.o文件（IR脚本）和DLL模块的结合，为开发者提供了一个灵活、高效的应用程序开发环境。

## 📦 发布包内容

### 核心文件
- `IR.exe` - IR集成环境核心解释器
- `ir_config.o` - 主程序配置脚本
- `dll_config.txt` - DLL模块配置文件

### DLL模块
- `dll/IR_Console.dll` - 控制台输入输出模块
- `dll/IR_GUI.dll` - 图形用户界面模块
- `dll/IR_Math.dll` - 数学计算模块
- `dll/IR_File.dll` - 文件操作模块
- `dll/IR_System.dll` - 系统功能模块
- `dll/IR_TextEditor.dll` - 文本编辑器模块

### 演示程序
- `IR_Demo_Complete.o` - 完整功能演示程序
- `IR_Demo_Calculator.o` - 计算器演示程序
- `ir_text_editor.o` - 文本编辑器演示

### 文档资料
- `IR框架DLL开发设计文档.md` - DLL开发规范和指南
- `IR框架开发者指南.md` - 完整的开发者使用指南
- `IR框架API参考文档.md` - 详细的API函数参考
- `IR框架功能总结.md` - 框架特性和功能总结
- `IR框架使用指南.md` - 快速入门和使用说明

## 🚀 快速开始

### 1. 运行Hello World

创建文件 `hello.o`：
```ir
load_dll "IR_Console"
IR_Console.IR_PrintLine "Hello, IR Framework!"
```

运行：
```bash
IR.exe hello.o
```

### 2. 运行完整演示

```bash
IR.exe IR_Demo_Complete.o
```

### 3. 运行计算器演示

```bash
IR.exe IR_Demo_Calculator.o
```

### 4. 运行文本编辑器

```bash
IR.exe ir_text_editor.o
```

## 📚 文档指南

### 新手入门
1. **阅读顺序**：
   - 先阅读 `IR框架功能总结.md` 了解框架概述
   - 然后阅读 `IR框架开发者指南.md` 学习基础语法
   - 参考 `IR框架API参考文档.md` 查找具体函数

2. **实践学习**：
   - 运行演示程序了解功能
   - 修改演示代码进行实验
   - 创建自己的简单程序

### 进阶开发
1. **模块开发**：
   - 阅读 `IR框架DLL开发设计文档.md`
   - 学习DLL开发规范和最佳实践
   - 创建自定义功能模块

2. **项目开发**：
   - 使用模块化设计组织代码
   - 利用include语句管理大型项目
   - 遵循命名规范和编码标准

## 🏗️ 框架架构

```
IR.exe (核心解释器)
    ↓
ir_config.o (主程序脚本)
    ↓
DLL模块 (功能封装层)
    ↓
系统API (底层实现)
```

### 核心特性
- ✅ **模块化设计** - 清晰的功能边界，便于维护
- ✅ **动态加载** - 运行时加载DLL，支持热插拔
- ✅ **脚本驱动** - 简洁的.o文件语法，易于学习
- ✅ **稳定核心** - IR.exe保持稳定，功能通过DLL扩展
- ✅ **跨模块调用** - 统一的API接口，模块间无缝协作

## 🎮 演示程序说明

### IR_Demo_Complete.o
**完整功能演示程序**
- 展示所有核心模块功能
- 包含GUI界面和交互演示
- 适合了解框架整体能力

**功能包括**：
- 控制台输入输出演示
- GUI控件创建和事件处理
- 数学计算功能展示
- 文件操作演示
- 系统信息获取
- 小游戏和图形绘制

### IR_Demo_Calculator.o
**计算器演示程序**
- 完整的GUI计算器应用
- 支持基本四则运算
- 展示事件驱动编程模型
- 演示复杂GUI应用开发

**特性**：
- 标准计算器界面
- 按钮点击事件处理
- 数学运算模块调用
- 错误处理和用户反馈

### ir_text_editor.o
**文本编辑器演示**
- 功能完整的文本编辑器
- 支持文件的新建、打开、保存
- 展示文本处理和文件操作
- 演示复杂应用的模块化设计

## 🛠️ 开发环境要求

### 运行环境
- Windows 10/11 (64位)
- .NET Framework 4.7.2或更高版本
- 至少100MB可用磁盘空间

### 开发环境（DLL开发）
- Visual Studio 2019或更高版本
- Windows 10 SDK
- C++编译器支持

## 📖 API模块概览

### IR_Console - 控制台模块
```ir
IR_Console.IR_PrintLine "输出文本"
user_input = IR_Console.IR_ReadLine
```

### IR_GUI - 图形界面模块
```ir
window_id = IR_GUI.IR_CreateWindow "标题" 100 100 800 600
button_id = IR_GUI.IR_CreateButton window_id "按钮" 50 50 100 30
IR_GUI.IR_ShowWindow window_id true
```

### IR_Math - 数学计算模块
```ir
result = IR_Math.IR_Add 10 20
root = IR_Math.IR_Sqrt 16
angle = IR_Math.IR_Sin 1.5708
```

### IR_File - 文件操作模块
```ir
content = IR_File.IR_ReadFile "config.txt"
IR_File.IR_WriteFile "output.txt" "Hello World"
exists = IR_File.IR_FileExists "data.txt"
```

### IR_System - 系统功能模块
```ir
time = IR_System.IR_GetCurrentTime
width = IR_System.IR_GetScreenWidth
IR_System.IR_Sleep 1000
```

## 🔧 自定义开发

### 创建新的.o程序

1. **基础结构**：
```ir
# 加载需要的模块
load_dll "IR_Console"
load_dll "IR_GUI"

# 定义全局变量
main_window = 0

# 主程序函数
function main():
    # 程序逻辑
endfunction

# 启动程序
main()
```

2. **模块化设计**：
```ir
# main.o - 主程序
include "ui_module.o"
include "logic_module.o"

function main():
    setup_ui()
    start_logic()
endfunction

main()
```

### 扩展DLL模块

参考 `IR框架DLL开发设计文档.md` 了解：
- DLL开发规范
- 函数导出标准
- 错误处理机制
- 最佳实践指南

## 🐛 故障排除

### 常见问题

**问题1**: 程序启动时提示DLL加载失败
**解决**: 检查dll文件夹是否完整，确保所有DLL文件存在

**问题2**: 中文字符显示乱码
**解决**: 确保系统支持UTF-8编码，或在命令行运行 `chcp 65001`

**问题3**: .o文件语法错误
**解决**: 检查语法是否正确，参考API文档确认函数名和参数

**问题4**: 窗口创建失败
**解决**: 检查屏幕分辨率和窗口坐标，确保参数合理

### 调试技巧

1. **使用控制台输出调试**：
```ir
IR_Console.IR_PrintLine "调试: 变量值 = " + variable
```

2. **检查返回值**：
```ir
result = IR_GUI.IR_CreateWindow "Test" 100 100 400 300
if result < 0:
    IR_Console.IR_PrintLine "窗口创建失败，错误码: " + result
endif
```

3. **分步测试**：
将复杂功能分解为简单步骤，逐步测试验证

## 🤝 社区和支持

### 获取帮助
- **文档**: 查阅完整的API参考文档
- **示例**: 研究演示程序的实现方式
- **实验**: 修改示例代码进行学习

### 贡献指南
- 报告Bug和问题
- 提交功能建议
- 分享使用经验
- 贡献示例代码

## 📄 许可证

本项目采用开源许可证，详细信息请查看LICENSE文件。

## 🔄 版本信息

**当前版本**: v1.0.0
**发布日期**: 2024年
**更新内容**:
- 完整的模块化架构
- 六大核心功能模块
- 完整的文档体系
- 丰富的演示程序

---

## 🎉 开始您的IR框架之旅

1. **运行演示**: `IR.exe IR_Demo_Complete.o`
2. **阅读文档**: 从功能总结开始
3. **动手实践**: 创建您的第一个.o程序
4. **深入学习**: 探索DLL开发和高级功能

欢迎使用IR框架，开启高效的程序开发之旅！