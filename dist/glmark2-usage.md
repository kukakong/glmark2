# glmark2 使用说明与参数文档

## 1. 概述

glmark2 是一个 OpenGL 2.0 和 OpenGL ES 2.0 性能基准测试工具。它通过运行一系列 3D 场景，测量 GPU 渲染性能并给出综合评分。

## 2. 可执行文件与后端对应关系

| 二进制名称 | 后端 | GL API | 适用场景 |
|-----------|------|--------|----------|
| glmark2 | X11 | OpenGL | 桌面 Linux X11 环境 |
| glmark2-es2 | X11 | OpenGL ES 2.0 | 嵌入式 Linux X11 环境 |
| glmark2-egl | X11 | OpenGL (EGL) | X11 + EGL 环境 |
| glmark2-wayland | Wayland | OpenGL | Wayland 桌面环境 |
| glmark2-es2-wayland | Wayland | OpenGL ES 2.0 | Wayland 嵌入式环境 |
| glmark2-drm | DRM/KMS | OpenGL | 无窗口系统直接 DRM 渲染 |
| glmark2-es2-drm | DRM/KMS | OpenGL ES 2.0 | 嵌入式 DRM 直接渲染 |
| glmark2-gbm | GBM | OpenGL | GBM 缓冲区管理渲染 |
| glmark2-es2-gbm | GBM | OpenGL ES 2.0 | 嵌入式 GBM 渲染 |
| glmark2-es2-dispmanx | Dispmanx | OpenGL ES 2.0 | Raspberry Pi 环境 |
| glmark2-null | Null | OpenGL | 无头模式（CI/CD） |
| glmark2-es2-null | Null | OpenGL ES 2.0 | 无头模式（CI/CD） |
| glmark2-win32 | Win32 | OpenGL | Windows 环境 |
| glmark2-es2-win32 | Win32 | OpenGL ES 2.0 | Windows ES 环境 |

## 3. 命令行参数详解

### 3.1 基准测试配置

| 参数 | 短选项 | 格式 | 说明 |
|------|--------|------|------|
| --benchmark | -b | BENCH | 指定要运行的基准描述，格式为 `(scene)?(:opt1=val1)*`，可多次使用 |
| --benchmark-file | -f | FILE | 从文件加载基准描述列表（每行一个），可多次使用 |
| --validate | - | - | 运行快速输出验证测试而非基准测试 |
| --list-scenes | -l | - | 列出所有可用场景及其选项 |
| --show-all-options | - | - | 显示基准中使用的所有场景选项值（默认仅显示显式设置的选项） |
| --run-forever | - | - | 无限循环运行，从最后一个基准回到第一个 |
| --annotate | - | - | 在屏幕上注释基准信息（等同于 -b :show-fps=true:title=#info#） |

### 3.2 渲染配置

| 参数 | 格式 | 默认值 | 说明 |
|------|------|--------|------|
| --size | WxH | 800x600 | 输出窗口大小。若只指定一个值，则宽高相同 |
| --fullscreen | - | - | 全屏模式（等同于 --size -1x-1） |
| --off-screen | [=NUM] | 3 | 渲染到离屏表面，在 NUM 个缓冲区间循环（1-10） |
| --visual-config | C | - | 渲染目标的视觉配置 |
| --good-config | - | - | 要求配置满足所有请求的组件要求 |
| --reuse-context | - | - | 所有场景使用同一 GL 上下文（默认每个场景独立上下文） |

### 3.3 帧控制

| 参数 | 格式 | 可选值 | 说明 |
|------|------|--------|------|
| --frame-end | METHOD | default, none, swap, finish, readpixels | 帧结束方式 |
| --swap-mode | MODE | default, immediate, mailbox, fifo | 帧交换模式。DRM flavor 支持所有模式，其他 flavor 仅 'fifo' 可用于强制垂直同步 |

**帧结束方式详解**：

- `default`：使用默认行为
- `none`：不执行任何帧结束操作
- `swap`：交换缓冲区后结束帧
- `finish`：调用 glFinish() 等待 GPU 完成
- `readpixels`：读取像素以确保渲染完成

**交换模式详解**：

- `immediate`：立即交换，不等待垂直同步
- `mailbox`：邮箱模式，最新帧替换旧帧
- `fifo`：先进先出，等待垂直同步

### 3.4 数据路径

| 参数 | 格式 | 说明 |
|------|------|------|
| --data-path | PATH | glmark2 模型、着色器和纹理的路径，默认为安装路径 |
| --extras-path | PATH | 额外资源路径 |

### 3.5 结果输出

| 参数 | 格式 | 说明 |
|------|------|------|
| --results | RESULTS | 每个基准报告的结果类型，以 ':' 分隔，可选：fps, cpu, shader |
| --results-file | FILE | 保存结果的文件，格式由文件扩展名决定（csv, xml） |

**结果类型详解**：

- `fps`：每秒帧数
- `cpu`：CPU 使用率（用户时间、系统时间、CPU 忙碌百分比）
- `shader`：着色器编译时间

### 3.6 窗口系统选项

| 参数 | 格式 | 说明 |
|------|------|------|
| --winsys-options | opt1=val1:opt2=val2 | 窗口系统特定选项，以 ':' 分隔的键值对 |

### 3.7 视觉配置详解

--visual-config 参数的格式为：

```
id=ID:red=R:green=G:blue=B:alpha=A:buffer=BUF:stencil=STENCIL:samples=SAMPLES
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| id | 0 | 视觉配置 ID。设为非零值时忽略其他参数 |
| red | 1 | 红色通道位数 |
| green | 1 | 绿色通道位数 |
| blue | 1 | 蓝色通道位数 |
| alpha | 1 | Alpha 通道位数 |
| buffer | 1 | 颜色缓冲区位数 |
| stencil | -1 | 模板缓冲区位数 |
| samples | 0 | 多重采样数 |

参数可按任意顺序定义，省略的参数使用默认值。

### 3.8 调试与信息

| 参数 | 短选项 | 说明 |
|------|--------|------|
| --debug | -d | 显示调试信息 |
| --version | - | 显示程序版本 |
| --help | -h | 显示帮助信息 |

## 4. 使用示例

### 4.1 基本使用

```bash
# 运行默认基准测试
glmark2-wayland

# 运行默认基准测试（DRM 后端）
glmark2-es2-drm

# 指定窗口大小
glmark2-wayland -s 1920x1080

# 全屏模式
glmark2-wayland --fullscreen
```

### 4.2 选择性基准测试

```bash
# 仅运行 build 场景
glmark2-wayland -b build

# 运行 build 场景的两个配置
glmark2-wayland -b build:use-vbo=false -b build:use-vbo=true

# 从文件加载基准列表
glmark2-wayland -f benchmarks.txt

# 列出所有可用场景
glmark2-wayland -l
```

### 4.3 离屏渲染（CI/CD）

```bash
# 无头模式离屏渲染
glmark2-es2-null --off-screen

# 指定离屏缓冲区数量
glmark2-es2-null --off-screen=5

# 离屏渲染并保存结果
glmark2-es2-null --off-screen --results-file results.csv
```

### 4.4 性能分析

```bash
# 报告 FPS 和 CPU 使用率
glmark2-wayland --results fps:cpu

# 报告所有指标
glmark2-wayland --results fps:cpu:shader

# 保存结果到 CSV 文件
glmark2-wayland --results-file output.csv

# 保存结果到 XML 文件
glmark2-wayland --results-file output.xml
```

### 4.5 DRM/KMS 直接渲染

```bash
# DRM 后端 OpenGL ES 2.0
glmark2-es2-drm

# DRM 后端指定交换模式
glmark2-es2-drm --swap-mode fifo

# DRM 后端指定帧结束方式
glmark2-es2-drm --frame-end finish
```

### 4.6 验证模式

```bash
# 验证渲染正确性
glmark2-wayland --validate
```

### 4.7 高级选项

```bash
# 自定义视觉配置
glmark2-wayland --visual-config red=8:green=8:blue=8:alpha=8:depth=24

# 复用 GL 上下文
glmark2-wayland --reuse-context

# 无限循环运行
glmark2-wayland --run-forever

# 带屏幕注释
glmark2-wayland --annotate
```

## 5. Android 使用

### 5.1 安装

```bash
adb install glmark2.apk
```

### 5.2 命令行参数

Android 版本可通过 intent 或文件传递参数：

```bash
# 通过 intent 传递参数
am start -a android.intent.action.MAIN \
  -n org.linaro.glmark2/org.linaro.glmark2.Glmark2Activity \
  -e args '-b :duration=2 -b texture -f /path/file --debug'

# 通过文件传递参数（/data/glmark2/args）
adb shell "echo '-b :duration=2' > /data/glmark2/args"
```

### 5.3 Android 限制

Android 版本不支持以下选项：

- --validate
- --frame-end
- --off-screen
- --reuse-context
- --fullscreen
- -l, --list-scenes

Android 默认视觉配置：`red=5:green=6:blue=5:alpha=0:depth=16:buffer=1`

## 6. 输出解读

### 6.1 标准输出

```
=======================================================
    glmark2 2023.01
=======================================================
OpenGL Information
    GL_VENDOR:     ...
    GL_RENDERER:   ...
    GL_VERSION:    ...
=======================================================
[build] use-vbo=false: FPS: 234
[build] use-vbo=true: FPS: 345
...
=======================================================
                                  glmark2 Score: 1234
=======================================================
```

### 6.2 CSV 结果文件

包含每个基准的 FPS、CPU 时间、着色器编译时间等数据。

### 6.3 XML 结果文件

结构化的 XML 格式结果，适合自动化分析。

## 7. 运行时依赖

| 后端 | 运行时库依赖 |
|------|-------------|
| Wayland | libwayland-client, libwayland-egl, libEGL, libGLESv2 或 libGL |
| DRM | libdrm, libgbm, libudev, libEGL, libGLESv2 或 libGL |
| GBM | libgbm, libEGL, libGLESv2 或 libGL |
| X11 | libX11, libGL 或 libEGL+libGLESv2 |
| Null | libEGL, libGLESv2 或 libGL |
| Android | libEGL, libGLESv2, libandroid |

## 8. 环境变量

| 变量 | 说明 |
|------|------|
| GLMARK_DATA_PATH | 数据文件路径（编译时默认值） |
| GLMARK_EXTRAS_PATH | 额外资源路径（编译时设置） |
