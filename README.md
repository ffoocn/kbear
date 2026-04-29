# Kbear 课本小助手

<p align="center">
  <img src="./assets/kbear-icon.png" width="128" alt="Kbear icon" />
</p>

Kbear 是一个桌面端资源辅助工具，用于浏览国家中小学智慧教育平台上的教材与课程教学资源，并把平台实际提供的可下载文件整理到本地。

> 本仓库只用于发布 Kbear 安装包，不包含源代码。

## 下载

请到 [Releases](https://github.com/ffoocn/kbear/releases) 下载最新版。当前最新版本为 `v0.1.1`。

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| macOS Apple Silicon | `Kbear_0.1.1_aarch64.dmg` | 适用于 M 系列芯片 Mac |
| Windows x64 | `Kbear_0.1.1_x64-setup.exe` | 适用于 64 位 Windows |

## 功能

- 浏览教材与课程教学资源
- 下载平台提供的 PDF、课件、教学设计、学习任务单、课后练习等资源
- 支持 M3U8 视频下载与本地合并
- 支持登录智慧教育平台账号后访问受限资源
- 按课程包与资源分类整理下载文件

## 截图

### 教材目录

![教材目录](./assets/screenshots/home.png)

### 课程教学资源

![课程教学资源](./assets/screenshots/detail.png)

## 说明

- Kbear 不是国家中小学智慧教育平台官方应用。
- Kbear 不提供、出售或重新分发教材内容，只做资源索引、下载和本地整理辅助。
- 资源版权归原平台、出版社和内容提供方所有。
- 请仅将下载内容用于个人学习、家庭教育或备课场景。

## 常见问题

### 为什么 Windows 只有 setup.exe？

`setup.exe` 是更适合普通用户的 Windows 安装包。构建系统也可能生成 MSI，但公开下载页默认只保留 `setup.exe`，避免用户混淆。

### 为什么 macOS 只有 aarch64？

当前公开版本优先提供 Apple Silicon 版本，适用于 M 系列芯片 Mac。Intel Mac 版本会在后续补充。
