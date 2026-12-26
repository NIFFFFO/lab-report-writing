# lab-report-writing

面向中文工科 / 计算机课程实验报告的 Agent Skill，规范事实底线、消除 AI 模板腔与自动化流水线痕迹，并统一 Markdown → PDF / Word 排版（正文仿宋 + Times New Roman、标题黑体、黑白三线表）。

## 使用用途（适用场景）

- **课程实验报告、上机报告、综合设计 / 课程设计报告**的撰写、润色与排版，覆盖 Markdown 正文及对应的 PDF、`.docx` 交付物。
- 推荐配合 `humanizer-zh` 等中文润色 skill 做终稿语感检查。

## 严禁使用场景（明确边界）

> **重要提醒**：撰写**学术论文**（SCI / EI / 中文核心、期刊/会议投稿）、**开题报告**、**本科/硕士学位论文（毕业论文）**及**文献综述**时，**严禁**触发或套用本 skill 的行文语气、省略格式或字体模板。

## 核心规范概览

- **事实与数据底线**：写作前逐项核对实验指导书，必答问题、步骤与思考题不漏项；文中全部实测整数计数器、十六进制编码、反汇编地址、校验和与原始命令行输出严禁编造或平滑改写；派生百分比与倍率常规保留 `1`–`2` 位小数（IPC 可保留 3 位）。
- **去 AI 味 6 条守则**：
  1. 清除 Agent 与脚本流水线痕迹（不出现自动取证路径或“自动化校验说明”章节）；
  2. 清除评分清单与咨询模板外壳（移除 `（必答）`、`（自检）`、文首摘要盒、导航条与频繁的 `---` 分隔线）；
  3. 用连贯段落替代机械的加粗清单轰炸与口号式结尾；
  4. 克制建表，仅在需要对齐多组数字或位域时建表；
  5. 采用少主语、平实客观的工科口吻，避免套话与商业/汇报腔；
  6. 克制行内反引号，普通数字、次数、字节数和百分比直接写纯文本。
- **PDF 与 Word 统一排版规范**：
  - 正文、列表、表格、图注、页眉页脚统一使用 `仿宋` + `Times New Roman`；
  - 各级标题使用 `黑体` + `Times New Roman Bold`；
  - 全文纯黑正文（`#000000`），页眉页脚深灰（`#444444`），不使用彩色装饰线、彩色超链接或代码语法高亮；
  - 消除句内代码字体跳变（PDF 重定义 `\texttt` 并禁用高亮；Word 清除 `Verbatim Char` / `Code` 样式，仅独立代码块使用 `Consolas` + `仿宋`）；
  - 统一使用经典黑白三线表（PDF 使用 `booktabs` + `longtable`，Word 去掉竖线与底纹并启用表头重复与跨页防断行）。
- **交付前验证清单**：禁用词扫描、Word 结构与字体校验（确认非代码块无 `Consolas` / `Microsoft YaHei` 混入）、PDF 关键页面目测。

## 目录结构

```text
lab-report-writing/
├── SKILL.md     # Agent Skill 主文件（触发条件与完整写作/排版规范）
├── README.md    # 使用用途、边界与安装说明
└── LICENSE      # MIT 开源协议
```

## 安装与使用

适用于支持 Agent Skills 规范的工具（如 Antigravity、Codex 等）。

**macOS / Linux：**

```bash
git clone https://github.com/NIFFFFO/lab-report-writing.git ~/.agents/skills/lab-report-writing
```

**Windows（PowerShell）：**

```powershell
git clone https://github.com/NIFFFFO/lab-report-writing.git "$env:USERPROFILE\.agents\skills\lab-report-writing"
```

安装完成后，在整理或润色课程实验报告时，直接要求 Agent 按 `lab-report-writing` 规范执行即可。

## 开源协议

本项目基于 **MIT License** 开源，详见 [LICENSE](LICENSE)。
