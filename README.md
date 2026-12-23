<p align="center">
  <img src="docs/images/boki-logo.svg" width="96" height="96" alt="Boki-VideoAI Logo" />
</p>

<h1 align="center">Boki-VideoAI</h1>

<p align="center">
  <strong>面向长视频内容理解的 Video Agent 平台</strong><br>
  上传长视频，提出分析目标，获得带时间戳证据的结构化结论，并围绕同一视频持续追问与溯源核验。
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e?style=flat-square" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Java-21-f472b6?style=flat-square" alt="Java 21">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.5.9-6DB33F?style=flat-square" alt="Spring Boot 3.5.9">
  <img src="https://img.shields.io/badge/RocketMQ-5.3.4-38bdf8?style=flat-square" alt="RocketMQ 5.3.4">
  <img src="https://img.shields.io/badge/LangChain4j-Agent-20232A?style=flat-square" alt="LangChain4j">
  <img src="https://img.shields.io/badge/Vue-3-42B883?style=flat-square" alt="Vue 3">
</p>

<p align="center">
  <a href="#项目预览">项目预览</a> ·
  <a href="#核心能力">核心能力</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#系统流程">系统流程</a> ·
  <a href="#技术栈">技术栈</a> ·
  <a href="#本地运行">本地运行</a> ·
  <a href="#开源协议">开源协议</a>
</p>

---

## 项目预览

<p align="center">
  <img src="docs/images/boki-agent-result.jpg" width="100%" alt="Boki-VideoAI Agent 分析报告、Planner 计划与执行轨迹">
</p>

视频工作台集中管理上传与解析任务。选中视频后可自动路由或手动选择分析模式（通用 / 学习 / 审查 / 创作），输出绑定原始视频时间戳的结构化结论，同时可视化展示 **Planner 任务拆解、阶段执行轨迹与 Critic 证据校验指标**，支持点击时间戳溯源及上下文多轮追问。

<table>
  <tr>
    <td width="58%" align="center" valign="top">
      <a href="docs/images/boki-workbench.jpg"><img src="docs/images/boki-workbench.jpg" width="100%" alt="Boki-VideoAI 工作台首页"></a><br>
      <b>视频工作台与双栏上传入口</b><br>
      <sub>支持本地 GB 级 5MB 分片断点续传与在线视频链接导入</sub>
    </td>
    <td width="42%" align="center" valign="top">
      <a href="docs/images/boki-agent-compose.png"><img src="docs/images/boki-agent-compose.png" width="100%" alt="Boki-VideoAI 模式选择与目标输入"></a><br>
      <b>分析模式与目标编排</b><br>
      <sub>支持自动意图路由与四类结构化产物定制</sub>
    </td>
  </tr>
</table>

---

## 核心能力

长视频处理天然是**长耗时、高资源消耗、外部调用成本敏感**的场景。Boki-VideoAI 的工程架构围绕这一痛点分为四层能力：

### 1. 可靠的视频上传与异步任务链路
* **GB 级分片断点续传**：前端按 **5 MB** 分片并发上传，**Redis** 维护分片进度与 SHA-256 校验，**MinIO** 存储对象；采用 **Redisson 读写锁**（传片加读锁并发不阻塞，合并加写锁互斥）结合整体 MD5 与 `ffprobe` 视频轨探测，保障弱网传输与并发合并一致性。
* **MySQL 本地消息表 + RocketMQ 异步削峰**：将长耗时视频解析从请求主线程剥离，提交即返回 `202 Accepted`；通过任务表定时补发防丢、**90s 租约 + 20s 心跳续约与代际号**防止节点宕机任务卡死或脑裂覆盖，多次失败的任务收敛至死信台账支持后台重放。
* **内容级去重与成本限流**：基于视频 MD5 与 **Redisson 分布式锁（WatchDog 自动续期）** 实现跨任务视频上下文复用，避免长耗时锁过期和重复烧 ASR/OCR 算力；入口用 **Redis + Lua**（Hash Tag 同槽位）实现用户级与全局级双层原子限流。

### 2. 时序多模态 VideoContext
* **双分支并行抽取**：`FFmpeg` 将音频按 60 秒切片送 ASR 转写，同时通过场景变化检测 + 30 秒保底采样抽取关键帧，经感知哈希去重后由 **Tesseract OCR** 提取中英文画面文字；两路分走独立有界线程池并行执行，单路失败降级保留另一路有效数据。
* **原生进程资源治理**：通过 `MediaProcessRunner` 使用公平 `Semaphore` 限制单机最大媒体进程并发与线程预算，超时或停机时递归回收子进程树，防止高负载打爆 CPU。
* **统一证据模型**：将语音区间、OCR 文本、关键帧与时间戳融合为统一的 `VideoSegment`，向上屏蔽底层模型与工具差异。

```text
[02:00 - 03:00]
ASR      接下来讲解二叉树的前序遍历
OCR      前序遍历：根节点、左子树、右子树
Evidence frame_000125.jpg
```

### 3. 受控 AgentLoop 与证据硬校验
* **三角色受控闭环**：基于 **LangChain4j** 构建 **`Planner → Executor → Critic`** 工作流，支持通用 / 学习 / 审查 / 创作四模式自动路由。
* **代码层 + 模型层双防幻觉**：每条结论强制绑定原视频时间戳与来源（ASR / OCR / ASR+OCR），除 Critic 语义复核外，Java 代码层对时间戳区间、原文引用、否定词边界与数值冲突做确定性硬校验，不通过则触发定向补检。
* **四维预算兜底**：限制最多 **2 轮**循环，并由 `AgentExecutionBudget` 约束总时长、估算 Token 与成本上限，杜绝死循环与费用失控。

### 4. 三路混合检索与分阶段 Checkpoint 断点续跑
* **混合检索与优雅降级**：每 5 分钟生成片段摘要、关键词与 `BAAI/bge-m3` 向量，结合 **Qdrant 语义召回 + 文本关键词 + OCR 视觉关键词**三路加权排序；向量库不可用时无缝降级为本地内存余弦与关键词检索。
* **阶段级 Checkpoint 断点恢复**：以 **MySQL 为持久化真相源、Redis 为热缓存**，按阶段保存 `VideoContext`、分块、Plan、Executor 草稿与 Critic 状态，中断重跑直接从最近成功阶段恢复。
* **跨实例实时推送**：后端状态通过 **Redis Pub/Sub** 跨实例广播，并由 **Java 21 虚拟线程** 驱动 SSE 推送至前端工作台。

---

## 系统架构

```mermaid
flowchart TB
    subgraph Client["接入层"]
        Web["Vue 3 工作台 (分片上传 / SSE)"]
        Ext["Chrome 侧边栏扩展"]
    end

    subgraph API["API 与并发治理层 (Spring Boot 3 / Java 21)"]
        Upload["分片续传服务 (Redisson 读写锁 + SHA-256)"]
        Dispatch["任务派发与限流 (Redis+Lua 双层限流 / Outbox)"]
        Event["跨实例 SSE 推送 (Redis Pub/Sub + 虚拟线程)"]
    end

    subgraph MQ["异步解耦与可靠性层"]
        RMQ["RocketMQ 5.3.4 (异步削峰 + 死信台账)"]
        Lease["任务租约调度 (90s 租约 / 20s 心跳 / 定时补发)"]
    end

    subgraph Engine["多模态解析与受控 Agent 引擎"]
        Media["VideoContext 并发抽取 (FFmpeg ASR + Tesseract OCR + Semaphore)"]
        Search["三路混合检索 (Qdrant 语义 + 文本/OCR 关键词 + 本地降级)"]
        Agent["AgentLoop 闭环 (LangChain4j: Planner -> Executor -> 硬校验/Critic)"]
    end

    subgraph Store["数据与存储层"]
        MySQL[("MySQL 8 (任务表 / Checkpoint 真源)")]
        Redis[("Redis 7.4 (热缓存 / 分布式锁 / 限流)")]
        MinIO[("MinIO (视频分片 / 关键帧对象)")]
        Qdrant[("Qdrant (片段向量索引)")]
    end

    Web --> Upload
    Web --> Dispatch
    Web -.->|SSE 实时进度| Event
    Ext --> Dispatch

    Upload --> MinIO
    Upload --> Redis
    Upload --> MySQL

    Dispatch --> Redis
    Dispatch --> MySQL
    Dispatch --> RMQ
    Lease <--> MySQL
    Lease --> RMQ

    RMQ --> Media
    Media --> MinIO
    Media --> MySQL
    Media --> Search

    Search <--> Qdrant
    Search --> Agent
    Agent <--> MySQL
    Agent <--> Redis
    Agent --> Event
    Event <--> Redis
```

## 系统流程

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant Web as Vue 3 工作台
    participant API as Spring Boot API
    participant MQ as RocketMQ
    participant Worker as 分析消费者
    participant Context as VideoContext
    participant Search as Qdrant 混合检索
    participant Agent as AgentLoop
    participant State as MySQL + Redis

    User->>Web: 上传视频并填写分析目标
    Web->>API: 5MB 分片并发上传（ReadLock）与合并（WriteLock）
    API->>State: 事务写本地任务表（Outbox）
    API->>MQ: 投递视频分析任务
    API-->>Web: 立即返回 202 Accepted
    MQ->>Worker: 异步消费（90s 租约 + 20s 心跳）
    Worker->>State: 查询内容指纹复用与阶段 Checkpoint

    alt 命中可恢复阶段
        State-->>Worker: 直接从最近成功阶段恢复
    else 首次解析
        par 语音分支
            Worker->>Context: FFmpeg 60s 切片 + ASR
        and 视觉分支
            Worker->>Context: 场景抽帧 + 去重 + Tesseract OCR
        end
        Context->>State: 保存时序多模态上下文
    end

    Worker->>Search: 摘要、关键词与 Embedding 三路混合检索
    Search-->>Agent: 返回 TopK 原始证据
    loop Critic 未通过且未达到预算上限
        Agent->>Agent: Planner -> Executor -> 代码级校验 + Critic
        Agent->>Search: 按反馈定向补充缺失时段证据
    end
    Agent->>State: 持久化结构化结果与 Checkpoint
    Worker-->>Web: Redis Pub/Sub + SSE 实时推送进度与结果
    Web-->>User: 展示结论、可点击时间戳证据与多轮追问
```

---

## 技术栈

| 层次 | 技术选型 | 核心用途 |
| :--- | :--- | :--- |
| **Web 前端** | Vue 3、Vite、SSE、Marked | 午夜粉蓝主题工作台、分片上传、实时进度与安全 Markdown 展示 |
| **后端服务** | Java 21、Spring Boot 3.5.9、Undertow、MyBatis-Plus、Flyway | 鉴权、分片管理、任务编排、证据硬校验与 REST/SSE 接口 |
| **异步与并发** | RocketMQ 5.3.4、Redis 7.4、Redisson | 异步削峰、读写锁、WatchDog 内容去重、Lua 双层限流、跨实例事件 |
| **数据与存储** | MySQL 8、MinIO、Qdrant | 任务表/Checkpoint 真源、大视频与关键帧对象存储、向量语义检索 |
| **音视频与 AI** | FFmpeg、Tesseract OCR、LangChain4j、DeepSeek、TeleSpeechASR、BGE-M3 | 音视频抽取、画面文字识别、多轮 Agent 编排与文本向量化 |
| **工程与部署** | Docker Compose、JUnit 5、ArchUnit、Spotless | 一键本地中间件编排、分层架构测试与格式检查 |

---

## 本地运行

### 1. 环境准备
* **JDK 21**、**Node.js 22+**、**Docker Compose v2**
* **FFmpeg**（`ffmpeg` / `ffprobe` 可用）与 **Tesseract OCR**（安装 `chi_sim` + `eng` 语言包）

### 2. 配置环境变量
```bash
cp .env.example .env
```
编辑 `.env`：修改数据库、Redis、MinIO、Qdrant 本地密码，填入 `SILICONFLOW_API_KEY`，Windows 本地环境可显式指定 `FFMPEG_DIR` 与 `OCR_COMMAND`。

### 3. 启动中间件（MySQL / Redis / MinIO / Qdrant / RocketMQ）
```bash
docker compose --env-file .env --profile vector up -d
```

### 4. 启动后端与前端
* **后端**（`http://127.0.0.1:9090`，健康检查 `/health` 返回 `UP`）：
  ```bash
  set -a && source .env && set +a
  cd server && ./mvnw spring-boot:run
  ```
* **前端**（`http://localhost:5173`，免后端预览可直接访问 `http://localhost:5173/?demo`）：
  ```bash
  cd client && npm ci && npm run dev
  ```

停止中间件（保留本地数据与镜像）：
```bash
docker compose --env-file .env --profile vector down
```

---

## 目录结构

```text
Boki-VideoAI
├── client/              # Vue 3 工作台（Boki 午夜粉蓝主题）
├── server/              # Spring Boot 3 后端 API 与 Video Agent
├── extension/           # Chrome 侧边栏扩展
├── docs/                # 架构设计、可靠性报告、面试拆解与界面截图
├── rocketmq/            # RocketMQ Broker 配置
├── infra/               # MinIO 镜像构建定义
├── ops/                 # Prometheus 告警规则
├── scripts/             # 本地启动与全栈测试脚本
├── docker-compose.yml   # 本地中间件一键编排
└── .env.example         # 环境变量配置模板
```

---

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
