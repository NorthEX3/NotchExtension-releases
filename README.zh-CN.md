<div align="center">

<img src="images/hero.zh-CN.webp" width="100%" alt="NotchTray：刘海展开成暂存架，里面有两张截图、一个 PDF 和两条指令。把刘海，变成暂存架。">

<h1>NotchTray</h1>

把 MacBook 的刘海变成临时暂存架的 macOS 应用。<br>
截图、文件、文字指令边看边收，最后按顺序一次粘贴给 Claude、ChatGPT 或 Cursor。

[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-2b2622?logo=apple&logoColor=white)](#安装)
[![Apple 芯片和 Intel](https://img.shields.io/badge/Apple%20silicon%20%7C%20Intel-universal-2b2622)](#安装)
[![免费](https://img.shields.io/badge/price-free-5883eb)](#安装)

**[免费下载](https://github.com/NorthEX3/NotchExtension-releases/releases?q=reseller&expanded=true)** · **[在 Gumroad 支持开发](https://zhanghengyi.gumroad.com/l/notchtray)** · **[English](README.md)** · **简体中文**

</div>

## 为什么做这个

让 Agent 改一个页面上的两处地方，通常要来回切很多次窗口。

| 以前 | 现在 |
|---|---|
| 1. 截图<br>2. 切到 Agent，粘贴、说明<br>3. 切回页面，再截一张<br>4. 切到 Agent，粘贴、说明 | 1. 截图 <kbd>⌃⌥S</kbd>，写指令 <kbd>⌃⌥N</kbd><br>2. 再截一张 <kbd>⌃⌥S</kbd>，写指令 <kbd>⌃⌥N</kbd><br>3. 切到 Agent，只切这一次<br>4. 按顺序全部粘贴 <kbd>⌃⌥P</kbd> |

## 功能

### 刘海里的暂存架

<p><img src="images/shelf.gif" width="900" alt="鼠标移到刘海上，暂存架展开，里面有截图、PDF 和两条指令，移开后收起。"></p>

- **什么都能放进去**：文件、图片、文字直接拖到刘海上，也可以截图，或收入剪贴板
- **不离开页面就能写指令**：每一项都有编号，指令和截图对得上
- **一次全部拿走**：按顺序逐条粘贴，整批拖到别的应用，或复制成文字和文件路径，交给 Claude Code 这类命令行 Agent
- **内容不会丢**：可以固定展开，重启后内容还在

### 剪贴板历史

<p><img src="images/clipboard.gif" width="900" alt="剪贴板历史列表，单击一行重新复制，行尾显示打钩。"></p>

- 保留最近复制的 20 条文字、图片和文件
- 单击重新复制，也可以直接拖出；向右滑可以删除或加入暂存架
- 密码管理器标记为隐藏的内容不会记录

### 正在播放和歌词

<p><img src="images/now-playing.gif" width="900" alt="收起的刘海两侧显示封面和波形，切歌时弹出歌名和歌手。"></p>

<p><img src="images/player.webp" width="900" alt="展开后的播放器，有封面、进度条和播放控制。"></p>

- Spotify 或「音乐」播放时，刘海两侧显示封面和跳动的波形
- 展开后是完整的播放器：拖动进度、切歌、播放和暂停
- 全屏时，刘海两侧显示同步歌词，正在唱的那句会亮起

### 还有

- **专注模式**：勿扰、睡眠、工作等模式开关时，刘海会弹开提示
- **没有刘海也能用**：在其他 Mac 和外接显示器上，它是屏幕顶部的一条细线
- **三种界面语言**：简体中文、日本語、English

## 快捷键

| 快捷键 | 作用 |
|---|---|
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>Space</kbd> | 展开 / 收起 |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>S</kbd> | 截图到暂存架 |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>N</kbd> | 写一条指令 |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>V</kbd> | 收入剪贴板 |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>P</kbd> | 全部粘贴到前台应用 |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>C</kbd> | 全部复制为文字和文件路径 |

## 安装

需要 macOS 14 或更高版本，Apple 芯片和 Intel 的 Mac 都能用。

1. 打开[免费版下载页](https://github.com/NorthEX3/NotchExtension-releases/releases?q=reseller&expanded=true)，下载最上面那个版本的 `.dmg`。标题带 `reseller` 的就是免费版：功能完整，不需要兑换码，会自动更新
2. 把 NotchTray 拖进「应用程序」文件夹，然后打开
3. 如果 macOS 提示无法验证开发者，到「系统设置 › 隐私与安全性」点「仍要打开」，只需要一次

如果它对你有帮助，可以在 [Gumroad](https://zhanghengyi.gumroad.com/l/notchtray) 付费支持。App 是同一个，用兑换码激活；标题不带 `reseller` 的版本就是它。

## 权限

| 权限 | 用途 |
|---|---|
| 屏幕录制 | 截图 |
| 辅助功能（可选） | 逐条粘贴。不授权时，「全部粘贴」会改为全部复制，由你按 <kbd>⌘V</kbd> 粘贴。macOS 27 里叫「设备控制和数据访问」 |
| 自动化（可选） | 显示 Spotify 和「音乐」的封面，控制播放 |

## 隐私

暂存架和剪贴板历史只保存在你的 Mac 上，位置是 `~/Library/Application Support/NotchExtension/`。没有账号，也没有云同步。只有这些情况会联网：

- **歌词**：需要显示全屏歌词时，把歌名、歌手、专辑和时长发给 [LRCLIB](https://lrclib.net)；查不到时，再把歌名和歌手发给苹果的 iTunes 搜索。可以在菜单栏里关闭
- **Spotify 封面**：从 Spotify 给出的链接下载
- **更新**：启动时和每天各检查一次
- **兑换码**：Gumroad 版会向 Gumroad 验证兑换码

## 反馈

遇到问题或有建议，欢迎[提 Issue](https://github.com/NorthEX3/NotchExtension-releases/issues)。这个仓库只放安装包和更新信息，源代码不公开。

## 致谢

- [capcap](https://github.com/realskyrin/capcap)（MIT）：刘海面板的位置计算
- [top-notch](https://github.com/techuila/top-notch)（MIT）：播放器控制、波形、接近检测和动画参数
- [Sparkle](https://github.com/sparkle-project/Sparkle)：自动更新
- [LRCLIB](https://lrclib.net)：同步歌词
- 界面风格参考 Smartisan OS，与锤子科技没有关联
