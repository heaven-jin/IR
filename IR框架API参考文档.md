# IR框架 API参考文档

## 概述

IR框架提供了丰富的API接口，通过DLL模块的形式为开发者提供各种功能。本文档详细描述了所有可用的API函数、参数和使用方法。

## 模块列表

### 1. IR_Console - 控制台模块
控制台输入输出功能

### 2. IR_GUI - 图形界面模块
GUI窗口和控件管理

### 3. IR_Math - 数学计算模块
数学运算和函数

### 4. IR_File - 文件操作模块
文件和目录操作

### 5. IR_System - 系统功能模块
系统信息和控制

### 6. IR_TextEditor - 文本编辑器模块
文本编辑功能

---

## IR_Console 模块

### IR_PrintLine

**功能**: 在控制台输出一行文本

**语法**: `IR_Console.IR_PrintLine text`

**参数**:
- `text` (string): 要输出的文本内容

**返回值**: 无

**示例**:
```ir
IR_Console.IR_PrintLine "Hello World"
IR_Console.IR_PrintLine "欢迎使用IR框架"
```

### IR_Print

**功能**: 在控制台输出文本（不换行）

**语法**: `IR_Console.IR_Print text`

**参数**:
- `text` (string): 要输出的文本内容

**返回值**: 无

**示例**:
```ir
IR_Console.IR_Print "输入数字: "
IR_Console.IR_Print "123"
IR_Console.IR_PrintLine ""  # 换行
```

### IR_ReadLine

**功能**: 从控制台读取一行输入

**语法**: `input = IR_Console.IR_ReadLine`

**参数**: 无

**返回值**: 
- `string`: 用户输入的文本

**示例**:
```ir
IR_Console.IR_PrintLine "请输入您的姓名:"
name = IR_Console.IR_ReadLine
IR_Console.IR_PrintLine "您好, " + name
```

---

## IR_GUI 模块

### 窗口管理

#### IR_CreateWindow

**功能**: 创建一个新窗口

**语法**: `window_id = IR_GUI.IR_CreateWindow title x y width height`

**参数**:
- `title` (string): 窗口标题
- `x` (int): 窗口X坐标
- `y` (int): 窗口Y坐标
- `width` (int): 窗口宽度
- `height` (int): 窗口高度

**返回值**:
- 成功: 正整数窗口ID
- 失败: 负数错误码

**示例**:
```ir
window_id = IR_GUI.IR_CreateWindow "我的应用" 100 100 800 600
if window_id > 0:
    IR_Console.IR_PrintLine "窗口创建成功，ID: " + window_id
else:
    IR_Console.IR_PrintLine "窗口创建失败"
endif
```

#### IR_ShowWindow

**功能**: 显示或隐藏窗口

**语法**: `IR_GUI.IR_ShowWindow window_id visible`

**参数**:
- `window_id` (int): 窗口ID
- `visible` (bool): true显示，false隐藏

**返回值**: 无

**示例**:
```ir
IR_GUI.IR_ShowWindow window_id true   # 显示窗口
IR_GUI.IR_ShowWindow window_id false  # 隐藏窗口
```

#### IR_SetWindowTitle

**功能**: 设置窗口标题

**语法**: `IR_GUI.IR_SetWindowTitle window_id title`

**参数**:
- `window_id` (int): 窗口ID
- `title` (string): 新标题

**返回值**: 无

**示例**:
```ir
IR_GUI.IR_SetWindowTitle window_id "新标题"
```

#### IR_SetWindowSize

**功能**: 设置窗口大小

**语法**: `IR_GUI.IR_SetWindowSize window_id width height`

**参数**:
- `window_id` (int): 窗口ID
- `width` (int): 新宽度
- `height` (int): 新高度

**返回值**: 无

**示例**:
```ir
IR_GUI.IR_SetWindowSize window_id 1024 768
```

#### IR_SetWindowPosition

**功能**: 设置窗口位置

**语法**: `IR_GUI.IR_SetWindowPosition window_id x y`

**参数**:
- `window_id` (int): 窗口ID
- `x` (int): 新X坐标
- `y` (int): 新Y坐标

**返回值**: 无

**示例**:
```ir
IR_GUI.IR_SetWindowPosition window_id 200 150
```

#### IR_DestroyWindow

**功能**: 销毁窗口

**语法**: `IR_GUI.IR_DestroyWindow window_id`

**参数**:
- `window_id` (int): 窗口ID

**返回值**: 无

**示例**:
```ir
IR_GUI.IR_DestroyWindow window_id
```

### 控件创建

#### IR_CreateButton

**功能**: 创建按钮控件

**语法**: `button_id = IR_GUI.IR_CreateButton parent_id text x y width height`

**参数**:
- `parent_id` (int): 父窗口ID
- `text` (string): 按钮文本
- `x` (int): X坐标
- `y` (int): Y坐标
- `width` (int): 宽度
- `height` (int): 高度

**返回值**:
- 成功: 正整数按钮ID
- 失败: 负数错误码

**示例**:
```ir
button_id = IR_GUI.IR_CreateButton window_id "点击我" 50 50 100 30
```

#### IR_CreateTextBox

**功能**: 创建文本框控件

**语法**: `textbox_id = IR_GUI.IR_CreateTextBox parent_id x y width height`

**参数**:
- `parent_id` (int): 父窗口ID
- `x` (int): X坐标
- `y` (int): Y坐标
- `width` (int): 宽度
- `height` (int): 高度

**返回值**:
- 成功: 正整数文本框ID
- 失败: 负数错误码

**示例**:
```ir
textbox_id = IR_GUI.IR_CreateTextBox window_id 50 100 200 25
```

#### IR_CreateLabel

**功能**: 创建标签控件

**语法**: `label_id = IR_GUI.IR_CreateLabel parent_id text x y width height`

**参数**:
- `parent_id` (int): 父窗口ID
- `text` (string): 标签文本
- `x` (int): X坐标
- `y` (int): Y坐标
- `width` (int): 宽度
- `height` (int): 高度

**返回值**:
- 成功: 正整数标签ID
- 失败: 负数错误码

**示例**:
```ir
label_id = IR_GUI.IR_CreateLabel window_id "用户名:" 50 150 80 25
```

### 控件操作

#### IR_SetButtonText

**功能**: 设置按钮文本

**语法**: `IR_GUI.IR_SetButtonText button_id text`

**参数**:
- `button_id` (int): 按钮ID
- `text` (string): 新文本

**返回值**: 无

**示例**:
```ir
IR_GUI.IR_SetButtonText button_id "新按钮文本"
```

#### IR_SetTextBoxText

**功能**: 设置文本框内容

**语法**: `IR_GUI.IR_SetTextBoxText textbox_id text`

**参数**:
- `textbox_id` (int): 文本框ID
- `text` (string): 文本内容

**返回值**: 无

**示例**:
```ir
IR_GUI.IR_SetTextBoxText textbox_id "Hello World"
```

#### IR_GetTextBoxText

**功能**: 获取文本框内容

**语法**: `text = IR_GUI.IR_GetTextBoxText textbox_id`

**参数**:
- `textbox_id` (int): 文本框ID

**返回值**:
- `string`: 文本框内容

**示例**:
```ir
user_input = IR_GUI.IR_GetTextBoxText textbox_id
IR_Console.IR_PrintLine "用户输入: " + user_input
```

### 事件处理

#### IR_SetEventHandler

**功能**: 设置控件事件处理函数

**语法**: `IR_GUI.IR_SetEventHandler control_id event_type function_name`

**参数**:
- `control_id` (int): 控件ID
- `event_type` (string): 事件类型（"click", "change", "focus"等）
- `function_name` (string): 处理函数名

**返回值**: 无

**示例**:
```ir
function on_button_click():
    IR_Console.IR_PrintLine "按钮被点击了！"
endfunction

IR_GUI.IR_SetEventHandler button_id "click" "on_button_click"
```

---

## IR_Math 模块

### 基础运算

#### IR_Add

**功能**: 加法运算

**语法**: `result = IR_Math.IR_Add a b`

**参数**:
- `a` (number): 第一个数
- `b` (number): 第二个数

**返回值**:
- `number`: 运算结果

**示例**:
```ir
result = IR_Math.IR_Add 10 20  # 结果: 30
```

#### IR_Subtract

**功能**: 减法运算

**语法**: `result = IR_Math.IR_Subtract a b`

**参数**:
- `a` (number): 被减数
- `b` (number): 减数

**返回值**:
- `number`: 运算结果

**示例**:
```ir
result = IR_Math.IR_Subtract 30 10  # 结果: 20
```

#### IR_Multiply

**功能**: 乘法运算

**语法**: `result = IR_Math.IR_Multiply a b`

**参数**:
- `a` (number): 第一个数
- `b` (number): 第二个数

**返回值**:
- `number`: 运算结果

**示例**:
```ir
result = IR_Math.IR_Multiply 5 6  # 结果: 30
```

#### IR_Divide

**功能**: 除法运算

**语法**: `result = IR_Math.IR_Divide a b`

**参数**:
- `a` (number): 被除数
- `b` (number): 除数

**返回值**:
- `number`: 运算结果
- 除数为0时返回错误

**示例**:
```ir
result = IR_Math.IR_Divide 20 4  # 结果: 5
```

### 高级数学函数

#### IR_Sin

**功能**: 正弦函数

**语法**: `result = IR_Math.IR_Sin angle`

**参数**:
- `angle` (number): 角度（弧度）

**返回值**:
- `number`: 正弦值

**示例**:
```ir
result = IR_Math.IR_Sin 1.5708  # sin(π/2) ≈ 1
```

#### IR_Cos

**功能**: 余弦函数

**语法**: `result = IR_Math.IR_Cos angle`

**参数**:
- `angle` (number): 角度（弧度）

**返回值**:
- `number`: 余弦值

**示例**:
```ir
result = IR_Math.IR_Cos 0  # cos(0) = 1
```

#### IR_Sqrt

**功能**: 平方根函数

**语法**: `result = IR_Math.IR_Sqrt value`

**参数**:
- `value` (number): 输入值（非负数）

**返回值**:
- `number`: 平方根

**示例**:
```ir
result = IR_Math.IR_Sqrt 16  # 结果: 4
```

#### IR_Power

**功能**: 幂运算

**语法**: `result = IR_Math.IR_Power base exponent`

**参数**:
- `base` (number): 底数
- `exponent` (number): 指数

**返回值**:
- `number`: 幂运算结果

**示例**:
```ir
result = IR_Math.IR_Power 2 3  # 2^3 = 8
```

---

## IR_File 模块

### 文件操作

#### IR_ReadFile

**功能**: 读取文件内容

**语法**: `content = IR_File.IR_ReadFile filepath`

**参数**:
- `filepath` (string): 文件路径

**返回值**:
- 成功: 文件内容字符串
- 失败: null

**示例**:
```ir
content = IR_File.IR_ReadFile "config.txt"
if content != null:
    IR_Console.IR_PrintLine "文件内容: " + content
else:
    IR_Console.IR_PrintLine "文件读取失败"
endif
```

#### IR_WriteFile

**功能**: 写入文件内容

**语法**: `success = IR_File.IR_WriteFile filepath content`

**参数**:
- `filepath` (string): 文件路径
- `content` (string): 要写入的内容

**返回值**:
- `bool`: true成功，false失败

**示例**:
```ir
success = IR_File.IR_WriteFile "output.txt" "Hello World"
if success:
    IR_Console.IR_PrintLine "文件写入成功"
else:
    IR_Console.IR_PrintLine "文件写入失败"
endif
```

#### IR_FileExists

**功能**: 检查文件是否存在

**语法**: `exists = IR_File.IR_FileExists filepath`

**参数**:
- `filepath` (string): 文件路径

**返回值**:
- `bool`: true存在，false不存在

**示例**:
```ir
if IR_File.IR_FileExists "config.txt":
    IR_Console.IR_PrintLine "配置文件存在"
else:
    IR_Console.IR_PrintLine "配置文件不存在"
endif
```

### 目录操作

#### IR_CreateDirectory

**功能**: 创建目录

**语法**: `success = IR_File.IR_CreateDirectory dirpath`

**参数**:
- `dirpath` (string): 目录路径

**返回值**:
- `bool`: true成功，false失败

**示例**:
```ir
success = IR_File.IR_CreateDirectory "output"
if success:
    IR_Console.IR_PrintLine "目录创建成功"
endif
```

#### IR_ListFiles

**功能**: 列出目录中的文件

**语法**: `files = IR_File.IR_ListFiles dirpath`

**参数**:
- `dirpath` (string): 目录路径

**返回值**:
- `array`: 文件名数组

**示例**:
```ir
files = IR_File.IR_ListFiles "."
for file in files:
    IR_Console.IR_PrintLine "文件: " + file
endfor
```

---

## IR_System 模块

### 系统信息

#### IR_GetCurrentTime

**功能**: 获取当前时间戳

**语法**: `timestamp = IR_System.IR_GetCurrentTime`

**参数**: 无

**返回值**:
- `number`: 时间戳（毫秒）

**示例**:
```ir
timestamp = IR_System.IR_GetCurrentTime
IR_Console.IR_PrintLine "当前时间戳: " + timestamp
```

#### IR_GetScreenWidth

**功能**: 获取屏幕宽度

**语法**: `width = IR_System.IR_GetScreenWidth`

**参数**: 无

**返回值**:
- `int`: 屏幕宽度（像素）

**示例**:
```ir
screen_width = IR_System.IR_GetScreenWidth
IR_Console.IR_PrintLine "屏幕宽度: " + screen_width
```

#### IR_GetScreenHeight

**功能**: 获取屏幕高度

**语法**: `height = IR_System.IR_GetScreenHeight`

**参数**: 无

**返回值**:
- `int`: 屏幕高度（像素）

**示例**:
```ir
screen_height = IR_System.IR_GetScreenHeight
IR_Console.IR_PrintLine "屏幕高度: " + screen_height
```

### 系统控制

#### IR_Sleep

**功能**: 暂停程序执行

**语法**: `IR_System.IR_Sleep milliseconds`

**参数**:
- `milliseconds` (int): 暂停时间（毫秒）

**返回值**: 无

**示例**:
```ir
IR_Console.IR_PrintLine "开始等待..."
IR_System.IR_Sleep 2000  # 等待2秒
IR_Console.IR_PrintLine "等待结束"
```

---

## IR_TextEditor 模块

### 文本编辑器

#### IR_CreateTextEditor

**功能**: 创建多行文本编辑器

**语法**: `editor_id = IR_TextEditor.IR_CreateTextEditor parent_id x y width height`

**参数**:
- `parent_id` (int): 父窗口ID
- `x` (int): X坐标
- `y` (int): Y坐标
- `width` (int): 宽度
- `height` (int): 高度

**返回值**:
- 成功: 正整数编辑器ID
- 失败: 负数错误码

**示例**:
```ir
editor_id = IR_TextEditor.IR_CreateTextEditor window_id 10 10 500 300
```

#### IR_SetEditorText

**功能**: 设置编辑器内容

**语法**: `IR_TextEditor.IR_SetEditorText editor_id text`

**参数**:
- `editor_id` (int): 编辑器ID
- `text` (string): 文本内容

**返回值**: 无

**示例**:
```ir
IR_TextEditor.IR_SetEditorText editor_id "# 这是一个IR脚本\nIR_Console.IR_PrintLine \"Hello World\""
```

#### IR_GetEditorText

**功能**: 获取编辑器内容

**语法**: `text = IR_TextEditor.IR_GetEditorText editor_id`

**参数**:
- `editor_id` (int): 编辑器ID

**返回值**:
- `string`: 编辑器内容

**示例**:
```ir
content = IR_TextEditor.IR_GetEditorText editor_id
IR_File.IR_WriteFile "script.o" content
```

---

## 错误码参考

### 通用错误码

| 错误码 | 说明 |
|--------|------|
| -1 | 参数错误 |
| -2 | 内存分配失败 |
| -3 | 系统调用失败 |
| -4 | 资源不存在 |
| -5 | 权限不足 |

### GUI模块错误码

| 错误码 | 说明 |
|--------|------|
| -10 | 窗口创建失败 |
| -11 | 控件创建失败 |
| -12 | 无效的窗口ID |
| -13 | 无效的控件ID |

### 文件模块错误码

| 错误码 | 说明 |
|--------|------|
| -20 | 文件不存在 |
| -21 | 文件读取失败 |
| -22 | 文件写入失败 |
| -23 | 目录创建失败 |

---

## 使用示例

### 完整的GUI应用示例

```ir
# 完整的GUI应用示例
load_dll "IR_GUI"
load_dll "IR_Console"
load_dll "IR_Math"

# 全局变量
main_window = 0
input1 = 0
input2 = 0
result_label = 0

# 主程序
function main():
    create_calculator_ui()
    IR_GUI.IR_ShowWindow main_window true
endfunction

# 创建计算器界面
function create_calculator_ui():
    main_window = IR_GUI.IR_CreateWindow "简单计算器" 200 200 300 200
    
    # 创建输入框
    IR_GUI.IR_CreateLabel main_window "数字1:" 20 20 60 25
    input1 = IR_GUI.IR_CreateTextBox main_window 90 20 100 25
    
    IR_GUI.IR_CreateLabel main_window "数字2:" 20 60 60 25
    input2 = IR_GUI.IR_CreateTextBox main_window 90 60 100 25
    
    # 创建按钮
    add_btn = IR_GUI.IR_CreateButton main_window "+" 20 100 40 30
    sub_btn = IR_GUI.IR_CreateButton main_window "-" 70 100 40 30
    mul_btn = IR_GUI.IR_CreateButton main_window "×" 120 100 40 30
    div_btn = IR_GUI.IR_CreateButton main_window "÷" 170 100 40 30
    
    # 结果显示
    IR_GUI.IR_CreateLabel main_window "结果:" 20 140 60 25
    result_label = IR_GUI.IR_CreateLabel main_window "0" 90 140 100 25
    
    # 绑定事件
    IR_GUI.IR_SetEventHandler add_btn "click" "on_add"
    IR_GUI.IR_SetEventHandler sub_btn "click" "on_subtract"
    IR_GUI.IR_SetEventHandler mul_btn "click" "on_multiply"
    IR_GUI.IR_SetEventHandler div_btn "click" "on_divide"
endfunction

# 事件处理函数
function on_add():
    calculate "+"
endfunction

function on_subtract():
    calculate "-"
endfunction

function on_multiply():
    calculate "*"
endfunction

function on_divide():
    calculate "/"
endfunction

function calculate(operation):
    val1 = string_to_number(IR_GUI.IR_GetTextBoxText input1)
    val2 = string_to_number(IR_GUI.IR_GetTextBoxText input2)
    result = 0
    
    if operation == "+":
        result = IR_Math.IR_Add val1 val2
    elif operation == "-":
        result = IR_Math.IR_Subtract val1 val2
    elif operation == "*":
        result = IR_Math.IR_Multiply val1 val2
    elif operation == "/":
        if val2 != 0:
            result = IR_Math.IR_Divide val1 val2
        else:
            IR_GUI.IR_SetLabelText result_label "错误:除零"
            return
        endif
    endif
    
    IR_GUI.IR_SetLabelText result_label number_to_string(result)
endfunction

# 启动应用
main()
```

---

本API参考文档涵盖了IR框架的所有核心功能。随着框架的发展，新的API将会不断添加到相应的模块中。建议开发者收藏此文档以便随时查阅。