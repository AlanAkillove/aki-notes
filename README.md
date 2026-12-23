# aki-notes

长期维护的个人知识库。用理论推导理解问题，用独立实现和实验检验判断，通过复盘安排持续学习。正文保存在本地 Markdown 文件中，Git 记录版本。

## 快速开始

Windows 下在 Obsidian 的仓库选择器中选择「打开本地仓库文件夹」，选中包含本文件的 aki-notes 根目录。打开 [Home](Home.md)，选一个问题并写下验证标准。

新建空笔记并命名，从命令面板执行 Templates 的插入模板命令，或复制模板正文并替换 `{{title}}`。按需删节。在 Codex 中打开同一根目录，从首页选提示词，填写变量后发送。可指定 TEACH、PRACTICE 或 ENGINEER，详见 [协作指南](AGENTS.md)。

另一台电脑安装 Git 并配置有私库访问权的 GitHub 身份后，在目标父目录执行以下命令，再按上述方式打开。Git 不跟踪空目录，Obsidian 设置也需逐机配置。

```powershell
git clone https://github.com/AlanAkillove/aki-notes.git
Set-Location aki-notes
New-Item -ItemType Directory -Force 98-Assets
```

## 目录

- 00-Inbox 临时问题与材料，01-Maps 学习路线与依赖。
- 90-Reviews 每周复盘与能力证据，95-Templates 笔记模板，96-Prompts 可复制的学习指令。
- 97-Labs [小型代码实践](97-Labs/README.md)，98-Assets 插图与轻量附件。

以下目录只在有真实内容时创建。

- 02-Mathematics 数学理论与推导，03-Computer-Science 算法与计算机基础，04-Engineering 工程实践。
- 05-Machine-Learning 机器学习与训练，06-LLM 语言模型原理，07-AI-Applications 检索与智能体应用，08-AI-Infrastructure 训练与推理基础设施。
- 09-English 英语读写，10-Research 研究方法与论文，11-Projects 项目设计与复盘，12-Career 职业与面试准备，99-Archive 停用资料。

## 笔记与 Obsidian

标题用中文，保留英文技术术语。用标准 Markdown 相对链接串联笔记。公式用 LaTeX，如 $x^2$，独立公式用双美元符号。复杂流程用 Mermaid，精确插图用 SVG。较长代码链接到 Labs 源文件。重要论断引用原始文献的章节或官方文档的对应版本。

在设置 → 文件与链接中，新链接格式选相对当前文件的路径，关闭 Wikilinks，开启自动更新内部链接。附件默认位置选指定文件夹，填 `98-Assets`。

在核心插件中开启 Backlinks、Outgoing Links、Outline、Templates、File Recovery。在 Templates 设置中指定 `95-Templates`。保持社区插件关闭。

## 日常同步

以下 PowerShell 命令在仓库根目录执行，假设已配置提交身份、main 跟踪 origin/main 且有远程权限。逐行执行，遇错先停。学习前若有修改，先检查差异和新文件，保存编辑器内容并提交要保留的工作，工作区干净后再拉取。

```powershell
git status
git pull --ff-only
```

学习后先检查新增文件和差异，确认没有私密内容或无关文件再全部暂存。提交前核对清单，按实际变化修改消息。

```powershell
git status
git diff
git add --all
git diff --cached --stat
git diff --cached
git commit -m "notes: describe changes"
git push
```

提交前缀可选 notes 笔记、lab 实践、review 复盘、docs 文档、fix 修正、chore 维护。

## 多设备与冲突

先保存各端修改并在各自设备提交。忘记推送时回原机检查并推送，另一台再同步。两台都改了同一篇时先让一端推送，另一端检查双方历史。

```powershell
git fetch origin
git log --oneline --left-right HEAD...origin/main
git diff HEAD origin/main
```

仅远程领先时运行 `git merge --ff-only origin/main`，仅本地领先时推送。历史分叉时在干净工作区运行 `git merge origin/main`。有冲突就用 VS Code Merge Editor 逐段保留双方需要的内容，核对后用 `git add -- "Home.md"` 暂存实际解决的文件，全部解决后执行 `git merge --continue`，复查再推送。不要强推或硬重置。

若 Codex 同时修改正在编辑的笔记，先暂停写入，把未保存的编辑器内容另存到库外。比较副本、磁盘文件与 Git 差异，手动合并后再保存。

## 备份与恢复

以首页为例。先备份未提交内容，查历史并预览，确认后只恢复这一篇。将示例提交号换成实际值。

```powershell
git log --follow -- Home.md
$rev = 'abc1234'
git show "${rev}:Home.md"
git restore --source=$rev -- Home.md
git diff -- Home.md
```

将下面的示例路径换成独立存储设备上已有目录中的新文件名。恢复时使用尚不存在的新目录。恢复副本的 origin 指向 bundle，同步前需重新关联 GitHub。

```powershell
$backup = 'E:\Backups\aki-notes-2026-W52.bundle'
git bundle create $backup --all
git bundle verify $backup
git clone $backup ..\aki-notes-restored
```

Git 无法恢复从未提交的文件。未提交的改动和本机配置需另行备份。
