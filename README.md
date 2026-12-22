# my-paper-manuscript-standard

适用于不同学科的论文写作与格式规范，可作为 Codex 本地 skill 使用。专业术语、研究对象和分组名称依据当前论文确定。

## 适用任务

- 语言润色与精炼，减少重复、机械衔接和不必要的单句段落。
- 章节与段落组织，完善结果、讨论和结论的衔接。
- 统一术语、标点、空格、单位、上下标和正斜体。
- Word/WPS 正文排版，整理公式、图题、表题和三线表。

作者本次明确要求、目标期刊规范和指定模板优先于默认规则。局部润色按指定范围实施，保留研究事实、数值、引用及必要的限定条件。

## 安装

下载此仓库并解压，将包含 `SKILL.md`、`agents` 和 `references` 的文件夹命名为 `my-paper-manuscript-standard`，放入 Codex 的 `$CODEX_HOME/skills/` 目录。未设置 `CODEX_HOME` 时，使用 `~/.codex/skills/`。

安装后目录应为：

```text
skills/
└── my-paper-manuscript-standard/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── manuscript-standard.md
```

保留整个文件夹，详细规范位于 `references/manuscript-standard.md`。

## 使用

在 Codex 下一轮对话中指定该技能及修改范围，例如：

```text
使用 $my-paper-manuscript-standard，精炼这篇论文的讨论部分，保留数值、引用和必要的限定条件。
```

```text
使用 $my-paper-manuscript-standard，检查并统一全文格式。目标期刊模板中的要求优先。
```

## 文件说明

- `SKILL.md`：技能入口与执行规则。
- `agents/openai.yaml`：技能显示信息和调用提示。
- `references/manuscript-standard.md`：完整的通用论文规范。

该技能提供编辑规范。直接修改已打开的 Word/WPS 文档，需要运行环境具备相应的文档工具。
