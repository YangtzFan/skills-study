# skills-study

用于研究、证据处理、学习笔记编写及 Word 和 PowerPoint 输出的 Agent Skills。整套技能（含 [AGENTS.md](AGENTS.md)、各 `SKILL.md` 与 `references/*.md`）统一采用中文编写，便于直接阅读与维护。

除研究协调器 `research-coordinator` 外，**每个工作技能均完全自包含，可脱离其他技能独立运行**；跨技能路由与多能力研究编排统一收口在 [AGENTS.md](AGENTS.md) 与 [research-coordinator](research-coordinator/SKILL.md) 中。

## 技能入口

| 技能 | 定位与主要用途 |
| --- | --- |
| [research-coordinator](research-coordinator/SKILL.md) | **研究协调器**：编排多能力研究、跨来源综合、任务级目录与预算及项目知识库维护 |
| [web-research](web-research/SKILL.md) | 公开网页检索、页面阅读、公开浏览器交互、公开下载与迭代网页研究 |
| [edge-browser-research](edge-browser-research/SKILL.md) | 本地授权 Edge 登录认证、学术数据库论文检索、任务窗口恢复与下载核验 |
| [document-ingest](document-ingest/SKILL.md) | 抽取本地文档（PDF、DOCX、表格、演示稿等）的文本、结构、锚点与覆盖限制 |
| [document-qa](document-qa/SKILL.md) | 基于可读文档文本或抽取结果检索作答、核对引文与覆盖度 |
| [image-analysis](image-analysis/SKILL.md) | 对图像、截图、图表与扫描图执行本地 OCR、宿主视觉或授权中转分析 |
| [intuitive-study-notes](intuitive-study-notes/SKILL.md) | 编写、续写或润色循序递进、侧重直观理解的中文理工科学习笔记与讲义 |
| [word-write](word-write/SKILL.md) | 将 Markdown 转换为新 Word 文档（`.docx`）或按模板样式写入现有 Word 文档 |
| [powerpoint-write](powerpoint-write/SKILL.md) | 根据研究报告或课程大纲制作 PowerPoint 演示文稿（`.pptx`），保留原著引文、数据与配图 |

职责切分说明：本地文档格式抽取归 `document-ingest`（扫描 PDF 可用本地 OCR），独立图像文件（PNG/JPEG/截图/图表）的 OCR 与视觉解读统一归 `image-analysis`。

## 顶层指令与调度分层

- **[AGENTS.md](AGENTS.md)** 由顶层代理在请求入口加载，负责全局约束、路由和非研究组合。例如写笔记并导出 Word 时，顶层代理先接收笔记，再独立调用写入技能，不让两个技能互调。
- **[research-coordinator](research-coordinator/SKILL.md)** 负责研究编排，可按需访问所有可用工作技能并分配输出目录和预算，不回读顶层指令。其他技能只使用自身资源、授权工具和任务输入，不能访问任何其他技能，包括协调器。
- 单个工作技能被直接调用时，依据自身的默认约束与用户指定路径独立完成操作，不要求预先存在任务目录、任务 ID 或其他技能的产出。

## 安装与启用

以下步骤适用于 Windows 和 Linux，统一使用 SSH 协议。请先安装 Git 和 SSH 客户端，并为 GitHub 账号配置 SSH 公钥。以 Codex 为例，常见的技能目录如下（将 `<用户名>` 替换为实际用户名）：

| 系统 | 技能目录示例 |
| --- | --- |
| Windows | `C:/Users/<用户名>/.codex/skills` |
| Linux | `/home/<用户名>/.codex/skills` |

如果目录不存在，先创建它。在该目录中打开终端，备份已有的自定义技能，然后按目录状态选择一种安装方式：

- **空目录**：直接执行 `git clone git@github.com:YangtzFan/skills-study.git`。
- **已有内容**：如果目录中已有 `.system/` 或其他技能，无法直接克隆到该目录，此时执行以下 Git 命令：

```bash
git init
git remote add origin git@github.com:YangtzFan/skills-study.git
git fetch origin
git switch --no-overwrite-ignore -c main --track origin/main
```

Git 在原目录初始化并检出仓库文件，保留 `.system/` 等不冲突的本地内容；若检出会覆盖未跟踪文件（包括被忽略的文件），`--no-overwrite-ignore` 会让 Git 停止操作。

安装完成后，在宿主的全局或项目级指令中加入以下内容，将两处 `<pack-root>` 替换为技能仓库的实际绝对路径，即包含本仓库 `AGENTS.md` 的目录：

```markdown
Before handling a request, read and follow <pack-root>/AGENTS.md.
Resolve skill and reference paths in that file against <pack-root>/.
Reuse loaded instructions until they change.
```

配置完成后，检查宿主列出的技能和加载诊断，确认能找到 `word-write`、`powerpoint-write` 等技能。仓库内部链接相对于所在文件解析；迁移仓库时只需更新上述入口路径。宿主内置技能仍由宿主管理。

## 使用示例

```text
使用 document-qa，根据下面提供的文档文本回答问题，标注章节出处。
```

```text
使用 intuitive-study-notes，沿用现有笔记续写下一节，侧重直观理解，重要补充放入 [!TIP]。
```

```text
使用 word-write，将 method.md 的 Markdown 内容转换并写入现有报告的“研究方法”章节，沿用模板样式，另存为报告_更新版.docx。
```

```text
续写这份中文线性代数笔记，沿用已有符号，用简单算例解释投影，
将重要补充放入 [!TIP]，并按模板输出为讲义.docx。
```

## 研究工件与参考导航

学习笔记与 Word 交付物按用户指定位置保存，纯回答不创建占位文件。需要持久化多能力研究工件时，由 `research-coordinator` 按 [任务目录与共享预算参考](research-coordinator/references/workspace-and-budget.md) 统一管理以下目录树（知识库规则见 [项目知识库参考](research-coordinator/references/knowledge-base.md)）：

```text
<workspace>/.agents-work/
├── <YYYY-MM-DD-task-slug>/
│   ├── index.md
│   ├── downloads/
│   ├── intermediates/
│   ├── documents/<doc_id>/
│   ├── images/<image-id>/
│   ├── search/
│   ├── web/
│   └── browser/session.json
└── knowledge/
    ├── index.md
    └── documents/<doc_id>/
```

各技能自带的内部参考文档（非独立注册技能）：
- `research-coordinator`：[任务目录与共享预算参考](research-coordinator/references/workspace-and-budget.md)、[项目知识库参考](research-coordinator/references/knowledge-base.md)
- `web-research`：[检索指南](web-research/references/search.md)、[阅读指南](web-research/references/reading.md)、[公开浏览器指南](web-research/references/public-browser.md)、[迭代网页研究指南](web-research/references/research.md)
- `edge-browser-research`：[Edge 启动与配置参考](edge-browser-research/references/launch-edge.md)、[任务浏览器会话参考](edge-browser-research/references/task-sessions.md)
- `word-write`：[DOCX 编辑实践参考](word-write/references/docx-editing.md)、[Markdown 转 Word 参考](word-write/references/markdown-to-word.md)

## 维护与验证

- 所有技能入口均包含合规 `name` / `description` frontmatter 及一致的 `agents/openai.yaml` 展示元数据；正文与参考文档统一采用中文。
- 检查技能入口和内部参考的链接：只有协调器可以链接其他技能，所有技能均不得反向链接顶层指令。
- 修改后运行 frontmatter 校验、全仓相对链接与锚点检查、工作技能独立性检查及 `git diff --check`。静态检查通过不代表真实站点权限、浏览器会话或模型能力已验证；仅在相关执行逻辑变动且具备授权时运行实机测试。
