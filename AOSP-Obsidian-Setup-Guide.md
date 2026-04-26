# AOSP Framework 源码学习 - Obsidian 笔记库搭建指南

> 目标：在 Linux 桌面环境搭建完整的 Obsidian + Git 笔记系统，用于 Android Framework 源码学习。
> 前提：AOSP 开发环境已就绪。

---

## 一、安装 Obsidian（AppImage）

```bash
# 创建应用目录
mkdir -p ~/apps

# 下载 Obsidian（如已下载可跳过）
cd ~/apps
wget https://github.com/obsidianmd/obsidian-releases/releases/download/v1.8.10/Obsidian-1.8.10.AppImage
chmod +x Obsidian-1.8.10.AppImage
mv Obsidian-1.8.10.AppImage Obsidian.AppImage

# 创建启动脚本（解决沙箱问题）
mkdir -p ~/bin
cat > ~/bin/obsidian << 'EOF'
#!/bin/bash
exec ~/apps/Obsidian.AppImage --no-sandbox ~/AOSP-Notes "$@"
EOF
chmod +x ~/bin/obsidian

# 加入 PATH
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## 二、创建笔记库目录结构

```bash
# 创建笔记库
mkdir -p ~/AOSP-Notes
cd ~/AOSP-Notes

# 创建完整目录结构
mkdir -p 00-Inbox          01-MOC          02-Systems/AMS          02-Systems/WMS          02-Systems/PMS          02-Systems/Input          02-Systems/Binder          02-Systems/Display          02-Systems/HAL          03-Classes          04-Flows          05-Versions/Android-13          05-Versions/Android-14          06-Snippets          99-Archive          Templates
```

---

## 三、Git 仓库初始化与配置

### 3.1 本地仓库

```bash
cd ~/AOSP-Notes
git init

# 创建 .gitignore
cat > .gitignore << 'EOF'
# Obsidian 工作区配置（跨设备可能不同）
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/plugins/obsidian-git/data.json

# OS 文件
.DS_Store
Thumbs.db
EOF

git add .
git commit -m "init: AOSP notes structure"
```

### 3.2 关联远程仓库（GitHub）

> 前提：已在 GitHub 创建空仓库 `aosp-notes`（不要勾选 README）

```bash
cd ~/AOSP-Notes
# 替换 yourname 为你的 GitHub 用户名
git remote add origin https://github.com/yourname/aosp-notes.git
git branch -M main
git push -u origin main
```

---

## 四、创建模板文件

### 4.1 类分析模板

文件路径：`~/AOSP-Notes/Templates/Class-Analysis.md`

```markdown
---
tags: [aosp]
system: 
android_version: 
source_path: 
created: {{date:YYYY-MM-DD}}
---

# {{title}}

## 基本信息
- **源码路径**: 
- **Android 版本**: 
- **继承关系**: 

## 核心成员
| 类型 | 名称 | 说明 |
|------|------|------|
| 方法 | | |

## 关联流程
- 

## 疑问 / TODO
- [ ] 
```

### 4.2 流程分析模板

文件路径：`~/AOSP-Notes/Templates/Flow-Analysis.md`

```markdown
---
tags: [flow]
system: 
android_version: 
created: {{date:YYYY-MM-DD}}
---

# {{title}}

## 触发条件
- 

## 时序图

## 涉及类
- 

## 关键日志
```log
```

## 版本差异
| 版本 | 变化 |
|------|------|
|      |      |
```

---

## 五、创建索引页（MOC）

文件路径：`~/AOSP-Notes/01-MOC/系统服务索引.md`

```markdown
# Android 系统服务索引

## 按子系统浏览
- [[02-Systems/AMS/ActivityManagerService|AMS]]
- [[02-Systems/WMS/WindowManagerService|WMS]]
- [[02-Systems/PMS/PackageManagerService|PMS]]
- [[02-Systems/Binder/Binder机制|Binder]]
- [[02-Systems/Input/输入系统|Input]]

## 最近更新
```dataview
TABLE file.mtime as "修改时间"
FROM "02-Systems" OR "03-Classes" OR "04-Flows"
SORT file.mtime DESC
LIMIT 10
```

## 待办
```dataview
TASK
FROM "02-Systems" OR "03-Classes" OR "04-Flows"
WHERE !completed
```
```

---

## 六、首次启动 Obsidian 配置步骤

1. **启动 Obsidian**
   ```bash
   obsidian
   ```

2. **打开本地仓库**
   - 选择 `~/AOSP-Notes`

3. **关闭安全模式**（设置 → 第三方插件 → 关闭安全模式）

4. **安装社区插件**（浏览 → 搜索安装）：
   - Templater
   - Dataview
   - Obsidian Git
   - Breadcrumbs
   - Excalidraw

5. **启用所有已安装插件**

6. **配置 Templater**
   - 设置 → Templater → 模板文件夹位置：`Templates`
   - 开启"触发器模板文件夹模板"
   - 文件夹模板配置：
     - `03-Classes` → `Templates/Class-Analysis.md`
     - `04-Flows` → `Templates/Flow-Analysis.md`

7. **配置 Obsidian Git**
   - 身份验证：填写 git 用户名和邮箱
   - 自动提交间隔：`10` 分钟
   - 自动推送：关闭（建议手动 push）
   - 提交信息模板：`vault backup: {{date}}`

8. **文件与链接设置**
   - 关闭"严格换行"
   - 新笔记默认存放路径：根目录

---

## 七、日常使用命令

```bash
# 启动 Obsidian
obsidian

# 查看笔记库 Git 状态
cd ~/AOSP-Notes && git status

# 手动提交（备用）
cd ~/AOSP-Notes
git add .
git commit -m "update: $(date +%Y-%m-%d)"

# 推送到远程备份
git push

# 打包备份（备用）
tar czvf ~/backups/aosp-notes-$(date +%Y%m%d).tar.gz ~/AOSP-Notes
```

---

## 八、目录结构说明

| 目录 | 用途 |
|------|------|
| `00-Inbox` | 临时想法，每日整理 |
| `01-MOC` | 索引地图（Table of Contents） |
| `02-Systems` | 按子系统分类（AMS/WMS/PMS/Binder/Input 等） |
| `03-Classes` | 具体类分析（自动套用类模板） |
| `04-Flows` | 流程分析（Activity启动、Touch分发等，自动套用流程模板） |
| `05-Versions` | 版本差异记录 |
| `06-Snippets` | 关键代码片段、Log |
| `99-Archive` | 已完成/废弃笔记 |
| `Templates` | Obsidian 模板文件 |

---

## 九、工作流建议

1. **读源码时**：在 `03-Classes/` 新建笔记，自动弹出模板，填入源码路径和版本
2. **分析流程时**：在 `04-Flows/` 新建笔记，画 Excalidraw 时序图
3. **临时想法**：扔进 `00-Inbox/Inbox.md`，晚上统一整理
4. **建立链接**：在笔记中用 `[[类名]]` 或 `[[流程名]]` 建立双向链接
5. **每日结束**：Obsidian Git 自动 commit，手动 `git push` 到 GitHub

---

## 十、常见问题

### Q: 启动报沙箱错误（SUID sandbox）
A: 已通过在启动脚本中加入 `--no-sandbox` 解决。

### Q: 桌面没有图标
A: 使用命令行 `obsidian` 启动即可，桌面图标非必需。如需图标，手动创建 `.desktop` 文件。

### Q: 模板没有自动弹出
A: 检查 Templater 的"文件夹模板"配置是否正确指向 `03-Classes` 和 `04-Flows`。
