# 📝 抽纸便笺 (Tissue Note)

一个简洁优雅的桌面便签应用，支持独立窗口、拖拽排序、提醒功能和云同步。  
A simple and elegant desktop note application which supports individual windows, drag to sort, remind function and sync.

![Version](https://img.shields.io/badge/version-0.1.3-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)

## ✨ 功能特性 / Features

### 核心功能 / Core Functions
- **便签管理 / Note Management**: 创建、编辑、删除便签，支持富文本格式（粗体、斜体、下划线）  
  Create, edit, and delete notes. Support rich text (bold, italic and underline)
- **独立窗口 / Individual Windows**: 每个便签可在独立浮窗中编辑，支持置顶功能  
  Each note can be edited in an individual floating window, supports always-on-top
- **拖拽排序 / Drag to Sort**: 通过拖拽调整便签顺序，瀑布流布局自动适配  
  Adjust note order by dragging, waterfall layout adapts automatically
- **颜色主题 / Color Themes**: 6 种精美配色（黄色、粉色、蓝色、绿色、橙色、紫色）  
  6 elegant color themes (yellow, pink, blue, green, orange, purple)
- **自动保存 / Auto Save**: 内容修改后自动保存，无需手动操作  
  Automatically saves after changes, no manual operation needed
- **创建时间 / Creation Time**: 鼠标悬停显示便签创建时间  
  Hover to show note creation time

### 提醒功能 / Reminders
- **定时提醒 / Timed Reminders**: 为便签设置提醒时间  
  Set reminder time for notes
- **重复提醒 / Repeating Reminders**: 支持每天/每周/每月重复  
  Supports daily/weekly/monthly repetition
- **提醒图标 / Reminder Icon**: 设置提醒后显示闹钟图标  
  Shows clock icon when reminder is set

### 云同步（可选）/ Cloud Sync (Optional)
- **文件同步 / File Sync**: 通过本地同步文件夹实现跨设备同步  
  Cross-device sync via local sync folder
- **兼容主流云盘 / Compatible with Major Cloud Drives**: 支持 OneDrive、Dropbox、Google Drive  
  Supports OneDrive, Dropbox, Google Drive
- **自动监听 / Auto Monitoring**: 实时监听文件变化，自动同步最新数据  
  Monitors file changes in real-time, automatically syncs latest data
- **冲突处理 / Conflict Resolution**: 智能处理多设备同时编辑的情况  
  Intelligently handles simultaneous edits from multiple devices

### 应用设置 / App Settings
- **托盘最小化 / Tray Minimization**: 关闭时最小化到系统托盘  
  Minimizes to system tray when closed
- **开机自启 / Startup Launch**: 支持开机自动启动和静默启动  
  Supports automatic launch on startup with silent mode
- **任务栏隐藏 / Taskbar Hiding**: 便签窗口可选择不在任务栏显示  
  Note windows can be hidden from taskbar
- **窗口位置记忆 / Window Position Memory**: 自动恢复上次打开的便签窗口位置  
  Automatically restores last opened note window positions
- **字体自定义 / Font Customization**: 多种字体选择（微软雅黑、思源黑体等）  
  Multiple font choices (Microsoft YaHei, Source Han Sans, etc.)
- **字体大小 / Font Size**: 12-32px 可调节  
  Adjustable from 12-32px

### 界面优化 / UI Enhancements
- **自定义滚动条 / Custom Scrollbar**: 优雅的自定义滚动条设计，支持拖拽和自动隐藏  
  Elegant custom scrollbar design, supports drag and auto-hide
- **流畅动画 / Smooth Animations**: FLIP 动画技术，拖拽和布局变化更流畅  
  FLIP animation technology, smoother dragging and layout changes
- **响应式布局 / Responsive Layout**: 窗口大小改变时自动调整列数  
  Automatically adjusts column count when window size changes

### 瀑布流布局 / Masonry Layout
**主界面采用瀑布流设计**：便签会根据长短自动排列，最大限度利用屏幕空间，避免了传统网格的死板。  
**Main interface uses masonry layout**: Notes automatically arrange based on length, maximizing screen space and avoiding the rigidity of traditional grids.

### 拖拽排序体验 / Drag & Sort Experience
**不仅是拖拽，更是享受**：  
**Not just dragging, but an experience**:

- **平滑交换 / Smooth Swapping**: 实现了自定义的拖拽排序算法，支持 FLIP 动画技术，便签交换位置时会有丝滑的过渡动画，而非生硬跳变。  
  Custom drag sorting algorithm with FLIP animation technology, providing smooth transition animations when swapping note positions instead of abrupt jumps.

- **拖拽占位 / Drag Placeholder**: 拖动时，原位置会显示虚线占位符，且其他便签会自动让位，交互反馈清晰直观。  
  When dragging, the original position shows a dotted placeholder, and other notes automatically move aside, providing clear and intuitive interaction feedback.

### 多源自动更新 / Multi-source Auto Update
**专门针对国内网络环境优化**：实现了 GitHub + Gitee (码云) 的双源检测机制。如果 GitHub 访问缓慢，会自动切换到 Gitee 检查更新，确保国内用户也能第一时间获取新版本。  
**Optimized for domestic network environment**: Implements dual-source detection mechanism for GitHub + Gitee. If GitHub access is slow, it automatically switches to Gitee for update checks, ensuring domestic users can also get new versions promptly.

### 强力提醒系统 / Powerful Reminder System
**支持设置单次或重复提醒**：支持每天、每周、工作日重复，提醒触发时不仅会弹窗，还会尝试置顶并闪烁窗口，确保你不会错过重要事项。  
**Supports single or repeating reminders**: Supports daily, weekly, and weekday repetition. When triggered, reminders not only pop up but also try to bring the window to front and flash, ensuring you don't miss important tasks.

### 托盘常驻 / System Tray
**支持最小化到系统托盘**：点击托盘图标可快速呼出/隐藏主界面。  
**Supports minimizing to system tray**: Click the tray icon to quickly show/hide the main interface.

### 无感启动 / Silent Startup
**支持开机自启并以"静默模式"运行**：启动时不弹出主窗口，只在后台准备好，随用随取。  
**Supports startup launch with "silent mode"**: Starts without popping up the main window, only prepares in background, ready for instant use.

### 国际化 / Internationalization
**底层架构已完整支持多语言切换**：基于 `i18n.js` 实现，目前已涵盖中英文界面。  
**Complete multi-language switching support in underlying architecture**: Implemented based on `i18n.js`, currently covering Chinese and English interfaces.

## 📦 安装使用 / Installation

### 方法 1: 下载安装包（推荐）/ Method 1: Download Installer (Recommended)

1. 前往 [Releases](https://github.com/Semper-Exploro/TissueNote/releases) 页面  
   Go to [Releases](https://github.com/Semper-Exploro/TissueNote/releases) page
2. 下载最新版本的 `抽纸便笺-Setup-exe`  
   Download the latest version of `TissueNote-Setup.exe`
3. 运行安装程序，按提示完成安装  
   Run the installer and follow the prompts
4. 或下载便携版 `抽纸便笺-portable.exe` 直接运行  
   Or download portable version `TissueNote-portable.exe` and run directly

## 📖 使用指南 / User Guide

### 主窗口操作 / Main Window Operations

1. **创建便签 / Create Note**: 在输入框输入内容，按 `Enter` 或点击"添加便签"  
   Type content in the input box, press `Enter` or click "Add Note"
2. **打开便签 / Open Note**: 单击便签卡片，在独立窗口中编辑  
   Click on a note card to edit in an individual window
3. **删除便签 / Delete Note**: 鼠标悬停在便签上，点击右上角的 `×` 按钮  
   Hover over a note and click the `×` button on the top right
4. **右键菜单 / Right-click Menu**: 
   - 更改颜色 / Change Color: 选择 6 种配色之一  
     Choose one of 6 color themes
   - 设置提醒 / Set Reminder: 设置提醒时间和重复规则  
     Set reminder time and repetition rules
   - 删除便签 / Delete Note
5. **拖拽排序 / Drag to Sort**: 按住便签拖动，释放后自动保存新顺序  
   Hold and drag notes, new order is saved automatically after release

### 独立便签窗口 / Individual Note Window

1. **编辑内容 / Edit Content**: 直接点击内容区域编辑，支持多行文本  
   Click content area directly to edit, supports multi-line text
2. **富文本格式 / Rich Text Formatting**: 鼠标悬停底部显示工具栏  
   Hover at the bottom to show toolbar
   - **B**: 粗体 / Bold
   - **I**: 斜体 / Italic
   - **U**: 下划线 / Underline
3. **置顶窗口 / Always-on-top Window**: 点击左上角图钉图标，窗口保持在最前  
   Click the pin icon on top left to keep window always on top
4. **自动保存 / Auto Save**: 修改后 500ms 自动保存  
   Automatically saves 500ms after modifications
5. **关闭窗口 / Close Window**: 点击右上角 `×`（不会删除便签）  
   Click `×` on top right (does not delete the note)

### 设置云同步 / Setting Up Cloud Sync

1. 打开设置窗口（点击主窗口左上角齿轮图标）  
   Open settings window (click gear icon on top left of main window)
2. 勾选"启用同步"  
   Check "Enable Sync"
3. 选择云盘的同步文件夹（如 `C:\Users\用户名\OneDrive\TissueNote`）  
   Select sync folder in your cloud drive (e.g., `C:\Users\Username\OneDrive\TissueNote`)
4. 确认后，便签数据会自动保存到该文件夹  
   After confirmation, note data will automatically save to that folder
5. 在其他设备上安装应用，选择同一文件夹即可同步  
   Install app on other devices and select the same folder to sync

**支持的云盘 / Supported Cloud Drives**:
- OneDrive
- Dropbox
- Google Drive
- 坚果云 / Nutstore
- 任何支持文件同步的云存储服务  
  Any cloud storage service that supports file sync

### 快捷键 / Keyboard Shortcuts

| 快捷键 / Shortcut | 功能 / Function |
|-------------------|-----------------|
| `Enter` | 添加便签（输入框聚焦时） / Add note (when input is focused) |
| `Ctrl+W` / `Esc` | 关闭当前窗口 / Close current window |
| `Ctrl+B` | 粗体（便签窗口） / Bold (note window) |
| `Ctrl+I` | 斜体（便签窗口） / Italic (note window) |
| `Ctrl+U` | 下划线（便签窗口） / Underline (note window) |

## 💾 数据存储 / Data Storage

### 本地存储 / Local Storage
- **位置 / Location**: 应用数据目录  
  App data directory
  - Windows: `C:\Users\[用户名]\AppData\Roaming\tissue-note`
- **格式 / Format**: localStorage (JSON)

### 云同步存储 / Cloud Sync Storage
- **文件名 / File Name**: `notes.json`
- **位置 / Location**: 用户选择的同步文件夹  
  User-selected sync folder
- **格式 / Format**: JSON 文本文件 / JSON text file
- **备份 / Backup**: 建议定期备份同步文件夹  
  Regular backup of sync folder is recommended

## 🛠️ 技术栈 / Tech Stack

- **框架 / Framework**: Electron 32.x
- **语言 / Language**: JavaScript (ES6+)
- **UI**: HTML5 + CSS3
- **存储 / Storage**: localStorage + File System
- **打包 / Build**: electron-builder
- **更新 / Updates**: electron-updater

## 📝 开发计划 / Development Roadmap

- [ ] 支持 Markdown 语法 / Markdown syntax support
- [ ] 便签分类和标签 / Note categorization and tagging
- [ ] 全文搜索功能 / Full-text search
- [ ] 导出为 PDF/图片 / Export to PDF/Image
- [ ] 多语言支持 / Multi-language support
- [ ] macOS 和 Linux 版本 / macOS and Linux versions

## 📄 许可证 / License

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件  
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

## 👨‍💻 作者 / Author

**Exploro (Yicheng Chen)**

- GitHub: [@Semper-Exploro](https://github.com/Semper-Exploro)
- 项目地址 / Project URL: [TissueNote](https://github.com/Semper-Exploro/TissueNote)

**如果觉得这个项目有帮助，请给个 ⭐ Star 支持一下！**  
**If you find this project helpful, please give it a ⭐ Star!**
