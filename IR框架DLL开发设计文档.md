# IR框架 DLL开发设计文档

## 1. 框架架构概述

### 1.1 整体架构

IR（Integrated Runtime）集成环境采用模块化架构设计：

```
IR.exe (核心引擎)
    ↓
ir_config.o (主程序脚本)
    ↓
DLL模块 (功能封装层)
    ↓
系统API (底层实现)
```

### 1.2 核心组件

- **IR.exe**: 核心解释器引擎，负责解析.o文件和调用DLL函数
- **.o文件**: IR脚本源码，使用类似Python的简洁语法
- **DLL模块**: 功能封装层，将系统API封装为IR可调用的函数
- **dll_config.txt**: DLL配置文件，管理可用的DLL模块

### 1.3 设计原则

1. **稳定性**: IR.exe保持稳定，不频繁修改
2. **模块化**: 功能通过DLL模块实现，便于扩展
3. **动态性**: 支持运行时动态加载DLL
4. **简洁性**: .o文件语法简单易学

## 2. DLL开发规范

### 2.1 命名规范

- **DLL文件名**: `IR_[模块名].dll` (如: IR_GUI.dll, IR_Console.dll)
- **函数名**: `IR_[功能描述]` (如: IR_CreateWindow, IR_PrintLine)
- **参数名**: `ir_[参数名]` (如: ir_window_id, ir_text)

### 2.2 函数导出规范

```cpp
// 标准导出格式
extern "C" {
    __declspec(dllexport) [返回类型] IR_[函数名]([参数列表]);
}

// 示例
extern "C" {
    __declspec(dllexport) int IR_CreateWindow(const char* ir_title, int ir_x, int ir_y, int ir_width, int ir_height);
    __declspec(dllexport) void IR_ShowWindow(int ir_window_id, bool ir_visible);
}
```

### 2.3 数据类型映射

| IR类型 | C++类型 | 说明 |
|--------|---------|------|
| int | int | 32位整数 |
| float | double | 双精度浮点数 |
| string | const char* | UTF-8编码字符串 |
| bool | bool | 布尔值 |
| handle | int | 句柄ID |

### 2.4 错误处理规范

```cpp
// 返回值约定
// 成功: 返回正值或0
// 失败: 返回负值

// 示例
int IR_CreateWindow(const char* ir_title, int ir_x, int ir_y, int ir_width, int ir_height) {
    if (!ir_title) return -1; // 参数错误
    
    HWND hwnd = CreateWindowEx(...);
    if (!hwnd) return -2; // 创建失败
    
    return RegisterWindow(hwnd); // 返回窗口ID
}
```

## 3. DLL开发流程

### 3.1 开发环境准备

1. **编译器**: Visual Studio 2019或更高版本
2. **SDK**: Windows 10 SDK
3. **工具链**: MSVC编译器

### 3.2 创建新DLL模块

#### 步骤1: 创建项目结构

```
ir_dll/
├── IR_[模块名].h      # 头文件
├── IR_[模块名].cpp    # 实现文件
└── build_[模块名].bat # 构建脚本
```

#### 步骤2: 编写头文件

```cpp
// IR_Example.h
#ifndef IR_EXAMPLE_H
#define IR_EXAMPLE_H

#ifdef __cplusplus
extern "C" {
#endif

// 函数声明
__declspec(dllexport) int IR_ExampleFunction(const char* ir_param);
__declspec(dllexport) void IR_ExampleCleanup();

#ifdef __cplusplus
}
#endif

#endif // IR_EXAMPLE_H
```

#### 步骤3: 实现功能

```cpp
// IR_Example.cpp
#include "IR_Example.h"
#include <windows.h>
#include <iostream>

// 全局变量管理
static std::map<int, void*> g_handles;
static int g_next_id = 1;

int IR_ExampleFunction(const char* ir_param) {
    if (!ir_param) return -1;
    
    // 实现具体功能
    // ...
    
    return g_next_id++;
}

void IR_ExampleCleanup() {
    // 清理资源
    g_handles.clear();
}
```

#### 步骤4: 创建构建脚本

```batch
@echo off
chcp 65001 >nul
echo 正在编译 IR_Example.dll...

g++ -shared -o IR_Example.dll IR_Example.cpp -luser32 -lgdi32

if exist IR_Example.dll (
    echo IR_Example.dll 编译成功！
    copy IR_Example.dll ..\IR_Release\dll\
) else (
    echo 编译失败！
)

pause
```

### 3.3 注册DLL模块

在`dll_config.txt`中添加新模块：

```
IR_Example|dll/IR_Example.dll|1.0.0|true
```

格式: `模块名|路径|版本|自动加载`

## 4. 最佳实践

### 4.1 内存管理

```cpp
// 字符串返回值处理
char* IR_GetSomeText() {
    static char buffer[1024];
    strcpy_s(buffer, sizeof(buffer), "返回的文本");
    return buffer; // 使用静态缓冲区
}

// 或者使用全局缓冲区管理
static std::string g_string_buffer;

const char* IR_GetDynamicText() {
    g_string_buffer = "动态生成的文本";
    return g_string_buffer.c_str();
}
```

### 4.2 线程安全

```cpp
#include <mutex>

static std::mutex g_mutex;
static std::map<int, HWND> g_windows;

int IR_CreateWindow(const char* ir_title, int ir_x, int ir_y, int ir_width, int ir_height) {
    std::lock_guard<std::mutex> lock(g_mutex);
    
    // 线程安全的操作
    HWND hwnd = CreateWindowEx(...);
    if (hwnd) {
        int id = g_next_id++;
        g_windows[id] = hwnd;
        return id;
    }
    return -1;
}
```

### 4.3 错误日志

```cpp
#include <fstream>

void IR_LogError(const char* ir_message) {
    std::ofstream log("ir_error.log", std::ios::app);
    if (log.is_open()) {
        log << "[ERROR] " << ir_message << std::endl;
        log.close();
    }
}
```

### 4.4 资源清理

```cpp
// DLL卸载时的清理函数
BOOL APIENTRY DllMain(HMODULE hModule, DWORD ul_reason_for_call, LPVOID lpReserved) {
    switch (ul_reason_for_call) {
    case DLL_PROCESS_ATTACH:
        // 初始化
        break;
    case DLL_PROCESS_DETACH:
        // 清理资源
        IR_ExampleCleanup();
        break;
    }
    return TRUE;
}
```

## 5. 调试和测试

### 5.1 调试技巧

1. **使用OutputDebugString输出调试信息**:

```cpp
void IR_DebugPrint(const char* ir_message) {
    OutputDebugStringA(ir_message);
}
```

2. **创建测试.o文件**:

```ir
# test_example.o
load_dll "IR_Example"

IR_Console.IR_PrintLine "开始测试 IR_Example 模块"
result = IR_Example.IR_ExampleFunction "测试参数"
IR_Console.IR_PrintLine "函数返回值: " + result
```

### 5.2 性能测试

```cpp
#include <chrono>

int IR_PerformanceTest() {
    auto start = std::chrono::high_resolution_clock::now();
    
    // 执行测试代码
    
    auto end = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);
    
    return static_cast<int>(duration.count());
}
```

## 6. 部署和分发

### 6.1 DLL依赖检查

使用Dependency Walker检查DLL依赖：

```batch
# 检查依赖
dumpbin /dependents IR_Example.dll
```

### 6.2 版本管理

在DLL中添加版本信息：

```cpp
const char* IR_GetVersion() {
    return "1.0.0";
}

const char* IR_GetDescription() {
    return "IR Example Module - 示例模块";
}
```

### 6.3 文档生成

为每个DLL模块创建API文档：

```markdown
# IR_Example API参考

## IR_ExampleFunction

**功能**: 示例函数

**语法**: `result = IR_Example.IR_ExampleFunction "参数"`

**参数**:
- `ir_param` (string): 输入参数

**返回值**:
- 成功: 正整数ID
- 失败: 负数错误码

**示例**:
```ir
load_dll "IR_Example"
result = IR_Example.IR_ExampleFunction "Hello World"
if result > 0:
    IR_Console.IR_PrintLine "成功，ID: " + result
else:
    IR_Console.IR_PrintLine "失败，错误码: " + result
endif
```
```

## 7. 常见问题和解决方案

### 7.1 编译错误

**问题**: 找不到Windows.h
**解决**: 安装Windows SDK

**问题**: 链接错误
**解决**: 检查库文件路径和依赖

### 7.2 运行时错误

**问题**: DLL加载失败
**解决**: 检查DLL路径和依赖库

**问题**: 函数调用失败
**解决**: 检查函数名和参数类型

### 7.3 性能问题

**问题**: 函数调用缓慢
**解决**: 优化算法，减少系统调用

**问题**: 内存泄漏
**解决**: 使用智能指针，及时释放资源

## 8. 扩展指南

### 8.1 添加新功能模块

1. 分析需求，设计API接口
2. 创建DLL项目
3. 实现核心功能
4. 编写测试用例
5. 更新配置文件
6. 编写文档

### 8.2 集成第三方库

```cpp
// 示例：集成JSON库
#include "json/json.h"

const char* IR_ParseJSON(const char* ir_json_string) {
    Json::Value root;
    Json::Reader reader;
    
    if (reader.parse(ir_json_string, root)) {
        // 处理JSON数据
        static std::string result;
        result = root["key"].asString();
        return result.c_str();
    }
    
    return nullptr;
}
```

### 8.3 跨平台考虑

虽然当前版本专注于Windows，但可以为跨平台做准备：

```cpp
#ifdef _WIN32
    // Windows特定代码
#elif __linux__
    // Linux特定代码
#elif __APPLE__
    // macOS特定代码
#endif
```

---

本文档为IR框架DLL开发提供了完整的指导，遵循这些规范可以确保开发的DLL模块与IR框架完美集成。