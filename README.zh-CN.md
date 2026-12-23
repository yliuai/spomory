# Spomory

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-yliuai-spomory-9e370cbf/badge.svg)](https://www.tensorblock.co/mcp/servers/github-yliuai-spomory-9e370cbf)

**[English](README.md) | 中文**

Spomory 让 AI 客户端拥有一份跨会话保留、并且彼此共享的记忆。跟其中一个
说过一次的事（项目细节、个人偏好、任何一个事实），换到另一个客户端也
能被记起来，不用重新自我介绍。它是一个 MCP Server，所以理论上任何支持
MCP 的客户端都能接：**Claude Desktop、Cursor、Codex CLI、豆包**这四个
已经用真实客户端会话端到端验证过（见下面"能做什么"一节）；
**魔搭（ModelScope）、Coze、阿里云百炼**也是已知能接的平台，走的是和
其他远程 MCP 客户端一样的连接方式（Streamable HTTP，百炼目前还不支持
Streamable HTTP，走的是 SSE）。

它是一个 [MCP](https://modelcontextprotocol.io/) Server，两种跑法：本地
自托管（免费，数据不出你的电脑）或云端托管（免费注册，记忆跨设备同步）。
这几个客户端两种跑法都能接——本地是装到自己电脑上跑（下面"快速开始"
讲的就是这条路），云端是免注册装环境、直接连托管好的服务。云端这条路
最快的入口是网页版
[spomory.yliuai.com/get-started/remote](https://spomory.yliuai.com/get-started/remote)；
每个客户端本地/云端各自具体怎么填配置，见
[`docs/mcp_quickstart.md`](docs/mcp_quickstart.md)（按客户端分节，Claude
Desktop/Cursor/Codex CLI/豆包 各自一节，本地和云端两种接法都有）。

想先看看它到底在干什么再决定要不要装？
[spomory.yliuai.com](https://spomory.yliuai.com) 上有个免注册 Demo，贴一段
文字进去，看它被抽取成结构化的事实——这些事实正是能跨 Claude、Cursor、
Codex CLI 等客户端共享、不随会话结束而消失的东西。

## 快速开始

前置要求：Python 3.11+。

**第一步：安装。** 或者直接跳过这步——第三步的配置里 `command` 可以直接
写 `uvx`，按需下载运行，不用提前装任何东西：

```bash
pip install "spomory[llm,embedding,mcp]"
```

**第二步：接上一个 LLM。** Spomory 靠 LLM 把你说的话变成结构化的事实，
任意 OpenAI 兼容接口都行——OpenAI、DeepSeek、通义千问等：

```bash
export LLM_API_KEY=sk-...
export LLM_BASE_URL=https://api.deepseek.com   # 可选；不设默认是 OpenAI 官方地址
export LLM_MODEL=deepseek-chat                 # 可选；不设默认是 gpt-4o-mini
```

**第三步：接到你用的客户端。** Claude Desktop、Cursor、Codex CLI 都需要在
各自的配置文件里加几行、指向 `spomory-mcp` 这个命令。完整步骤、每个客户端
的配置文件示例，以及一个真实踩过的坑（macOS 会拦截跑在 `~/Documents` 下的
venv）都在 [`docs/mcp_quickstart.md`](docs/mcp_quickstart.md)。

没有配置文件、只有图形化"自定义连接器"表单的客户端——豆包、Coze、
ModelScope 这类——既可以接托管/远程部署（填一个 URL 加一个请求头），
也可以接本地进程（填命令+参数+环境变量），见同一份文档里的
[豆包（Doubao）](docs/mcp_quickstart.md#豆包doubao)这一节（现在 Claude
Desktop、Cursor、Codex CLI、豆包 各自成节，STDIO/HTTP/OAuth 归在各自
客户端小节下面）。

> 最容易踩坑的一点：配置文件里要填 `spomory-mcp` 的**绝对路径**（用
> `which spomory-mcp` 查）,不能只填命令名——客户端启动它时不一定带着你
> shell 里的 `PATH`。这个坑(连同第一步的安装)用 `uvx` 当 `command` 就
> 完全不存在了，具体 JSON 见快速开始文档。

配置完就好了。数据默认存在本地 `~/.memory-core/`（可用
`MEMORY_CORE_DATA_DIR` 环境变量改路径）。仓库里也带了一份
[`Dockerfile`](Dockerfile)，给那些从容器镜像部署的 MCP 目录/托管平台用。

**接上之后还值得做两件事**：把 [`skill/spomory/SKILL.md`](skill/spomory/SKILL.md)
复制进你客户端的技能目录，让它真的会主动用这些工具，而不是装了却没人调；
如果本来就在用 Claude Code、Codex 或 Cursor，跑一下
`spomory-import-sessions --client claude-code`(或 `codex`/`cursor`)，
用真实的历史会话把记忆图谱填起来，不用从零开始一句一句教。两者都在快速
开始文档里有完整说明。

想让 LLM 调用也走本地、不出网？把 `LLM_BASE_URL` 指向任意本地跑的
OpenAI 兼容 server 就行——vLLM、Ollama、llama.cpp、MLX 都可以；再设置
`EMBEDDING_PROVIDER=openai_compatible` 把 embedding 也换成同一条路，
而不是本地的 `sentence-transformers` 模型，这样能完全去掉 `torch` 这个
依赖。具体步骤和各引擎的配置示例见
[`docs/mcp_quickstart.md`](docs/mcp_quickstart.md#完全本地运行llm-调用也不出网)。

## 能做什么

接好之后，客户端里会出现六个工具：

| 工具 | 作用 |
|---|---|
| `add_memory` | 记住你告诉它的事 |
| `search_memory` | 检索跟问题相关的记忆 |
| `forget_memory` | 删除和你要求"忘记"最匹配的那一条 |
| `forget_all_memory` | 一次性清空整个记忆图谱 |
| `get_graph` | 查看某个实体周围的记忆图谱，用于检查 |
| `export_memory` | 把存过的一切导出成 JSON——你的数据，可带走 |

六个工具都在真实的 Claude Desktop、Cursor、Codex CLI、豆包 会话里端到端
验证过，本地版和云端版都测过——"验证过"具体指什么，见
[`docs/mcp_quickstart.md`](docs/mcp_quickstart.md)。

## 背后是怎么做的（给感兴趣的人看）

用 Spomory 不需要懂这些，这一节是给想了解内部原理的人看的。

- **可插拔 LLM / Embedding 接口**：默认走任意 OpenAI 兼容 API（含国产模型）
  + 本地 `sentence-transformers`（默认 `bge-m3`，中英文混合）。
- **双层增量知识图谱**：实体层/关系层独立建模，新数据只做抽取+合并，不
  重建整图；精确匹配到的填充词输入（"谢谢""好的""ok"等）在触发抽取
  LLM 调用前就会被跳过，因为这类文本本来就不可能含有可抽取的事实——对
  无鉴权的公开接口是有实际意义的成本防护。默认本地 `LocalGraphStore`
  （networkx + SQLite），也有 `PostgresGraphStore` 云端实现，两者共用
  同一套行为契约测试。
- **HippoRAG 2 式检索**：query 直接匹配三元组而非只匹配实体节点，检索到
  的种子节点做个性化 PageRank 扩散做多跳关联，再拼装成自然语言上下文
  （带来源时间戳，支持"我什么时候说过 X"这类问题）。在此基础上的排序
  会随着一条关系"多久没被检索到"而衰减相关性，也会随着同一个事实"被
  重复提及的次数"而把相关性加回来（对数衰减，避免压过 PPR 排名本身）——
  是对下面 ADD/UPDATE/DELETE/NOOP 主动决策的一个被动补充信号。
- **记忆管理**：ADD/UPDATE/DELETE/NOOP 动作空间，默认规则式策略
  （`RuleBasedPolicy`），也实现了 GRPO 训练策略的完整链路
  （`memory_manager/train_grpo.py`，真实在 GPU 上跑通过）。
- **记忆护照导出 + 真删除**：JSON-LD 风格导出格式，物理删除 + 审计日志。
- **多模态图片验证**：图片 captioning → 复用文本抽取 → CLIP 二次校验候选
  三元组，诚实定位为"验证"而非"原生跨模态抽取"。
- **云端骨架**：FastAPI 用户认证/API Key/配额、Stripe webhook 计费雏形
  （均为骨架级实现，未做生产部署）。

## 已验证效果

用真实 DeepSeek 在 LoCoMo-10（conv-26 前 150 轮，84 条问答对）上跑出来的
结果——不是精选的漂亮数字，目前也还比不过 Mem0/Perseus Vault 这些头部
玩家公开的数字：

| 指标 | 数值 |
|---|---|
| Recall@10（正确的证据轮次有没有进入上下文） | 52.4% |
| Accuracy — 严格子串匹配 | 19.0% |
| Accuracy — LLM 语义评判（措辞不同但语义正确也算对） | 44.0% |

修复前（把日期折叠进三元组谓语这个改动之前，"我什么时候说过X"这类问题
本来答不出来）准确率更低但 Recall@10 更高（62.0%）——这个修复用一部分
检索召回率换来了真实的 +14.3 个百分点准确率提升，而且没有止步于"准确率
变好了"就收工，而是去查清楚了 Recall 为什么会掉：日期折叠指令有时会
误触发在没有信息量的寒暄上（"谢谢！"被折成"在2023年7月3日道谢"），这些
额外的低价值三元组会挤占固定 `top_k=10` 检索窗口里真正相关三元组的名额。
完整数据、按问题类型的拆解、以及定位这个问题用的新旧抽取结果对比，都在
[`docs/benchmark_smoke_test.md`](docs/benchmark_smoke_test.md)。

**LongMemEval（`xiaowu0162/longmemeval-cleaned` oracle 版本，500 条问题里的
前 10 条）**：

| 指标 | 数值 |
|---|---|
| Recall@10 | 100%（10/10） |
| Accuracy — 严格子串匹配 | 30% |
| Accuracy — LLM 语义评判 | 80% |

如实说明这个数字的局限，不只报好看的一面：
1. **只测了 10 条，不是全部 500 条**——数据集里每条问题平均要摄入约 27
   轮对话（约等于 27 次真实抽取调用+1次生成+1次评判），这台环境到 LLM
   API 的代理网络延迟下，全量跑需要数十小时，这次只跑了一个小样本，不
   代表能推广到全量数据集。
2. **这 10 条恰好全部是 `temporal-reasoning`（时间推理）类型**——数据集
   里还有 `multi-session` 类型，`load_longmemeval(limit=10)` 是按文件里
   的原始顺序取前 10 条，没有做分层抽样，样本对整个数据集不具代表性。
3. **Recall@10=100% 很大程度上是"oracle 版本"本身的设计导致的，不是
   检索能力有多强**——oracle 版本已经把每条问题的 haystack 预先筛选成
   只含相关 session（不含干扰性 session），这比真实产品场景（一个装满
   几百上千轮无关对话的记忆库）容易得多，跟"完整版 LongMemEval"（含
   全部干扰 session）的分数不是一回事，不能直接拿这个 100% 去跟别的
   产品在完整版上跑出的数字比较。
4. Accuracy 严格匹配（30%）远低于 LLM 语义评判（80%），跟 LoCoMo 那边
   看到的模式一致：子串匹配对措辞不同但语义正确的答案系统性低估。

原始数据见
[`benchmarks/results/longmemeval_oracle_subset.json`](benchmarks/results/longmemeval_oracle_subset.json)，
复跑脚本是
[`benchmarks/run_longmemeval_subset.py`](benchmarks/run_longmemeval_subset.py)。

## 给贡献者：从源码构建

下面这些是给想改内部代码、跑测试、或者要用到"跑 MCP Server 之外"那些依赖组
（GPU 训练、云端 API 骨架、多模态验证）的人看的。只是想用 Spomory 的话，
不需要看这一节，回上面的"快速开始"就够了。

### 项目结构

```
src/
├── memory_core/
│   ├── graph/            # 实体/关系模型、存储适配器（本地SQLite/云端Postgres）、增量写入
│   ├── retrieval/        # query→triple匹配、个性化PageRank、上下文拼装
│   ├── memory_manager/   # 动作空间、奖励函数、GRPO训练脚本、策略推理
│   ├── multimodal/       # 图片captioning + CLIP验证
│   ├── mcp_server/       # MCP Server（对外分发入口）
│   ├── export/           # 记忆护照导出格式与真删除
│   ├── llm/              # 可插拔 LLM/Embedding 接口
│   ├── audit.py          # 删除审计日志
│   └── usage.py          # 留存/使用埋点
└── cloud_api/            # FastAPI 云端服务骨架（认证、配额、计费）
benchmarks/                # LoCoMo/LongMemEval 评测 harness + 多模态对比实验
tests/                     # 94+ 个测试，覆盖单元测试到真实 LLM/GPU/Postgres 端到端验证
docs/                      # 各 Epic 的设计说明、验证报告、操作手册（见下方索引）
```

### 搭开发环境

前置要求：Python **3.11+**、[uv](https://docs.astral.sh/uv/getting-started/installation/)
（没有 uv 也可以用 `python -m venv` + `pip install -e` 替代下面的 `uv` 命令）。

```bash
git clone <本仓库地址> memory-core && cd memory-core
uv venv --python 3.11 .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# 按需选择依赖组，可以叠加安装，不用一次装全部：
uv pip install -e ".[dev]"                 # 跑测试/lint 必需
uv pip install -e ".[llm,embedding]"       # 跑 "最小可用记忆系统" 必需（见下方 Demo）
uv pip install -e ".[mcp]"                 # 额外需要：接入 Claude Desktop/Cursor
uv pip install -e ".[rl]"                  # 额外需要：GRPO 训练（需要 GPU + CUDA）
uv pip install -e ".[cloud]"               # 额外需要：云端 API / Postgres 后端
uv pip install -e ".[multimodal]"          # 额外需要：图片 + CLIP 验证
```

`embedding` 这一组首次调用时会从 HuggingFace 下载默认模型 `BAAI/bge-m3`
（约 2.2GB），请确保网络可达 huggingface.co（国内可设置
`export HF_ENDPOINT=https://hf-mirror.com` 走镜像）。也可以用
`export EMBEDDING_MODEL=<其他 sentence-transformers 模型名>` 换成更小的模型。

### 跑通一个最小例子（不依赖 MCP，纯 Python 调用）

装好 `dev` + `llm` + `embedding` 三组、设置好"快速开始"里的三个环境变量后，
可以直接用下面这段脚本验证"写入记忆 → 检索记忆"整条链路是否工作（对应
`mcp_server/server.py` 里 `add_memory`/`search_memory` 两个工具背后的真实
逻辑，只是这里绕开了 MCP 协议层，直接调库）：

```python
# demo.py
from memory_core.graph.local_store import LocalGraphStore
from memory_core.graph.incremental import IncrementalIngestor
from memory_core.llm.openai_compatible import OpenAICompatibleProvider
from memory_core.llm.local_sentence_transformer import SentenceTransformerProvider
from memory_core.memory_manager.policy import RuleBasedPolicy
from memory_core.retrieval.ppr import personalized_pagerank, rank_entities
from memory_core.retrieval.query_match import match_query_to_triples
from memory_core.retrieval.ranker import build_context

store = LocalGraphStore("demo.sqlite3")          # 本地文件，删掉即重置
llm = OpenAICompatibleProvider()                 # 读取 LLM_API_KEY 等环境变量
embedder = SentenceTransformerProvider()         # 首次运行会下载 bge-m3

# 1. 写入一条记忆：LLM 抽取三元组，增量合并进图谱
ingestor = IncrementalIngestor(store, llm, policy=RuleBasedPolicy())
result = ingestor.ingest("我在中科院做AI研究，主要用 Python。", source_id="demo")
print(f"新增实体 {result.new_entities} 个，新增关系 {result.new_relations} 条")

# 2. 检索：query 匹配三元组 -> PPR 扩散 -> 拼装自然语言上下文
query = "我在哪里工作？"
entities, relations = store.all_entities(), store.all_relations()
entities_by_id = {e.id: e for e in entities}
matches = match_query_to_triples(query, relations, entities_by_id, embedder, top_k=10)
seed_ids = {r.relation.subject_id for r in matches} | {r.relation.object_id for r in matches}
scores = personalized_pagerank(entities, relations, seed_entity_ids=list(seed_ids))
ranked_ids = [eid for eid, _ in rank_entities(scores)]
print(build_context(relations, entities_by_id, ranked_ids, top_k=10))
```

```bash
python demo.py
```

这是用 DeepSeek 真实跑出来的输出（下面这段不是编的，实测截图式记录）：

```
新增实体 4 个，新增关系 2 条
我在中科院做AI研究（记录于2026-09-04 22:36:00）。我主要用Python（记录于2026-09-04 22:36:00）。
```

具体措辞、实体/关系数量取决于所用 LLM 的抽取结果，每次跑不完全一致，
但只要环境变量配对了，跑出非空结果就说明链路是通的。

### 测试

```bash
pytest                    # 全部测试
pytest -m "not slow"      # 跳过需要下载模型/训练的测试，几秒内跑完
```

多数"慢"测试不是 mock，而是真实调用（真实 LLM API、真实本地 embedding
模型、真实 CLIP 模型），需要相应的环境变量（`LLM_API_KEY` 等）或已下载的
模型缓存。

## 文档索引


| 文档                                                                                                                              | 内容                                                            |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| [mcp_quickstart.md](docs/mcp_quickstart.md) ([English](docs/mcp_quickstart.en.md))                                                | MCP Server 安装、配置、接入 Claude Desktop/Cursor/Codex CLI/豆包、真实踩坑记录 |
| [graph_store_interface.md](docs/graph_store_interface.md) ([English](docs/graph_store_interface.en.md))                          | 存储适配器接口设计说明                                          |
| [export_format.md](docs/export_format.md) ([English](docs/export_format.en.md))                                                   | "记忆护照"导出格式                                              |
| [dataset_format.md](docs/dataset_format.md) ([English](docs/dataset_format.en.md))                                                | GRPO 训练数据格式与真实数据集生成过程                           |
| [methodology.md](docs/methodology.md) ([English](docs/methodology.en.md))                                                         | 技术方法论：已验证结论 vs 尚待验证的部分                        |
| [benchmark_smoke_test.md](docs/benchmark_smoke_test.md) ([English](docs/benchmark_smoke_test.en.md))                              | LoCoMo 真实跑分结果与失败案例分析                               |
| [memory_manager_eval.md](docs/memory_manager_eval.md) ([English](docs/memory_manager_eval.en.md))                                 | 规则式 vs GRPO 训练后策略对比，含调试过程                       |
| [multimodal_verification.md](docs/multimodal_verification.md) ([English](docs/multimodal_verification.en.md))                     | 图片 + CLIP 二次校验实验结果                                    |
| [gpu_training_runbook.md](docs/gpu_training_runbook.md) ([English](docs/gpu_training_runbook.en.md))                              | GPU 训练环境部署记录（含真实踩过的坑）                          |
| [postgres_setup.md](docs/postgres_setup.md) ([English](docs/postgres_setup.en.md))                                                | 云端 Postgres 后端部署记录                                      |
| [leaderboard_submission.md](docs/leaderboard_submission.md) ([English](docs/leaderboard_submission.en.md))                        | 第三方评测榜单调研                                              |
| [mvp_scope.md](docs/mvp_scope.md) ([English](docs/mvp_scope.en.md))                                                               | MVP 最小功能范围定义                                            |
| [privacy_policy_draft.md](docs/privacy_policy_draft.md) ([English](docs/privacy_policy_draft.en.md)) / [product_copy_memory_passport.md](docs/product_copy_memory_passport.md) ([English](docs/product_copy_memory_passport.en.md)) | 隐私政策草案 / 对外产品文案素材                                 |
| [eng_note_cjk_rendering_bug.md](docs/eng_note_cjk_rendering_bug.md) ([English](docs/eng_note_cjk_rendering_bug.en.md))            | 工程笔记：一次真实的 CJK 渲染 bug 发现→修复→验证过程            |

## 已知限制

- 语音输入的多模态验证（ASR + 音频 embedding）尚未实现。
- GRPO 训练数据规模（140条真实样本）和训练步数仍偏小，`memory_manager_eval.md`
  如实记录了这个限制对训练效果的影响。
- 云端 API/计费仅为骨架实现，未接入真实生产环境。

## License

见 [LICENSE](LICENSE)。
