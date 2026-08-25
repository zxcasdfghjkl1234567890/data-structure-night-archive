# 数据结构禁忌档案馆

面向零基础 408 考研学习者的数据结构规则怪谈互动游戏。项目使用真实情境、动态图解、分角色朗读、即时答题和进度奖励，帮助对抽象概念有畏惧感的学习者建立直觉。

[![License: MIT](https://img.shields.io/badge/License-MIT-d8af62.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/在线体验-GitHub%20Pages-ce3443.svg)](https://zxcasdfghjkl1234567890.github.io/data-structure-night-archive/)

## 在线体验

[直接体验数据结构禁忌档案馆](https://zxcasdfghjkl1234567890.github.io/data-structure-night-archive/)

## 功能

- 按 408 数据结构顺序组织七讲内容
- 每讲包含八帧情境化学习流程
- 白话讲解、看图找知识点、准确定义三步讲解
- 浏览器中文语音朗读、倍速和自定义配音
- 情境音效、背景音乐和画面焦点动画
- 每帧答题、错误反馈、理智值与违规记录
- 七讲进度奖励和本地学习记录
- 无后端依赖，不收集或上传用户数据

## 项目结构

```text
.
|-- index.html              # 完整游戏源码、样式、内容和交互逻辑
|-- images/                 # 网站直接加载的轻量版章节和分镜图片
|-- assets/                 # 原始高清视觉资源
|-- .github/workflows/      # GitHub Pages 自动发布配置
|-- CONTRIBUTING.md         # 参与贡献说明
|-- SECURITY.md             # 安全问题反馈说明
`-- LICENSE                 # MIT 开源协议
```

## 本地运行

直接双击 `index.html` 可以查看大部分功能。为了避免浏览器对本地文件的限制，推荐启动一个本地静态服务器：

```bash
python -m http.server 8080
```

然后打开：

```text
http://127.0.0.1:8080/
```

也可以使用任意静态服务器，例如 VS Code Live Server。

## 发布到 GitHub Pages

1. 在 GitHub 创建一个公开仓库，仓库名建议使用 `data-structure-night-archive`。
2. 将本目录中的所有文件提交并推送到仓库的 `main` 分支。
3. 打开仓库的 `Settings` -> `Pages`。
4. 在 `Build and deployment` 中选择 `GitHub Actions`。
5. 等待仓库顶部 `Actions` 页面中的 `Deploy static site to GitHub Pages` 运行成功。
6. 在 `Settings` -> `Pages` 查看最终公开网址。

首次发布通常需要几分钟。后续每次推送到 `main`，网站都会自动更新。

## 浏览器与语音说明

朗读功能使用浏览器的 Web Speech API。实际音色由操作系统和浏览器提供，因此不同设备的声音可能不同。部分浏览器要求用户先点击页面，才允许播放语音和音效。

自定义配音只保存在当前浏览器会话中，不会上传到服务器。学习进度使用 `localStorage` 保存在当前设备中，清理浏览器数据后会重置。

## 内容范围

当前版本覆盖：基本概念、线性表、栈/队列/数组、树与二叉树、图、查找与字符串、排序。

欢迎通过 Issue 提交知识错误、叙事改进、无障碍问题和新题建议。

## 开源协议

除另有标注外，本仓库的代码、文本和项目内视觉资源使用 [MIT License](LICENSE)。

本项目为公开开源项目。任何人都可以在保留许可证和版权声明的前提下使用、修改、分发或二次开发。
