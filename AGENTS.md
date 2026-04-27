# AOSP-Notes 项目指南

> 本文档面向 AI 编码助手。本项目不是一个传统软件工程仓库，而是一个基于 Obsidian 的 AOSP（Android Open Source Project）Framework 源码学习笔记库，使用 Git 进行版本控制。

---

## 项目概述

- **项目名称**：AOSP-Notes
- **项目类型**：Obsidian Markdown 知识库（Vault）
- **核心目标**：系统性地记录和分析 Android Framework 源码（当前聚焦 Android 15）
- **主要语言**：简体中文（所有笔记、注释、文档均使用中文）
- **远程仓库**：`git@github.com:hyylyyh/aosp-notes.git`

---

## 技术栈与工具链

| 组件 | 说明 |
|------|------|
| **Obsidian** | 桌面端 Markdown 知识管理工具（AppImage v1.8.10） |
| **Git** | 版本控制与备份 |
| **Markdown** | 笔记格式，统一使用 YAML Frontmatter |
| **Mermaid** | 流程图、时序图绘制（内嵌于 Markdown） |
| **Dataview** | Obsidian 社区插件，用于动态查询笔记元数据 |
| **Templater** | Obsidian 社区插件，用于自动套用模板 |
| **Obsidian Git** | Obsidian 社区插件，用于自动 commit |
| **Breadcrumbs** | Obsidian 社区插件，用于层级导航 |
| **Excalidraw** | Obsidian 社区插件，用于手绘风格图表 |

### 启动方式

```bash
# Obsidian 通过自定义脚本启动（带 --no-sandbox 以解决 Linux 沙箱问题）
obsidian
# 实际等价于：~/apps/Obsidian.AppImage --no-sandbox ~/AOSP-Notes
```

---

## 目录结构

笔记库采用**数字前缀 + 帕斯卡命名**的目录组织方式，所有有意义的笔记放在编号目录下：

```
AOSP-Notes/
├── 00-Inbox/              # 临时想法、待整理内容（每日统一归档）
├── 01-MOC/                # 索引地图（Map of Contents），如系统服务总览
├── 02-Systems/            # 按子系统分类的系统服务分析
│   ├── AMS/               # ActivityManagerService
│   ├── WMS/               # WindowManagerService
│   ├── PMS/               # PackageManagerService
│   ├── Binder/            # Binder IPC 机制
│   ├── Input/             # 输入系统
│   ├── Display/           # 显示系统
│   └── HAL/               # 硬件抽象层
├── 03-Classes/            # 具体类分析（自动套用 Class-Analysis 模板）
├── 04-Flows/              # 流程分析（自动套用 Flow-Analysis 模板）
├── 05-Versions/           # 版本差异记录（Android-13/14/15...）
├── 06-Snippets/           # 关键代码片段、Log 日志
├── 99-Archive/            # 已完成或废弃笔记
├── Templates/             # Obsidian 模板文件
└── .obsidian/             # Obsidian 配置与插件（部分被 Git 忽略）
```

---

## 笔记规范

### YAML Frontmatter

每篇笔记头部必须包含统一的 YAML Frontmatter：

```yaml
---
tags: [aosp, <子系统标签>, <类型标签>]
android_version: Android 15
source_path: ~/root_dir/<AOSP 源码路径>
created: YYYY-MM-DD
---
```

常用标签：
- 系统标签：`ams`, `wms`, `pms`, `binder`, `input`, `display`, `hal`
- 类型标签：`system`, `class`, `flow`, `version`, `daily`

### 双向链接

笔记之间通过 Obsidian 的 Wiki 链接语法建立关联：

```markdown
[[04-Flows/Activity启动流程|Activity 启动流程]]
[[03-Classes/ActivityRecord|ActivityRecord 类分析]]
```

### 模板体系

| 模板文件 | 用途 | 自动触发文件夹 |
|---------|------|--------------|
| `Templates/Class-Analysis.md` | 类分析笔记 | `03-Classes/` |
| `Templates/Flow-Analysis.md` | 流程分析笔记 | `04-Flows/` |
| `Templates/System-Overview.md` | 子系统概览 | 手动使用 |
| `Templates/Daily-Note.md` | 每日阅读记录 | 手动使用 |

模板使用 Templater 语法，如 `{{date:YYYY-MM-DD}}`、`{{title}}`。

### 内容风格

- **源码引用**：必须标注完整 AOSP 文件路径，使用 `~/root_dir/` 作为源码根目录占位符
- **表格**：大量使用 Markdown 表格梳理职责、字段、方法、版本差异
- **时序图**：流程分析笔记必须包含 Mermaid `sequenceDiagram`
- **代码块**：Java 源码使用 `java`，Log 日志使用 `log`
- **TODO**：使用 `- [ ] ` 任务列表记录疑问和待办

---

## 工作流

### 日常阅读工作流

1. **临时记录**：碎片想法写入 `00-Inbox/Inbox.md`
2. **类分析**：在 `03-Classes/` 新建笔记，Templater 自动弹出模板，填写源码路径和版本
3. **流程分析**：在 `04-Flows/` 新建笔记，绘制 Mermaid 时序图或 Excalidraw 图
4. **建立链接**：在笔记中用 `[[...]]` 建立双向链接，形成知识网络
5. **索引维护**：`01-MOC/系统服务索引.md` 通过 Dataview 动态聚合最新笔记和待办

### Git 工作流

```bash
# 查看状态
cd ~/AOSP-Notes && git status

# 手动提交（备用，通常由 Obsidian Git 自动完成）
git add .
git commit -m "update: $(date +%Y-%m-%d)"

# 推送到远程备份
git push
```

- **自动提交**：Obsidian Git 每 10 分钟自动 commit，消息模板为 `vault backup: {{date}}`
- **自动推送**：关闭，需手动 `git push` 到 GitHub
- **备份建议**：定期打包 `tar czvf ~/backups/aosp-notes-$(date +%Y%m%d).tar.gz ~/AOSP-Notes`

---

## 构建与测试

本项目**无构建过程**，也**无自动化测试**。验证方式：

1. **Obsidian 中打开**：确认笔记渲染正常、Dataview 查询无报错、Wiki 链接有效
2. **Git 状态检查**：确认无意外的大文件或敏感信息被提交
3. **Markdown 语法检查**：确保 Frontmatter 闭合、代码块标记正确、表格对齐

---

## 安全与隐私注意事项

- **AppImage 沙箱**：Obsidian 在 Linux 下通过 `--no-sandbox` 启动，这是已知权衡，用于解决 SUID sandbox 报错
- **Git 忽略**：`.gitignore` 已排除 Obsidian 工作区文件（`workspace.json`）和插件私有数据，防止跨设备配置冲突
- **无敏感数据**：本仓库仅包含公开技术笔记，不应包含 AOSP 源码本身、内部账号、密钥或个人隐私信息
- **远程仓库**：已关联 GitHub 私有/公开仓库，推送前请确认不包含敏感内容

---

## 常用参考

- **入口索引**：`01-MOC/系统服务索引.md`
- **搭建指南**：`AOSP-Obsidian-Setup-Guide.md`（含完整的 Obsidian 安装、插件配置、目录初始化步骤）
- **当前聚焦版本**：Android 15（AOSP 15）
- **源码根目录约定**：笔记中统一使用 `~/root_dir/` 指代本地 AOSP 源码目录
