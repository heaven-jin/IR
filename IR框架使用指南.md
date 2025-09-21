# IR集成环境 v2.0 使用指南

## 概述
IR框架是一个灵活的程序执行环境，支持动态DLL加载、流控制和模块化编程。

## 核心特性

### 1. 自动主程序执行
- IR.exe启动时自动执行`ir_config.o`作为主程序
- 支持命令行参数指定其他.o文件：`IR.exe your_file.o`

### 2. 动态DLL加载
- 通过`dll_config.txt`配置可用的DLL模块
- 使用`load_dll "DLL名称"`语句动态加载DLL
- 支持基础层DLL和扩展DLL

### 3. 流控制和模块化
- 使用`include "文件名.o"`包含其他程序模块
- 支持多层嵌套include调用
- 实现模块化编程和代码复用

## 文件结构

```
IR_Release/
├── IR.exe                 # 主程序
├── dll_config.txt         # DLL配置文件
├── ir_config.o           # 默认主程序
├── dll/                  # DLL目录
│   ├── IR_Console.dll    # 控制台功能
│   ├── base/             # 基础层DLL
│   │   ├── IR_Base.dll
│   │   └── IR_GUI.dll
│   └── external/         # 扩展DLL目录
└── *.o                   # 程序源码文件
```

## 语法说明

### 基础语法
```
# 注释以#开头
IR_Console.IR_PrintLine "输出文本"  # 控制台输出
```

### 动态DLL加载
```
load_dll "IR_GUI"          # 加载GUI模块
load_dll "IR_Network"      # 加载网络模块（如果存在）
```

### 流控制
```
include "module1.o"        # 包含模块1
include "module2.o"        # 包含模块2
```

## 使用示例

### 示例1：基础使用
```bash
# 运行默认主程序
./IR.exe

# 运行指定文件
./IR.exe ir_advanced_test.o
```

### 示例2：创建模块化程序

**main.o**
```
IR_Console.IR_PrintLine "=== 主程序开始 ==="
load_dll "IR_GUI"
include "ui_module.o"
include "logic_module.o"
IR_Console.IR_PrintLine "=== 主程序结束 ==="
```

**ui_module.o**
```
IR_Console.IR_PrintLine "初始化用户界面..."
# GUI相关代码
```

**logic_module.o**
```
IR_Console.IR_PrintLine "执行业务逻辑..."
include "data_module.o"
```

## 配置文件说明

### dll_config.txt
```
# DLL配置文件
# 格式: DLL名称=相对路径

IR_Base=dll\base\IR_Base.dll
IR_GUI=dll\base\IR_GUI.dll
IR_Console=dll\IR_Console.dll

# 扩展DLL
# IR_Network=dll\external\IR_Network.dll
```

## 优势特性

1. **IR.exe稳定性**：主程序代码保持不变，所有功能通过DLL扩展
2. **配置驱动**：通过修改.o文件和配置文件控制程序行为
3. **模块化设计**：支持代码复用和模块化开发
4. **动态扩展**：运行时动态加载所需功能模块
5. **错误容错**：DLL加载失败不会终止程序执行

## 开发建议

1. 将复杂逻辑拆分为多个.o模块文件
2. 使用include实现代码复用
3. 根据需要动态加载DLL以优化性能
4. 利用配置文件管理DLL依赖关系
5. 保持IR.exe不变，通过更新DLL和.o文件扩展功能

## 故障排除

- **DLL加载失败**：检查dll_config.txt配置和DLL文件是否存在
- **include文件不存在**：确保被包含的.o文件在正确路径
- **程序无响应**：检查是否存在无限递归include
- **中文乱码**：确保.o文件使用UTF-8编码保存