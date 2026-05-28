# glmark2 编译构建文档

> **glmark2** — OpenGL 2.0 与 OpenGL ES 2.0 性能基准测试工具 · 构建指南

---

## 目录

1. [构建环境](#1-构建环境)
2. [依赖库](#2-依赖库)
3. [交叉编译配置](#3-交叉编译配置)
4. [构建命令](#4-构建命令)
5. [构建结果](#5-构建结果)
6. [Android 构建](#6-android-构建)
7. [输出目录结构](#7-输出目录结构)
8. [常见构建问题及解决方案](#8-常见构建问题及解决方案)

---

## 1. 构建环境

| 属性 | 值 |
|------|------|
| **Host 系统** | Ubuntu 22.04 (x86_64) |
| **构建系统** | Meson 1.x + Ninja |
| **ARM32 工具链** | arm-linux-gnueabihf-gcc/g++ 13.3.0 |
| **ARM64 工具链** | aarch64-linux-gnu-gcc/g++ 13.3.0 |
| **x86_64 工具链** | gcc/g++ 13.3.0 (native) |

---

## 2. 依赖库

| 依赖 | 版本 | 用途 |
|------|------|------|
| libdrm | 2.4.125 | DRM/KMS 后端 |
| gbm | 25.2.8 | GBM 后端 |
| libudev | 255 | DRM 后端设备管理 |
| wayland-client | 1.22.0 | Wayland 后端 |
| wayland-cursor | 1.22.0 | Wayland 光标 |
| wayland-egl | 18.1.0 | Wayland EGL |
| wayland-protocols | 1.45 | Wayland 协议定义 |
| wayland-scanner | 1.22.0 | Wayland 协议代码生成 |
| libjpeg | 2.1.5 | JPEG 图像解码 |
| libpng | 1.6.43 | PNG 图像解码 |
| libx11 | 2:1.8.7 | X11 后端 |
| libEGL | - | EGL 接口 |
| libGLESv2 | - | OpenGL ES 2.0 |
| libGL | - | OpenGL |

---

## 3. 交叉编译配置

### 3.1 ARM32 交叉编译文件 (cross-arm32.txt)

```ini
[binaries]
c = 'arm-linux-gnueabihf-gcc'
cpp = 'arm-linux-gnueabihf-g++'
ar = 'arm-linux-gnueabihf-ar'
strip = 'arm-linux-gnueabihf-strip'
pkgconfig = '/workspace/pkg-config-arm32'

[built-in options]
cpp_args = ['-I/usr/include/arm-linux-gnueabihf']

[host_machine]
system = 'linux'
cpu_family = 'arm'
cpu = 'armv7l'
endian = 'little'
```

### 3.2 ARM64 交叉编译文件 (cross-arm64.txt)

```ini
[binaries]
c = 'aarch64-linux-gnu-gcc'
cpp = 'aarch64-linux-gnu-g++'
ar = 'aarch64-linux-gnu-ar'
strip = 'aarch64-linux-gnu-strip'
pkgconfig = '/workspace/pkg-config-arm64'

[built-in options]
cpp_args = ['-I/usr/include/aarch64-linux-gnu']

[host_machine]
system = 'linux'
cpu_family = 'aarch64'
cpu = 'aarch64'
endian = 'little'
```

### 3.3 pkg-config 包装脚本

对于交叉编译，需要包装 pkg-config 以指向正确的架构特定 pkgconfig 目录。

**ARM32** (`pkg-config-arm32`):

```bash
#!/bin/bash
export PKG_CONFIG_LIBDIR=/usr/lib/arm-linux-gnueabihf/pkgconfig:/usr/share/pkgconfig
exec pkg-config "$@"
```

**ARM64** (`pkg-config-arm64`):

```bash
#!/bin/bash
export PKG_CONFIG_LIBDIR=/usr/lib/aarch64-linux-gnu/pkgconfig:/usr/share/pkgconfig
exec pkg-config "$@"
```

---

## 4. 构建命令

### 4.1 ARM32 构建

```bash
# 配置
meson setup build-arm32 --cross-file cross-arm32.txt \
  -Dflavors=wayland-gl,wayland-glesv2,drm-gl,drm-glesv2,gbm-gl,gbm-glesv2,null-gl,null-glesv2

# 编译
ninja -C build-arm32
```

### 4.2 ARM64 构建

```bash
# 配置
meson setup build-arm64 --cross-file cross-arm64.txt \
  -Dflavors=wayland-gl,wayland-glesv2,drm-gl,drm-glesv2,gbm-gl,gbm-glesv2,null-gl,null-glesv2

# 编译
ninja -C build-arm64
```

### 4.3 x86_64 原生构建

```bash
# 配置
meson setup build-x86_64 \
  -Dflavors=wayland-gl,wayland-glesv2,drm-gl,drm-glesv2,gbm-gl,gbm-glesv2,null-gl,null-glesv2

# 编译
ninja -C build-x86_64
```

---

## 5. 构建结果

所有三种架构的构建均成功完成（各 181/181 编译单元）。

### 5.1 生成的二进制文件

| Flavor | 二进制名称 | 后端 | GL API |
|--------|-----------|------|--------|
| wayland-gl | glmark2-wayland | Wayland | OpenGL |
| wayland-glesv2 | glmark2-es2-wayland | Wayland | OpenGL ES 2.0 |
| drm-gl | glmark2-drm | DRM/KMS | OpenGL |
| drm-glesv2 | glmark2-es2-drm | DRM/KMS | OpenGL ES 2.0 |
| gbm-gl | glmark2-gbm | GBM | OpenGL |
| gbm-glesv2 | glmark2-es2-gbm | GBM | OpenGL ES 2.0 |
| null-gl | glmark2-null | Null (headless) | OpenGL |
| null-glesv2 | glmark2-es2-null | Null (headless) | OpenGL ES 2.0 |

### 5.2 文件类型验证

| 架构 | ELF 类型 |
|------|---------|
| ARM32 | ELF 32-bit LSB pie executable, ARM, EABI5, dynamic, interpreter /lib/ld-linux-armhf.so.3 |
| ARM64 | ELF 64-bit LSB pie executable, ARM aarch64, dynamic, interpreter /lib/ld-linux-aarch64.so.1 |
| x86_64 | ELF 64-bit LSB pie executable, x86-64, dynamic, interpreter /lib64/ld-linux-x86-64.so.2 |

### 5.3 编译警告

ARM32 构建中有 GCC 7.1 ABI 变更的 note（`parameter passing for argument of type ... changed in GCC 7.1`），这是 ARM 平台上 `std::vector<uint64_t>` 的已知行为，不影响功能正确性。ARM64 和 x86_64 构建无此类警告。

---

## 6. Android 构建

### 6.1 前置条件

- Android SDK (with build-tools 26.0.1)
- Android NDK (tested with r18b+)
- JDK 8
- 环境变量: `ANDROID_SDK`, `ANDROID_NDK`, `JAVA_HOME`

### 6.2 构建步骤

```bash
# 安装 JDK
sudo apt-get install openjdk-8-jdk

# 设置环境变量
export ANDROID_SDK=/path/to/Android/Sdk
export ANDROID_NDK=/path/to/Android/Sdk/ndk-bundle
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

# 构建
cd android
./build.sh

# 安装
adb install glmark2.apk
```

### 6.3 NDK 配置

| 配置项 | 值 |
|--------|-----|
| APP_ABI | all（支持所有 CPU 架构，包括 ARM32 armeabi-v7a 和 ARM64 arm64-v8a） |
| APP_STL | c++_static |
| APP_PLATFORM | android-16 |
| APP_CPPFLAGS | -std=c++17 |

---

## 7. 输出目录结构

```
dist/
├── bin/
│   ├── arm32/
│   │   ├── glmark2-wayland
│   │   ├── glmark2-es2-wayland
│   │   ├── glmark2-drm
│   │   ├── glmark2-es2-drm
│   │   ├── glmark2-gbm
│   │   ├── glmark2-es2-gbm
│   │   ├── glmark2-null
│   │   └── glmark2-es2-null
│   ├── arm64/
│   │   ├── glmark2-wayland
│   │   ├── glmark2-es2-wayland
│   │   ├── glmark2-drm
│   │   ├── glmark2-es2-drm
│   │   ├── glmark2-gbm
│   │   ├── glmark2-es2-gbm
│   │   ├── glmark2-null
│   │   └── glmark2-es2-null
│   └── x86_64/
│       ├── glmark2-wayland
│       ├── glmark2-es2-wayland
│       ├── glmark2-drm
│       ├── glmark2-es2-drm
│       ├── glmark2-gbm
│       ├── glmark2-es2-gbm
│       ├── glmark2-null
│       └── glmark2-es2-null
```

---

## 8. 常见构建问题及解决方案

1. **交叉编译时找不到架构特定的头文件**：在 cross-file 的 `[built-in options]` 中添加 `cpp_args = ['-I/usr/include/<triple>']`
2. **pkg-config 找不到交叉编译库**：创建 pkg-config 包装脚本，设置 `PKG_CONFIG_LIBDIR`
3. **gbm_surface_create_with_modifiers2 检测**：meson 自动通过 `has_function` 检测，gbm >= 17.1 时可用
4. **ARM32 ABI 警告**：GCC 7.1+ 的已知行为，不影响正确性
