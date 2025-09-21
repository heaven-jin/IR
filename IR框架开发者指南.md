# IR框架开发者指南

## 快速入门

### 1. 环境准备

#### 1.1 系统要求
- Windows 10/11 (64位)
- Visual Studio 2019或更高版本
- Windows 10 SDK
- Git (可选，用于版本控制)

#### 1.2 获取IR框架

1. 下载IR_Release发布包
2. 解压到开发目录
3. 验证安装：运行`IR.exe ir_config.o`

### 2. 第一个Hello World程序

#### 2.1 创建简单程序

创建文件`hello.o`：

```ir
# hello.o - 我的第一个IR程序
load_dll "IR_Console"

IR_Console.IR_PrintLine "Hello, IR Framework!"
IR_Console.IR_PrintLine "欢迎使用IR集成环境"
```

#### 2.2 运行程序

```bash
IR.exe hello.o
```

### 3. 创建GUI应用

#### 3.1 基础窗口程序

创建文件`gui_hello.o`：

```ir
# gui_hello.o - GUI Hello World
load_dll "IR_GUI"
load_dll "IR_Console"

# 创建主窗口
window_id = IR_GUI.IR_CreateWindow "我的第一个GUI程序" 100 100 400 300

# 创建按钮
button_id = IR_GUI.IR_CreateButton window_id "点击我" 50 50 100 30

# 显示窗口
IR_GUI.IR_ShowWindow window_id true

IR_Console.IR_PrintLine "GUI程序已启动"
```

## IR语法详解

### 1. 基本语法

#### 1.1 变量定义

```ir
# 整数
count = 10
window_width = 800

# 浮点数
pi = 3.14159
ratio = 0.618

# 字符串
name = "IR Framework"
message = "Hello World"

# 布尔值
is_visible = true
is_enabled = false
```

#### 1.2 函数调用

```ir
# 基本调用
IR_Console.IR_PrintLine "消息内容"

# 带返回值
result = IR_Math.IR_Add 10 20

# 多参数调用
window_id = IR_GUI.IR_CreateWindow "标题" 100 100 800 600
```

#### 1.3 条件语句

```ir
if count > 10:
    IR_Console.IR_PrintLine "数量大于10"
else:
    IR_Console.IR_PrintLine "数量小于等于10"
endif

# 复杂条件
if is_visible and count > 0:
    IR_GUI.IR_ShowWindow window_id true
endif
```

#### 1.4 循环语句

```ir
# for循环
for i in range(5):
    IR_Console.IR_PrintLine "循环次数: " + i
endfor

# while循环
while count > 0:
    IR_Console.IR_PrintLine "倒计时: " + count
    count = count - 1
endwhile
```

#### 1.5 函数定义

```ir
function create_button(parent_id, text, x, y):
    button_id = IR_GUI.IR_CreateButton parent_id text x y 100 30
    return button_id
endfunction

# 调用自定义函数
my_button = create_button window_id "我的按钮" 50 100
```

### 2. 模块系统

#### 2.1 加载DLL模块

```ir
# 加载单个模块
load_dll "IR_Console"
load_dll "IR_GUI"
load_dll "IR_Math"

# 检查模块是否加载成功
if dll_loaded("IR_GUI"):
    IR_Console.IR_PrintLine "GUI模块加载成功"
endif
```

#### 2.2 包含其他.o文件

```ir
# 包含其他脚本文件
include "common_functions.o"
include "gui_components.o"

# 调用包含文件中的函数
setup_main_window()
create_menu_bar()
```

#### 2.3 模块化开发

创建`common_functions.o`：

```ir
# common_functions.o - 通用函数库

function show_message(title, message):
    window_id = IR_GUI.IR_CreateWindow title 200 200 300 150
    label_id = IR_GUI.IR_CreateLabel window_id message 20 20 260 50
    button_id = IR_GUI.IR_CreateButton window_id "确定" 110 80 80 30
    IR_GUI.IR_ShowWindow window_id true
endfunction

function calculate_distance(x1, y1, x2, y2):
    dx = x2 - x1
    dy = y2 - y1
    distance = IR_Math.IR_Sqrt(dx * dx + dy * dy)
    return distance
endfunction
```

## 开发最佳实践

### 1. 代码组织

#### 1.1 项目结构

```
my_project/
├── main.o              # 主程序入口
├── config/
│   ├── settings.o      # 配置设置
│   └── constants.o     # 常量定义
├── modules/
│   ├── gui.o          # GUI相关功能
│   ├── data.o         # 数据处理
│   └── utils.o        # 工具函数
└── resources/
    ├── images/         # 图片资源
    └── data/          # 数据文件
```

#### 1.2 命名规范

```ir
# 变量命名：小写字母+下划线
window_id = 0
button_count = 5
user_name = "张三"

# 函数命名：动词+名词
function create_window():
    # ...
endfunction

function update_display():
    # ...
endfunction

# 常量命名：大写字母+下划线
MAX_WINDOWS = 10
DEFAULT_WIDTH = 800
APP_VERSION = "1.0.0"
```

### 2. 错误处理

#### 2.1 检查返回值

```ir
window_id = IR_GUI.IR_CreateWindow "测试窗口" 100 100 400 300
if window_id < 0:
    IR_Console.IR_PrintLine "错误：无法创建窗口"
    return
endif

# 继续处理
IR_GUI.IR_ShowWindow window_id true
```

#### 2.2 资源清理

```ir
function cleanup_resources():
    # 销毁所有窗口
    for i in range(window_count):
        if window_ids[i] > 0:
            IR_GUI.IR_DestroyWindow window_ids[i]
        endif
    endfor
    
    IR_Console.IR_PrintLine "资源清理完成"
endfunction

# 程序结束时调用
cleanup_resources()
```

### 3. 性能优化

#### 3.1 减少函数调用

```ir
# 不推荐：频繁调用
for i in range(1000):
    IR_Console.IR_PrintLine "处理项目: " + i
endfor

# 推荐：批量处理
message = ""
for i in range(1000):
    message = message + "处理项目: " + i + "\n"
endfor
IR_Console.IR_PrintLine message
```

#### 3.2 缓存计算结果

```ir
# 缓存复杂计算结果
calculated_values = {}

function get_complex_value(input):
    if input in calculated_values:
        return calculated_values[input]
    endif
    
    result = complex_calculation(input)
    calculated_values[input] = result
    return result
endfunction
```

## 调试技巧

### 1. 调试输出

#### 1.1 基本调试

```ir
# 调试变量值
IR_Console.IR_PrintLine "调试：window_id = " + window_id
IR_Console.IR_PrintLine "调试：button_count = " + button_count

# 调试函数执行
function debug_function(name):
    IR_Console.IR_PrintLine "[DEBUG] 进入函数: " + name
endfunction

debug_function "create_main_window"
create_main_window()
IR_Console.IR_PrintLine "[DEBUG] 函数执行完成"
```

#### 1.2 条件调试

```ir
# 调试开关
DEBUG_MODE = true

function debug_print(message):
    if DEBUG_MODE:
        IR_Console.IR_PrintLine "[DEBUG] " + message
    endif
endfunction

debug_print "开始创建窗口"
window_id = IR_GUI.IR_CreateWindow "测试" 100 100 400 300
debug_print "窗口创建完成，ID: " + window_id
```

### 2. 错误追踪

#### 2.1 错误日志

```ir
function log_error(message):
    timestamp = IR_System.IR_GetCurrentTime()
    log_message = timestamp + " [ERROR] " + message
    IR_File.IR_WriteFile "error.log" log_message
    IR_Console.IR_PrintLine log_message
endfunction

# 使用示例
result = IR_GUI.IR_CreateWindow "测试" 100 100 400 300
if result < 0:
    log_error "窗口创建失败，错误码: " + result
endif
```

## 高级功能

### 1. 事件处理

#### 1.1 按钮事件

```ir
# 定义事件处理函数
function on_button_click():
    IR_Console.IR_PrintLine "按钮被点击了！"
    IR_GUI.IR_SetWindowTitle window_id "按钮已点击"
endfunction

# 绑定事件
button_id = IR_GUI.IR_CreateButton window_id "点击我" 50 50 100 30
IR_GUI.IR_SetEventHandler button_id "click" "on_button_click"
```

#### 1.2 窗口事件

```ir
function on_window_close():
    IR_Console.IR_PrintLine "窗口即将关闭"
    cleanup_resources()
endfunction

IR_GUI.IR_SetEventHandler window_id "close" "on_window_close"
```

### 2. 数据处理

#### 2.1 文件操作

```ir
# 读取配置文件
config_content = IR_File.IR_ReadFile "config.txt"
if config_content != null:
    IR_Console.IR_PrintLine "配置加载成功"
    # 解析配置内容
else:
    IR_Console.IR_PrintLine "配置文件不存在，使用默认设置"
endif

# 保存数据
data = "用户设置数据"
result = IR_File.IR_WriteFile "user_data.txt" data
if result:
    IR_Console.IR_PrintLine "数据保存成功"
endif
```

#### 2.2 数组和字典

```ir
# 数组操作
window_ids = []
window_ids.append(window1_id)
window_ids.append(window2_id)

for window_id in window_ids:
    IR_GUI.IR_ShowWindow window_id true
endfor

# 字典操作
window_info = {
    "title": "主窗口",
    "width": 800,
    "height": 600,
    "visible": true
}

IR_Console.IR_PrintLine "窗口标题: " + window_info["title"]
```

## 部署和分发

### 1. 打包应用

#### 1.1 创建发布包

```
my_app_release/
├── IR.exe              # IR运行时
├── main.o              # 主程序
├── dll/                # DLL模块
│   ├── IR_Console.dll
│   ├── IR_GUI.dll
│   └── IR_Math.dll
├── dll_config.txt      # DLL配置
├── resources/          # 资源文件
└── README.txt          # 使用说明
```

#### 1.2 创建启动脚本

创建`run_app.bat`：

```batch
@echo off
chcp 65001 >nul
echo 启动我的IR应用...
IR.exe main.o
pause
```

### 2. 用户指南

#### 2.1 安装说明

创建`README.txt`：

```
我的IR应用 v1.0

安装说明：
1. 解压所有文件到任意目录
2. 双击 run_app.bat 启动应用
3. 或者在命令行运行：IR.exe main.o

系统要求：
- Windows 10/11
- .NET Framework 4.7.2或更高版本

故障排除：
- 如果出现DLL加载错误，请检查dll文件夹是否完整
- 如果出现中文乱码，请确保系统支持UTF-8编码

联系方式：
- 邮箱：support@example.com
- 网站：https://example.com
```

## 社区和支持

### 1. 学习资源

- **官方文档**：IR框架完整文档
- **示例项目**：GitHub上的示例代码
- **视频教程**：B站/YouTube教学视频
- **社区论坛**：开发者交流平台

### 2. 贡献指南

#### 2.1 报告问题

1. 在GitHub Issues中报告Bug
2. 提供详细的错误信息和重现步骤
3. 包含系统环境信息

#### 2.2 贡献代码

1. Fork项目仓库
2. 创建功能分支
3. 提交Pull Request
4. 等待代码审查

### 3. 获取帮助

- **官方QQ群**：123456789
- **微信群**：扫描二维码加入
- **Stack Overflow**：使用ir-framework标签
- **GitHub Discussions**：技术讨论区

---

本指南涵盖了IR框架开发的各个方面，从基础语法到高级功能，从开发技巧到部署分发。遵循这些指导原则，您可以高效地使用IR框架开发出优秀的应用程序。