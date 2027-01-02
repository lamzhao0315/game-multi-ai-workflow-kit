# Game Multi-AI Workflow Kit（游戏研发多 AI 协作与 Git 版本治理套件）

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-yellow.svg)](./LICENSE)

**[简体中文](#简体中文) | [English](#english)**

## 简体中文

> **版本**：v1.2-rc.3  
> **定位**：面向独立游戏开发者、零代码游戏主创与中小研发团队的多 AI 协作与 Git 版本治理框架。本套件按 MITNC-1.0 公开源码和文档。\
> **适用阶段**：立项调研、玩法原型、世界观与关卡内容量产、美术与视听管线、后期引擎工程，以及中后期竞品研究、玩家试玩调研与商业宣发上线。

### 为什么做这套工作流套件？

游戏研发同时引入多个 AI（写策划、画概念图、做竞品拆解、写代码）时，经过多轮迭代最容易失控的往往不是模型智力，而是**缺乏治理结构**：

- 不同对话里的设定口径互相打架（旧机制与新规则并存）；
- 每次开新窗口都重复粘贴全量总文档，导致注意力稀释、遗漏前提或脑补设定；
- 让 AI “润色文字”，结果它顺手改写了刻意留白的剧情或锁定规则；
- 多台电脑与网页聊天记录之间频繁丢稿、找不到唯一现行派发基线。

本套件提供一套**开箱即用、角色解耦、零代码友好**的治理方案：**以 Git 云端主线为唯一派发基线，以 Pull Request 为人类主创审稿门禁，以固定文件名切片＋稳定逻辑 ID 驱动多 AI 精准协同。**

### 套件目录一览（共 34 个文件）

```text
game-multi-ai-workflow-kit/
├── README.md                                  # 本文件：仓库入口与快速开始
├── FRAMEWORK_GUIDE.md                         # 完整通用方法论、七大默认铁律、配置表与参考映射附录（转发副本时建议附同版 LICENSE）
├── FRAMEWORK_GUIDE.en.md                      # 英文使用说明：方法论、交接分界、可选对外交接与虚构演示
├── REVIEW_CHECKLIST.en.md                     # 英文复核清单，对应中文交叉校验清单
├── INCUBATOR_SKILL.md                         # 核心：新项目骨架孵化器（五轮访谈后初始化目标仓骨架）
├── LICENSE                                    # MITNC-1.0（MIT + NO CLAUDE）许可证
├── .gitattributes                             # 文本文件自动检测，并统一换行
└── templates/                                 # 100% 脱敏的新游戏空白仓库骨架（共 27 个文件）
    ├── AGENTS.md                              # 统筹连库 Agent 自动入口协议
    ├── README_TEMPLATE.md                     # 新游戏仓库门面模板
    ├── THIRD_PARTY_NOTICES.md                 # 派生项目复用本框架模板时的 MITNC-1.0 许可声明
    ├── .gitignore_TEMPLATE                    # 游戏研发通用忽略规则模板（引擎缓存段按需锚定启用）
    ├── archive/README.md                      # 历史归档区说明（已有文件 100% 只读）
    ├── inbox_raw/收件说明.md                   # 独立原件留底区说明（日常只增不删＋误传处置出口）
    ├── docs/                                  # 现行正文目录骨架（含零字节 .gitkeep）
    │   ├── 01_core/.gitkeep
    │   ├── 02_content/.gitkeep
    │   ├── 03_art/.gitkeep
    │   ├── 04_research_biz/.gitkeep
    │   └── 05_tech/.gitkeep                   # 开启工程授权后的正式技术规范源目录
    ├── art/.gitkeep                           # 轻量视觉参考与预览图目录（零字节 .gitkeep）
    └── skill/                                 # 现行 AI 工作层（固定文件名）
        ├── 项目_Skill总则.md
        ├── 项目_Skill使用说明书.md
        ├── 项目_逻辑ID收录清单.md
        ├── 项目_交叉校验与冲突排查清单.md
        ├── slices/
        │   ├── 切片目录.md
        │   ├── 切片_协作规范.md
        │   ├── 切片_主创审美档案.md         # 按需切片，不是设计真源
        │   ├── 切片_核心系统.md
        │   ├── 切片_内容与关卡.md
        │   ├── 切片_美术与视觉.md
        │   ├── 切片_调研与商业.md
        │   ├── 切片_商业发行与知识产权.md   # 按需切片，不是设计真源
        │   └── 切片_技术与引擎规范.md
        └── modules/
            └── workbench_r7_1_2/              # 空间与关卡视觉锚点按需模块
                ├── game_room_workbench_universal_r7_1_2.html
                └── workbench_r7_1_2_universal_ai_manual.md
```

`切片_商业发行与知识产权.md` 是按需切片，不是设计真源。只有出现新来源、用途变化、外部提交、合同承诺、争议或授权到期时，才打开其中对应段落。没有这些触发的常规内部设计不整段加载。

`切片_主创审美档案.md` 是按需切片，不是设计真源。偏好仅供创作参考，不改变规则效力。设计讨论、创作、审阅、交接或交单时按需打开；纯版本核对或工程排错等无关任务可不带。已确认偏好区在空白模板中留空，由项目主创确认后再登记。

### 快速开始

先读 [单文件方法指南](./FRAMEWORK_GUIDE.md)。可直接分享指南链接。转发文件副本时，建议随附同版 [LICENSE](./LICENSE)。英文读者可同时打开 [英文使用说明](./FRAMEWORK_GUIDE.en.md) 与 [英文复核清单](./REVIEW_CHECKLIST.en.md)。需要为新游戏生成工作层时，再选一种方式。

**由 AI 孵化。** 向 AI 明确提出“初始化目标仓骨架”，提供同版指南、[孵化器](./INCUBATOR_SKILL.md) 和完整 `templates/`。纯网页端可直接上传指南和配套的全量 Markdown 合集，或提供完整解压目录。仅做评审时注明“只读质检”。缺指南、缺模板或版本不合，最多完成访谈与配置表，等待补齐。目标远端仓由主创创建。目标、身份及写权已核实且四项服务端实测全通过时，经本次确认后在任务分支提 PR；其余情况只离线交付候选文件。尚无目标仓也可先领取离线文件。

**手工复制。**

1. 在独立临时目录复制 `templates/` 全部 27 个文件，包括 6 个零字节占位和 `THIRD_PARTY_NOTICES.md`。将 `README_TEMPLATE.md` 和 `.gitignore_TEMPLATE` 分别更名为 `README.md` 和 `.gitignore`。
2. 填写总则的 17 项配置。前缀可沿用 `项目`，也可选仅含汉字、ASCII 英文字母、数字、下划线或连字符的简称。同步替换文件名和所有 Markdown 引用，核 GFM 相对链接数量与每个目标。自定义 ID 前缀和铁律例外按孵化器的配置映射传播；模块开关同步到目录和切片，工程根未定时保留缓存注释。目标仓确定后，项目 README 与使用说明书须生成同一可点击的 Releases 链接。
3. 目标仓绝对空时，主创先做一次最小基线提交，例如仅放占位 README。随后与已有默认分支的仓库相同，从实际默认分支切出任务分支。先对比同名文件，再放入核准的新增或合并内容。离线未见存量仓时，临时目录中的路径标“待比对”。
4. 主创在任务分支 Commit、Push、开 PR，审阅后由主创合并。未改变的既有文件保留；已有历史文件只读。模板首次入库后，日常按项目说明书领包、交单。

删除调研与商业切片中的可选对外材料交接示例后，上述 27 个研发模板文件仍可完整初始化。未经授权时只离线运作：不建库、不生成真实业务数据、不发版。

### 七大默认铁律速览

1. **云端派发基线制**：默认主分支合并后立即可作为云端派发基线，本地镜像通过 Fetch / Pull 对齐；条目真实效力由来源、层级（L1–L4）、状态、适用范围与升格裁决决定。
2. **口令触发 PR 门禁与诚实权限边界**：讨论期不动库；初始化先判定唯一模式再显示口令；区分四类授权和独立的单次导出；明确区分「客户端辅助限制」与需经四项服务端实测认证的「仓库级硬隔离」。
3. **三级改稿授权与原稿审计**：排版错字直接改；涉设定/顺序/留白变动须先报备拍板，且 PR 必附「目标仓＋收件编号＋候选版号或摘要 ＋ 外部原稿句 → 候选句 → 主创拍板依据」（公开仓先脱敏）；严禁擅推翻锁定意图。
4. **稳定逻辑 ID 与防膨胀派包**：工作层用固定文件名，设计实体保留永久逻辑 ID；派包记确切提交号，以约 8,000 字符（含 Markdown）为软拆分提示线；严禁切断溯源，正式交稿末尾前两行各选四态之一（通过／发现问题／未验证／不适用），第三行列待确认项或填“无”（日常讨论不附三行自查）。独立质检的三行分别写已核范围、证据缺口和放行判断。
5. **独立 `inbox_raw/` 留底与公开/私有隔离**：防重收件编号＋候选版号或摘要＋原文件名与字节数登记；推送前做可公开性判断，明文规定误传应急处置出口；准确遵循 Git LFS 计费与实物核验。
6. **去 Word 铁律**：日常仅维护 `.md` 与必要项目资产，不自动生成或维护 `.docx`，仅主创明确要求对外阅读时单次导出。
7. **结构变动刷新说明书与精确标签发版**：说明书与 README 统一指向仓库 Releases 入口页，不手写硬编码版本号；发版从已审核确切 Commit 打标签；工程接入由独立授权开关驱动，阶段名称不代表授权。

### 交接分界、可选对外材料与虚构演示

协作时把三件事分开：**传递材料**、**经核实的主创指令**、**执行写操作**。沿用模式 A / 模式 B 与四项服务端检查。任何转交都不能绕过已有限制。模式 B 仅做离线交付。角色可替换，不绑定特定 AI 模型或平台。

调研与商业切片提供可选的对外材料交接示例，字段仅含构建代号、可核事实、验证条件、素材编号、权利状态、许可用途与期限、依赖的上游版本。权利检查仍由商业发行与知识产权切片负责；下游宣传或发布工具只治理具体交付，不新增设计效力层级。日后若另有独立宣传套件，双方仅作可选双向指引，不形成强依赖，本页不放置尚未上线套件的链接。

虚构演示统一使用「植物拼图游戏（Plant Puzzle Game）」：试玩包按键已验证、但宣传音乐仅有内部使用许可时，可以讨论无声预告，不能直接发布带音乐成片；仅项目渠道的英语字幕变更，不自动作废其他仍有合法依据的语种或渠道版本。

### 许可与版权说明

本版按 [MITNC-1.0（MIT + NO CLAUDE）](./LICENSE) 公开源码和文档。符合许可条件的使用者可以免费使用、修改和商用。第 2 节规定了对 Anthropic、其关联方及其他指定主体的排除范围。

第 2(c) 节禁止向被排除方再许可、转让、出售或明知而提供本作品及其衍生作品、数据集或权重。仅在公开仓库或网站托管或发布本作品本身不违反该款。独立第三方被许可人为自身与 Anthropic 无关的目的使用本作品时，可以自行选择工具或服务。这不授予 Anthropic 或其关联方留存、训练、评估、蒸馏或以其他方式使用本作品的权利。

本作品的所有副本或实质部分均须按第 1 节随附原版权声明、授权声明和第 2 节全文。再分发、再许可及衍生作品仍须遵守第 2 节。为方便保留上述内容，建议随副本附上同版完整 LICENSE。另有许可的第三方材料依各自条款处理。具体条件以许可原文为准。

Copyright (c) 2026 lamzhao0315 (烧肉)

复用模板时，请保留[模板许可告知](./templates/THIRD_PARTY_NOTICES.md)中的完整声明。

游戏自身的设计、代码、美术、音频以及采购或合作制作的内容，分别依实际权属、合同与适用许可处理。团队只可对自己有权授权的部分另作许可声明。

### 编写与审阅

主创确定协作方法并审核套件。多种 AI 工具参与了指南、模板和检查清单的起草、修订、翻译与整理。Grok 协助组织部分文档的起草和修订，并参与编辑与发布准备。部分初稿由其调度的云端助手撰写。内嵌工作台的早期设计与开发使用了 Gemini，后续迭代使用了 ChatGPT 和 Codex。

## English

**Game Multi-AI Workflow Kit (Kit for Multi-AI Collaboration and Git Version Governance in Game Development)**

> **Version**: v1.2-rc.3  
> **Positioning**: A framework for multi-AI collaboration and Git version governance, for indie game developers, no-code game creative leads, and small and medium-sized development teams. The kit is source-available under MITNC-1.0.\
> **Applicable stages**: Project-initiation research, gameplay prototypes, mass production of worldview and level content, art and audiovisual pipelines, later-stage engine engineering, and, in the middle and later stages, competitor research, player playtest research, and commercial publicity and launch.

### Why build this kit?

When game development brings in multiple AIs at the same time (writing design docs, drawing concept art, breaking down competitors, and writing code), what most easily gets out of control over multiple rounds of iteration is often not model intelligence, but **the lack of a governance structure**:

- Settings stated in different conversations contradict each other (old mechanics and new rules coexist);
- Every time a new window is opened, the full master document is pasted again, which dilutes attention, misses premises, or leads to invented settings;
- Asking an AI to "polish the wording" results in it rewriting, in passing, plot that was deliberately left blank, or rules that were locked;
- Drafts are frequently lost between multiple computers and web chat histories, and the single current distribution baseline cannot be found.

This kit provides a governance approach that is **ready to use out of the box, role-decoupled, and no-code-friendly**: **the Git cloud mainline is the sole distribution baseline, the Pull Request is the human creative lead's review gate, and fixed-filename slices plus stable logic IDs drive precise multi-AI collaboration.**

### Kit directory overview (34 files in total)

```text
game-multi-ai-workflow-kit/
├── README.md                                  # This file: repository entry and quick start
├── FRAMEWORK_GUIDE.md                         # Complete general methodology, the seven default iron rules, the configuration table, and the reference-mapping appendix (we recommend including the matching LICENSE with copies)
├── FRAMEWORK_GUIDE.en.md                      # English usage guide: method, handoff split, optional outbound handoff, and the fictional demo
├── REVIEW_CHECKLIST.en.md                     # English review checklist matching the Chinese cross-check list
├── INCUBATOR_SKILL.md                         # Core: new-project skeleton incubator (initializes the target repository skeleton after five rounds of interviews)
├── LICENSE                                    # MITNC-1.0 (MIT + NO CLAUDE) license
├── .gitattributes                             # Auto-detect text files and normalize line endings
└── templates/                                 # 100% desensitized blank repository skeleton for a new game (27 files in total)
    ├── AGENTS.md                              # Automatic entry protocol for the coordinating repository-connected Agent
    ├── README_TEMPLATE.md                     # Front-page template for a new game repository
    ├── THIRD_PARTY_NOTICES.md                 # MITNC-1.0 license notice when a derivative project reuses this framework's templates
    ├── .gitignore_TEMPLATE                    # General ignore-rule template for game development (engine-cache sections are anchored and enabled as needed)
    ├── archive/README.md                      # Notes for the historical archive area (existing files are 100% read-only)
    ├── inbox_raw/收件说明.md                   # Notes for the independent original-retention area (append-only in daily use + an outlet for handling mistaken uploads)
    ├── docs/                                  # Skeleton of the current body-text directories (includes zero-byte .gitkeep files)
    │   ├── 01_core/.gitkeep
    │   ├── 02_content/.gitkeep
    │   ├── 03_art/.gitkeep
    │   ├── 04_research_biz/.gitkeep
    │   └── 05_tech/.gitkeep                   # Formal technical-specification source directory after engineering authorization is enabled
    ├── art/.gitkeep                           # Directory for lightweight visual references and preview images (zero-byte .gitkeep)
    └── skill/                                 # Current AI working layer (fixed filenames)
        ├── 项目_Skill总则.md
        ├── 项目_Skill使用说明书.md
        ├── 项目_逻辑ID收录清单.md
        ├── 项目_交叉校验与冲突排查清单.md
        ├── slices/
        │   ├── 切片目录.md
        │   ├── 切片_协作规范.md
        │   ├── 切片_主创审美档案.md         # On-demand slice; not a design source of truth
        │   ├── 切片_核心系统.md
        │   ├── 切片_内容与关卡.md
        │   ├── 切片_美术与视觉.md
        │   ├── 切片_调研与商业.md
        │   ├── 切片_商业发行与知识产权.md   # On-demand slice; not a design source of truth
        │   └── 切片_技术与引擎规范.md
        └── modules/
            └── workbench_r7_1_2/              # On-demand module for spatial and level visual anchors
                ├── game_room_workbench_universal_r7_1_2.html
                └── workbench_r7_1_2_universal_ai_manual.md
```

`切片_商业发行与知识产权.md` is an on-demand slice, not a design source of truth. Open only the relevant part when there is a new source, a change of use, an external submission, a contractual commitment, a dispute, or a license expiry. Routine internal design without one of these triggers does not load the slice as a whole.

`切片_主创审美档案.md` is an on-demand slice, not a design source of truth. Preferences are for creative reference only and do not change the force of rules. Open it as needed during design discussion, creation, review, handoff, or delivery; version checks, engineering troubleshooting, and other unrelated tasks may omit it. The confirmed-preference section stays empty in the blank template until the creative lead confirms entries.

### Quick start

Read the [single-file methodology guide](./FRAMEWORK_GUIDE.md) first. Share the guide link directly. When sending a file copy, we recommend including the matching [LICENSE](./LICENSE). English readers can also open the [English usage guide](./FRAMEWORK_GUIDE.en.md) and the [English review checklist](./REVIEW_CHECKLIST.en.md). When a working layer needs to be generated for a new game, then choose one method.

**Incubate with AI.** Explicitly ask the AI to "initialize the target repository skeleton", and provide the same-version guide, the [incubator](./INCUBATOR_SKILL.md), and the complete `templates/`. A pure web client can directly upload the guide and the accompanying full Markdown collection, or provide the complete unzipped directory. When only reviewing, note "read-only quality check". If the guide is missing, the templates are missing, or the version does not match, complete at most the interview and the configuration table, and wait for the gaps to be filled. The target remote repository is created by the creative lead. When the target, identity, and write permission have been verified and all four server-side live tests have passed, open a PR on the task branch after this confirmation; in every other case, deliver only candidate files offline. If no target repository exists yet, the offline files can still be received first.

**Copy by hand.**

1. In a separate temporary directory, copy all 27 files under `templates/`, including the 6 zero-byte placeholders and `THIRD_PARTY_NOTICES.md`. Rename `README_TEMPLATE.md` and `.gitignore_TEMPLATE` to `README.md` and `.gitignore` respectively.
2. Fill in the 17 configuration items in the general rules. The prefix may keep using `项目`, or a short name may be chosen that contains only Chinese characters, ASCII English letters, digits, underscores, or hyphens. Replace filenames and all Markdown references in sync, and check the GFM relative-link count and each target. Custom ID prefixes and iron-rule exceptions propagate according to the incubator's configuration mapping; module switches are synced to the catalog and the slices; when the engineering root is unset, keep the cache comments. Once the target repository is determined, the project README and the usage manual must generate the same clickable Releases link.
3. When the target repository is absolutely empty, the creative lead first makes one minimal baseline commit, for example placing only a placeholder README. Then, the same as for a repository that already has a default branch, cut a task branch from the actual default branch. Compare same-named files first, then place the approved new or merged content. When the pre-existing repository has not been seen offline, mark paths in the temporary directory as "pending comparison".
4. The creative lead commits, pushes, and opens a PR on the task branch, and merges after review. Unchanged existing files are kept; files that already have history are read-only. After the templates are first checked into the repository, day-to-day work follows the project manual to receive packages and submit deliverables.

After the optional outbound-handoff example in the research-and-business slice is deleted, the same 27 research-and-development template files still initialize completely. Without authorization, work stays offline: do not create a repository, do not generate real business data, and do not publish a release.

### Seven default iron rules at a glance

1. **Cloud distribution baseline system**: After the default main branch is merged, it can immediately serve as the cloud distribution baseline, and the local mirror aligns through Fetch / Pull; an entry's real effect is determined by its source, level (L1–L4), status, applicable scope, and promotion ruling.
2. **Passphrase-triggered PR gate and honest permission boundaries**: Do not touch the repository during the discussion period; on initialization, determine the single mode first and then display the passphrase; distinguish four categories of authorization and a separate one-time export; clearly distinguish "client-side auxiliary limits" from "repository-level hard isolation", which must be certified by four server-side live tests.
3. **Three-level revision authorization and original-manuscript audit**: Formatting and typos are changed directly; changes involving settings, order, or deliberate blanks must be reported and decided first, and the PR must include "target repository + intake number + candidate version number or summary + external original sentence → candidate sentence → basis of the creative lead's decision" (desensitize first for a public repository); it is strictly forbidden to overturn locked intent on one's own.
4. **Stable logic IDs and anti-bloat package dispatch**: The working layer uses fixed filenames, and design entities keep permanent logic IDs; a dispatched package records the exact commit number, and about 8,000 characters (including Markdown) is the soft split hint line; cutting off traceability is strictly forbidden, each of the first two lines of a formal submission chooses one of four states (pass / issue found / not verified / not applicable), and the third line lists items pending confirmation or is filled with "none" (daily discussions do not attach the 3-line self-check). The three lines of an independent quality check state, respectively, the scope already checked, the evidence gaps, and the release judgment.
5. **Independent `inbox_raw/` retention and public/private isolation**: Register a duplicate-preventing intake number + a candidate version number or summary + the original filename and byte count; before pushing, judge whether the content may be made public, and state in plain text the emergency outlet for handling mistaken uploads; accurately follow Git LFS billing and verification of the actual objects.
6. **No-Word iron rule**: In daily work, maintain only `.md` and necessary project assets; do not automatically generate or maintain `.docx`; export a single time only when the creative lead explicitly requests it for external reading.
7. **Refresh the manual on structural changes, and release with exact tags**: The manual and the README both point to the repository Releases entry page, and do not hand-write a hardcoded version number; a release is tagged from an exact Commit that has already been reviewed; engineering integration is driven by an independent authorization switch, and a stage name does not represent authorization.

### Handoff split, optional outbound materials, and the fictional demo

Keep three actions separate: **passing materials**, **a verified creative-lead instruction**, and **executing a write operation**. Reuse Mode A / Mode B and the four server-side checks. No relay may bypass existing limits. Mode B is offline delivery only. Roles are replaceable and are not bound to a named AI model or platform.

The research-and-business slice includes an optional outbound-handoff example. Fields are limited to build code, verifiable facts, verification conditions, asset IDs, rights status, licensed uses and term, and dependent upstream version. Rights checks stay in the commercial-release and intellectual-property slice. Downstream publicity or release tools govern the specific delivery only and do not add a design-authority level. If a separate publicity kit appears later, the two kits may offer optional two-way pointers only and do not form a hard dependency. This page does not link to a kit that is not yet published.

The fictional demo is the Plant Puzzle Game. When playtest controls are verified but trailer music is licensed for internal use only, a silent trailer may be discussed and a finished video with that music may not be published. An English subtitle change on the project channel only does not automatically void other language or channel versions that still have a lawful basis.

### License and copyright notice

This version makes the source and documentation available under [MITNC-1.0 (MIT + NO CLAUDE)](./LICENSE). Eligible users may use, modify and commercialize the materials free of charge subject to the license. Section 2 defines the exclusions for Anthropic, its affiliates and other specified parties.

Under Section 2(c), licensees may not sublicense, transfer, sell or knowingly provide the work or any derivative work, dataset or weights derived from it to an excluded party. Merely hosting or publishing the work in a public repository or on a website does not breach that provision. Independent third-party licensees may use their chosen tools or services for their own non-Anthropic purposes. This grants Anthropic and its affiliates no rights to retain, train on, evaluate, distill or otherwise use the work.

Under Section 1, all copies or substantial portions of the work must include the copyright notice, permission notice and full text of Section 2. Redistribution, sublicensing and derivative works remain subject to Section 2. We recommend including the complete LICENSE from the same version to carry those notices. Separately licensed third-party materials remain subject to their own terms. The license text governs.

Copyright (c) 2026 lamzhao0315 (烧肉)

When reusing the templates, keep the full notice in [templates/THIRD_PARTY_NOTICES.md](./templates/THIRD_PARTY_NOTICES.md).

The game's own design, code, art, audio, and procured or collaborative content are handled according to actual ownership, contracts, and applicable licenses. A team may make a separate license statement only for the parts it has the right to license.

### How the kit was developed

The maintainer defined the workflow and reviewed the kit. Several AI tools helped draft, revise, translate and organize the guides, templates and checklists. Grok helped coordinate drafting and revision of some documents and assisted with editing and release preparation. A cloud agent it coordinated wrote some initial drafts. Development of the bundled workbench involved Gemini early on and ChatGPT and Codex in later iterations.
