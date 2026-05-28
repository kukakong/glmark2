# glmark2 代码维基

> **glmark2** — OpenGL 2.0 与 OpenGL ES 2.0 性能基准测试工具

---

## 目录

1. [项目概述](#1-项目概述)
2. [架构总览](#2-架构总览)
3. [关键源文件及其职责](#3-关键源文件及其职责)
4. [场景详解](#4-场景详解)
5. [构建系统 (Meson)](#5-构建系统-meson)
6. [Android 构建](#6-android-构建)
7. [数据目录](#7-数据目录)
8. [核心流程分析](#8-核心流程分析)
9. [类继承关系](#9-类继承关系)
10. [默认基准测试套件](#10-默认基准测试套件)

---

## 1. 项目概述

| 属性 | 值 |
|------|------|
| **项目名称** | glmark2 |
| **版本** | 2023.01 |
| **许可证** | GPLv3 |
| **语言** | C++17 / C |
| **构建系统** | Meson (≥ 0.47) |
| **原始作者** | Ben Smith (原始 glmark) |
| **主要开发者** | Alexandros Frantzis, Jesse Barker |
| **代码仓库** | https://github.com/glmark2/glmark2 |

glmark2 是一个用于测试和比较 OpenGL 2.0 及 OpenGL ES 2.0 实现性能的基准测试工具。它通过运行一系列精心设计的 3D 场景（Scene），测量每秒帧数（FPS）等指标，最终给出一个综合评分（glmark2 Score）。

### 1.1 核心特性

- **多平台后端支持**：X11、Wayland、DRM/GBM、Dispmanx、Win32、Null（无头模式）
- **多 GL API 支持**：OpenGL、OpenGL ES 2.0，通过 EGL/GLX/WGL 接口
- **可配置的场景选项**：每个场景支持多种参数组合
- **验证模式**：通过像素比较验证渲染正确性
- **离屏渲染**：支持 FBO 离屏渲染，适用于 CI/CD 环境
- **Android 支持**：提供完整的 Android APK 构建流程

---

## 2. 架构总览

glmark2 采用**分层架构**设计，各层之间通过抽象接口解耦，使得不同平台和 GL API 的组合可以灵活搭配。

```
┌─────────────────────────────────────────────────────┐
│                    Main Loop                         │
│         (MainLoop / MainLoopDecoration /             │
│          MainLoopValidation)                         │
├─────────────────────────────────────────────────────┤
│                  Benchmark Layer                     │
│    (Benchmark + BenchmarkCollection +                │
│     SceneCollection + DefaultBenchmarks)             │
├─────────────────────────────────────────────────────┤
│                   Scene Layer                        │
│  (Scene基类 + 18个场景实现 + SceneGrid等中间基类)      │
├─────────────────────────────────────────────────────┤
│                  Canvas Layer                        │
│        (Canvas抽象 + CanvasGeneric实现)               │
├──────────────────────┬──────────────────────────────┤
│   Native State Layer │      GL State Layer           │
│  (平台窗口抽象)       │   (OpenGL上下文抽象)           │
│  X11/Wayland/DRM/    │   GLStateEGL /               │
│  GBM/Dispmanx/       │   GLStateGLX /               │
│  Win32/Null          │   GLStateWGL                  │
└──────────────────────┴──────────────────────────────┘
```

### 2.1 Native State 层（平台抽象层）

`NativeState` 是平台窗口系统的抽象基类，定义了平台无关的接口：

```cpp
class NativeState {
public:
    virtual bool init_display() = 0;           // 初始化原生显示
    virtual void* display() = 0;               // 获取原生显示
    virtual bool create_window(WindowProperties const& properties) = 0;  // 创建窗口
    virtual void* window(WindowProperties& properties) = 0;  // 获取窗口
    virtual void visible(bool v) = 0;          // 设置窗口可见性
    virtual bool should_quit() = 0;            // 是否应退出
    virtual void flip() = 0;                   // 翻转显示
};
```

| 实现类 | 平台 | 依赖库 |
|--------|------|--------|
| `NativeStateX11` | X11 窗口系统 | libx11 |
| `NativeStateWayland` | Wayland 合成器 | libwayland-client, libwayland-cursor, libwayland-egl, wayland-protocols |
| `NativeStateDRM` | DRM/KMS（直接渲染管理器） | libdrm, libgbm, libudev |
| `NativeStateGBM` | GBM（通用缓冲区管理器） | libgbm |
| `NativeStateDispmanx` | Raspberry Pi Dispmanx | bcm_host |
| `NativeStateWin32` | Windows Win32 | opengl32 |
| `NativeStateNull` | 无头模式（离屏渲染） | 无 |

`WindowProperties` 结构体封装了窗口属性：

```cpp
struct WindowProperties {
    int width;
    int height;
    bool fullscreen;
    intptr_t visual_id;
    std::vector<uint64_t> modifiers;
};
```

### 2.2 GL State 层（OpenGL 抽象层）

`GLState` 是 OpenGL 上下文管理的抽象基类：

```cpp
class GLState {
public:
    virtual bool init_display(void *native_display, GLVisualConfig& config_pref) = 0;
    virtual bool init_surface(void *native_window) = 0;
    virtual bool init_gl_extensions() = 0;
    virtual bool valid() = 0;
    virtual bool reset() = 0;
    virtual void swap() = 0;
    virtual bool gotNativeConfig(intptr_t& vid, std::vector<uint64_t>& mods) = 0;
    virtual void getVisualConfig(GLVisualConfig& vc) = 0;
    virtual bool supports_sync() = 0;
    virtual std::unique_ptr<GLStateSync> sync() = 0;
};
```

| 实现类 | GL 接口 | 适用场景 |
|--------|---------|----------|
| `GLStateEGL` | EGL | Wayland, DRM, GBM, X11-EGL, Null, Win32-GLESv2 |
| `GLStateGLX` | GLX | X11-GL |
| `GLStateWGL` | WGL | Win32-GL |

`GLStateEGL` 是最通用的实现，内部管理 `EGLDisplay`、`EGLConfig`、`EGLContext`、`EGLSurface` 等 EGL 资源，并通过 `EglConfig` 辅助类处理配置选择。它还通过 `SharedLibrary` 动态加载 EGL 和 GL 库。

### 2.3 Canvas 层

`Canvas` 是渲染目标的抽象接口，定义了所有场景共享的画布操作：

| 方法 | 说明 |
|------|------|
| `init()` | 初始化画布并设为 GL 操作目标 |
| `reset()` | 重置画布，销毁并重建资源 |
| `visible(bool)` | 设置画布可见性 |
| `clear()` | 清除画布 |
| `update()` | 刷新画布内容到屏幕 |
| `read_pixel(x, y)` | 读取指定像素（用于验证） |
| `write_to_file(filename)` | 将画布内容写入文件 |
| `should_quit()` | 是否应退出 |
| `resize(w, h)` | 调整画布大小 |
| `fbo()` | 获取关联的 FBO |

`CanvasGeneric` 是通用实现，组合了 `NativeState` 和 `GLState`，内部管理 FBO（帧缓冲对象）用于离屏渲染：

```cpp
class CanvasGeneric : public Canvas {
    NativeState& native_state_;
    GLState& gl_state_;
    std::vector<FBO> fbos_;
    // ...
};
```

`CanvasAndroid` 是 Android 专用实现，不自行管理 GLES 上下文（由 Java 层处理），仅负责 GL 扩展初始化和像素操作。

### 2.4 Scene 层

`Scene` 是所有基准测试场景的基类，定义了场景的生命周期：

```
load() → setup() → [update() + draw() 循环] → teardown() → unload()
```

| 生命周期方法 | 说明 |
|-------------|------|
| `load()` | 加载与选项无关的资源（仅执行一次） |
| `unload()` | 释放与选项无关的资源 |
| `setup()` | 根据选项配置场景（每次基准运行前调用） |
| `teardown()` | 释放选项相关资源 |
| `update()` | 更新场景状态 |
| `draw()` | 绘制当前帧 |
| `validate()` | 验证渲染结果 |

`Scene` 还包含重要的内部类型：

- **`Option`**：场景选项，包含名称、默认值、描述、可接受值列表
- **`Stats`**：运行统计，包含平均帧时间、用户/系统时间、CPU 占用率、着色器编译时间
- **`ValidationResult`**：验证结果枚举（`ValidationFailure` / `ValidationSuccess` / `ValidationUnknown`）

### 2.5 Benchmark 层

`Benchmark` 类将 `Scene` 与选项值绑定，形成可执行的基准测试单元：

```cpp
class Benchmark {
    Scene &scene_;
    std::vector<OptionPair> options_;
    static std::map<std::string, Scene *> sceneMap_;  // 场景注册表
};
```

支持三种构造方式：
1. 通过 `Scene` 对象引用 + 选项列表
2. 通过场景名称 + 选项列表
3. 通过描述字符串（格式：`scene[:opt1=val1:opt2=val2...]`）

`BenchmarkCollection` 负责从命令行选项或文件收集并管理多个 `Benchmark` 实例。

### 2.6 Main Loop 层

| 类 | 说明 |
|----|------|
| `MainLoop` | 基准主循环基类，依次执行每个 Benchmark，计算总分 |
| `MainLoopDecoration` | 带装饰的主循环，显示 FPS 和场景标题（使用 `TextRenderer`） |
| `MainLoopValidation` | 验证主循环，运行场景并检查渲染正确性 |

主循环的核心逻辑：

```
for each benchmark:
    scene.setup()  →  while scene.running():
                          scene.update()
                          scene.draw()
                      scene.teardown()
计算总分 → 输出 glmark2 Score
```

---

## 3. 关键源文件及其职责

### 3.1 入口与核心控制

| 文件 | 职责 |
|------|------|
| [src/main.cpp](src/main.cpp) | 程序入口点。根据编译时宏定义创建对应的 `NativeState` 和 `GLState` 实例，构造 `CanvasGeneric`，注册场景，运行基准或验证循环 |
| [src/options.cpp](src/options.cpp) / [options.h](src/options.h) | 命令行选项解析。定义 `Options` 结构体，包含基准列表、窗口大小、帧结束模式、交换模式、视觉配置等 |
| [src/main-loop.cpp](src/main-loop.cpp) / [main-loop.h](src/main-loop.h) | 主循环实现。`MainLoop` 基类及 `MainLoopDecoration`、`MainLoopValidation` 三个变体 |
| [src/benchmark.cpp](src/benchmark.cpp) / [benchmark.h](src/benchmark.h) | Benchmark 类实现。场景注册、选项加载、场景设置/拆卸 |
| [src/benchmark-collection.cpp](src/benchmark-collection.cpp) / [benchmark-collection.h](src/benchmark-collection.h) | 基准集合管理。从命令行选项和文件填充基准列表 |
| [src/scene-collection.h](src/scene-collection.h) | 场景注册中心。创建所有可用场景实例并调用 `Benchmark::register_scene()` |
| [src/default-benchmarks.h](src/default-benchmarks.h) | 默认基准套件。定义无命令行参数时运行的 32 个基准配置 |
| [src/results-file.cpp](src/results-file.cpp) / [results-file.h](src/results-file.h) | 结果文件输出。抽象接口支持不同格式的结果导出 |

### 3.2 Canvas 与渲染基础设施

| 文件 | 职责 |
|------|------|
| [src/canvas.h](src/canvas.h) | 抽象画布接口。定义 `Canvas` 基类和 `Pixel` 结构体 |
| [src/canvas-generic.cpp](src/canvas-generic.cpp) / [canvas-generic.h](src/canvas-generic.h) | 通用画布实现。组合 `NativeState` + `GLState`，管理 FBO 离屏渲染 |
| [src/canvas-android.cpp](src/canvas-android.cpp) / [canvas-android.h](src/canvas-android.h) | Android 画布实现。不自行管理 GL 上下文，由 Java 层处理 |
| [src/gl-visual-config.cpp](src/gl-visual-config.cpp) / [gl-visual-config.h](src/gl-visual-config.h) | GL 视觉配置。封装颜色/深度/模板缓冲区位数等参数 |

### 3.3 平台抽象层

| 文件 | 职责 |
|------|------|
| [src/native-state.h](src/native-state.h) | 原生状态抽象基类。定义 `NativeState` 接口和 `WindowProperties` |
| [src/native-state-x11.cpp](src/native-state-x11.cpp) / [native-state-x11.h](src/native-state-x11.h) | X11 后端。使用 Xlib 创建窗口 |
| [src/native-state-wayland.cpp](src/native-state-wayland.cpp) / [native-state-wayland.h](src/native-state-wayland.h) | Wayland 后端。使用 wayland-client 和 xdg-shell 协议 |
| [src/native-state-drm.cpp](src/native-state-drm.cpp) / [native-state-drm.h](src/native-state-drm.h) | DRM/GBM 后端。使用 libdrm + libgbm + libudev，支持 KMS 显示 |
| [src/native-state-gbm.cpp](src/native-state-gbm.cpp) / [native-state-gbm.h](src/native-state-gbm.h) | GBM 独立后端。仅使用 libgbm，不含 DRM KMS |
| [src/native-state-dispmanx.cpp](src/native-state-dispmanx.cpp) / [native-state-dispmanx.h](src/native-state-dispmanx.h) | Raspberry Pi Dispmanx 后端 |
| [src/native-state-win32.cpp](src/native-state-win32.cpp) / [native-state-win32.h](src/native-state-win32.h) | Windows Win32 后端 |
| [src/native-state-null.cpp](src/native-state-null.cpp) / [native-state-null.h](src/native-state-null.h) | 无头后端。仅用于离屏渲染，必须配合 `--off-screen` |

### 3.4 GL 状态层

| 文件 | 职责 |
|------|------|
| [src/gl-state.h](src/gl-state.h) | GL 状态抽象基类。定义 `GLState` 和 `GLStateSync` 接口 |
| [src/gl-state-egl.cpp](src/gl-state-egl.cpp) / [gl-state-egl.h](src/gl-state-egl.h) | EGL 实现。管理 `EGLDisplay/Config/Context/Surface`，通过 `SharedLibrary` 动态加载库 |
| [src/gl-state-glx.cpp](src/gl-state-glx.cpp) / [gl-state-glx.h](src/gl-state-glx.h) | GLX 实现。管理 `GLXFBConfig` 和 `GLXContext` |
| [src/gl-state-wgl.cpp](src/gl-state-wgl.cpp) / [gl-state-wgl.h](src/gl-state-wgl.h) | WGL 实现。管理 Windows OpenGL 上下文 |
| [src/gl-headers.cpp](src/gl-headers.cpp) / [gl-headers.h](src/gl-headers.h) | GL 头文件统一包含，处理不同 GL API 的宏差异 |
| [src/shared-library.cpp](src/shared-library.cpp) / [shared-library.h](src/shared-library.h) | 动态库加载封装。跨平台的 `dlopen`/`LoadLibrary` 抽象 |

### 3.5 场景实现

| 文件 | 职责 |
|------|------|
| [src/scene.cpp](src/scene.cpp) / [scene.h](src/scene.h) | Scene 基类。定义生命周期、选项管理、统计收集、验证框架 |
| [src/scene-build.cpp](src/scene-build.cpp) | SceneBuild：顶点缓冲对象（VBO）基准 |
| [src/scene-texture.cpp](src/scene-texture.cpp) | SceneTexture：纹理过滤基准 |
| [src/scene-shading.cpp](src/scene-shading.cpp) | SceneShading：着色模型基准 |
| [src/scene-conditionals.cpp](src/scene-conditionals.cpp) | SceneConditionals：着色器条件分支基准 |
| [src/scene-function.cpp](src/scene-function.cpp) | SceneFunction：着色器函数调用基准 |
| [src/scene-loop.cpp](src/scene-loop.cpp) | SceneLoop：着色器循环基准 |
| [src/scene-bump.cpp](src/scene-bump.cpp) | SceneBump：凹凸贴图基准 |
| [src/scene-effect-2d.cpp](src/scene-effect-2d.cpp) | SceneEffect2D：2D 后处理效果基准 |
| [src/scene-pulsar.cpp](src/scene-pulsar.cpp) | ScenePulsar：脉冲星渲染基准 |
| [src/scene-desktop.cpp](src/scene-desktop.cpp) | SceneDesktop：桌面合成基准 |
| [src/scene-buffer.cpp](src/scene-buffer.cpp) | SceneBuffer：缓冲区更新基准 |
| [src/scene-ideas.cpp](src/scene-ideas.cpp) | SceneIdeas：复杂动画场景（灵感灯泡） |
| [src/scene-terrain.cpp](src/scene-terrain.cpp) | SceneTerrain：地形渲染基准 |
| [src/scene-jellyfish.cpp](src/scene-jellyfish.cpp) / [scene-jellyfish.h](src/scene-jellyfish.h) | SceneJellyfish：水母渲染基准 |
| [src/scene-shadow.cpp](src/scene-shadow.cpp) | SceneShadow：阴影映射基准 |
| [src/scene-refract.cpp](src/scene-refract.cpp) / [scene-refract.h](src/scene-refract.h) | SceneRefract：折射效果基准 |
| [src/scene-clear.cpp](src/scene-clear.cpp) | SceneClear：清除场景（最简场景） |
| [src/scene-grid.cpp](src/scene-grid.cpp) | SceneGrid：网格场景中间基类 |
| [src/scene-default-options.cpp](src/scene-default-options.cpp) | SceneDefaultOptions：默认选项设置场景 |

### 3.6 场景子模块

| 目录 | 职责 |
|------|------|
| [src/scene-ideas/](src/scene-ideas/) | Ideas 场景子模块。包含灯泡(lamp)、桌面(table)、标志(logo)、样条(splines)等组件，以及各字母渲染(a, d, e, i, m, n, o, s, t) |
| [src/scene-terrain/](src/scene-terrain/) | Terrain 场景子模块。包含渲染器链(renderer-chain)、模糊(blur)、亮度(luminance)、法线(normal-from-height)、叠加(overlay)、噪声(simplex-noise)、地形(terrain)、纹理(texture)等渲染器 |

### 3.7 渲染工具库

| 文件 | 职责 |
|------|------|
| [src/mesh.cpp](src/mesh.cpp) / [mesh.h](src/mesh.h) | 3D 网格处理。顶点格式定义、VBO 管理、网格生成（如 `make_grid`）、渲染方法 |
| [src/model.cpp](src/model.cpp) / [model.h](src/model.h) | 3D 模型加载。支持 3DS 和 OBJ 格式，自动计算法线和纹理坐标 |
| [src/texture.cpp](src/texture.cpp) / [texture.h](src/texture.h) | 纹理加载。支持 PNG 和 JPEG 格式，自动发现可用纹理 |
| [src/text-renderer.cpp](src/text-renderer.cpp) / [text-renderer.h](src/text-renderer.h) | 屏幕文字渲染。使用 OpenGL 纹理和字形图集(glyph atlas)渲染文本 |
| [src/image-reader.cpp](src/image-reader.cpp) / [image-reader.h](src/image-reader.h) | 图像读取。统一 PNG/JPEG 图像加载接口 |

### 3.8 线性代数库 (libmatrix)

| 文件 | 职责 |
|------|------|
| [src/libmatrix/mat.h](src/libmatrix/mat.h) / [mat.cc](src/libmatrix/mat.cc) | 矩阵类。`mat2`/`mat3`/`mat4` 模板，列主序存储，支持常用矩阵运算 |
| [src/libmatrix/vec.h](src/libmatrix/vec.h) | 向量类。`vec2`/`vec3`/`vec4`/`uvec3` 模板，支持算术运算和类型转换 |
| [src/libmatrix/program.h](src/libmatrix/program.h) / [program.cc](src/libmatrix/program.cc) | GLSL 着色器程序。`Shader` 类（编译/附加）+ `Program` 类（链接/使用/Uniform 绑定） |
| [src/libmatrix/shader-source.h](src/libmatrix/shader-source.h) / [shader-source.cc](src/libmatrix/shader-source.cc) | 着色器源码处理。文件加载、字符串替换、精度设置、常量注入 |
| [src/libmatrix/stack.h](src/libmatrix/stack.h) | 矩阵栈。用于矩阵变换的压栈/出栈操作 |
| [src/libmatrix/log.h](src/libmatrix/log.h) / [log.cc](src/libmatrix/log.cc) | 日志系统。分级日志输出 |
| [src/libmatrix/util.h](src/libmatrix/util.h) / [util.cc](src/libmatrix/util.cc) | 工具函数。字符串分割等 |
| [src/libmatrix/gl-if.h](src/libmatrix/gl-if.h) | GL 接口抽象。为 libmatrix 提供 GL 函数的间接调用 |

### 3.9 GL 加载库 (glad)

| 文件 | 职责 |
|------|------|
| [src/glad/include/glad/gl.h](src/glad/include/glad/gl.h) | OpenGL 函数加载器头文件 |
| [src/glad/include/glad/gles2.h](src/glad/include/glad/gles2.h) | OpenGL ES 2.0 函数加载器头文件 |
| [src/glad/include/glad/egl.h](src/glad/include/glad/egl.h) | EGL 函数加载器头文件 |
| [src/glad/include/glad/glx.h](src/glad/include/glad/glx.h) | GLX 函数加载器头文件 |
| [src/glad/include/glad/wgl.h](src/glad/include/glad/wgl.h) | WGL 函数加载器头文件 |
| [src/glad/src/gl.c](src/glad/src/gl.c) | OpenGL 函数加载实现 |
| [src/glad/src/gles2.c](src/glad/src/gles2.c) | OpenGL ES 2.0 函数加载实现 |
| [src/glad/src/egl.c](src/glad/src/egl.c) | EGL 函数加载实现 |
| [src/glad/src/glx.c](src/glad/src/glx.c) | GLX 函数加载实现 |
| [src/glad/src/wgl.c](src/glad/src/wgl.c) | WGL 函数加载实现 |

---

## 4. 场景详解

### 4.1 场景总览

| 场景 | 类名 | 基类 | 测试重点 |
|------|------|------|----------|
| Build | `SceneBuild` | `Scene` | 顶点缓冲对象（VBO）性能 |
| Texture | `SceneTexture` | `Scene` | 纹理过滤模式性能 |
| Shading | `SceneShading` | `Scene` | 着色模型性能 |
| Conditionals | `SceneConditionals` | `SceneGrid` | 着色器条件分支性能 |
| Function | `SceneFunction` | `SceneGrid` | 着色器函数调用性能 |
| Loop | `SceneLoop` | `SceneGrid` | 着色器循环性能 |
| Bump | `SceneBump` | `Scene` | 凹凸贴图技术性能 |
| Effect2D | `SceneEffect2D` | `Scene` | 2D 后处理卷积效果性能 |
| Pulsar | `ScenePulsar` | `Scene` | 多四边形脉冲渲染性能 |
| Desktop | `SceneDesktop` | `Scene` | 桌面窗口合成性能 |
| Buffer | `SceneBuffer` | `Scene` | 缓冲区更新策略性能 |
| Ideas | `SceneIdeas` | `Scene` | 复杂动画场景（灯泡创意） |
| Terrain | `SceneTerrain` | `Scene` | 程序化地形渲染性能 |
| Jellyfish | `SceneJellyfish` | `Scene` | 水母渲染（动画+焦散）性能 |
| Shadow | `SceneShadow` | `Scene` | 阴影映射性能 |
| Refract | `SceneRefract` | `Scene` | 折射效果性能 |
| Clear | `SceneClear` | `Scene` | 最简场景，仅清除缓冲区 |

### 4.2 各场景详细说明

#### SceneBuild — 顶点缓冲对象基准

测试使用和不使用 VBO（Vertex Buffer Object）时的渲染性能差异。渲染一个旋转的 3D 模型（马）。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `use-vbo` | `true` | 是否使用 VBO |

默认基准配置：
- `build:use-vbo=false` — 不使用 VBO（客户端顶点数组）
- `build:use-vbo=true` — 使用 VBO

#### SceneTexture — 纹理过滤基准

测试不同纹理过滤模式对性能的影响。渲染一个带纹理的旋转 3D 模型。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `texture-filter` | `mipmap` | 纹理过滤模式：`nearest`、`linear`、`mipmap` |

默认基准配置：
- `texture:texture-filter=nearest` — 最近邻过滤
- `texture:texture-filter=linear` — 线性过滤
- `texture:texture-filter=mipmap` — Mipmap 过滤

#### SceneShading — 着色模型基准

测试不同着色模型的 GPU 性能开销。渲染一个旋转的 3D 模型。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `shading` | `phong` | 着色模型：`gouraud`、`blinn-phong-inf`、`phong`、`cel` |

默认基准配置：
- `shading:shading=gouraud` — Gouraud 着色（逐顶点光照）
- `shading:shading=blinn-phong-inf` — Blinn-Phong 无限光源
- `shading:shading=phong` — Phong 着色（逐像素光照）
- `shading:shading=cel` — 卡通着色

#### SceneConditionals — 着色器条件分支基准

测试着色器中条件分支的性能影响。继承自 `SceneGrid`，渲染一个网格平面。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `vertex-steps` | `0` | 顶点着色器中的条件步数 |
| `fragment-steps` | `0` | 片段着色器中的条件步数 |

默认基准配置：
- `conditionals:vertex-steps=0:fragment-steps=0` — 无条件分支
- `conditionals:vertex-steps=0:fragment-steps=5` — 片段着色器 5 步条件
- `conditionals:vertex-steps=5:fragment-steps=0` — 顶点着色器 5 步条件

#### SceneFunction — 着色器函数调用基准

测试着色器中函数调用的性能影响。继承自 `SceneGrid`。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `fragment-steps` | `5` | 片段着色器函数调用步数 |
| `fragment-complexity` | `low` | 函数复杂度：`low`、`medium` |

默认基准配置：
- `function:fragment-steps=5:fragment-complexity=low` — 低复杂度函数
- `function:fragment-steps=5:fragment-complexity=medium` — 中等复杂度函数

#### SceneLoop — 着色器循环基准

测试着色器中循环的性能影响。继承自 `SceneGrid`。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `vertex-steps` | `5` | 顶点着色器循环步数 |
| `fragment-steps` | `5` | 片段着色器循环步数 |
| `fragment-loop` | `false` | 是否使用循环结构 |
| `fragment-uniform` | `false` | 是否使用 uniform 控制循环 |

默认基准配置：
- `loop:vertex-steps=5:fragment-steps=5:fragment-loop=false`
- `loop:vertex-steps=5:fragment-steps=5:fragment-uniform=false`
- `loop:vertex-steps=5:fragment-steps=5:fragment-uniform=true`

#### SceneBump — 凹凸贴图基准

测试不同凹凸贴图技术的性能。渲染一个带凹凸效果的旋转模型。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `bump-render` | `normals-tangent` | 凹凸渲染方式：`high-poly`、`normals`、`normals-tangent`、`height` |

默认基准配置：
- `bump:bump-render=high-poly` — 高多边形凹凸
- `bump:bump-render=normals` — 法线贴图
- `bump:bump-render=height` — 高度贴图

#### SceneEffect2D — 2D 后处理效果基准

测试 2D 卷积后处理效果的性能。使用自定义卷积核对纹理进行后处理。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `kernel` | `0,1,0;1,-4,1;0,1,0;` | 卷积核矩阵 |

默认基准配置：
- `effect2d:kernel=0,1,0;1,-4,1;0,1,0;` — 边缘检测核
- `effect2d:kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;` — 模糊核

#### ScenePulsar — 脉冲星渲染基准

测试多四边形叠加渲染的性能。渲染多个旋转缩放的四边形形成脉冲效果。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `quads` | `5` | 四边形数量 |
| `texture` | `false` | 是否使用纹理 |
| `light` | `false` | 是否使用光照 |

默认基准配置：
- `pulsar:quads=5:texture=false:light=false`

#### SceneDesktop — 桌面合成基准

测试桌面窗口合成效果的性能。模拟窗口移动、模糊和阴影效果。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `windows` | `4` | 窗口数量 |
| `effect` | `blur` | 效果类型：`blur`、`shadow` |
| `blur-radius` | `5` | 模糊半径 |
| `passes` | `1` | 模糊通道数 |
| `separable` | `true` | 是否使用可分离模糊 |

默认基准配置：
- `desktop:windows=4:effect=blur:blur-radius=5:passes=1:separable=true`
- `desktop:windows=4:effect=shadow`

#### SceneBuffer — 缓冲区更新基准

测试不同缓冲区更新策略的性能。使用网格模拟动态数据更新。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `update-fraction` | `0.5` | 更新比例 |
| `update-dispersion` | `0.9` | 更新分散度 |
| `columns` | `200` | 列数 |
| `update-method` | `map` | 更新方法：`map`、`subdata` |
| `interleave` | `false` | 是否交错顶点数据 |

默认基准配置：
- `buffer:update-method=map:interleave=false`
- `buffer:update-method=subdata:interleave=false`
- `buffer:update-method=map:interleave=true`

#### SceneIdeas — 灵感场景

复杂的动画场景，模拟灯泡亮起的创意动画。包含多个子组件：灯泡(lamp)、桌面(table)、标志(logo)、字母等。使用样条曲线驱动动画。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `speed` | `duration` | 动画速度模式 |

默认基准配置：
- `ideas:speed=duration`

#### SceneTerrain — 地形渲染基准

测试程序化地形生成的渲染性能。使用渲染器链(Renderer Chain)架构，包含多个渲染阶段：噪声生成→法线计算→模糊→亮度→叠加→最终渲染。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| （无特定选项） | — | — |

默认基准配置：
- `terrain`

#### SceneJellyfish — 水母渲染基准

测试水母动画渲染性能。包含焦散效果(caustics)和半透明渲染。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| （无特定选项） | — | — |

默认基准配置：
- `jellyfish`

#### SceneShadow — 阴影映射基准

测试阴影映射(Shadow Mapping)技术的性能。包含深度通道和渲染通道。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| （无特定选项） | — | — |

默认基准配置：
- `shadow`

#### SceneRefract — 折射效果基准

测试折射渲染效果的性能。使用环境贴图实现折射效果。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| （无特定选项） | — | — |

默认基准配置：
- `refract`

#### SceneClear — 清除场景

最简单的场景，仅执行缓冲区清除操作。用于测量最小 GPU 开销。

| 选项 | 默认值 | 说明 |
|------|--------|------|
| （无选项） | — | — |

---

## 5. 构建系统 (Meson)

### 5.1 构建文件结构

```
meson.build          ← 项目定义、依赖检测、flavor 分发
meson_options.txt    ← 构建选项定义（flavors、data-path、extras-path）
src/meson.build      ← 源文件列表、静态库、可执行文件定义
data/meson.build     ← 数据文件安装
doc/meson.build      ← 文档/手册安装
```

### 5.2 Flavor 机制

glmark2 通过 **flavor** 机制组合不同的平台后端和 GL API，每个 flavor 生成独立的可执行文件：

| Flavor | 二进制名称 | Native State | GL API | WSI |
|--------|-----------|-------------|--------|-----|
| `x11-gl` | `glmark2` | X11 | OpenGL | GLX |
| `x11-glesv2` | `glmark2-es2` | X11 | OpenGL ES 2.0 | EGL |
| `x11-gl-egl` | `glmark2-egl` | X11 | OpenGL | EGL |
| `wayland-gl` | `glmark2-wayland` | Wayland | OpenGL | EGL |
| `wayland-glesv2` | `glmark2-es2-wayland` | Wayland | OpenGL ES 2.0 | EGL |
| `drm-gl` | `glmark2-drm` | DRM | OpenGL | EGL |
| `drm-glesv2` | `glmark2-es2-drm` | DRM | OpenGL ES 2.0 | EGL |
| `gbm-gl` | `glmark2-gbm` | GBM | OpenGL | EGL |
| `gbm-glesv2` | `glmark2-es2-gbm` | GBM | OpenGL ES 2.0 | EGL |
| `dispmanx-glesv2` | `glmark2-es2-dispmanx` | Dispmanx | OpenGL ES 2.0 | EGL |
| `win32-gl` | `glmark2-win32` | Win32 | OpenGL | WGL |
| `win32-glesv2` | `glmark2-es2-win32` | Win32 | OpenGL ES 2.0 | EGL |
| `null-gl` | `glmark2-null` | Null | OpenGL | EGL |
| `null-glesv2` | `glmark2-es2-null` | Null | OpenGL ES 2.0 | EGL |

### 5.3 构建选项

定义在 `meson_options.txt` 中：

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `flavors` | 数组 | `[]` | 要构建的 flavor 列表（必须至少选一个） |
| `data-path` | 字符串 | `''` | 数据文件路径（空则使用默认安装路径） |
| `extras-path` | 字符串 | `''` | 额外资源路径 |
| `version-suffix` | 字符串 | `''` | 版本号后缀 |

### 5.4 构建流程

```bash
# 配置（以 Wayland + GLESv2 为例）
meson setup build -Dflavors=wayland-glesv2

# 编译
ninja -C build

# 安装
ninja -C build install
```

### 5.5 依赖关系

根据所选 flavor，meson.build 自动检测所需依赖：

| 依赖 | 所需 Flavor |
|------|-------------|
| `x11` | x11-* |
| `wayland-client`, `wayland-cursor`, `wayland-egl`, `wayland-protocols` (≥1.12), `wayland-scanner` | wayland-* |
| `libdrm`, `gbm` (≥17.1), `libudev` | drm-* |
| `gbm` | gbm-* |
| `bcm_host` | dispmanx-* |
| `opengl32` | win32-gl |
| `libjpeg` | 所有（Windows 下使用内嵌 libjpeg-turbo） |
| `libpng` | 所有（Windows 下使用内嵌 libpng） |
| `libm`, `libdl`, `threads` | 所有 |

### 5.6 源文件组织

`src/meson.build` 中的构建策略：

1. **公共源文件** (`common_sources`)：所有 flavor 共享的 63 个源文件
2. **按 GL API 分组**：`lib_common_gl`（OpenGL）和 `lib_common_glesv2`（GLESv2）分别编译公共源文件
3. **Native State 静态库**：每个平台后端编译为独立静态库（如 `native-wayland`、`native-drm`）
4. **WSI 源依赖**：`gl-state-egl.cpp`、`gl-state-glx.cpp`、`gl-state-wgl.cpp` 作为源依赖编入最终可执行文件
5. **最终链接**：每个 flavor 的可执行文件链接 `main.cpp` + `canvas-generic.cpp` + 对应的公共库 + Native 库 + GL 库 + WSI 库

---

## 6. Android 构建

### 6.1 构建文件结构

```
android/
├── Android.mk              ← AOSP 源码树构建
├── AndroidManifest.xml     ← Android 应用清单
├── build.sh                ← APK 构建脚本
├── build.xml               ← Ant 构建文件
├── project.properties      ← 项目属性
├── jni/
│   ├── Android.mk          ← NDK 构建定义（AOSP 源码树）
│   ├── Android.ndk.mk      ← NDK 构建定义（独立 NDK）
│   └── Application.mk      ← NDK 应用配置
├── src/org/linaro/glmark2/
│   ├── Glmark2Activity.java     ← 主 Activity
│   ├── Glmark2Native.java       ← JNI 接口
│   ├── Glmark2SurfaceView.java  ← GL Surface View
│   ├── MainActivity.java        ← 启动界面
│   ├── ResultsActivity.java     ← 结果展示
│   ├── EditorActivity.java      ← 选项编辑
│   ├── BenchmarkListManager.java← 基准列表管理
│   ├── SceneInfo.java           ← 场景信息
│   └── GLVisualConfig.java      ← GL 视觉配置
└── res/                    ← Android 资源文件
```

### 6.2 NDK 配置

**Application.mk**：

```makefile
APP_ABI := all              # 支持所有 CPU 架构
APP_STL := c++_static       # 使用静态 C++ 标准库
APP_PLATFORM := android-16  # 最低 API 级别 16 (Android 4.1)
APP_BUILD_SCRIPT := jni/Android.ndk.mk
APP_CPPFLAGS := -std=c++17  # 使用 C++17 标准
```

### 6.3 构建的静态库

| 库名 | 说明 |
|------|------|
| `libglmark2-matrix` | 线性代数库（libmatrix） |
| `libglmark2-png` | PNG 解码库 |
| `libglmark2-jpeg` | JPEG 解码库（libjpeg-turbo） |
| `libglmark2-ideas` | Ideas 场景子模块 |
| `libglad-egl` | EGL 函数加载器 |
| `libglad-glesv2` | GLESv2 函数加载器 |

### 6.4 共享库

`libglmark2-android` 是最终生成的共享库，链接所有静态库。其源文件排除 `canvas-*`、`gl-state-*`、`native-state-*`、`main.cpp`，并加入 `canvas-android.cpp` 和 `scene-terrain/*.cpp`。

### 6.5 构建脚本

`build.sh` 执行以下步骤：

1. 检查环境变量：`ANDROID_SDK`、`ANDROID_NDK`、`JAVA_HOME`
2. 调用 `ndk-build` 编译原生库
3. 使用 `aapt` 打包资源
4. 使用 `javac` 编译 Java 源码
5. 使用 `dx` 转换为 DEX 格式
6. 使用 `aapt` 打包 APK
7. 使用 `jarsigner` 签名
8. 使用 `zipalign` 对齐

```bash
# 构建命令
cd android
./build.sh
```

### 6.6 Android 特有实现

`CanvasAndroid` 是 Android 平台的画布实现，其特点：

- **不自行管理 GL 上下文**：EGL 上下文由 Java 层的 `Glmark2SurfaceView` 管理
- **通过 JNI 调用**：`Glmark2Native` 提供 JNI 接口，Java 层调用原生代码
- **使用 SharedLibrary 动态加载**：通过 `egl_lib_` 和 `gles_lib_` 加载 EGL/GLES 函数

---

## 7. 数据目录

### 7.1 目录结构

```
data/
├── models/                 ← 3D 模型文件
│   ├── asteroid-high.3ds   ← 高精度小行星模型 (3DS 格式)
│   ├── asteroid-low.3ds    ← 低精度小行星模型 (3DS 格式)
│   ├── bunny.obj           ← 斯坦福兔子模型 (OBJ 格式)
│   ├── cat.3ds             ← 猫模型 (3DS 格式)
│   ├── cube.3ds            ← 立方体模型 (3DS 格式)
│   ├── horse.3ds           ← 马模型 (3DS 格式)
│   └── jellyfish.jobj      ← 水母模型 (自定义 JOBJ 格式)
├── shaders/                ← GLSL 着色器文件
│   ├── *.vert              ← 顶点着色器
│   ├── *.frag              ← 片段着色器
│   └── *.all               ← 顶点+片段合一着色器
└── textures/               ← 纹理图片文件
    ├── *.png               ← PNG 格式纹理
    └── *.jpg               ← JPEG 格式纹理
```

### 7.2 着色器文件分类

| 场景 | 着色器文件 |
|------|-----------|
| Build | `light-basic.vert`, `light-basic.frag`, `light-basic-tex.frag`, `light-basic-tex-bilinear.frag` |
| Texture | `light-basic-texgen.vert`, `light-basic-tex.frag` |
| Shading | `light-basic.vert`, `light-phong.vert`, `light-phong.frag`, `light-cel.frag`, `light-advanced.vert`, `light-advanced.frag` |
| Conditionals | `conditionals.vert`, `conditionals.frag`, `conditionals-step-simple.all`, `conditionals-step-conditional.all` |
| Function | `function.vert`, `function.frag`, `function-step-low.all`, `function-step-medium.all`, `function-call.all` |
| Loop | `loop.vert`, `loop.frag`, `loop-step-simple.all`, `loop-step-loop.all` |
| Bump | `bump-poly.vert/frag`, `bump-normals.vert/frag`, `bump-normals-tangent.vert/frag`, `bump-height.vert/frag` |
| Effect2D | `effect-2d.vert`, `effect-2d-convolution.frag` |
| Pulsar | `pulsar.vert`, `pulsar-light.vert` |
| Desktop | `desktop.vert`, `desktop.frag`, `desktop-blur.frag` |
| Buffer | `buffer-wireframe.vert`, `buffer-wireframe.frag` |
| Ideas | `ideas-lamp-lit.vert/frag`, `ideas-lamp-unlit.vert/frag`, `ideas-logo.vert/frag`, `ideas-logo-flat.vert/frag`, `ideas-logo-shadow.vert/frag`, `ideas-paper.vert/frag`, `ideas-table.vert/frag`, `ideas-text.vert/frag`, `ideas-under-table.vert/frag` |
| Terrain | `terrain.vert/frag`, `terrain-texture.vert`, `terrain-blur.frag`, `terrain-luminance.frag`, `terrain-noise.frag`, `terrain-normalmap.frag`, `terrain-overlay.frag` |
| Jellyfish | `jellyfish.vert`, `jellyfish.frag` |
| Shadow | `shadow.vert`, `shadow.frag`, `depth.vert`, `depth.frag` |
| Refract | `light-refract.vert`, `light-refract.frag` |
| 通用 | `gradient.vert/frag`, `text-renderer.vert/frag` |

### 7.3 纹理文件分类

| 纹理 | 用途 |
|------|------|
| `crate-base.png` | Build/Texture 场景的木箱纹理 |
| `asteroid-*.png` | Bump 场景的小行星纹理（高度图、法线图） |
| `effect-2d.png` | Effect2D 场景的源图像 |
| `desktop-*.png` | Desktop 场景的窗口/阴影纹理 |
| `jellyfish256.png` | Jellyfish 场景的水母纹理 |
| `jellyfish-caustics-*.png` | Jellyfish 场景的焦散纹理（32帧动画） |
| `nasa1/2/3.png` | Terrain 场景的地球纹理 |
| `terrain-*.jpg/png` | Terrain 场景的地形纹理 |
| `glyph-atlas.png` | TextRenderer 的字形图集 |

---

## 8. 核心流程分析

### 8.1 程序启动流程

```
main()
  │
  ├─ 1. 根据编译宏创建 NativeState 实例
  │     GLMARK2_USE_X11    → NativeStateX11
  │     GLMARK2_USE_DRM    → NativeStateDRM
  │     GLMARK2_USE_GBM    → NativeStateGBM
  │     GLMARK2_USE_WAYLAND → NativeStateWayland
  │     GLMARK2_USE_DISPMANX → NativeStateDispmanx
  │     GLMARK2_USE_WIN32  → NativeStateWin32
  │     GLMARK2_USE_NULL   → NativeStateNull
  │
  ├─ 2. Options::parse_args() 解析命令行参数
  │
  ├─ 3. 根据编译宏创建 GLState 实例
  │     GLMARK2_USE_EGL → GLStateEGL
  │     GLMARK2_USE_GLX → GLStateGLX
  │     GLMARK2_USE_WGL → GLStateWGL
  │
  ├─ 4. 构造 CanvasGeneric(native_state, gl_state, width, height)
  │
  ├─ 5. SceneCollection(canvas).register_scenes() 注册所有场景
  │
  ├─ 6. canvas.init() 初始化画布
  │     ├─ native_state.init_display()
  │     ├─ gl_state.init_display()
  │     ├─ gl_state.gotNativeConfig() → 获取视觉配置
  │     ├─ native_state.create_window()
  │     ├─ gl_state.init_surface()
  │     └─ gl_state.init_gl_extensions()
  │
  ├─ 7. canvas.visible(true) 显示窗口
  │
  └─ 8. 根据模式运行
        ├─ Options::validate → do_validation() → MainLoopValidation
        └─ 默认 → do_benchmark() → MainLoop / MainLoopDecoration
```

### 8.2 基准运行流程

```
do_benchmark(canvas)
  │
  ├─ BenchmarkCollection.populate_from_options()
  │     从命令行选项/文件/默认配置创建 Benchmark 列表
  │
  ├─ 选择主循环类型
  │     needs_decoration() → MainLoopDecoration（显示 FPS/标题）
  │     否则 → MainLoop（纯基准模式）
  │
  └─ MainLoop.step() 循环
        │
        ├─ benchmark.setup_scene()
        │     ├─ scene.set_option() 设置选项
        │     ├─ scene.load() 加载资源
        │     └─ scene.setup() 配置场景
        │
        ├─ while (scene.running())
        │     ├─ scene.update() 更新状态
        │     └─ scene.draw() 绘制帧
        │
        ├─ benchmark.teardown_scene()
        │     └─ scene.teardown() 释放选项相关资源
        │
        └─ 累计 score → 输出 "glmark2 Score: XXX"
```

### 8.3 场景生命周期

```
                    ┌────────────────────────────────────────┐
                    │           Scene 生命周期                 │
                    └────────────────────────────────────────┘

  ┌─────────┐    ┌─────────┐    ┌──────────────────────────┐
  │  load()  │───▶│ setup() │───▶│ update() + draw() 循环    │
  │ 加载资源  │    │ 配置选项  │    │ 每帧更新状态并绘制         │
  └─────────┘    └─────────┘    └──────────────────────────┘
                                      │
                                      ▼ scene.running_ = false
                                 ┌───────────┐    ┌──────────┐
                                 │ teardown() │───▶│ unload()  │
                                 │ 释放选项资源 │    │ 释放所有资源 │
                                 └───────────┘    └──────────┘
```

- `load()` / `unload()`：选项无关的资源加载/释放，通常只执行一次
- `setup()` / `teardown()`：选项相关的配置/清理，每次基准运行前后调用
- `prepare()` = `load()` + `setup()`，`finish()` = `teardown()` + `unload()`

---

## 9. 类继承关系

### 9.1 NativeState 继承树

```
NativeState (抽象基类)
├── NativeStateX11
├── NativeStateWayland
├── NativeStateDRM
├── NativeStateGBM
├── NativeStateDispmanx
├── NativeStateWin32
└── NativeStateNull
```

### 9.2 GLState 继承树

```
GLState (抽象基类)
├── GLStateEGL
├── GLStateGLX
└── GLStateWGL

GLStateSync (抽象基类)
└── (各 GLState 实现的内部类)
```

### 9.3 Canvas 继承树

```
Canvas (抽象基类)
├── CanvasGeneric    ← 通用实现（组合 NativeState + GLState）
└── CanvasAndroid    ← Android 专用实现
```

### 9.4 Scene 继承树

```
Scene (抽象基类)
├── SceneDefaultOptions   ← 默认选项设置
├── SceneBuild            ← VBO 基准
├── SceneTexture          ← 纹理过滤基准
├── SceneShading          ← 着色模型基准
├── SceneGrid             ← 网格场景中间基类
│   ├── SceneConditionals ← 条件分支基准
│   ├── SceneFunction     ← 函数调用基准
│   └── SceneLoop         ← 循环基准
├── SceneBump             ← 凹凸贴图基准
├── SceneEffect2D         ← 2D 后处理基准
├── ScenePulsar           ← 脉冲星基准
├── SceneDesktop          ← 桌面合成基准
├── SceneBuffer           ← 缓冲区更新基准
├── SceneIdeas            ← 灵感场景
├── SceneTerrain          ← 地形渲染基准
├── SceneJellyfish        ← 水母渲染基准
├── SceneShadow           ← 阴影映射基准
├── SceneRefract          ← 折射效果基准
└── SceneClear            ← 清除场景
```

### 9.5 MainLoop 继承树

```
MainLoop (基类)
├── MainLoopDecoration    ← 带 FPS/标题装饰
└── MainLoopValidation    ← 验证模式
```

---

## 10. 默认基准测试套件

当不指定任何命令行参数时，glmark2 运行以下 32 个基准配置：

| 序号 | 基准描述 | 测试重点 |
|------|----------|----------|
| 1 | `build:use-vbo=false` | 无 VBO 渲染 |
| 2 | `build:use-vbo=true` | VBO 渲染 |
| 3 | `texture:texture-filter=nearest` | 最近邻纹理过滤 |
| 4 | `texture:texture-filter=linear` | 线性纹理过滤 |
| 5 | `texture:texture-filter=mipmap` | Mipmap 纹理过滤 |
| 6 | `shading:shading=gouraud` | Gouraud 着色 |
| 7 | `shading:shading=blinn-phong-inf` | Blinn-Phong 着色 |
| 8 | `shading:shading=phong` | Phong 着色 |
| 9 | `shading:shading=cel` | 卡通着色 |
| 10 | `bump:bump-render=high-poly` | 高多边形凹凸 |
| 11 | `bump:bump-render=normals` | 法线贴图凹凸 |
| 12 | `bump:bump-render=height` | 高度贴图凹凸 |
| 13 | `effect2d:kernel=0,1,0;1,-4,1;0,1,0;` | 边缘检测效果 |
| 14 | `effect2d:kernel=1,1,1,1,1;1,1,1,1,1;1,1,1,1,1;` | 模糊效果 |
| 15 | `pulsar:quads=5:texture=false:light=false` | 脉冲星渲染 |
| 16 | `desktop:windows=4:effect=blur:blur-radius=5:passes=1:separable=true` | 桌面模糊合成 |
| 17 | `desktop:windows=4:effect=shadow` | 桌面阴影合成 |
| 18 | `buffer:update-fraction=0.5:update-dispersion=0.9:columns=200:update-method=map:interleave=false` | Map 更新非交错 |
| 19 | `buffer:update-fraction=0.5:update-dispersion=0.9:columns=200:update-method=subdata:interleave=false` | SubData 更新非交错 |
| 20 | `buffer:update-fraction=0.5:update-dispersion=0.9:columns=200:update-method=map:interleave=true` | Map 更新交错 |
| 21 | `ideas:speed=duration` | 灵感场景 |
| 22 | `jellyfish` | 水母渲染 |
| 23 | `terrain` | 地形渲染 |
| 24 | `shadow` | 阴影映射 |
| 25 | `refract` | 折射效果 |
| 26 | `conditionals:vertex-steps=0:fragment-steps=0` | 无条件分支 |
| 27 | `conditionals:vertex-steps=0:fragment-steps=5` | 片段着色器条件 |
| 28 | `conditionals:vertex-steps=5:fragment-steps=0` | 顶点着色器条件 |
| 29 | `function:fragment-steps=5:fragment-complexity=low` | 低复杂度函数 |
| 30 | `function:fragment-steps=5:fragment-complexity=medium` | 中等复杂度函数 |
| 31 | `loop:vertex-steps=5:fragment-steps=5:fragment-loop=false` | 展开循环 |
| 32 | `loop:vertex-steps=5:fragment-steps=5:fragment-uniform=false` | 常量循环 |
| 33 | `loop:vertex-steps=5:fragment-steps=5:fragment-uniform=true` | Uniform 循环 |

---

## 附录：命令行选项速查

| 选项 | 说明 |
|------|------|
| `-b, --benchmark` | 指定基准描述（可多次使用） |
| `-f, --benchmark-file` | 从文件读取基准列表 |
| `--validate` | 验证模式 |
| `--off-screen` | 离屏渲染 |
| `--list-scenes` | 列出所有可用场景及选项 |
| `-s, --size WxH` | 窗口大小 |
| `--fullscreen` | 全屏模式 |
| `--frame-end` | 帧结束方式：`none`、`swap`、`finish`、`readpixels` |
| `--swap-mode` | 交换模式：`immediate`、`mailbox`、`fifo` |
| `--run-forever` | 无限循环运行 |
| `--reuse-context` | 场景间复用 GL 上下文 |
| `--annotate` | 注释输出 |
| `--results-file` | 结果输出文件 |
| `--results` | 结果类型：`fps`、`cpu`、`shader` |
| `--visual-config` | GL 视觉配置 |
| `--winsys-options` | 窗口系统选项 |
| `-d, --debug` | 显示调试信息 |
| `-h, --help` | 显示帮助 |
| `--version` | 显示版本 |
