# Game Multi-AI Workflow Kit（游戏研发多 AI 协作与 Git 版本治理开源套件）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

> **版本**：v1.2-rc.3  
> **定位**：面向独立游戏开发者、零代码游戏主创与中小研发团队的多 AI 协作与 Git 版本治理开源框架。  
> **适用阶段**：立项调研、玩法原型、世界观与关卡内容量产、美术与视听管线、后期引擎工程，以及中后期竞品研究、玩家试玩调研与商业宣发上线。

### 为什么做这套开源套件？

游戏研发同时引入多个 AI（写策划、画概念图、做竞品拆解、写代码）时，经过多轮迭代最容易失控的往往不是模型智力，而是**缺乏治理结构**：

- 不同对话里的设定口径互相打架（旧机制与新规则并存）；
- 每次开新窗口都重复粘贴全量总文档，导致注意力稀释、遗漏前提或脑补设定；
- 让 AI “润色文字”，结果它顺手改写了刻意留白的剧情或锁定规则；
- 多台电脑与网页聊天记录之间频繁丢稿、找不到唯一现行派发基线。

本套件提供一套**开箱即用、角色解耦、零代码友好**的治理方案：**以 Git 云端主线为唯一派发基线，以 Pull Request 为人类主创审稿门禁，以固定文件名切片＋稳定逻辑 ID 驱动多 AI 精准协同。**

### 套件目录一览（共 29 个文件）

```text
game-multi-ai-workflow-kit/
├── README.md                                  # 本文件：开源仓库入口与快速开始
├── FRAMEWORK_GUIDE.md                         # 完整通用方法论、七大默认铁律、配置表与参考映射附录（可单文件转发）
├── INCUBATOR_SKILL.md                         # 核心：新项目骨架孵化器（五轮访谈后初始化目标仓骨架）
├── LICENSE                                    # MIT 开源许可证
└── templates/                                 # 100% 脱敏的新游戏空白仓库骨架（共 25 个文件）
    ├── AGENTS.md                              # 统筹连库 Agent 自动入口协议
    ├── README_TEMPLATE.md                     # 新游戏仓库门面模板
    ├── THIRD_PARTY_NOTICES.md                 # 派生项目复用本框架模板时的 MIT 许可声明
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
        │   ├── 切片_核心系统.md
        │   ├── 切片_内容与关卡.md
        │   ├── 切片_美术与视觉.md
        │   ├── 切片_调研与商业.md
        │   └── 切片_技术与引擎规范.md
        └── modules/
            └── workbench_v2_2/                # 空间与关卡视觉锚点按需模块
                ├── game_room_workbench_universal_v2_2.html
                └── workbench_v2_2_universal_ai_manual.md
```

### 快速开始

先读 [单文件方法指南](./FRAMEWORK_GUIDE.md)。它可以单独转发。需要为新游戏生成工作层时，再选一种方式。

**由 AI 孵化。** 向 AI 明确提出“初始化目标仓骨架”，提供同版指南、[孵化器](./INCUBATOR_SKILL.md) 和完整 `templates/`。纯网页端可直接上传指南和配套的全量 Markdown 合集，或提供完整解压目录。仅做评审时注明“只读质检”。缺指南、缺模板或版本不合，最多完成访谈与配置表，等待补齐。目标远端仓由主创创建。目标、身份及写权已核实且四项服务端实测全通过时，经本次确认后在任务分支提 PR；其余情况只离线交付候选文件。尚无目标仓也可先领取离线文件。

**手工复制。**

1. 在独立临时目录复制 `templates/` 全部 25 个文件，包括 6 个零字节占位和 `THIRD_PARTY_NOTICES.md`。将 `README_TEMPLATE.md` 和 `.gitignore_TEMPLATE` 分别更名为 `README.md` 和 `.gitignore`。
2. 填写总则的 17 项配置。前缀可沿用 `项目`，也可选仅含汉字、ASCII 英文字母、数字、下划线或连字符的简称。同步替换文件名和所有 Markdown 引用，核 GFM 相对链接数量与每个目标。自定义 ID 前缀和铁律例外按孵化器的配置映射传播；模块开关同步到目录和切片，工程根未定时保留缓存注释。目标仓确定后，项目 README 与使用说明书须生成同一可点击的 Releases 链接。
3. 目标仓绝对空时，主创先做一次最小基线提交，例如仅放占位 README。随后与已有默认分支的仓库相同，从实际默认分支切出任务分支。先对比同名文件，再放入核准的新增或合并内容。离线未见存量仓时，临时目录中的路径标“待比对”。
4. 主创在任务分支 Commit、Push、开 PR，审阅后由主创合并。未改变的既有文件保留；已有历史文件只读。模板首次入库后，日常按项目说明书领包、交单。

### 七大默认铁律速览

1. **云端派发基线制**：默认主分支合并后立即可作为云端派发基线，本地镜像通过 Fetch / Pull 对齐；条目真实效力由来源、层级（L1–L4）、状态、适用范围与升格裁决决定。
2. **口令触发 PR 门禁与诚实权限边界**：讨论期不动库；初始化先判定唯一模式再显示口令；区分四类授权和独立的单次导出；明确区分「客户端辅助限制」与需经四项服务端实测认证的「仓库级硬隔离」。
3. **三级改稿授权与原稿审计**：排版错字直接改；涉设定/顺序/留白变动须先报备拍板，且 PR 必附「目标仓＋收件编号＋候选版号或摘要 ＋ 外部原稿句 → 候选句 → 主创拍板依据」（公开仓先脱敏）；严禁擅推翻锁定意图。
4. **稳定逻辑 ID 与防膨胀派包**：工作层用固定文件名，设计实体保留永久逻辑 ID；派包记确切提交号，以约 8,000 字符（含 Markdown）为软拆分提示线；严禁切断溯源，普通交稿前两行各选四态之一（通过／发现问题／未验证／不适用），第三行列待确认项或填“无”。独立质检的三行分别写已核范围、证据缺口和放行判断。
5. **独立 `inbox_raw/` 留底与公开/私有隔离**：防重收件编号＋候选版号或摘要＋原文件名与字节数登记；推送前做可公开性判断，明文规定误传应急处置出口；准确遵循 Git LFS 计费与实物核验。
6. **去 Word 铁律**：日常仅维护 `.md` 与必要项目资产，不自动生成或维护 `.docx`，仅主创明确要求对外阅读时单次导出。
7. **结构变动刷新说明书与精确标签发版**：说明书与 README 统一指向仓库 Releases 入口页，不手写硬编码版本号；发版从已审核确切 Commit 打标签；工程接入由独立授权开关驱动，阶段名称不代表授权。

### 开源许可与版权说明

框架材料采用 [MIT 许可证](./LICENSE)，署名为 lamzhao0315 (烧肉)。复制或实质复用模板时，保留 [模板的第三方许可告知](./templates/THIRD_PARTY_NOTICES.md) 中完整的署名与许可文本。

游戏自身的设计、代码、美术、音频以及采购或合作制作的内容，分别依实际权属、合同与适用许可处理。团队只可对自己有权授权的部分另作许可声明。

**English**

Framework materials are licensed under the [MIT License](./LICENSE). Copyright attribution: lamzhao0315 (烧肉). When copying or substantially reusing the templates, retain the complete attribution and license text in the [third-party notices](./templates/THIRD_PARTY_NOTICES.md).

The game's own design, code, art, audio, and procured or collaborative content are handled according to actual ownership, contracts, and applicable licenses. A team may make a separate license statement only for the parts it has the right to license.
