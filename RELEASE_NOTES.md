## CPSL 0.1.0 — 首个公开发布

中文编程语言 CPSL 的解释器。源码文件使用 `.cpsls` 扩展名。

### 覆盖平台与架构

| 系统 | 架构 | 安装包 |
|---|---|---|
| Windows | x86 (32位) | `.msi` |
| Windows | x64 (64位) | `.msi` |
| Windows | arm64 | `.msi` |
| Linux | x86_64 | `.deb` / `.rpm` / `.AppImage` / `.tar.gz` |
| Linux | aarch64 | `.deb` / `.rpm` / `.AppImage` / `.tar.gz` |
| macOS | x86_64 (Intel) | `.tar.gz` |
| macOS | arm64 (Apple Silicon) | `.tar.gz` |

### 安装方式

**Windows**：双击 `.msi`（Windows Installer 原生安装包，支持安装/修复/卸载/升级）。

**Debian/Ubuntu**：
```bash
sudo dpkg -i cpsl-*-linux-x86_64.deb && sudo ldconfig
```

**Fedora/RHEL/openSUSE**：
```bash
sudo rpm -i cpsl-*x86_64.rpm
```

**任意 Linux（免安装）**：
```bash
chmod +x cpsl-*-x86_64.AppImage
./cpsl-*-x86_64.AppImage 程序.cpsls
```

**便携（免安装，所有平台）**：
```bash
tar xzf cpsl-*-linux-x86_64.tar.gz
cd cpsl-0.1.0-linux-x86_64
./bin/cpsl share/cpsl/games/full_capability_test.cpsls
```

### 校验完整性

```bash
sha256sum -c SHA256SUMS
```

### 安装后验证

```bash
cpsl share/cpsl/games/full_capability_test.cpsls
```

预期 59 行输出、0 个错误，覆盖全部语法与 65 个内置函数。

### 语言特性

- 中文关键字（`角色`/`如果`/`当`/`对于`/`重复`/`说`/`变量` 等）
- 终端渲染：双缓冲 + ANSI 转义序列、批量渲染、坐标定位
- 65+ 内置函数（字符串/列表/字典/数学/随机/终端控制）
- 事件系统（广播、按键、终端大小改变）
- 插件架构（`.dll`/`.so`/`.dylib` 系统模块可扩展）

### 备注

本仓库仅分发编译产物，不含源码。