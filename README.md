# XJTU 作业助手

这个仓库包含一个通用的中文 AI Skill：`xjtu-homework`。

它适用于各门课程的作业：先按章节读取教材 PDF 和课堂 PPT，再对习题截图做详细 OCR 并让用户确认原题，最后逐题给出“学生版解答”和单独的“关键点与解题思路”讲解。绘图题同时提供实际图片、图意解释和每张图的手抄步骤。

## 核心流程

- **章节学习**：读取指定课程、指定章节的教材和 PPT，报告知识点和缺失资料，不主动解题。
- **习题 OCR**：逐题完整转写原题；含图的题另写“图形文字描述”（元件、连接关系、箭头、标注、符号画法），看不清的标注“待核对”，用户确认前不解题。
- **习题解答**：每题先写作业本风格的学生版解答，再单独讲解考点、思路和易错点。
- **参考答案核对**：独立检查 PPT 参考答案，发现错误或条件缺失时明确指出。
- **绘图题**：按原题、教材、PPT 的画法写 SVG，渲染成 PNG 直接嵌入答案，并在每题末尾附 SVG 源码；有看图能力时对照资料校对符号、字体、连接和布局。
- **逐图解释与手抄指导**：每张图分别说明从哪里起笔、怎么连线、哪些符号写在哪里、每个箭头的含义与方向、哪些辅助标注必须保留、哪些可省略，以及画完如何检查。实际图片与指导同时交付。
- **按学科处理**：分别处理电路、模电、绕组、磁路、波形、相量、受力图、方块图及根轨迹；不把根轨迹的极零点、渐近线和增益箭头套到其他课程。
- **仅问如何抄图**：直接解释指定图并给出手抄步骤，不重新做整题；明确要求重画时，仍交付修正后的 SVG 与 PNG。

## 仓库结构

```text
README.md
xjtu-homework/
  SKILL.md
  agents/
    openai.yaml
  assets/
    icon.svg
  references/
    hand-copy-drawing-standard.md
    diagram-domain-guides.md
    diagram-output-examples.md
    root-locus-standard.md
    root-locus-cases.md
```

`xjtu-homework/` 是真正的 Skill 目录。`SKILL.md` 是入口；`references/` 中的详细规范与案例按任务需要读取。参考文档里的示例参数不作为当前题目的条件。`agents/openai.yaml` 提供界面名称、图标与调用元数据；不使用该文件的工具仍可读取 Skill 正文和参考文档。

## 安装

### Claude Code

把 `xjtu-homework/` 文件夹复制到个人 Skills 目录，然后重启 Claude Code：

```text
Windows:       %USERPROFILE%\.claude\skills\xjtu-homework
macOS / Linux: ~/.claude/skills/xjtu-homework
```

只想在某个项目里用时，复制到该项目的 `.claude/skills/xjtu-homework`。

### Claude 网页版 / 桌面版

把 `xjtu-homework/` 文件夹压缩成 zip，在 Skills 管理界面上传。

Windows 上请用 `tar` 打包，不要用 `Compress-Archive`（Windows PowerShell 5.1 自带版本会生成反斜杠路径，可能无法识别）：

```powershell
tar -a -c -f xjtu-homework.zip xjtu-homework
```

### Codex

把 `xjtu-homework/` 文件夹复制到 Codex 的个人 Skills 目录，然后重启 Codex：

```text
Windows:       %USERPROFILE%\.codex\skills\xjtu-homework
macOS / Linux: ~/.codex/skills/xjtu-homework
```

### 不支持 Skills 的 AI

删掉 `SKILL.md` 开头两个 `---` 之间的部分，把剩下的正文粘贴到该 AI 的自定义指令、系统提示词或项目说明里。规则同样生效，只是不会自动触发。

绘图任务还需要让 AI 能访问 `references/` 中对应的规范与案例；仅粘贴主文件不会自动附带这些内容。

## 使用示例

```text
请学习电机学第二章。
```

```text
请OCR电机学第二章习题。
```

```text
题目确认无误。请解答电机学第二章习题。
```

```text
检查我的答案。
```

```text
只给学生版。
```

```text
重画第3题的图，求和点按教材画成圆圈内打叉，正负号标在箭头旁。
```

```text
每张图都解释一下：从哪里开始画、哪些线相连、符号写在哪里、箭头朝哪、哪些可以省略。
```

```text
我只想知道这张图怎么抄到作业本上，不用重新解题。
```

## 注意

这个 Skill 本身不包含教材、PPT 或题目，使用时需要把对应课程的资料放在当前工作目录或直接发给 AI。遇到教材、PPT 与老师要求不一致时，以老师明确要求为准。

实际出图需要当前环境具备 SVG 渲染和图片显示能力；若确实不可用，应明确说明限制，提供 SVG 源码和具体手绘方案。详细 OCR、计算检查和视觉校对用于降低错误，无法保证所有题目绝对无误；影响解题的疑点仍须核对。
