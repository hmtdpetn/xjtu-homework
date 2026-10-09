# XJTU 作业助手

这个仓库包含一个通用的中文 AI Skill：`xjtu-homework`。

它适用于各门课程的作业：先按章节读取教材 PDF 和课堂 PPT，再对习题截图做 OCR 并让用户确认原题，最后逐题给出“学生版解答”和单独的“关键点与解题思路”讲解。

## 核心流程

- **章节学习**：读取指定课程、指定章节的教材和 PPT，报告知识点和缺失资料，不主动解题。
- **习题 OCR**：逐题完整转写原题；含图的题另写“图形文字描述”（元件、连接关系、箭头、标注、符号画法），看不清的标注“待核对”，用户确认前不解题。
- **习题解答**：每题先写作业本风格的学生版解答，再单独讲解考点、思路和易错点。
- **参考答案核对**：独立检查 PPT 参考答案，发现错误或条件缺失时明确指出。
- **绘图题**：按原题、教材、PPT 的画法写 SVG，渲染成 PNG 直接嵌入答案，并附 SVG 源码；有看图能力时对照教材样式反复校对微调，不加自创样式；最后给出手抄到作业本时的布局建议。

## 仓库结构

```text
README.md
xjtu-homework/
  SKILL.md
  agents/
    openai.yaml
```

`xjtu-homework/` 是真正的 Skill 目录。`SKILL.md` 使用通用的 Agent Skills 格式，Claude、ChatGPT / Codex 等支持 Skills 的工具都可以直接读取；`agents/openai.yaml` 只给 Codex 提供界面显示名，其他工具会忽略。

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

## 注意

这个 Skill 本身不包含教材、PPT 或题目，使用时需要把对应课程的资料放在当前工作目录或直接发给 AI。遇到教材、PPT 与老师要求不一致时，以老师明确要求为准。
