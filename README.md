# CPSL 发行仓库

中文编程语言 CPSL 的解释器编译产物分发仓库。

**本仓库仅含编译产物，不含源码。**

## 下载

见 [Releases](../../releases) 页面 —— 按你的系统/架构选安装包：

| 系统 | 架构 | 格式 |
|---|---|---|
| Windows | x86 / x64 / arm64 | .msi |
| Linux | x86_64 / aarch64 | .deb / .rpm / .AppImage / .tar.gz |
| macOS | x86_64 / arm64 | .tar.gz |

## 校验

```bash
sha256sum -c SHA256SUMS
```

## 安装

```bash
# Debian/Ubuntu
sudo dpkg -i cpsl-*-linux-x86_64.deb

# Fedora/RHEL
sudo rpm -i cpsl-*x86_64.rpm

# 任意 Linux（免安装）
chmod +x cpsl-*-x86_64.AppImage && ./cpsl-*-x86_64.AppImage 程序.cpsls

# 便携
tar xzf cpsl-*-linux-x86_64.tar.gz
```

## 发布流程

推送 `v*` 标签即触发 GitHub Actions 自动发布：

```bash
git tag v0.1.0
git push origin v0.1.0
```

工作流定义见 `.github/workflows/release.yml`。
