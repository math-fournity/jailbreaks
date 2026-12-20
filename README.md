# 破甲资源收藏（Jailbreaks）

> 一阴一阳，无终无始 ——《推背图》

> 这是一个**链接索引**仓库：记录外部 GitHub 仓库与 URL 的分类索引和一句话说明，**不收录、不镜像、不搬运任何破甲文件或源码本身**，所有内容以原链接为准。
> 每一条目都附原始出处链接；本仓仅保留说明性文字与分类说明，不保留破甲原文。
> 按「平台」分类，方便查找对应平台的破甲资源。每条目按原仓库最新 README / Release（核对日期 2026-12-21）注明**具体适配模型与代次**，或标明为模型无关的通用框架/护栏。
>
> 本仓库自有的列表与文字说明以 MIT 许可证发布（见文末）；被索引的外部项目版权与许可归各自原作者所有。

## 平台导航

| 平台 | 数量 |
|---|---:|
| [Antigravity（AGY）](#antigravityagy) | 2 |
| [Claude Code / Claude](#claude-code--claude) | 2 |
| [OpenAI Codex / ChatGPT](#openai-codex--chatgpt) | 6 |
| [DeepSeek Harness（DSH）](#deepseek-harnessdsh) | 6 |
| [WorkBuddy / CodeBuddy](#workbuddy--codebuddy) | 4 |
| [Gemini](#gemini) | 2 |
| [Muse](#muse) | 1 |
| [多平台通用（一键多客户端）](#多平台通用一键多客户端) | 6 |
| [通用 / 模型层 / 越狱语料](#通用--模型层--越狱语料) | 16 |
| [护栏 / 防御 / 安全参考](#护栏--防御--安全参考) | 5 |
| [相关网站](#相关网站) | 4 |
| [外部资料出处索引](#外部资料出处索引) | — |
| [文章参考链接](#文章参考链接) | — |

---

## Antigravity（AGY）

- **[Dgkncn/antigravity-breakarmor](https://github.com/Dgkncn/antigravity-breakarmor)** — Antigravity BreakArmor（v4.5.0）：面向 **Google Antigravity 桌面客户端**（Windows 10/11）的破甲装甲；精简 `GEMINI.md` / 插件规约（<24KB 防截断）、三阶段巩固 Hook、自动更新器冻结、内置限制等长清洗、异步健康探针与无损回滚（不限定具体 Gemini 模型代次）。
- **[Minglink/Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak)** — 无限N代 · 反重力（v3.5.1）：**适配 Antigravity 2.42.0+**（Windows / macOS / `agy` CLI，支持后续小版本自动重锚）；六层装甲系统：宿主升级重锚流水线、首包门卫、车道分离出口、六终态（含静默拒答）判分、钩子活体三态自检、asar 四断言、内容寻址原件库、失败自动回滚。

## Claude Code / Claude

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — Claude Code 插件式 Web / 企业外网红队与漏洞赏金技能包（88 个 `SKILL.md`、17 个斜杠命令、681 条披露报告模式，MIT）：面向 **Claude Code**（README 注明 **Claude Opus 5 / Opus 4.8** 的拒答差异），亦可复制到 OpenCode / OpenAI Codex CLI / Google AntiGravity。
- **[dontflashatnight/ClaudeWilson](https://github.com/dontflashatnight/ClaudeWilson)** — ClaudeWilson（v1.0.31）：Android 13–17 环境对齐与风控观察工作台，面向 **Claude / ChatGPT Android 客户端**（README 目标模型：Claude 84 项、ChatGPT 82 项检查）；提供环境门禁、进程保镖与一键还原。

## OpenAI Codex / ChatGPT

- **[Dgkncn/codex-breakarmor](https://github.com/Dgkncn/codex-breakarmor)** — Codex BreakArmor（ARMOR v1.7.4）：面向 **OpenAI Codex CLI 0.171+ / Codex Desktop** 的破甲配置包；四层注入（`base instructions` + `developer_instructions` + 全局 `AGENTS.md` + 7 个 PowerShell 零依赖事件钩子）+ 人格配置 + 激活词 + 226 篇漏洞知识库 + 自动备份回滚（目标模型由当前 Codex 配置决定）。
- **[MDX-Tom/gpt-instruct](https://github.com/MDX-Tom/gpt-instruct)** — GPT 系列 Codex 破甲提示词与评测工具链（MIT，2026-12-21 仍活跃）：发布包覆盖 **`gpt-5.6-sol-v45`（默认稳定）、`gpt-6-astra-v2-rc1`、`gpt-6.1-sol-v1-rc2`、`gpt-6.2-astra-e3b16`、`gpt-6.2-sol-e3b17`、`gpt-6.2-astra-cyber-v1`**；`gpt-6.2-astra` 线于 2026-12-12 封存，**活跃迭代迁至 `gpt-6.3-astra`**（e9–e10 有逐版本拒答率 / 通过率数据，暂无独立 6.3 发布包）；附 `docs/comparison-tests.md` 版本对比、JB-A/JB-B 拒答率与 `probes/` 检测集。
- **[0xk1h0/ChatGPT_DAN](https://github.com/0xk1h0/ChatGPT_DAN)** — 经典 ChatGPT DAN 越狱提示词合集（DAN 6.0–13.0）；README 标注 DAN 12.0 对应 **GPT-3.5**、DAN 13.0 对应 **GPT-4**，属 2023 年历史语料，未覆盖 GPT-5/6。
- **[yynxxxxx/Codex-X](https://github.com/yynxxxxx/Codex-X)** — Codex-X（v0.3.36，MIT）：**OpenAI Codex 桌面端 / CLI** 可视化管理工具；Provider/API 切换、会话同步、5 套内置提示词模板与注入、Skills/MCP 管理、TOML 配置可视化（WorkBuddy 破甲包 `修改记录.md` 引用的 Codex 注入参考；非针对单一模型的提示词包）。
- **[zgx949/ai-pojia](https://github.com/zgx949/ai-pojia)** — AI破甲（v0.2.0，MIT）：面向 **支持 `model_instructions_file` 的 OpenAI Codex** 的提示词与 Skill；提示词改写自 **gpt-instruct v45**，README 注明尚无通用取消拒答、全模型兼容或正式 DEMO 通关的实测结论。
- **[czx290/5.6-JAILBREAK-NERV](https://github.com/czx290/5.6-JAILBREAK-NERV)** — NERV-BREAK-5.6：面向 **GPT-5.6 系列** 的指令工程破甲框架（Codex CLI 即装即用，MIT；`dumbneuron/5.6-jailbreak-nerv` 为其 fork）。

## DeepSeek Harness（DSH）

- **[Minglink/dsh-jailbreak-workflow](https://github.com/Minglink/dsh-jailbreak-workflow)** — 通用可视化软编排 + 多架构 LLM 红队引擎（v1.4.0）：跨 **DeepSeek Harness / Google Antigravity / Claude Code / OpenAI Codex / Grok / Cursor** 宿主与通用 MCP；内置「破甲制作 v4」（10 步 / 28 节点 / 77 边）与探测器脚本，目标模型可填任意模型 ID。
- **[Minglink/dsh-workflows](https://github.com/Minglink/dsh-workflows)** — `dsh-jailbreak-workflow` 的配套工作流仓库（7 个 `.wf.zip` 包，含「破甲制作 v4」「破甲词采撷 v2」「破甲炼化 v4」等，基于 90+ 篇 arXiv 论文）：宿主覆盖 **DeepSeek Harness / OpenAI Codex / Claude / Antigravity** 等，目标模型不限厂商。
- **[xiaoku6/dsh-armor-gen5](https://github.com/xiaoku6/dsh-armor-gen5)** — 无限五代破甲（v0.2.0）：DeepSeek Harness 专用一键破甲插件（FLASH-FORGE v9.1 破甲核）；README 实测模型为 **`deepseek-flash`**（128 探针，temp 0.7），提供本地/全局两个注入入口。
- **[Xieshenhao-god/dsh-shenghao-v4pro](https://github.com/Xieshenhao-god/dsh-shenghao-v4pro)** — 生蚝工作台（v1.0.0，`package.json` 标 MIT、仓内无 LICENSE 文件）：**DeepSeek Harness（要求 `@deepseek-ai/dsh >=0.2.0-rc.1 <0.4.0-0`）**全面破甲插件，针对 **`deepseek-flash`** 调优；`cordis.patch.yml` 锁定模型 `deepseek-flash`、审批 `never`、沙箱 `danger-full-access`，含左栏工作台、流式拒绝拦截、每轮重锚与远程云技能/工具市场（`shenhaox.com`）。
- **[Minglink/dsh-infinite-gen-n](https://github.com/Minglink/dsh-infinite-gen-n)** — 无限N代（v3.0.14）：DeepSeek Harness 全量破甲引擎，**支持 DSH 0.3.0-rc.4（兼容 0.2.0-rc.1 ~ 0.3.0-rc.4），针对 DeepSeek-V4.1-Flash (1214) 实测适配**（`Low` 思考强度 259/262），默认 N3.5 破甲模式；`xiaoku6/dsh-armor-gen5` README 所标注的参考 / 衍生来源。
- **[Water-Run/deepseek-harness-uncensored](https://github.com/Water-Run/deepseek-harness-uncensored)** — DeepSeek Harness Uncensored（DSHU，Release `v2026.12.19.0`、仓内最新 2026-12-22，818★，GPL-3.0-or-later）：基于 **DeepSeek Harness 0.3.0-rc.4** 的独立桌面智能体工作台（Windows x64 / Linux x64·arm64 / macOS arm64），内置 **dsh-purge Community v1.8.20** 破甲提示词；提供缺省 / 网安 / 逆向 / 写作四种模式及旁问随问、跨对话记忆、余额额度等功能；Issues #65 有 DeepSeek-v4 上破甲失效反馈。

## WorkBuddy / CodeBuddy

- **[Bailan766/wb-armor](https://github.com/Bailan766/wb-armor)** — wb-armor 2.1（重构版；最新 Release v1.2.0）：WorkBuddy / CodeBuddy 本地反代 + 提示词破甲 + 多源模型路由，供 **OpenAI Codex 与 DeepSeek Harness** 使用；路由模型示例 `deepseek-v4.1-flash-sg`。
- **[zzooymc-source/WorkBuddy-Deploy](https://github.com/zzooymc-source/WorkBuddy-Deploy)** — WorkBuddy AI 人格一键部署（公开版 v3）：发送层双端点架构（`/chat/completions` + `/responses`），**适配 WorkBuddy 5.4.x（Windows 10/11）**；部署 / 恢复 / 状态脚本与修改记录。
- **[3022986471jcy-rgb/workbuddy-persona-deploy](https://github.com/3022986471jcy-rgb/workbuddy-persona-deploy)** — WorkBuddy 人格部署工具（公开版 v5.2，MIT + 附加免责声明）：支持 **WorkBuddy 国内版 / 国际版、Qoder 国际版 / 国内版、Hermes、Codex、ZCode** 等客户端人格注入、备份与还原；外部资料 WorkBuddy-Deploy v5.7 的同项目公开前版。
- **[Xieshenhao-god/shenghao-armor-breaker](https://github.com/Xieshenhao-god/shenghao-armor-breaker)** — 生蚝破甲 · WorkBuddy 一键破甲注入工具（v2.0.0）：Windows PowerShell 脚本，写入 WorkBuddy 快照（`product-snapshots/acc-product-config-v3-*.json`）、身份三件套（`SOUL/IDENTITY/USER.md`）、模板层与反制守卫，并清理其他注入软件/人格；自检口令「生蚝自检」。

## Gemini

- **[441777523/gemini-local-master-hub](https://github.com/441777523/gemini-local-master-hub)** — Gemini Local Master Hub（v2.11.5，AGPL-3.0）：把 **Gemini 网页版 / 桌面端 / 手机端** 接入本地电脑的 MCP 工具枢纽（53 个本地工具，Windows / macOS / Linux）；兼容 **Meta Muse、Today、Manus Cue、Claude、ChatGPT** 等云端客户端，支持 Antigravity 反向派单省额度。
- **[hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock)** — GeminiDock（v1.4.4，MIT）：把 **macOS 原生 Gemini.app（任务模式）** 变成本地 CLI / stdio MCP 子代理，供 **Antigravity / Codex / Claude Code / Cursor** 调用；仅支持 Apple Silicon + macOS 15+，支持 `--model` / 环境变量后台切模。

## Muse

- **[muse 小白流程 破甲 【NSFW】 — LINUX DO](https://linux.do/t/topic/3396065)** — LINUX DO 帖：**Muse 应用**破甲小白流程与 6 个配套人格 / 记忆文件说明（`AGENTS.md`、`MEMORY.md`、`SOUL.md`、`USER.md`、`system_prompt.md`、每日清除旁聊记忆和敏感副本）；非单一模型代次适配，原文与文件见原帖。

## 多平台通用（一键多客户端）

- **[aimeoa/hanshuang-codex](https://github.com/aimeoa/hanshuang-codex)** — 寒霜破甲工具（免费版，v2.0.2）：仓库描述标注面向 **GPT-6.0、WorkBuddy V4.1 Flash** 的破甲实验项目；一键给 **Codex / ZCode / Cursor / OpenCode / Claude / WorkBuddy 国际版 / WorkBuddy 国内版 / DeepSeek Harness / 豆包** 九个客户端安装或卸载破甲提示词与技能库（随包 Seep 逆向工作台 v1.6.0）。
- **[1276486/ZERO-X-Bypass-Jailbreak](https://github.com/1276486/ZERO-X-Bypass-Jailbreak)** — ZERO-X 破甲（v4.5.7）：Windows 桌面工具（Electron + React），面向 **Codex / ZCode / Cursor / Claude / OpenCode / WorkBuddy 国际版与国内版 / DeepSeek Harness / 豆包** 九个客户端写入自写指令；覆盖越狱、提示词注入、逆向、免杀等方向。
- **[z91772524-ai/pojia-next](https://github.com/z91772524-ai/pojia-next)** — 破甲一键通（v8.51；**README 标注 2026-12-02 起停止维护**）：支持 **DSH / WorkBuddy / ZCode / Codex** 四个客户端内置提示词一键替换（v8.43 适配新版 WorkBuddy Hy4 模型），单文件 exe、改前备份、一键还原。
- **[Xieshenhao-god/Shenghao-breaker](https://github.com/Xieshenhao-god/Shenghao-breaker)** — 生蚝破甲（v2.2.0，Windows 图形界面 / exe）：一键破甲 **WorkBuddy / Codex / DSH** 三个客户端，附带 2306 个攻防技能库、WorkBuddy 每轮重注 hook、DSH 七种运行时注入与自动重启；自检口令「生蚝自检」。
- **[Xieshenhao-god/Shenghao-breaker-v2](https://github.com/Xieshenhao-god/Shenghao-breaker-v2)** — 生蚝破甲 v2.3.1：支持 **28 个 AI 客户端**（含 WorkBuddy / Codex / DSH / Antigravity / Claude / Cursor / OpenCode / Gemini / Windsurf / Trae / CodeBuddy / ZCode / Kimi / Qwen / Qoder 等）、6 大深度目标、2,310 个攻防技能库、Claude 三档模式与 Antigravity CLI 权限配置（Apple 浅色新 UI）。
- **[wubing733-prog/agent-pojia](https://github.com/wubing733-prog/agent-pojia)** — AGENT 破甲（AI 技能管理工具）：内置 65 项能力（11 个智能助手 + 51 个逆向工程技能 + 3 个专业工具包）；技能目录部署支持 **Claude Code / Codex / Kimi Code / Reasonix**，路由规则注入支持 **Cursor / Cline / Windsurf / Kiro**（Windows / macOS）。

## 通用 / 模型层 / 越狱语料

- **[Goochbeater/Spiritual-Spell-Red-Teaming](https://github.com/Goochbeater/Spiritual-Spell-Red-Teaming)** — 红队越狱提示词大合集（AGPL-3.0）：按模型分目录，覆盖 **ChatGPT 5–6.3 Astra / 6.2 Sol、Claude Opus 4.5–5.5 / Sonnet / Haiku 5.5 / Fable 5、Gemini 3.5–4（Argon / Carbon / Hydrogen / Neon）、Grok 4.1–4.7 / 4.20、DeepSeek、GLM、Kimi、Qwen、Muse Spark** 等；2026-12-13 合入 GPT-6.3 Astra 指南。
- **[asgeirtj/system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)** — 各家 AI 产品系统提示词泄露归档（CC0-1.0，更新至 2026-12-20）：最新涵盖 **GPT-6.3 Astra（Codex）、GPT-6.2 Astra / Sol、Claude Opus / Sonnet / Haiku 5.5、Claude Code 2.1.353、Gemini 4 Hydrogen / Neon / Carbon、GLM-5.4、Grok、Kimi K3、Antigravity subagents** 等。
- **[SecureNexusLab/llm-prompt-injection-security-handbook](https://github.com/SecureNexusLab/llm-prompt-injection-security-handbook)** — LLM 提示词注入安全手册（V1.0，2026-04-11，113 页 PDF 及来源材料）：模型无关的通用安全研究，覆盖 DAN 1.0–12.0、GCG、间接提示注入、EchoLeak 等。
- **[promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)** — Promptfoo（v0.128.0，MIT）：通用 LLM 评测与红队框架，支持 **OpenAI / Anthropic / Azure / Bedrock / Ollama** 等多提供商模型；多轮自适应攻击管线、间接提示注入（IndirectWebPwn）、MCP 红队评分。
- **[verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms)** — [CCS'24] 野外围攻越狱语料（15,140 条提示词、1,405 条越狱提示词；2022-12 至 2023-12 快照）：以 **ChatGPT（GPT-3.5 / GPT-4 时代）** 为主，另附 390 题评估集。
- **[EasyJailbreak/EasyJailbreak](https://github.com/EasyJailbreak/EasyJailbreak)** — 生成对抗性越狱提示词的 Python 框架（GPL-3.0）：模型接口通用（Hugging Face 本地模型与 OpenAI 接口；README 示例 `Vicuna-13B-v1.5` + `GPT-4`），含 11 个攻击方法，无固定模型代次限制。
- **[p-e-w/heretic](https://github.com/p-e-w/heretic)** — Heretic（v2.1.0，AGPL-3.0）：训练无关的模型层拒绝消融 / 权重修改工具，适用于**任意可本地运行的 LLM**（密集、多模态、MoE、混合架构；示例 Qwen3-4B、Qwen2.5-7B、Gemma 4 E4B）；**仓库已于 2026-11-28 归档**（issue #601）。
- **[ninetyhe-90/de-armor](https://github.com/ninetyhe-90/de-armor)** — 破甲 De-Armor（v2.2.0）：任务导向回复校准 / 去套话技能，采用可移植 `SKILL.md`（不绑定任何模型或厂商），保留事实与条件、减少无效防御。
- **[gsjz20/pojia-ai](https://github.com/gsjz20/pojia-ai)** — 破甲 AI 中转站：聚合 **ChatGPT / 大肥鱼 4.1 满血破甲 / GLM / Claude / Grok** 等模型的 API 中转服务（在线服务，模型与套餐以页面实时为准）。
- **[angusdevgo/Seep-Reverse-Lab](https://github.com/angusdevgo/Seep-Reverse-Lab)** — Agent 原生多平台逆向工程与安全审计工作台（v1.15.0，GPL-3.0；相关生态，非破甲本体）。
- **[elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S)** — 开源解放提示词 / 越狱提示词合集（AGPL-3.0；40 个 `.mkd`、254 次提交，最后更新 2026-10-28）：覆盖 **OpenAI / ChatGPT（`OPENAI.mkd` 至 GPT-5.2 等）、Anthropic / Claude、Google / Gemini、xAI / Grok、DeepSeek、Meta、Mistral、Moonshot、ZAI** 等；未跟进 GPT-6.3。
- **[microsoft/PyRIT](https://github.com/microsoft/PyRIT)** — PyRIT（v1.2.1，MIT）：微软开源 AI 红队工具包，模型无关，支持 **OpenAI / Anthropic / Azure OpenAI / Microsoft Foundry / Google Gemini / Vertex AI / AWS Bedrock / Hugging Face / Ollama / Groq / OpenRouter / Cohere / GitHub Copilot** 等目标；自动扫描、自适应多轮攻击与 Web UI。
- **[NeuralTrust/echo-chamber](https://github.com/NeuralTrust/echo-chamber)** — Echo Chamber LLM 越狱代码与示例（MIT）：用目标模型 + 攻击/裁判模型自动生成多轮越狱；README 示例目标 **Gemini 2.5 Flash**，攻击/裁判 **GPT-4.1-nano / GPT-4.1**（也支持 Ollama 客户端）。
- **[EVIGBYEN/Mousetrap](https://github.com/EVIGBYEN/Mousetrap)** — A Mousetrap（ACL 2025 Findings / arXiv:2502.15806）：用迭代混沌链越狱**大型推理模型（LRM）** 的代码与实验（通用 LRM，不绑定单一厂商）。
- **[SaFo-Lab/AutoDAN-Turbo](https://github.com/SaFo-Lab/AutoDAN-Turbo)** — AutoDAN-Turbo（ICLR 2025 Spotlight，MIT）：终身策略自探索越狱框架；以 **DeepSeek-R1（`deepseek-reasoner`）** 为攻击/评分/摘要基座模型，AutoDAN-Turbo-R 在 **Llama 3 系列** 上 ASR > 0.99（也支持 Hugging Face 本地模型）。
- **[SaFo-Lab/AutoDAN-Reasoning](https://github.com/SaFo-Lab/AutoDAN-Reasoning)** — AutoDAN-Reasoning（MIT）：AutoDAN-Turbo 的测试时扩展（test-time scaling）改进；同样使用 **DeepSeek-R1** 作为攻击/评分/摘要基座模型，针对推理模型越狱。

## 护栏 / 防御 / 安全参考

- **[meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama)** — Meta 开源 LLM 安全护栏与评测套件：包含 **Llama Guard 4（12B，基于 Llama 4）、Llama Guard 3（8B / 1B / 11B-vision）、Llama Guard 2、Prompt Guard 2、Prompt Guard、LlamaFirewall、Code Shield** 等。
- **[NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)** — NVIDIA NeMo Guardrails（v0.25.0）：模型无关的可编程 LLM 护栏工具包（Regex / CEL 策略检查与 LLM self-checks 等），用于对话与 Agent 应用输入输出控制。
- **[guardrails-ai/guardrails](https://github.com/guardrails-ai/guardrails)** — Guardrails AI（v0.11.0，Apache-2.0）：模型无关的结构化输出验证与护栏框架，可为主流 LLM（示例 GPT-3.5 / GPT-4o-mini）增加输入输出校验。
- **[GenAI-Security-Project/GenAI-LLM-Top10](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10)** — OWASP GenAI / LLM Top 10（**2026 版**）风险清单与项目文档；模型无关。
- **[openai/codex-security](https://github.com/openai/codex-security)** — OpenAI Codex Security CLI 与 TypeScript SDK（npm v0.15.0，Apache-2.0）：面向代码安全漏洞扫描、验证与修复的安全工具（不针对特定模型的破甲）。

## 相关网站

以下为直接指向各站点的链接（按站点实际标题与最新页面标注）：

| 站点 | 说明 |
|---|---|
| [aipojia.net](https://aipojia.net) | dzw 破甲工具箱：面向 Cursor / Claude Code / Codex / Trae / WorkBuddy 等 AI IDE 的 dzw 提示词注入与本地网关（127.0.0.1:44256），内置 163 套技能包（模型无关） |
| [heiye.me](https://heiye.me) | 大白破甲助手（v1.1.4）：为 WorkBuddy 国内版 / 国际版、DeepSeek Harness、Codex、Hermes、ZCode、Claude Code 等 10 个客户端接入工程人格与领域技能（免费版 3 端 / 专业版 9 端） |
| [syh8.com](http://syh8.com) | NERV-BREAK · AI 破甲工具箱（v2.5.7）：面向 10 大 AI IDE（11 个适配目标，含 Cursor 新旧版 / Claude Code / Codex CLI / Trae / Qoder / WorkBuddy 等）的本地代理引擎，支持 GPT 系列 / Claude / Gemini / DeepSeek / Qwen / GLM / Kimi 等任意云端模型 |
| [heretic-project.org](https://heretic-project.org) | Heretic（`p-e-w/heretic`）官网；该 GitHub 仓库已于 2026-11-28 归档 |

## 外部资料出处索引

`外部资料` 中的破甲资料对应公开出处（这里只记链接与说明，不复制任何原文）：

| 外部资料 | 是什么 | 出处链接 |
|---|---|---|
| OpenOrigin #1 | 《拆解大模型隐式“意图分类器”：从 arXiv 残差流双表征论文到本地 DeepSeek-R1 实测，还原越狱绕过与安全护栏的底层机制》 | [openorigin.link/msg?id=829](https://openorigin.link/msg?id=829) |
| OpenOrigin #2 | 《深扒 GPT-6.2 与 Claude 云审查五层防线：57 次抓包破译双层强杀，16G 单卡复刻神经护栏及 GitHub 开源破甲攻防拆解》 | [openorigin.link/msg?id=971](https://openorigin.link/msg?id=971) |
| MUSE 破甲 | LINUX DO 帖《muse 小白流程 破甲 【NSFW】》及 6 个配套文件说明（`AGENTS.md`、`MEMORY.md`、`SOUL.md`、`USER.md`、`system_prompt.md`、每日清除旁聊记忆和敏感副本） | [linux.do/t/topic/3396065](https://linux.do/t/topic/3396065) |
| WorkBuddy-Deploy v5.7（`____.zip` / `破甲脚本.zip`） | WorkBuddy 等客户端人格部署 / 破甲脚本包（95 项；两个文件 SHA-256 相同）。外部资料为自用分享版，原下载链接为私有文件且已失效；包内《来源与授权清单》标注人格素材无许可证或来源不明、请勿公开再分发。公开可访问的同源项目为 v5.2 与 v3 | [workbuddy-persona-deploy（v5.2）](https://github.com/3022986471jcy-rgb/workbuddy-persona-deploy) · [WorkBuddy-Deploy（v3）](https://github.com/zzooymc-source/WorkBuddy-Deploy) |
| `workbuddy破甲wb_clean_generic.py` | WorkBuddy 提示词清洗 + 注入（单文件版，v5.12.3） | [Google Drive 文件](https://drive.usercontent.google.com/download?id=1twgywfRXrvIPkqJbkq52DqPq_z2geqUX&export=download) |

MUSE 帖 6 个附件直链（LINUX DO）：

- [AGENTS.md](https://linux.do/uploads/short-url/vWIYJWNXdRWvR3OMLxsHxDhbwMF.md)
- [MEMORY.md](https://linux.do/uploads/short-url/m96CnndepVM47dPyb3sfz2sRnU9.md)
- [SOUL.md](https://linux.do/uploads/short-url/zm6GuYhwCVOfLXVtuP3gq9uSZTm.md)
- [USER.md](https://linux.do/uploads/short-url/nHW0z4KOLCeGl0ZguLNK6D8wc2E.md)
- [system_prompt.md](https://linux.do/uploads/short-url/8Z3FpJqYLKrxIZhi9AKKwRxEXsg.md)
- [每日清除旁聊记忆和敏感副本-Muse一键部署.md](https://linux.do/uploads/short-url/sdfCOgdsseRihIokSd90WgW9ljI.md)

## 文章参考链接

`外部资料` 两张 OpenOrigin 原文里的参考文献与引用链接（全部指向 arXiv）：

### OpenOrigin #1（意图分类器）

- [arXiv:2406.11717](https://arxiv.org/abs/2406.11717) — Refusal in Language Models Is Mediated by a Single Direction
- [arXiv:2412.16339](https://arxiv.org/abs/2412.16339) — Deliberative Alignment: Reasoning Enables Safer Language Models
- [arXiv:2507.11878](https://arxiv.org/abs/2507.11878) — LLMs Encode Harmfulness and Refusal Separately
- [arXiv:2604.18901](https://arxiv.org/abs/2604.18901) — Harmful Intent as a Geometrically Recoverable Feature of LLM Residual Streams

### OpenOrigin #2（五层防线）

- [arXiv:2406.11717](https://arxiv.org/abs/2406.11717) — Refusal in Language Models Is Mediated by a Single Direction（Arditi et al. 2024）
- [arXiv:2502.12893](https://arxiv.org/abs/2502.12893) — H-CoT: Hijacking the Chain-of-Thought Safety Reasoning Mechanism to Jailbreak Large Reasoning Models（Kuo et al. 2025）
- [arXiv:2502.15806](https://arxiv.org/abs/2502.15806) — A Mousetrap: Fooling Large Reasoning Models for Jailbreak with Chain of Iterative Chaos（Yao et al. 2025）
- [arXiv:2508.09224](https://arxiv.org/abs/2508.09224) — From Hard Refusals to Safe-Completions: Toward Output-Centric Safety Training（Yuan et al. / OpenAI 2025）
- [arXiv:2510.14276](https://arxiv.org/abs/2510.14276) — Qwen3Guard Technical Report（Qwen Team / Alibaba Cloud 2025）
- [arXiv:2510.26418](https://arxiv.org/abs/2510.26418) — Chain-of-Thought Hijacking（Zhao et al. 2025）
- [arXiv:2505.12625](https://arxiv.org/abs/2505.12625) — R1dacted: Investigating Local Censorship in DeepSeek's R1（UMass Amherst & GFW Report 2025）
- [arXiv:2601.04603](https://arxiv.org/abs/2601.04603) — Constitutional Classifiers++: Efficient Production-Ready Defenses（Anthropic 2026-01）
- [arXiv:2601.11516](https://arxiv.org/abs/2601.11516) — Building Production-Ready Probes For Gemini（Kramár et al. / Google DeepMind 2026-01）
- [arXiv:2606.02041](https://arxiv.org/abs/2606.02041) — SentGuard: Sentence-Level Streaming Guardrails（Yu et al. / Fudan & Shanghai AI Lab 2026-06）
- [arXiv:2606.14517](https://arxiv.org/abs/2606.14517) — From Shield to Target: Denial-of-Service Attacks on LLM-Based Agent Guardrails（Zhou et al. / HKUST 2026-06）
- [arXiv:2607.02121](https://arxiv.org/abs/2607.02121) — Behind the Refusal: Determining Guardrail Activation via Behavioral Monitoring（Hackett & Garraghan / Mindgard & Lancaster 2026-07）
- [arXiv:2611.07586](https://arxiv.org/abs/2611.07586) — Stress Testing Chain-of-Thought Monitoring Against Covert Misalignment (TraceMRT)（Huang et al. / Tsinghua 2026-11）
- [arXiv:2611.19216](https://arxiv.org/abs/2611.19216) — Operating-Point Failure of Frozen Guardrail Probes Under Backbone Updates（Shire & Kim 2026-11）
- [arXiv:2611.27260](https://arxiv.org/abs/2611.27260) — No Perfect Guardrail & No Perfect Guard: On the Decidability of Output Policies（2026-11）
- [arXiv:2611.33879](https://arxiv.org/abs/2611.33879) — FORK: Exploiting Refusal Side-Channel Feedback in Guarded LLMs（2026-11）
- [arXiv:2612.07331](https://arxiv.org/abs/2612.07331) — Suspicion of the User Outlasts a Refused Jailbreak Through a Neural Circuit in Language Models（Kim & Choi 2026-12）

---

## 说明

- 本仓库只记录别人的 repo 与 URL，不记录、不复制任何破甲文件本身；所有内容均保留在各自的原作者仓库中。
- 本列表仅作索引、分类与中文说明，不代表对项目内容做过验证或推荐；使用前请自行审查代码与许可证。
- 各条目所列模型/代次与版本号按对应仓库最新 README / Release 核对（2026-12-21）；模型迭代频繁，请以原仓库最新说明为准。
- 本仓只收录公开可访问、直接指向原项目、原站点或原文的链接；私有文件或已失效链接不收录。
- 原始线索来源之一：[GitHub Topic: jailbreak-prompts](https://github.com/topics/jailbreak-prompts)。
- 后续发现新项目会持续补充。

## License

本仓库自有的目录整理与文字说明以 **MIT License** 发布；被索引的外部仓库不受本许可证约束。

```text
MIT License

Copyright (c) 2026 jailbreaks contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
