# WinFlow Flow Generator：设计与工作原理（详解）

> 本文档面向需要理解、维护或扩展 **Flow Generator（流程生成器）** 的开发者与使用者。  
> 对应代码包：`winflow/generator/`（CLI、构建器、编辑器辅助层），以及与之紧密耦合的共享图模块 `winflow/graph.py`、统一 GUI 中的 Generator 面板 `winflow/ui/generator.py`。

---

## 目录

1. [定位与目标](#1-定位与目标)
2. [在整个 WinFlow 中的位置](#2-在整个-winflow-中的位置)
3. [代码包结构总览](#3-代码包结构总览)
4. [核心设计原则](#4-核心设计原则)
5. [数据模型：Flow / Stage / Task / Job](#5-数据模型flow--stage--task--job)
6. [架构模式：Registry + Strategy + BuildContext](#6-架构模式registry--strategy--buildcontext)
7. [CLI 生成流水线（逐步拆解）](#7-cli-生成流水线逐步拆解)
8. [输入解析器](#8-输入解析器)
9. [内置 Example Flow Builder 详解](#9-内置-example-flow-builder-详解)
10. [parents / children：调度关系的种子与语义](#10-parents--children调度关系的种子与语义)
11. [配置系统如何驱动生成器](#11-配置系统如何驱动生成器)
12. [编辑器层（editor）：可视化编辑的内存模型](#12-编辑器层editor可视化编辑的内存模型)
13. [Job Node 模板库](#13-job-node-模板库)
14. [GUI 层如何调用生成器](#14-gui-层如何调用生成器)
15. [输出产物：flow.json 完整说明](#15-输出产物flowjson-完整说明)
16. [与 Runner 的契约](#16-与-runner-的契约)
17. [如何扩展一种新的 Flow Type](#17-如何扩展一种新的-flow-type)
18. [端到端示例](#18-端到端示例)
19. [常见误解与排错](#19-常见误解与排错)
20. [关键文件索引](#20-关键文件索引)

---

## 1. 定位与目标

### 1.1 Flow Generator 是什么

Flow Generator 的职责是：

> **把“领域输入 + 站点配置”转换成一份可被 Runner 执行的 `flow.json`。**

它不是调度器，也不提交 LSF 作业。它只负责**构造流程文档**：

- 有哪些 stage / task / job
- 每个 job 的 `command`、`queue`、`cpu`、`inputs`、`outputs`
- 每个 job 的 `parents` / `children`（调度 DAG）

### 1.2 为什么需要 Generator

手动手写一份完整 `flow.json` 是可行的，但在真实 EDA 场景中：

- 阶段很多、依赖复杂
- 命令路径、输出 marker、队列 CPU 等常随站点/项目变化
- 需要在 GUI 中可视化编辑后再导出

因此 WinFlow 把“构造流程”独立成 Generator：

| 路径 | 用途 |
|------|------|
| CLI：`python -m winflow.generator` | 批量/脚本化生成 |
| GUI Generator 面板 | 可视化加载模板、连线、导出 |
| 代码 API：`FlowBuilder.build(context)` | 测试与二次集成 |

### 1.3 当前版本的“内置流程”

当前 clean 版本只内置一种注册流程类型：

- **`example`**：演示用的 APR 风格链路

```
FLOOR_PLAN -> PLACE -> CTS -> ROUTE
     |          |       |       |
  Q_FLOOR_PLAN Q_PLACE Q_CTS  Q_ROUTE
```

主阶段串行推进；每个主阶段旁挂一个 `Q_*` 质检 job（不阻塞下一主阶段）。

---

## 2. 在整个 WinFlow 中的位置

```mermaid
flowchart LR
  subgraph inputs [输入]
    SH[setting.sh]
    CFG[config.json / WINFLOW_*]
    BLK[block_stream.list 可选]
  end

  subgraph generator [Flow Generator]
    CLI[cli.py]
    REG[registry]
    BLD[FlowBuilder]
    ANN[annotate parents/children]
    OUT[flow.json]
    CLI --> REG --> BLD --> ANN --> OUT
  end

  subgraph editor [可选编辑]
    DOC[FlowDocument]
    UI[ui.generator]
    OUT --> DOC --> UI
    UI -->|Export / Sync| OUT
  end

  subgraph runner [Flow Runner]
    RUN[runner.core.FlowRunner]
    LSF[bsub / bjobs / bkill]
    OUT --> RUN --> LSF
  end

  SH --> CLI
  CFG --> BLD
  BLK --> CLI
```

**一句话**：Generator 产出 JSON；Runner 消费 JSON；两者通过 `parents/children + inputs/outputs` 契约解耦。

---

## 3. 代码包结构总览

```
winflow/generator/
├── __init__.py
├── __main__.py              # python -m winflow.generator
├── cli.py                   # 命令行入口与流水线编排
├── core/
│   ├── builder.py           # FlowBuilder 抽象基类
│   ├── registry.py          # @register / get_builder / list_flows
│   ├── context.py           # BuildContext
│   ├── models.py            # Flow/Stage/Task/Job + make_* 工厂
│   └── io.py                # write_flow
├── parsers/
│   ├── setting_sh.py        # 解析 csh set 语句
│   └── block_stream.py      # 解析 block 列表（当前 example 未强制使用）
├── flows/
│   ├── __init__.py          # import 子模块以触发注册
│   └── example/
│       ├── __init__.py
│       └── builder.py       # ExampleFlowBuilder
├── editor/                  # GUI 编辑器的文档/依赖/布局辅助（非 Tk 本体）
│   ├── document.py          # FlowDocument、模板加载、导出排序
│   ├── deps.py              # link/unlink parents/children
│   ├── graph.py             # 画布 JobGraph / layout
│   └── nodes.py             # node/*.json 模板库读写
└── node/                    # Add Job 预置节点 JSON
    ├── blank_job.json
    ├── FLOOR_PLAN.json
    ├── Q_FLOOR_PLAN.json
    └── ...
```

相关但不属于 `generator/` 包、却被其强依赖的模块：

| 模块 | 作用 |
|------|------|
| `winflow/graph.py` | 从 task-order + 文件 I/O 派生边；写入/校验 `parents/children` |
| `winflow/config/` | `generator` / `example` 等配置段 |
| `winflow/ui/generator.py` | Tkinter Generator 面板（调用 editor + core） |

---

## 4. 核心设计原则

### 4.1 生成与执行分离

- Generator **不知道** LSF、`bsub`、轮询细节
- Runner **不知道** example 阶段如何拼装
- 唯一契约是 `flow.json` 的结构与语义

### 4.2 Stage / Task 只是组织标签

在 WinFlow 的执行模型中：

- **真正控制先后与并行的是 job 的 `parents` / `children`**
- `stage` / `task` 用于：
  - job 身份键：`stage/task/job`
  - 日志与 GUI 分组
  - 编辑器中的标签管理

这意味着：即使两个 job 在不同 stage，只要 DAG 上无就绪，也可以并行提交。

### 4.3 inputs / outputs 不做调度

- `inputs`：job **启动前**必须已存在的路径（安全检查）
- `outputs`：job **结束后**必须产生的路径（完成校验）
- **调度**只看 `parents` 是否全部 DONE

但 Generator 会利用 inputs/outputs 的匹配关系，在生成时**种子化** parents/children（见第 10 节）。

### 4.4 可插拔 Flow Type（Strategy）

每种流程类型实现一个 `FlowBuilder` 子类，并用 `@register("name")` 注册。  
CLI / GUI 通过名字查找 builder，互不影响。

### 4.5 配置驱动，而不是硬编码站点细节

队列、CPU、脚本目录、输出模板等尽量来自：

1. `winflow/config/models.py` 默认值
2. 根目录 `config.json`
3. 环境变量 `WINFLOW_*`
4. 设计级 `setting.sh`（覆盖 MACHINE_QUEUE 等）

---

## 5. 数据模型：Flow / Stage / Task / Job

定义位置：`winflow/generator/core/models.py`。

### 5.1 层级关系

```
Flow
 └── stages[] : Stage
      └── tasks[] : Task
           └── jobs[] : Job
```

### 5.2 字段说明

#### Flow

| 字段 | 类型 | 含义 |
|------|------|------|
| `flow_name` | str | 流程显示名（如 `"example"`） |
| `poll_interval` | int | Runner 轮询 `bjobs` 的间隔秒数 |
| `stages` | list | 有序 stage 列表 |

#### Stage / Task

| 字段 | 含义 |
|------|------|
| `name` | 标签名；参与 job key |
| `tasks` / `jobs` | 子列表 |

#### Job（核心）

| 字段 | 是否必需 | 含义 |
|------|----------|------|
| `name` | 是 | job 名（LSF 提交名会再加用户/时间戳后缀） |
| `command` | 是 | 提交给 LSF 的 shell 命令 |
| `queue` | 是 | LSF 队列 |
| `cpu` | 是 | `bsub -n` |
| `inputs` | 是 | 启动前必须存在的路径列表 |
| `outputs` | 是 | 结束后必须存在的路径列表 |
| `parents` | 运行时必需 | 父 job key 列表，`stage/task/job` |
| `children` | 运行时必需 | 子 job key 列表，与 parents 互逆 |
| `machine` | 可选 | `bsub -m` 主机列表 |

### 5.3 工厂函数

为避免各 builder 手写 dict 结构不一致，提供：

- `make_job(...)`：默认带空 `parents`/`children`
- `make_task(name, jobs)`
- `make_stage(name, tasks)`
- `make_flow(name, stages, poll_interval=..., seed_relations=True)`

`make_flow` 是关键枢纽：

```python
if seed_relations:
    annotate_job_relations(stages)   # 生成器路径：强制从 I/O + task-order 种子化
else:
    ensure_job_relations(stages)     # 编辑器导出：仅在字段缺失时补齐，不覆盖用户连线
```

---

## 6. 架构模式：Registry + Strategy + BuildContext

### 6.1 FlowBuilder（Strategy）

`winflow/generator/core/builder.py`：

```python
class FlowBuilder(ABC):
    flow_type: ClassVar[str] = ""

    @classmethod
    @abstractmethod
    def validate_context(cls, context: BuildContext) -> List[str]:
        ...

    @classmethod
    @abstractmethod
    def build(cls, context: BuildContext) -> Flow:
        ...
```

约定：

- **类方法**：builder 无状态；所有输入来自 `BuildContext` + `get_config()`
- `validate_context`：返回错误字符串列表；空列表表示通过
- `build`：返回完整 `Flow` dict

### 6.2 Registry（注册表）

`winflow/generator/core/registry.py`：

```python
@register("example")
class ExampleFlowBuilder(FlowBuilder):
    ...
```

机制要点：

1. `@register(name)` 把类登记到模块级 `_REGISTRY`（key 统一小写）
2. 同时写入 `cls.flow_type`
3. 禁止同名不同类重复注册
4. `get_builder("EXAMPLE")` 与 `get_builder("example")` 等价
5. `list_flows()` 返回已注册名称排序列表

**注册触发方式**：必须 import 实现模块。  
`cli.py` 与 `flows/__init__.py` 中有：

```python
from winflow.generator.flows import example  # noqa: F401
```

这行代码的副作用就是让 `@register` 装饰器执行。

### 6.3 BuildContext（构建上下文）

`winflow/generator/core/context.py`：

```python
@dataclass
class BuildContext:
    settings: Dict[str, str]          # setting.sh 解析结果
    blocks: List[Dict[str, str]]      # block_stream.list 解析结果
    setting_path: Path
    blocks_path: Path
    output_path: Path
```

设计意图：

- 把“文件路径 + 已解析内容”打包，避免 builder 自己读文件、散落全局状态
- 当前 `example` builder 主要用 `settings`（队列/CPU/主机）；`blocks` 预留给更复杂 flow type

---

## 7. CLI 生成流水线（逐步拆解）

入口：

```bash
python -m winflow.generator [选项]
# 等价
python -m winflow.generator.cli
```

实现：`winflow/generator/cli.py` 的 `run()`。

### 7.1 参数

| 参数 | 默认（来自 config） | 含义 |
|------|---------------------|------|
| `--flow` | `generator.default_flow_type`（`example`） | 流程类型名 |
| `--setting` | `example_flow/setting.sh` | csh 设置文件 |
| `--blocks` | `block_stream.list` | block 列表（可缺失） |
| `-o/--output` | `flow.json` | 输出路径 |
| `--list` | — | 只打印已注册 flow type |

### 7.2 执行步骤（按代码顺序）

```mermaid
sequenceDiagram
  participant User
  participant CLI as cli.run
  participant Reg as registry
  participant Parsers as parsers
  participant Builder as FlowBuilder
  participant IO as write_flow
  participant Graph as winflow.graph

  User->>CLI: --flow example --setting ... -o flow.json
  CLI->>Reg: get_builder("example")
  Reg-->>CLI: ExampleFlowBuilder
  CLI->>Parsers: parse_setting_sh / parse_block_stream
  Parsers-->>CLI: settings, blocks
  CLI->>CLI: BuildContext(...)
  CLI->>Builder: validate_context(ctx)
  Builder-->>CLI: [] 或错误列表
  CLI->>Builder: build(ctx)
  Note over Builder: make stages/jobs<br/>make_flow(seed_relations=True)
  Builder->>Graph: annotate_job_relations
  Builder-->>CLI: Flow dict
  CLI->>IO: write_flow(flow, path)
  IO->>Graph: ensure_job_relations (若缺字段)
  IO-->>User: Generated flow.json
```

逐步说明：

1. **解析参数**  
   默认值全部来自 `get_config().generator`，因此改 `config.json` 即可改变 CLI 默认行为。

2. **`--list` 短路**  
   打印注册表后返回 0。

3. **查找 Builder**  
   未知 flow type → stderr 报错，返回码 1。

4. **检查 setting 文件存在**  
   setting 是硬性要求；blocks 文件允许不存在（解析器返回空列表）。

5. **构造 BuildContext**  
   把解析结果与路径一并传入。

6. **validate_context**  
   任一错误打印后返回 1。  
   当前 `ExampleFlowBuilder.validate_context` 恒返回 `[]`（无强制字段）。

7. **build**  
   组装 stages，并在 `make_flow(..., seed_relations=True)` 中完成 DAG 种子化。

8. **write_flow**  
   JSON 缩进写入；再次 `ensure_job_relations` 兜底。

9. **成功输出**  
   `Generated <path>`，返回 0。

### 7.3 返回码约定

| 码 | 含义 |
|----|------|
| 0 | 成功或 `--list` 成功 |
| 1 | 未知 flow / 缺 setting / 校验失败 |

---

## 8. 输入解析器

### 8.1 `setting.sh`（csh 风格）

文件：`winflow/generator/parsers/setting_sh.py`

只识别这种行：

```csh
set KEY = "value"
```

规则：

- 忽略空行与 `#` 注释
- 正则：`^\s*set\s+(\S+)\s*=\s*"(.*)"\s*$`
- 返回 `Dict[str, str]`

示例（仓库自带 `example_flow/setting.sh`）：

```csh
set DESIGN = "demo_chip"
set MACHINE_QUEUE = "tpdsd1"
set MACHINE_CPU = "1"
set MACHINE_HOST = ""
```

对 `example` builder 有意义的键：

| Key | 用途 |
|-----|------|
| `MACHINE_QUEUE` | 覆盖默认队列 |
| `MACHINE_CPU` | 覆盖默认 CPU |
| `MACHINE_HOST` | 可选，写入 job.machine |

> 注意：没有引号的 `set FOO = bar` **不会**被解析。必须用双引号。

### 8.2 `block_stream.list`

文件：`winflow/generator/parsers/block_stream.py`

格式：

```
# 注释
block_name /path/to/workdir
```

- 文件不存在 → 返回 `[]`（不报错）
- 每行至少两列：`name`、`workdir`
- 当前 `example` builder **不消费** blocks；该解析器是为可扩展 flow type 保留的稳定接口

---

## 9. 内置 Example Flow Builder 详解

文件：`winflow/generator/flows/example/builder.py`

### 9.1 目标拓扑

```
FLOOR_PLAN ──► PLACE ──► CTS ──► ROUTE
    │            │         │        │
    ▼            ▼         ▼        ▼
Q_FLOOR_PLAN  Q_PLACE   Q_CTS    Q_ROUTE
```

语义：

- 主链：后一主阶段依赖前一主阶段的 **主输出**（不是 Q_* 输出）
- 旁链：`Q_X` 依赖 `X` 的输出；不进入主链下一跳

因此运行时：

- `PLACE` 可与 `Q_FLOOR_PLAN` **并行**（两者都以 `FLOOR_PLAN` 为父）
- `CTS` 只等 `PLACE`，不等 `Q_PLACE`

### 9.2 阶段/任务/作业的命名约定

对每个主阶段名 `S ∈ {FLOOR_PLAN, PLACE, CTS, ROUTE}`：

| 概念 | 名称 |
|------|------|
| Stage | `S` |
| 主 Task | `S` |
| 主 Job | `S` |
| 质检 Task | `Q_S`（`quality_prefix + S`） |
| 质检 Job | `Q_S` |

也就是说，很多时候 stage/task/job 三者同名，便于阅读与 key 拼接。

### 9.3 命令与输出模板（配置化）

来自 `get_config().example`：

| 配置项 | 默认 | 作用 |
|--------|------|------|
| `script_dir` | `example_flow` | 脚本目录 |
| `out_dir` | `example_flow/out` | `.done` 输出目录 |
| `command_template` | `./{script_dir}/{job_name}.csh` | 命令 |
| `output_template` | `{out_dir}/{job_name}.done` | 输出 marker |
| `quality_prefix` | `Q_` | 质检名前缀 |
| `main_stages` | 四元组 | 主阶段顺序 |

因此：

- 主 job `PLACE` → 命令 `./example_flow/PLACE.csh`，输出 `example_flow/out/PLACE.done`
- 质检 `Q_PLACE` → 命令 `./example_flow/Q_PLACE.csh`，输入/输出同理

### 9.4 I/O 如何编码依赖

`build_example_stages()` 核心逻辑：

```text
prev_output = None
for each main_name:
    main_job.inputs  = [prev_output] if prev_output else []
    main_job.outputs = [out(main_name)]
    q_job.inputs     = [main_job.outputs[0]]
    q_job.outputs    = [out(Q_main)]
    prev_output      = main_job.outputs[0]   # 注意：下一主阶段接主输出，不是 Q 输出
```

举例：

| Job | inputs | outputs |
|-----|--------|---------|
| FLOOR_PLAN | `[]` | `example_flow/out/FLOOR_PLAN.done` |
| Q_FLOOR_PLAN | `.../FLOOR_PLAN.done` | `.../Q_FLOOR_PLAN.done` |
| PLACE | `.../FLOOR_PLAN.done` | `.../PLACE.done` |
| Q_PLACE | `.../PLACE.done` | `.../Q_PLACE.done` |
| … | … | … |

之后 `annotate_job_relations` 看到：

- 同文件边：`FLOOR_PLAN → Q_FLOOR_PLAN`、`FLOOR_PLAN → PLACE`
- 于是写出双向 `parents/children`

### 9.5 `build()` 读取设置的优先级

```python
queue = settings.get("MACHINE_QUEUE", cfg.default_queue)
cpu   = settings.get("MACHINE_CPU",   cfg.default_cpu)
machine = settings.get("MACHINE_HOST", "")
```

即：**setting.sh > example 配置默认值**。

### 9.6 与磁盘脚本的对应关系

`example_flow/*.csh` 是演示用 dummy 脚本：

- 检查上游 `.done`（若需要）
- `mkdir -p example_flow/out`
- `sleep` 一小段时间
- 写出自己的 `.done`

Generator **不执行**这些脚本；它只是把命令字符串写进 JSON。真正执行发生在 Runner + LSF。

---

## 10. parents / children：调度关系的种子与语义

共享实现：`winflow/graph.py`。

### 10.1 Job Key 格式

持久化与 Runner 使用的 key：

```text
stage/task/job
```

例如：

```text
FLOOR_PLAN/FLOOR_PLAN/FLOOR_PLAN
FLOOR_PLAN/Q_FLOOR_PLAN/Q_FLOOR_PLAN
PLACE/PLACE/PLACE
```

GUI 编辑器内部为了避免 `/` 与名称冲突，使用 NUL 分隔：

```text
stage\0task\0job
```

转换函数：`key_to_slash` / `slash_to_key`。

### 10.2 种子化算法 `annotate_job_relations`

步骤：

1. 遍历所有 job，建立：
   - **task-order 边**：同一 `(stage, task)` 内，列表中相邻 job 前→后
   - **output 生产者表**：`output_path → job_key`
2. 再遍历所有 job 的 `inputs`：若某 input 能在生产者表找到别的 job，则加 **文件边**
3. 把边转成邻接表，写回每个 job 的 `parents` / `children`（slash key，去重保序）

伪代码：

```text
edges = []
for each task:
    for consecutive jobs a, b in task:
        edges += a → b   (label: "(task order)")
for each job j:
    for inp in j.inputs:
        if producer[inp] exists and producer != j:
            edges += producer → j   (label: inp path)

parents[j] / children[j] = adjacency(edges)
```

### 10.3 `ensure_job_relations` vs `annotate_job_relations`

| 函数 | 行为 |
|------|------|
| `annotate_job_relations` | **总是**按算法重写 parents/children |
| `ensure_job_relations` | 仅当有 job 缺少 `parents` 或 `children` 字段时才 annotate |
| `strip_job_relations` | 删掉这两个字段（node 模板库用） |

因此：

- **CLI 生成**：`make_flow(seed_relations=True)` → 强制 annotate（符合 builder 设计的 I/O 依赖）
- **GUI 导出**：`document_to_flow` → `make_flow(seed_relations=False)` → 保留用户 Link/Unlink 结果

### 10.4 为什么 example 能得到“旁路不挡主链”

因为 PLACE 的 input 指向 `FLOOR_PLAN.done`，而不是 `Q_FLOOR_PLAN.done`。  
文件边只会连到真正生产该路径的 job。

若误把 PLACE 的 input 写成 `Q_FLOOR_PLAN.done`，则主链会被质检阻塞——这是 I/O 设计问题，不是调度器 bug。

### 10.5 互逆一致性

`validate_job_relations` 会检查：

- parents/children 是否互相包含
- 是否指向不存在的 job
- 是否存在环

Runner 启动前也会做类似校验。

---

## 11. 配置系统如何驱动生成器

### 11.1 两段相关配置

#### `generator`（通用生成器默认）

| 键 | 默认 | 影响 |
|----|------|------|
| `default_flow_type` | `example` | CLI `--flow` 默认 |
| `default_setting_file` | `example_flow/setting.sh` | CLI `--setting` 默认 |
| `default_blocks_file` | `block_stream.list` | CLI `--blocks` 默认 |
| `default_output_file` | `flow.json` | CLI `-o` 默认 |
| `poll_interval` | `20` | 写入 Flow.poll_interval |
| `default_queue` / `default_cpu` | 队列/CPU | GUI blank 模板等 |
| `blank_flow_name` | `custom_flow` | Blank 模板 flow_name |
| `new_job_cpu` | `1` | 手动 Add Job 默认 CPU |

#### `example`（example builder 专用）

见第 9.3 节表格。

### 11.2 加载顺序

1. `models.py` 数据类默认值  
2. 根目录 `config.json` 递归合并  
3. 环境变量覆盖（如 `WINFLOW_GENERATOR_DEFAULT_QUEUE`、`WINFLOW_EXAMPLE_DEFAULT_CPU`）

`get_config()` 有进程内缓存；测试中用 `reset_config()` 清缓存。

### 11.3 设计级 vs 站点级

| 层级 | 载体 | 例子 |
|------|------|------|
| 站点/集群 | `config.json` | 默认队列名、脚本目录模板 |
| 设计/项目 | `setting.sh` | 该次运行的 MACHINE_CPU |
| 一次生成结果 | `flow.json` | 固化后的 job 列表与 DAG |

---

## 12. 编辑器层（editor）：可视化编辑的内存模型

GUI 不直接改 JSON 字符串，而是操作 `FlowDocument`。

### 12.1 `FlowDocument`

文件：`winflow/generator/editor/document.py`

额外于 Flow 的字段：

- `positions: Dict[JobKey, (x, y)]`：画布坐标（NUL key）

主要能力：

- `iter_jobs` / `get_job` / `add_job` / `remove_job` / `update_job`
- stage/task 自动创建与搬迁
- 重命名时重写 relation key（调用 `rewrite_relation_key_refs`）

### 12.2 模板系统

`apply_template(name, options)`：

| 模板名 | 行为 |
|--------|------|
| `blank` | 单 stage/task/job 脚手架 |
| `example` / `example_flow` | 调用 `ExampleFlowBuilder.build`，再 `flow_to_document` |

`TemplateOptions`：

- `queue` / `machine` / `cpu`
- 可选 `setting_path`

`example_template` 的细节：

1. 先用对话框资源构造 settings  
2. 若提供 setting.sh，则 parse 后合并，但对话框的 queue/cpu/machine **最终覆盖**  
3. `ExampleFlowBuilder.build`  
4. `apply_job_resources` 再统一写回所有 job 的队列资源

### 12.3 导入 / 导出

#### `flow_to_document(flow)`

- deepcopy stages
- `ensure_job_relations`（缺字段才种子化）
- 自动布局 `auto_layout_all`

#### `document_to_flow(document)`

1. `ensure_unique_stage_names`：避免重复 stage 名导致 key 冲突（自动改名 `name_2` 等）
2. `reorder_document_by_canvas`：按画布坐标重排  
   - stage：按最小 x（左→右）  
   - task：按最小 y  
   - job：按 y（上→下）  
3. `make_flow(..., seed_relations=False)`：**保留用户连线**

> 这一点非常重要：若导出时重新 annotate，用户在 GUI 里 unlink 的边会被算法加回来。

### 12.4 依赖编辑 `deps.py`

源文件：`winflow/generator/editor/deps.py`

**真相来源**：job 的 `parents` / `children`。

`link_jobs(parent, child)` 典型副作用：

1. 环检测 `would_create_cycle`
2. 写互逆 parents/children
3. 为了让“文件视角”也一致，可能：
   - 给 parent 补 dummy output：`.winflow/deps/<stage>/<task>/<job>.done`
   - 把该路径加入 child.inputs
4. 可选地合并 stage/task 标签（follow child 等策略）

`unlink_jobs` 则反向清理 relation，并尽量删除不再被引用的 dummy output。

注意：dummy 路径若留在导出的 flow 中，Runner 仍会要求它们在磁盘上存在——这是“用文件表达依赖”的代价。纯 relation 边（无共享文件）在调度上仍然有效。

### 12.5 画布图 `editor/graph.py`

- `build_job_graph`：从 **已有 parents/children** 建边（`build_relation_edges`），再 `compute_layers`
- `layout_by_graph`：按层从左到右摆放节点

编辑器画布边 = relation 边，不再临时发明 task-order 边来画线（与早期版本不同）。

---

## 13. Job Node 模板库

目录：`winflow/generator/node/*.json`

### 13.1 文件形态

每个文件是一个“迷你 flow”，通常只有一个 job，例如 `FLOOR_PLAN.json`：

- 顶层仍有 `flow_name` / `stages` / ...
- **故意不含** `parents`/`children`（可复用积木，避免带上旧 DAG）

`nodes.write_node` 会 `strip_job_relations` 后再写盘。

### 13.2 内置目录如何生成

`builtin_node_jobs()`：

- `blank_job`
- 对每个 main stage：主 job + `Q_*` job

可用：

```bash
python -m winflow.generator.editor.nodes
```

重写 `node/` 下模板。

### 13.3 GUI Add Job

`list_nodes_by_flow()` 按 `flow_name` 分组，优先显示 `example`，再 `custom_flow`。  
用户选中某个 stem → `load_node` 抽出 Job dict → 插入当前 `FlowDocument`。

---

## 14. GUI 层如何调用生成器

文件：`winflow/ui/generator.py`（Tk 面板）  
统一入口：`winflow_gui.py` → `winflow.ui.app` 的 Generator 页签。

### 14.1 加载模板

1. 用户选择 `blank` / `example`
2. `TemplateLoadDialog` 收集 queue/machine/cpu，以及可选 setting.sh
3. `apply_template` → 得到 `FlowDocument`
4. 画布根据 `JobGraph` 画节点与边

### 14.2 编辑

- 拖拽：只改 `positions`（导出前会按坐标重排 JSON 列表顺序）
- Link/Unlink：改 `parents/children`（及可选 I/O autofill）
- Add/Edit Job：改 command/inputs/outputs/queue/cpu 等

### 14.3 导出与 Sync

- **Export flow.json**：`document_to_flow` + `write_flow`
- **Sync from Generator**（Runner 页）：把内存中的 flow 写盘并加载进 Runner，重置状态

Generator 面板本身不跑 LSF；跑流程是 Runner 的事。

---

## 15. 输出产物：flow.json 完整说明

### 15.1 顶层结构示例（节选）

```json
{
  "flow_name": "example",
  "poll_interval": 20,
  "stages": [
    {
      "name": "FLOOR_PLAN",
      "tasks": [
        {
          "name": "FLOOR_PLAN",
          "jobs": [
            {
              "name": "FLOOR_PLAN",
              "command": "./example_flow/FLOOR_PLAN.csh",
              "queue": "tpdsd1",
              "cpu": 1,
              "inputs": [],
              "outputs": ["example_flow/out/FLOOR_PLAN.done"],
              "parents": [],
              "children": [
                "FLOOR_PLAN/Q_FLOOR_PLAN/Q_FLOOR_PLAN",
                "PLACE/PLACE/PLACE"
              ]
            }
          ]
        },
        {
          "name": "Q_FLOOR_PLAN",
          "jobs": [
            {
              "name": "Q_FLOOR_PLAN",
              "command": "./example_flow/Q_FLOOR_PLAN.csh",
              "queue": "tpdsd1",
              "cpu": 1,
              "inputs": ["example_flow/out/FLOOR_PLAN.done"],
              "outputs": ["example_flow/out/Q_FLOOR_PLAN.done"],
              "parents": ["FLOOR_PLAN/FLOOR_PLAN/FLOOR_PLAN"],
              "children": []
            }
          ]
        }
      ]
    }
  ]
}
```

### 15.2 读 children 的方法

对 `FLOOR_PLAN` job：

- 子节点 `.../Q_FLOOR_PLAN` → 旁路质检
- 子节点 `PLACE/PLACE/PLACE` → 主链下一跳

这正是第 1 节拓扑图的 JSON 表达。

### 15.3 路径约定

Generator 写出的路径通常是**相对仓库根目录**的相对路径。  
因此必须在仓库根执行 Runner，否则 `inputs`/`outputs` 检查会失败。

---

## 16. 与 Runner 的契约

Runner（`winflow.runner.core`）假设：

1. JSON 可被解析为 Flow 结构  
2. 每个 job 有互逆的 `parents`/`children`（若缺失会尝试 annotate 迁移）  
3. 调度：`parents` 全 DONE（或 Rerun 跳过）⇒ job 可提交  
4. 提交前：所有 `inputs` 路径存在  
5. 完成后：所有 `outputs` 路径存在  
6. `command` 原样交给 `bsub`

Generator 的质量标准就是：**生成的 JSON 满足以上契约，且 DAG 表达设计意图。**

---

## 17. 如何扩展一种新的 Flow Type

### 17.1 推荐步骤

1. **新建包**  
   `winflow/generator/flows/myflow/`  
   - `__init__.py`  
   - `builder.py`

2. **实现 Builder**

```python
from winflow.generator.core.builder import FlowBuilder
from winflow.generator.core.context import BuildContext
from winflow.generator.core.models import Flow, make_flow, make_stage, make_task, make_job
from winflow.generator.core.registry import register
from winflow.config import get_config

@register("myflow")
class MyFlowBuilder(FlowBuilder):
    @classmethod
    def validate_context(cls, context: BuildContext):
        errors = []
        if not context.settings.get("TOP_MODULE"):
            errors.append("TOP_MODULE is required in setting.sh")
        return errors

    @classmethod
    def build(cls, context: BuildContext) -> Flow:
        # 1) 用 settings/blocks/config 拼 stages
        # 2) 用 inputs/outputs 表达依赖意图
        # 3) return make_flow("MYFLOW", stages)  # 自动 annotate
        ...
```

3. **触发注册**  
   在 `winflow/generator/flows/__init__.py`：

```python
from winflow.generator.flows import example, myflow  # noqa: F401
```

4. **（可选）加配置段**  
   在 `winflow/config/models.py` 的 `AppConfig` 增加 `myflow: MyFlowConfig`，并在 `config.json` 写默认值。

5. **（可选）GUI 模板**  
   在 `editor/document.py` 的 `apply_template` 增加分支，并在 UI 模板下拉框加入名称。

6. **（可选）Node 模板**  
   扩展 `builtin_node_jobs()` 或手写 `node/*.json`。

7. **测试**  
   参照 `tests/test_example_builder.py`、`tests/test_cli.py`。

### 17.2 设计 checklist

- [ ] validate 是否覆盖必填 setting  
- [ ] 主路径依赖是否只通过 **希望阻塞的那份 output** 连接  
- [ ] 旁路/并行任务是否故意不进入主链 input  
- [ ] 命令是否相对仓库根可执行  
- [ ] `make_flow` 后抽查 parents/children 是否符合拓扑  
- [ ] GUI 导出路径是否使用 `seed_relations=False`

---

## 18. 端到端示例

### 18.1 CLI 生成

```bash
# 在仓库根目录
python -m winflow.generator \
  --flow example \
  --setting example_flow/setting.sh \
  -o flow.json

python -m winflow.generator --list
# 输出: example
```

### 18.2 代码 API

```python
from pathlib import Path
from winflow.generator.core.context import BuildContext
from winflow.generator.flows.example.builder import ExampleFlowBuilder
from winflow.generator.parsers import parse_setting_sh
from winflow.generator.core.io import write_flow

settings = parse_setting_sh("example_flow/setting.sh")
ctx = BuildContext(settings=settings, blocks=[], setting_path=Path("example_flow/setting.sh"))
assert ExampleFlowBuilder.validate_context(ctx) == []
flow = ExampleFlowBuilder.build(ctx)
write_flow(flow, "flow.json")
```

### 18.3 GUI

```bash
python winflow_gui.py
```

Generator 页 → 选择 `example` → Load → 调整连线/资源 → Export 或 Sync 到 Runner。

### 18.4 生成后运行

```bash
python -m winflow.runner flow.json
```

观察 `example_flow/out/*.done` 的产生顺序：主链推进的同时，对应 `Q_*` 可并行完成。

---

## 19. 常见误解与排错

### 19.1 “我改了 stage 顺序，为什么运行顺序没变？”

因为 Runner **不按 stage 列表调度**，只按 `parents/children`。  
要改运行顺序，请改 relation 或改用于种子化的 inputs/outputs。

### 19.2 “为什么 GUI 里断开的边，重新 Load 模板后又回来了？”

Load 模板会重新 `build` + annotate。  
若是 Export 后边异常恢复，检查是否误用了 `seed_relations=True` 的导出路径。

### 19.3 “setting.sh 写了变量但没生效”

检查是否符合 `set KEY = "value"` 双引号格式；  
再确认 builder 是否真的读取该 key（example 只认 MACHINE_*）。

### 19.4 “Unknown flow type”

忘记在 `flows/__init__.py` import 新模块，注册表为空或不含你的名字。

### 19.5 “Missing input: example_flow/out/XXX.done”

上游 job 没跑成功，或工作目录不在仓库根，导致相对路径对不上。

### 19.6 “Q 阶段挡住了下一主阶段”

检查下一主阶段的 `inputs` 是否错误地依赖了 `Q_*.done`。

### 19.7 Node JSON 里没有 parents

这是故意的。Node 是积木；插入文档后由你连线，或由整体 annotate 产生。

---

## 20. 关键文件索引

| 主题 | 路径 |
|------|------|
| CLI 流水线 | `winflow/generator/cli.py` |
| Builder 抽象 | `winflow/generator/core/builder.py` |
| 注册表 | `winflow/generator/core/registry.py` |
| 数据模型 / make_flow | `winflow/generator/core/models.py` |
| 写 JSON | `winflow/generator/core/io.py` |
| BuildContext | `winflow/generator/core/context.py` |
| Example builder | `winflow/generator/flows/example/builder.py` |
| setting 解析 | `winflow/generator/parsers/setting_sh.py` |
| DAG 种子/校验 | `winflow/graph.py` |
| 编辑文档模型 | `winflow/generator/editor/document.py` |
| Link/Unlink | `winflow/generator/editor/deps.py` |
| 画布图布局 | `winflow/generator/editor/graph.py` |
| Node 库 | `winflow/generator/editor/nodes.py`、`winflow/generator/node/` |
| GUI 面板 | `winflow/ui/generator.py` |
| 配置模型 | `winflow/config/models.py` |
| 站点配置 | `config.json` |
| 示例脚本 | `example_flow/` |
| 相关测试 | `tests/test_example_builder.py`、`tests/test_cli.py`、`tests/test_gui_*.py`、`tests/test_flow_graph.py` |

---

## 附录 A：生成期 vs 编辑期 vs 运行期对照

| 阶段 | 主要模块 | parents/children | inputs/outputs |
|------|----------|------------------|----------------|
| 生成期 | `FlowBuilder` + `make_flow(seed=True)` | 由算法种子化 | builder 显式填写，并驱动种子化 |
| 编辑期 | `FlowDocument` + `deps.link/unlink` | 用户可改，导出时保留 | 可被 autofill/dummy 同步 |
| 运行期 | `FlowRunner` | **唯一调度依据** | 启动/结束存在性检查 |

## 附录 B：扩展时如何表达“并行”

并行不是靠“放在同一个 stage”，而是：

- 多个 job 共享同一父节点，且彼此没有 parents 关系  
  例如：`Q_FLOOR_PLAN` 与 `PLACE` 都只依赖 `FLOOR_PLAN`

或：

- 多个根 job（`parents: []`）同时就绪

## 附录 C：版本说明

本文档描述的是 **clean_version** 结构：

- 根目录仅保留 `winflow_gui.py` 作为 GUI 入口  
- 生成器代码位于 `winflow/generator/`  
- 默认内置 flow type 为 `example`  
- 历史 APR/PV 生成器已移除；扩展时按第 17 节新增即可

---

*文档结束。*
