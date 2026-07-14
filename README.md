<div align="center">

# 从零搭建基于 Codex 和 Obsidian 的 LLM Wiki 知识库

**把 AI 的“记忆”从一次性上下文，变成自己拥有、可以检查、可以迁移、可以持续维护的 Markdown 知识资产。**

![LLM Wiki 三层架构](docs/assets/architecture.svg)

一个面向个人知识管理的、以本地 Markdown 为核心的 LLM Wiki 搭建教程。

</div>

> 本仓库只介绍通用搭建方法，不包含任何现有知识库的页面、来源、主题、个人资料或真实数据；示例均为通用占位内容。

## 这篇教程适合谁

- 想把 Obsidian vault 变成可持续维护的个人知识系统。
- 想让 Codex 按固定规则摄入、整理和回写 Markdown。
- 想保留原始资料、来源证据、页面关系和 Git 版本。
- 想先跑通一个简单可靠的本地闭环，再考虑向量检索或知识图谱。

## 你会学到什么

1. 如何设计 `raw/`、`wiki/` 和 `AGENTS.md` 三层架构。
2. 如何用 frontmatter、五层分类和 wikilink 组织长期知识。
3. 如何通过 Obsidian Local REST API with MCP 连接 Codex。
4. 如何设计摄入、查询、lint 和人工复核闭环。
5. 如何在公开 GitHub 仓库中安全展示教程，避免泄露密钥和私密资料。

## 快速路径

| 阶段 | 你要做什么 | 结果 |
|---|---|---|
| 1. 建库 | 创建 `raw/`、`wiki/`、`templates/`、`tools/` | 一个可打开的 Obsidian vault |
| 2. 定规则 | 编写 `AGENTS.md`、模板、索引和日志 | Codex 有稳定的维护协议 |
| 3. 接 MCP | 启用 Obsidian 插件并配置 Codex | Agent 能读取和更新 vault |
| 4. 跑闭环 | 摄入一份资料，更新 Wiki，运行检查 | 第一条可复用知识链路 |
| 5. 再扩展 | Git、离线门户、全文/向量检索 | 可迁移、可检索、可展示 |

## 目录

- [系统架构：三层 + 一个维护闭环](#一系统架构三层--一个维护闭环)
- [准备工作](#二准备工作)
- [从零创建最小目录](#三从零创建最小目录)
- [先写 `AGENTS.md`](#四先写-agentsmd再让-codex-工作)
- [设计页面模板](#五设计页面模板让知识可以持续合并)
- [连接 Obsidian 和 Codex](#六连接-obsidian-和-codex)
- [一次完整摄入](#七一次完整摄入是怎样发生的)
- [查询闭环](#八一次查询也应该形成闭环)
- [维护纪律](#九维护纪律让知识库可以长期运行)
- [质量检查与安全边界](#十质量检查与安全边界)
- [可选扩展：本地离线门户](#十一可选扩展本地离线知识门户)
- [上传 GitHub 前的最后一步](#十二上传-github-前的最后一步)

如果你只想先跑通最小版本，直接阅读 [第三节](#三从零创建最小目录)、[第四节](#四先写-agentsmd再让-codex-工作) 和 [第六节](#六连接-obsidian-和-codex)。

## 你最终会得到什么

- 一个以 Markdown 为核心、可以用 Git 备份和迁移的知识库。
- 一套 `raw/ → wiki/` 分层，保证原始资料和整理结论不互相污染。
- 一个写在 `AGENTS.md` 里的维护协议，让每次 Codex 会话遵守同一套规则。
- 一个通过 MCP 连接 Obsidian 的工作流，让 Agent 能搜索、读取和增量更新 vault。
- 一套来源、链接、分类、日志和 lint 机制，避免知识库只剩下一堆总结。

## 先理解原理：这不是把模型训练成“记住你”

普通聊天的上下文会结束。向量检索可以帮助找到相似片段，但它本身不会自动决定哪些内容应该合并成概念页、哪些来源互相矛盾、哪些旧结论需要更新。

LLM Wiki 的关键是把“记忆”拆成四个可维护的动作：

1. 保存原始资料。
2. 提炼长期有用的知识。
3. 用页面和 wikilink 建立关系。
4. 通过日志、lint 和人工复核持续更新。

因此，模型负责理解和维护；Markdown 文件负责持久化；Obsidian 负责观察和操作；Git 负责版本、回滚和迁移。

## 一、系统架构：三层 + 一个维护闭环

### 1. 三层职责

| 层 | 目录/文件 | 主要 owner | 作用 |
|---|---|---|---|
| 原始资料层 | `raw/` | 人类 | 保存网页剪藏、PDF、转录稿、图片、数据和原始笔记；默认只读 |
| 知识维护层 | `wiki/` | Codex / LLM Agent | 保存来源页、概念页、实体页、地图页、输出页和检查报告 |
| 规则层 | `AGENTS.md` | 人类 + Agent | 规定语言、分类、命名、引用、更新、冲突和验证方式 |

![三层架构图](docs/assets/architecture.svg)

```mermaid
flowchart LR
  A["人类选择资料"] --> B["raw/ 原始资料"]
  B --> C["Codex 摄入"]
  R["AGENTS.md 规则"] -.约束.-> C
  C --> D["wiki/ 维护型知识"]
  D --> E["Obsidian 阅读、搜索、图谱"]
  D --> F["Git 版本与备份"]
  E --> G["人工复核与新问题"]
  G --> C
```

### 2. 为什么必须保留 `raw/`

如果让 Agent 直接覆盖原始资料，后续很难判断一句结论来自哪里，也无法区分“来源原话”和“模型推断”。将来源层和维护层分开，可以做到：

- 原文永远有落点，方便回看和审计。
- Wiki 页面可以重写、合并和纠错，不破坏证据。
- 新来源与旧结论冲突时，可以登记矛盾，而不是静默覆盖。
- 原始资料可以放在私有仓库，公开教程只展示结构和规则。

## 二、准备工作

建议先准备：

- Obsidian Desktop 和一个新 vault。
- Git，以及一个用于备份的远程 Git 仓库（本文暂不上传）。
- Codex App、Codex CLI 或 Codex IDE extension 任一客户端。
- Obsidian 社区插件 **Local REST API with MCP**。
- Node.js，用于 MCP 适配器或可选的本地门户脚本。

Codex 的 CLI、桌面端和 IDE 扩展共享 Codex 主机上的 MCP 配置；项目级 `.codex/config.toml` 只应放适合公开共享的配置，个人密钥应放在环境变量或本机用户级配置中。

## 三、从零创建最小目录

先在终端创建一个 vault。路径不要写死到教程里，使用你自己的目录：

```bash
mkdir -p llm-wiki/{raw/inbox,raw/sources,raw/assets}
mkdir -p llm-wiki/wiki/{sources,concepts,entities,maps,outputs,reviews}
mkdir -p llm-wiki/templates llm-wiki/tools
cd llm-wiki
git init
```

推荐的最小结构如下：

```text
llm-wiki/
├── AGENTS.md                 # Codex 的长期维护规则
├── README.md                 # 人类入口
├── raw/                      # 原始资料层
│   ├── inbox/                # 新资料先放这里
│   ├── sources/              # 已归档来源
│   └── assets/               # 图片和附件
├── wiki/                     # 维护型知识层
│   ├── index.md              # 内容入口和页面索引
│   ├── log.md                # 追加式活动日志
│   ├── questions.md          # 开放问题和待办
│   ├── contradictions.md     # 来源冲突和不确定性
│   ├── sources/              # 来源笔记
│   ├── concepts/             # 概念、机制、方法
│   ├── entities/             # 人、组织、产品、工具、项目
│   ├── maps/                 # 主题地图、关系图、分类
│   ├── outputs/              # 报告、教程、对比、题库
│   └── reviews/              # lint 和健康检查
├── templates/                # 页面模板
└── tools/                    # lint、构建和刷新脚本
```

文件夹不是目的。真正重要的是：每一类内容有稳定的去处，Codex 每次都知道应该先读什么、更新什么、最后检查什么。

## 四、先写 `AGENTS.md`，再让 Codex 工作

`AGENTS.md` 是这套方法的“操作协议”。Codex 会按目录层级发现它；放在仓库根目录，就能作为整个项目的共同约束。

下面是一份可以直接改写的精简版本：

```markdown
# LLM Wiki Agent 规则

## 核心模型

- `raw/` 保存原始资料，默认只读。
- `wiki/` 保存 Agent 维护的知识页、索引、日志和输出。
- `AGENTS.md` 规定所有摄入、查询和维护行为。

## 每次摄入前

1. 先读 `AGENTS.md`、`wiki/index.md` 和 `wiki/log.md`。
2. 读取 `raw/` 中的来源，不改写原文。
3. 判断原文语言，按原文语言保存知识页。
4. 检查已有页面，优先增量更新，避免重复建页。

## 五层分类

所有新增内容都按照：

领域 → 子领域 → 知识对象 → 知识模块 → 具体内容

分类不确定时放入“待归类”，并在 `wiki/questions.md` 登记，不要硬归类。

## 证据与更新

- 来源驱动的结论必须有 `source_ids` 和来源段落。
- 推断必须明确写“推断”。
- 新来源与旧页面冲突时，登记到 `wiki/contradictions.md`。
- 每次维护后更新 `wiki/index.md`、相关地图和 `wiki/log.md`。
- 可行时运行 lint；不要删除 `raw/` 中的人类资料。
```

这里的规则要写“可验证的动作”，不要只写“认真整理”“高质量总结”这类无法检查的要求。

## 五、设计页面模板：让知识可以持续合并

每个整理页面都应该有 frontmatter。五层分类比只依赖标签更适合长期维护：

```yaml
---
type: concept
status: draft
created: 2026-07-14
updated: 2026-07-14
source_ids:
  - example-source-2026-07-14
classification:
  domain: 待归类
  subdomain: 待归类
  object: 示例知识对象
  module: 定义与边界
  content: 一个可复用的具体知识点
tags:
  - concept
---
```

常见页面类型：

| 类型 | 适合保存什么 |
|---|---|
| `source` | 一个网页、文件、PDF 或资料包的来源笔记 |
| `concept` | 概念、机制、协议、方法和模式 |
| `entity` | 人、组织、产品、工具、设备和项目 |
| `map` | 主题地图、分类、时间线和关系 |
| `output` | 教程、报告、对比、题库和可复用答案 |
| `review` | lint、健康检查和维护结果 |

### 五层分类示例

```text
领域
└── 子领域
    └── 知识对象
        └── 知识模块
            └── 具体内容
```

标签适合做横向检索，五层分类适合做长期导航。两者不是二选一。

![五层分类示意图](docs/assets/classification.svg)

## 六、连接 Obsidian 和 Codex

### 1. 在 Obsidian 中启用 Local REST API with MCP

在 Obsidian 的社区插件中安装并启用 `Local REST API with MCP`，然后在插件设置中：

1. 生成并复制 API key。
2. 保持服务只监听本机地址。
3. 优先使用插件提供的 HTTPS MCP endpoint。
4. 记下 endpoint 和 key，但不要把 key 写进 Git 仓库、截图或文章。

当前插件同时提供 REST API 和内置 MCP server。默认安全 HTTPS endpoint 通常是：

```text
https://127.0.0.1:27124/mcp/
```

如果你明确启用了 HTTP endpoint，才使用对应的 HTTP 地址；不要为了“连得上”而把服务暴露到局域网或公网。

### 2. 在 Codex 中配置 MCP

Codex 支持在 `~/.codex/config.toml` 或可信项目的 `.codex/config.toml` 中配置 MCP。推荐把 token 放到环境变量：

```toml
[mcp_servers.obsidian]
url = "https://127.0.0.1:27124/mcp/"
bearer_token_env_var = "OBSIDIAN_API_KEY"
startup_timeout_sec = 120
```

如果客户端对本地自签名证书或 HTTP transport 的兼容性不足，可使用 `mcp-remote` 作为适配器。示例只展示变量名，不展示真实 token：

```toml
[mcp_servers.obsidian]
command = "/absolute/path/to/node"
args = [
  "/absolute/path/to/mcp-remote/dist/proxy.js",
  "https://127.0.0.1:27124/mcp/",
  "--header",
  "Authorization:${OBSIDIAN_MCP_AUTH_HEADER}",
  "--transport",
  "http-only",
  "--silent"
]
startup_timeout_sec = 120

[mcp_servers.obsidian.env]
OBSIDIAN_MCP_AUTH_HEADER = "Bearer <read-from-local-secret-store>"
```

不要把上面最后一行替换成真实密钥后提交。更安全的做法是让环境变量在 Codex 进程启动前注入：

```bash
export OBSIDIAN_API_KEY="<your-local-key>"
export OBSIDIAN_MCP_AUTH_HEADER="Bearer <your-local-key>"
```

### 3. 验证连接

重启 Codex 或新开一个任务，然后检查：

```bash
codex mcp list
```

在 Codex TUI 中也可以使用 `/mcp` 查看已连接服务器。验证时先做只读操作：

```text
请列出当前 Obsidian vault 根目录，并只读取 wiki/index.md。
不要写入任何文件。
```

如果能看到 vault 内容，再测试增量写入。将“先读规则和索引、再写入、写后 lint”写进 `AGENTS.md`，比每次临时提醒更稳定。

### 4. 失败排查顺序

1. Obsidian 是否正在运行，插件是否启用。
2. endpoint 是否可达，端口是否正确。
3. API key 是否过期、是否被复制了多余空格。
4. Codex 是否读取了你编辑的那份 `config.toml`。
5. 是否需要重启 Codex 或新开任务加载配置。
6. 最后才检查 MCP server 或 transport 的兼容性。

## 七、一次完整摄入是怎样发生的

![知识摄入工作流](docs/assets/workflow.svg)

```mermaid
sequenceDiagram
  participant H as 人
  participant R as raw/
  participant C as Codex
  participant W as wiki/
  participant O as Obsidian
  participant G as Git
  H->>R: 放入网页、PDF、笔记或图片
  C->>W: 读取 AGENTS.md、index.md、log.md
  C->>R: 按原文语言读取来源
  C->>W: 创建或更新 source/concept/entity/map/output
  C->>W: 补充 source_ids、wikilink、分类和索引
  C->>W: 追加 log.md，运行 lint
  O->>W: 人工阅读、搜索和查看图谱
  G->>W: 提交可复用的知识变更
```

一个可执行的摄入提示可以很短：

```text
摄入 raw/inbox/某份资料.md。
先读取并遵守 AGENTS.md、wiki/index.md 和 wiki/log.md。
保留原始资料不变；按原文语言提取长期事实、概念、实体、开放问题和冲突。
检查是否已有可更新页面，避免重复建页。
更新来源页、相关概念/实体/地图页、索引和日志；最后运行 lint。
返回：新增/更新文件、分类、来源、冲突和 lint 结果。
```

这里最重要的不是提示词有多长，而是仓库里已经存在规则、模板和索引。

## 八、一次查询也应该形成闭环

查询时不要一上来扫描全部原始资料。推荐顺序：

1. 先读 `wiki/index.md`。
2. 搜索相关概念页、实体页、地图页和输出页。
3. 只有证据不足或需要核对时，再回到 `raw/`。
4. 对有长期价值的答案，回写到 `wiki/outputs/` 或更新已有页面。
5. 在 `wiki/log.md` 记录查询和回写。

例如：

```text
基于当前 wiki 回答：这个主题的核心机制、边界条件和常见误区是什么？
先列出使用的页面和来源；区分已有事实、推断和待确认项。
如果答案适合长期复用，请在 wiki/outputs/ 下生成一份带 frontmatter 的输出页。
```

这样做的结果是：下一次面对相似问题时，Agent 不必从一堆原文重新开始。

## 九、维护纪律：让知识库可以长期运行

### 1. 新来源进入时

- 放入 `raw/inbox/`，默认不改写。
- 先查索引和全库，避免重复页面。
- 确认来源语言和五层分类。
- 生成来源页，保留 URL、路径、作者和日期。
- 增量更新已有概念、实体、地图和输出。
- 追加日志，必要时登记冲突和开放问题。

### 2. 查询产生长期价值时

- 只引用已经检查过的页面和来源。
- 将新的稳定结论回写到合适的页面。
- 不把一次性聊天内容全部复制进知识库。
- 把不确定性明确留下，不要用流畅语言掩盖缺口。

### 3. 结构调整时

- 先记录原因和影响范围。
- 保留人类写的内容。
- 避免无必要的大规模重命名或移动。
- 重大合并、删除和重构先人工确认。

## 十、质量检查与安全边界

### 1. 每次更新后的检查清单

- 是否保留了原始资料，没有覆盖 `raw/`？
- 新页面是否有 frontmatter 和五层分类？
- 来源驱动的结论是否有 `source_ids`？
- wikilink 是否指向实际存在的页面，或已经登记为缺口？
- 是否更新了 `index.md`、分类地图和 `log.md`？
- 是否记录了冲突、推断和待确认项？
- 是否把私密路径、凭据、客户信息或内部截图带进了公开仓库？
- 是否运行了 lint？

### 2. 绝对不要提交的内容

- Obsidian Local REST API key。
- Codex 配置中的 bearer token。
- 客户名、项目代号、内部 IP、内部 URL 和测试数据。
- 含有凭据或本机绝对路径的日志。
- 没有确认版权和公开权限的 PDF、网页附件和图片。

`.gitignore` 只能减少误提交，不能替代人工检查。提交前仍然要看：

```bash
git status --short
git diff --check
git diff --cached
```

### 3. 不要把“向量检索”当成治理方案

向量检索适合在知识规模变大后加速找候选内容，但它不能替代来源引用、概念合并、冲突登记、页面链接、人工复核和版本控制。

先用 Markdown、Obsidian 搜索和 wikilink 跑通闭环，再决定是否增加向量数据库、全文索引、知识图谱或离线门户。

## 十一、可选扩展：本地离线知识门户

当 `wiki/` 页面较多时，可以从同一套规范化内容构建一个本地离线门户，提供首页、浏览、知识详情、搜索和关系图。

重要原则：门户是 Wiki 的阅读投影，不是第二套内容源。源数据仍然是 Markdown，门户每次由当前构建产物导出；构建失败时保留上一个可用版本，并记录结果。

推荐的扩展结构：

```text
portal/
├── app/                 # 唯一的界面和交互源
├── scripts/content/     # Markdown → 规范化数据
├── scripts/export/      # 规范化数据 → 离线 HTML
├── generated/           # 构建产物
└── offline/             # 可双击打开的离线副本
```

离线门户的发布白名单应只包含允许公开的整理页，明确排除 `raw/`、来源页、凭据、本地路径和敏感日志。

## 十二、上传 GitHub 前的最后一步

审阅完成后，公开教程仓库只应包含：

- 文章和配图。
- 脱敏后的示例目录和规则片段。
- 不含密钥的配置示例。
- 公开可引用的参考链接。

在确认没有暴露本地信息后，再执行：

```bash
git add README.md docs/assets .gitignore
git diff --cached --check
git commit -m "docs: add Codex Obsidian LLM Wiki guide"
git branch -M main
git remote add origin <your-github-repository-url>
git push -u origin main
```

本次交付先停在本地草稿，不执行 `git remote add`、`git push` 或 GitHub 创建仓库。

## 参考资料

- [Andrej Karpathy: LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Codex Manual](https://learn.chatgpt.com/docs/)
- [Codex: custom instructions with `AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)
- [Codex: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp.md)
- [Obsidian Local REST API with MCP](https://github.com/coddingtonbear/obsidian-local-rest-api)

## 结语

一个有价值的 LLM Wiki，不是“让 AI 记住更多聊天记录”，而是让重要知识拥有稳定的文件位置、清晰的来源、可追踪的关系、明确的不确定性和可重复的维护流程。

先从一个真实主题开始，先把“放入资料 → 提炼 → 回写 → 复核 → 版本化”跑通。等知识开始复利，再增加更复杂的检索和展示层。
