# AutoResume

AutoResume 是一个面向简历定制的 Agent 工作区。它把“可信的基础简历素材”作为事实来源，根据目标岗位 JD 自动生成更匹配岗位的 Markdown 简历，并在需要时同步映射到 LaTeX 模板生成 PDF。



## 项目能做什么

- 用 `baseline.md` 保存候选人的基础事实材料。
- 用 `resume-skill/resume-role-tailor/` 定义一套可复用的简历改写 Agent 工作流。
- 根据 JD 提取岗位关键词，调整简历摘要、项目顺序、经历表述和技能关键词。
- 优先生成 Markdown，便于人工审阅和二次修改。
- 在需要 PDF 时，把确认后的 Markdown 内容同步到 `template/main.tex`。
- 使用 XeLaTeX 编译生成一页式中文简历 PDF。
- 通过 `.gitignore` 隔离生成文件、本地私有材料和 LaTeX 中间产物。

## 目录结构

```text
autoresume/
├── README.md
├── .gitignore
├── baseline.md
├── resume-skill/
│   └── resume-role-tailor/
│       ├── SKILL.md
│       ├── agents/
│       │   └── openai.yaml
│       └── references/
│           ├── input-template.md
│           ├── rewrite-rules.md
│           └── source-files.md
└── template/
    ├── main.tex
    ├── settings.tex
    ├── readme.txt
    ├── fonts/
    │   ├── SweiSpring.ttf
    │   └── SweiSpring Bold.ttf
    └── images/
        ├── avatar.png
        ├── footer.png
        ├── header.png
        ├── whu_logo_1.png
        └── whu_logo_big.png
```

## 核心文件说明

### `baseline.md`

基础简历素材，也是事实来源。真实使用时应填写候选人的教育背景、项目经历、实习经历、技能、奖项、联系方式和作品链接。Agent 改写简历时不应编造 `baseline.md` 中没有出现、用户也没有确认过的信息。

### `resume-skill/resume-role-tailor/SKILL.md`

核心 Agent 指令。它定义了如何读取 JD、选择简历基线、重写摘要和项目 bullet、控制输出风格、生成 Markdown，以及在需要时更新 LaTeX 模板。

### `references/input-template.md`

岗位输入模板。当用户只说“帮我投某岗位”但没有给清楚 JD、公司、输出风格和强调点时，可以让用户按这个模板补全信息。

### `references/rewrite-rules.md`

简历改写规则。它约束改写时应该怎样压缩表述、提高岗位关键词密度、突出产品/技术/筛选导向，同时避免虚构指标和泛泛自夸。

### `references/source-files.md`

工作区文件地图。它告诉 Agent 哪些文件是基础素材、哪个文件是 LaTeX 模板、PDF 产物应放在哪里，以及哪些文件不应该提交到公开仓库。

### `template/main.tex`

一页式中文简历模板。当前示例内容以“Agent 开发工程师实习生”为目标岗位，包含个人信息、匹配优势、教育背景、项目经历、实习经历和技能补充信息。

### `template/settings.tex`

LaTeX 公共配置。包含宏包、页面边距、字体、列表间距、章节样式、主题色等设置。

### `template/fonts/`

模板使用的字体文件。当前使用狮尾四季春字体，便于在本地复现中文 PDF 样式。

### `template/images/`

模板使用的图片资源，包括页眉、页脚、头像和背景标识。公开仓库使用前请确认图片版权和隐私风险；如果包含真实头像或学校/公司标识，应替换为可公开的示例资源。

## 使用流程

1. 复制一份 `baseline.md` 到本地私有目录，例如 `private/baseline.local.md`。
2. 把真实、可核验的简历事实填入私有 baseline。
4. 让 Codex 或其他 Agent ， 将复制粘贴的Jd `resume-role-tailor` 工作流生成岗位定制 Markdown。
5. 人工检查 Markdown，确认没有事实错误、夸大内容或敏感信息泄露。
6. 如果需要 PDF，把确认后的 Markdown 内容同步到 `template/main.tex`。
7. 进入 `template/` 目录，用 XeLaTeX 编译 PDF。
8. 将生成的 PDF 和 Markdown 放到 `outputs/` 或其他被 `.gitignore` 忽略的目录。

## PDF 编译

需要安装 TeX Live 或 MiKTeX，并确保 XeLaTeX 可用。

在 PowerShell 中执行：

```powershell
cd template
xelatex -interaction=nonstopmode main.tex
```

如果 LaTeX 提示需要重新运行，再执行一次相同命令。

## 依赖

Markdown 输出只需要：

- 文本编辑器
- 能读取本仓库指令的 Codex 或其他 Agent 工具

PDF 输出需要：

- XeLaTeX
- `xeCJK`
- `fontspec`
- `fontawesome5`
- `titlesec`
- `enumitem`
- `tabularx`
- `tikz`
- `hyperref`
- `graphicx`
- `fancybox`
- `geometry`
- `template/fonts/` 中的字体文件
- `template/images/` 中的模板图片资源

## 示例输入

```md
候选人姓名：张三

岗位名称：Agent 开发工程师实习生

公司名：示例科技

JD / 岗位要求：
- 参与大模型 Agent 应用开发，支持工具调用、RAG、结构化输出和效果评测
- 熟悉 Python 或 TypeScript，有 Web 应用开发经验
- 能与产品、算法、后端协作，推动 Demo 到可用功能

输出风格：
- 技术导向版

必须突出：
- Agent 工作流理解
- RAG 与工具调用
- 工程实现能力
- 问题排查和文档沉淀

尽量弱化或不要写：
- 与岗位无关的课程细节
- 无法公开的项目细节

输出文件名：
- 张三_Agent开发工程师实习生
```

## 字体与授权

模板内置狮尾四季春字体文件。字体授权请查看上游项目：

- https://github.com/max32002/swei-spring

如果继续加入第三方模板、图片、图标或字体，请在 README 中补充来源和授权说明。
