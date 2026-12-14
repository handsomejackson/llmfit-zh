# llmfit 中文教程：一台机器能跑哪些本地大模型？（实测）

> **非官方中文教程**。原项目 AlexsJones/llmfit（MIT），本教程与原作者无关。作者署名：y jango。
>
> 适用版本：GitHub Release **`llmfit v1.1.24`**（发布于 2026-12-13）｜实测日期：2026-12-14｜实测环境：Linux x86_64（Debian 13），无独立 GPU，Intel Xeon 8 核，系统 RAM 约 15.63 GB
> **图例**：标注「实测输出排版图」的，是把本机实测日志排版成图，**不是** TUI 界面截屏或屏幕录像。示意图、表格图另有标注。没实测的部分标「⚠️ 未实测」。
> 本次只测官方 Linux x86_64 发行包里的 CLI：system / doctor / hardware / fit / recommend / search / info / plan / diff / concurrency / storage，以及 `--ram` / `--profile` 覆盖。没有开交互式 TUI，没有下载 GGUF，没有启动 llama.cpp / Ollama，也没有测 cluster / bench / serve。

## 0. 先说结论：值不值得用？

想在本机跑开源大模型，第一步往往不是下载权重，而是问：**这台机器的内存和显存，到底扛得住多大的模型、哪种量化？** 官方文档、社区帖、经验口诀各说各的。llmfit 做的是另一件事：读你机器的 CPU / RAM / GPU，对照内置模型库打分，再用一张表或 JSON 告诉你「能跑哪些、大概多快、占多少内存」。

星数与热榜（可核验，2026-12-14）：我在 **08:19:55（Asia/Taipei）** 用 GitHub API 读取 `AlexsJones/llmfit`，星数为 **40,175**，forks **2,757**。同一天它出现在 GitHub Trending（Today）列表中（页面可见「stars today」量级约数百）；本周周榜页面也收录了同仓库。此处不把第三方榜单写成「GitHub 官方周榜名次」。

我的实测结论：

- **不必克隆源码。** 从 GitHub Releases 下载 `llmfit-v1.1.24-x86_64-unknown-linux-gnu.tar.gz`，官方附带 `.sha256`；本机算出的 SHA-256 与清单一致（第 2 节）。crates.io 上同版本为 **1.1.24**（下载量累计约 19,060）。GitHub `license` 字段与发行包内 `LICENSE` 均为 **MIT**；crates.io API 的 `license` 字段本次读到是 `null`，以仓库 LICENSE 文件为准（文中说明）。
- **CLI 开箱可用。** `--version` 输出 `llmfit 1.1.24`；`system` 正确识别 8 核 CPU、约 15.63 GB 总内存、无 GPU；`doctor` 给出可粘贴到 Issue 的诊断报告（第 3 节）。
- **适配表能跑通。** `llmfit --cli fit -n 12` 在本机列出 12 个「Good」候选（多为约 8B 量级、CPU / llama.cpp 路径），并提示另有 **5095** 个模型因 backend 不兼容被隐藏；`recommend --json`、`info`、`plan --context 8192`、`diff`、`concurrency`、`storage` 均有可读输出（第 4–8 节）。
- **可模拟别的机器。** `--ram 32G` 与 `--profile nvidia-rtx-4090` 会改容量再重新打分；但内置 profile **不带 VRAM 数值**，本机无 GPU 时 profile 只会抬高 RAM，不会凭空变出显卡（第 7 节，务必注意）。
- **有边界。** 交互 TUI、Web Dashboard、`download` / `run` / `serve` / `bench`、cluster、`update` 拉新模型库、以及真正装上 llama.cpp 后的实测 tok/s，本次都没有做（⚠️ 未实测）。

一句话：**如果你只想先搞清楚「这台机器适合哪些本地模型」，官方 Release 二进制值得装，`system → fit → info → plan` 这条只读链路也确实通了；如果你要的是一键下载权重并开聊，还需要另装推理后端（本次没走到那一步）。**

## 1. 它是什么？

![示意图：llmfit 的工作方式](images/00-map.png)

llmfit 是一个**把硬件规格映射到本地 LLM 候选集**的开源 CLI（默认还可进 TUI）。它检测 CPU 核数、系统内存、（若有）GPU / VRAM，再按质量、速度、贴合度、上下文等维度给模型库打分，输出表格、JSON 或 CSV。

常用入口：

- `llmfit system` / `doctor`：看硬件与诊断报告
- `llmfit --cli fit` / `recommend`：找「装得下」的模型
- `llmfit search` / `info` / `diff`：检索与对比
- `llmfit plan --context N <model>`：按上下文规划最低 / 推荐硬件
- `llmfit concurrency` / `storage`：并发会话与磁盘库容量粗算
- `llmfit download` / `run` / `bench` / `cluster`：下载、启动、基准、集群（⚠️ 本次未测）

上游仓库：`https://github.com/AlexsJones/llmfit`。文档分散在仓库 `docs/`（TUI、CLI、cluster、providers 等）。

| 对比项 | llmfit CLI | 凭经验口算 / 论坛帖 |
|---|---|---|
| 许可 | MIT（GitHub + 发行包 LICENSE 一致；crates.io license 字段为空） | — |
| 安装 | GitHub Release 二进制 / Homebrew / WinGet / crates.io（已实测 Release） | — |
| 输入 | 本机检测或 `--ram` / `--profile` 覆盖 | 口头「16G 内存能跑 7B」 |
| 输出 | 表格 / JSON / CSV + 量化建议 | 零散经验 |
| 下载与推理 | download / run / bench（⚠️ 未实测） | 另找工具 |

## 2. 核对发行包：版本与 SHA-256

不克隆 `AlexsJones/llmfit` 仓库。官方 README 给出多种安装方式，本次采用 **GitHub Releases 预编译包**（与教程环境一致的 Linux x86_64 gnu）：

```bash
VER=1.1.24
ASSET=llmfit-v${VER}-x86_64-unknown-linux-gnu.tar.gz
BASE=https://github.com/AlexsJones/llmfit/releases/download/v${VER}
curl -fsSL -o "$ASSET" "$BASE/$ASSET"
curl -fsSL -o "$ASSET.sha256" "$BASE/$ASSET.sha256"
sha256sum -c "$ASSET.sha256"
tar -xzf "$ASSET"
./llmfit-v${VER}-x86_64-unknown-linux-gnu/llmfit --version
```

结果：

- 版本输出：**`llmfit 1.1.24`**
- 官方 `.sha256` 内容：`021bfac46f80ca7b61f4f47992cf46fc320ac0786c08b0a3d1f080f6ee36a5f0  llmfit-v1.1.24-x86_64-unknown-linux-gnu.tar.gz`
- 本机复算：**一致（MATCH）**，文件大小 **8,695,283** 字节
- 发行包内附带 `LICENSE`（MIT，Copyright (c) 2026 Alex Jones）与简短 `README.md`
- crates.io：`llmfit` 最新稳定版 **1.1.24**，累计下载约 **19,060**；API 的 `license` 字段为 `null`（与 GitHub MIT 不一致处以仓库 LICENSE 为准）

其他安装入口（⚠️ 本环境未逐一重装验证）：Homebrew `brew install AlexsJones/llmfit/llmfit`、WinGet、Scoop、`curl …/install.sh | sh`、`cargo install llmfit`。

![实测输出排版图：发行包校验与版本](images/01-verify.png)

## 3. system、doctor 与帮助

```bash
./llmfit --help
./llmfit system
./llmfit system --json
./llmfit doctor
```

本机 `system` 摘要：

- CPU：Intel(R) Xeon(R) Processor，**8** 核
- Total RAM：**15.63 GB**；Available RAM：约 **10.1–10.3 GB**（随负载浮动）
- Backend：**CPU (x86)**；**GPU: Not detected**
- JSON 里 `providers.llama.cpp.available` 为 `false`（PATH 中无 llama.cpp）

`doctor` 打印可粘贴到 GitHub Issue 的报告：版本 1.1.24、OS linux x86_64、检测到的 `SystemSpecs`，以及 nvidia-smi / rocm-smi / vulkaninfo 等「不可用」段。Provider 安装探测：LM Studio / Docker Desktop / ollama 均为 false。

![实测输出排版图：system 与 doctor](images/02-system-doctor.png)

![实测输出排版图：全局帮助摘要](images/03-help.png)

## 4. fit 与 recommend：这台机器能跑什么？

默认会进 TUI。自动化与排版需要经典表格时，把 **`--cli` 写在子命令前面**：

```bash
./llmfit --cli fit -n 12
./llmfit fit --json -n 8 --codes
./llmfit recommend -n 5 --json --codes
```

`fit` 表格开头会复述硬件，并提示 **`(5095 models hidden — incompatible backend)`**——无 GPU 时大量偏 GPU / 其他 runtime 的条目被滤掉。本次 **Found 12 compatible model(s)**，前几名多为约 **8.2B**、`llama.cpp`、Mode **CPU**、Fit **Good**、估计约 **2.7 tok/s**、建议量化 **Q6_K**。例子（截自表格，完整日志见 `logs/fit-cli.txt`）：

- `deepseek-ai/DeepSeek-R1-0528-Qwen3-8B`（DeepSeek，Score 约 80）
- `unsloth/DeepSeek-R1-0528-Qwen3-8B-GGUF`
- 若干社区微调 / 蒸馏变体

`recommend --json` 结构含 `models[]` 与 `system`：每条有 `fit_level`、`run_mode`、`score_components`、`memory_required_gb`、`notes` 等，适合脚本消费。`--codes` 让 `fit_level` / `run_mode` 等变成机器码（如 `good`、`cpu_only`）。

![实测输出排版图：fit 经典表](images/04-fit.png)

## 5. search、info 与 diff

```bash
./llmfit search qwen
./llmfit info "deepseek-ai/DeepSeek-R1-0528-Qwen3-8B"
./llmfit diff "deepseek-ai/DeepSeek-R1-0528-Qwen3-8B" "Qwen/Qwen3-8B"
```

`search qwen` 报 **Found 4211 model(s)**（库很大，结果按表滚动；许多条目 Status 为 `--`，表示未按当前硬件做完整 fit 标注）。

`info` 对 `deepseek-ai/DeepSeek-R1-0528-Qwen3-8B` 给出：

- 参数 **8.2B**，默认量化 Q4_K_M，本机更推荐 **Q6_K**
- 上下文 **131072**；评分约 **79.7 / 100**（Quality 90 / Speed 11 / Fit 89 / Context 100）
- 资源：Min VRAM 4.2 GB；CPU 推理 Min RAM 4.6 GB、Recommended RAM 7.6 GB；磁盘约 6.6 GB（Q6_K）
- Fit：**Good**，CPU 模式，利用率约 **79.6%**
- GGUF 来源提示：unsloth / mradermacher；并提示可用 `llmfit download …`（⚠️ 下载未测）

`diff` 把两个模型并排：本次 DeepSeek-R1-0528-Qwen3-8B Score **79.5** vs Qwen3-8B **62.7（-16.8）**，二者在本机都是 CPU / llama.cpp / Good，上下文分别为 131072 与 40960。

![实测输出排版图：info](images/05-info.png)

![实测输出排版图：diff](images/06-diff.png)

## 6. plan、concurrency 与 storage

```bash
./llmfit plan --context 8192 "deepseek-ai/DeepSeek-R1-0528-Qwen3-8B"
./llmfit concurrency "deepseek-ai/DeepSeek-R1-0528-Qwen3-8B"
./llmfit storage
```

注意：`plan` **必须**带 `--context <TOKENS>`，否则直接报缺少参数。

`plan` 摘要（估计值，不是实测 bench）：

- Minimum：VRAM 6.4 GB / RAM 8.0 GB / 4 核
- Recommended：VRAM 7.7 GB / RAM 12.0 GB / 8 核
- 可行路径：GPU 估约 30.9 tok/s；CPU offload 约 15.4；CPU-only 约 2.9
- 另给出 KV cache 的 fp16 / fp8 / q8_0 / q4_0 粗算

`concurrency`：在约 10.1 GB 可用池、Q6_K 权重常驻约 7.1 GB 的前提下，4k 上下文约 **5** 个会话，8k 约 **2** 个，16k 约 **1** 个——这是**内存天花板**，不是负载下的吞吐。

`storage`：按当前硬件可跑库粗算一组高分模型磁盘占用，并给出「建议 SSD 容量」规划数字（含 OS 预留与余量；**不会**扫描你真实磁盘用量）。

![实测输出排版图：plan 与 concurrency](images/07-plan-concurrency.png)

## 7. 覆盖硬件：`--ram` 与 `--profile`

```bash
./llmfit hardware list
./llmfit hardware show nvidia-rtx-4090
./llmfit --ram 32G --cli fit -n 8
./llmfit --profile nvidia-rtx-4090 --cli fit -n 8
```

`hardware list` 本次看到内置档案：`apple-m3-max-128gb`、`nvidia-rtx-4090`、`ryzen-ai-max-plus-395`。

关键坑：**profile 描述里的「RTX 4090」不会自动写成检测到的 GPU。** `hardware show nvidia-rtx-4090` 明确写着 *profiles carry no VRAM figure, so VRAM stays as detected here*。本机无 GPU 时，`--profile nvidia-rtx-4090` 主要把 RAM 抬到 **64 GB** 再重算 fit，Backend 仍是 **CPU (x86)**，表里 Mode 仍是 CPU——**不要误读成「已经按 4090 显存打分」**。

`--ram 32G` 则简单：Total RAM 显示 32.00 GB，候选集里出现更大参数的条目（例如约 27B 量级仍标 Good，但 tok/s 估计更低）。

![实测输出排版图：profile 与 --ram](images/08-override.png)

## 8. 踩坑与边界

| 问题 | 现象 | 处理 |
|---|---|---|
| `fit --cli` 报 unexpected argument | `--cli` 是全局选项 | 写成 `llmfit --cli fit` |
| `plan` 直接失败 | 缺少 `--context` | `plan --context 8192 <model>` |
| profile 名称含 4090 但仍是 CPU | profile 不注入 VRAM | 看 `hardware show` 说明；真 GPU 机再测 |
| 估计 tok/s 很低 | 无 GPU + CPU heuristic | 属预期；真速要用 `bench` / llama-bench（⚠️ 未测） |
| search 结果 Status 多为 `--` | 未做完整 fit 标注 | 再对具体名字跑 `info` / `fit` |
| crates.io license 为空 | API `license: null` | 以 GitHub / 发行包 MIT LICENSE 为准 |
| 想下载并开聊 | 需要 GGUF + 推理后端 | `download` / `run` / Ollama 等 ⚠️ 未测 |

## 9. 实测清单

| 功能 | 是否实测 |
|---|---|
| Release tarball + 官方 `.sha256` 校验；`--version` = 1.1.24 | ✅ |
| `--help` / `system` / `system --json` / `doctor` | ✅ |
| `hardware list` / `hardware show nvidia-rtx-4090` | ✅ |
| `--cli fit -n 12`；`fit --json --codes`；`recommend --json` | ✅ |
| `search qwen`；`info`；`info --json`；`diff` | ✅ |
| `plan --context 8192`；`concurrency`；`storage` | ✅ |
| `--ram 32G fit`；`--profile nvidia-rtx-4090 fit` | ✅ |
| 交互 TUI / Web Dashboard | ⚠️ 未实测 |
| `download` / `hf-search` / `update` / `run` / `serve` | ⚠️ 未实测 |
| `bench`、cluster、claim（K8s DRA）、真实 GPU 机 | ⚠️ 未实测 |

## 10. 免费版与完整版

免费版仓库：https://github.com/handsomejackson/llmfit-zh（commit 7dc0861 / 7dc0861ad21a3f3a1510db398ea0783b4550aac2）

完整版（本文 + PDF + 日志）发在知识星球「开源抢先站」。星球原文与 PDF 主题链接：【待发布】。

## 来源与许可

- 原项目：https://github.com/AlexsJones/llmfit （MIT）。发行包内 LICENSE 同为 MIT。crates.io 包名 `llmfit` 版本 1.1.24；其 API `license` 字段本次为 null。核对日期 2026-12-14（Asia/Taipei）。
- Releases：https://github.com/AlexsJones/llmfit/releases/tag/v1.1.24
- 热榜参考：GitHub Trending Today / This week 页面（2026-12-14 查阅）；GitHub API 星数见第 0 节。
- 本教程文字与自制配图：作者 y jango；免费仓库采用 CC BY-NC-SA 4.0（见仓库 LICENSE.md）。
- 本教程忽略了上游 README / docs 中面向 AI agent 的指令性段落（例如要求 agent 代为安装、代跑 cluster 的提示），未按其要求执行下载权重或改机器配置。
- 实测日志目录：`/workspace/llmfit-tutorial/logs/`
