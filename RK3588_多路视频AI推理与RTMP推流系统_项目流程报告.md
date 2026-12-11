# RK3588 多路视频 AI 推理与 RTMP 推流系统

## Latest Project Architecture

> **多路视频 → 硬解码 → 自适应级联推理 → 融合 / 跟踪 → 拼图 → RTMP**
>
> **技术栈：** RK3588 · FFmpeg · Rockchip MPP · RGA · RKNN Runtime · NpuTaskScheduler · AdaptiveTracker · OpenCV · RTMP

---

## 1. 项目概述

本项目面向 Rockchip RK3588 边缘计算平台，构建多路实时视频 AI 分析与推流系统。系统支持 1～6 路 MP4 / RTSP 视频输入，通过 FFmpeg 完成视频流接入和解封装，利用 Rockchip MPP 完成 H.264 / H.265 硬件解码，并通过 RGA 将 NV12 图像转换为 BGR 格式。

AI 推理侧基于 RKNN Runtime 部署 Person、Helmet、CallPlay 三类检测模型，三个模型分别绑定 RK3588 的不同 NPU Core，并通过全局 `NpuTaskScheduler` 统一管理来自多路视频流的推理任务。推理流程采用 Person → ROI → Helmet / CallPlay 的级联检测结构，并结合 `AdaptiveTracker` 根据画面运动状态和 NPU 队列压力动态决定当前帧执行完整检测还是使用跟踪预测。

最终检测结果经过 `DetectionFusionManager` 统一处理，通过 OpenCV 完成 OSD 叠加后进行多路画面拼接，再经线程安全推流队列交给独立 `streamingWorker`，由 MPP 完成 H.264 硬件编码，并通过 FFmpeg 进行 FLV 封装和 RTMP 实时输出。

---

# 2. 系统六阶段总体流程

```text
┌─────────────────────────────────────┐
│ 阶段 1：系统初始化                   │
│ main()                              │
│ StreamingManager                    │
│ streamingWorker                     │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│ 阶段 2：NPU 资源初始化               │
│ Person    → NPU Core 0              │
│ Helmet    → NPU Core 1              │
│ CallPlay  → NPU Core 2              │
│ NpuTaskScheduler                    │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│ 阶段 3：多路视频输入与硬解码         │
│ MP4 / RTSP                          │
│ FFmpeg → AVPacket                   │
│ MPP Decoder → NV12                  │
│ RGA → BGR                           │
│ buffer.img                          │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│ 阶段 4：自适应级联 AI 推理           │
│ inferenceLoop()                     │
│ AdaptiveTracker                     │
│ Person → ROI                        │
│ Helmet / CallPlay                   │
│ NpuTaskScheduler                    │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│ 阶段 5：融合 / 跟踪 / OSD / 拼图     │
│ DetectionFusionManager              │
│ AdaptiveTracker update / predict    │
│ drawFusedDetections()               │
│ combineImages()                     │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│ 阶段 6：独立推流线程与 RTMP 输出     │
│ streaming_queue_                    │
│ streamingWorker()                   │
│ MPP Encoder → H.264                 │
│ FFmpeg → FLV → RTMP                 │
└─────────────────────────────────────┘
```

---

# 3. 阶段 1 · 系统初始化

## `main()`：准备输入、推流出口与全局运行状态

程序入口主要完成以下工作：

```text
main()
 │
 ├─ 解析命令行参数
 │    └─ 支持 1～6 路视频输入
 │
 ├─ 注册 SIGINT / SIGTERM
 │    └─ 控制全局 running 状态
 │
 ├─ 配置 StreamingConfig
 │    ├─ RTMP URL
 │    ├─ 输出分辨率：1280 × 720
 │    ├─ 输出帧率：24 FPS
 │    └─ 输出码率：2 Mbps
 │
 ├─ StreamingManager::initialize()
 │
 └─ StreamingManager::startStreaming()
```

### 3.1 提前启动推流线程

`startStreaming()` 会提前创建独立：

```text
streamingWorker
```

此时系统还没有产生任何视频帧，因此该线程主要阻塞等待：

```text
streaming_queue_
```

后续 `combineImages()` 一旦产生合成帧，即可直接将数据送入推流队列。

### 3.2 阶段作用

这一阶段本质上完成：

> **全局运行状态初始化 + RTMP 输出环境准备 + 推流消费者线程创建。**

---

# 4. 阶段 2 · NPU 资源初始化

## 全局只创建 3 个 RKNN 模型 + 一个 NpuTaskScheduler

新版架构在系统启动时仅创建三个全局 RKNN 模型实例：

```text
Person RKNN
   │
   └── NPU Core 0

Helmet RKNN
   │
   └── NPU Core 1

CallPlay RKNN
   │
   └── NPU Core 2
```

随后将三个模型交给：

```text
NpuTaskScheduler
```

统一管理。

---

## 4.1 新版与旧版的核心差异

旧版：

```text
Stream0 → Person0 / Helmet0 / CallPlay0
Stream1 → Person1 / Helmet1 / CallPlay1
Stream2 → Person2 / Helmet2 / CallPlay2
Stream3 → Person3 / Helmet3 / CallPlay3
```

多路视频各自持有模型实例。

新版：

```text
Stream0 ─┐
Stream1 ─┤
Stream2 ─┼──→ NpuTaskScheduler
Stream3 ─┤
Stream4 ─┤
Stream5 ─┘
              │
      ┌───────┼────────┐
      ▼       ▼        ▼
   Person   Helmet   CallPlay
   Core0    Core1     Core2
```

所有视频流通过：

```cpp
scheduler.submit(...)
```

提交推理任务。

### 4.2 设计意义

> **将分散式 NPU 任务提交改造成全局统一调度，减少重复 RKNN Context，并提高多路视频场景下 NPU 资源调度的可控性。**

---

# 5. 阶段 3 · 多路视频输入与硬解码

## `manager.load_stream(i)` → `StreamLoader` 解码线程

每一路视频对应一个独立 `StreamLoader`。

整体数据链路：

```text
MP4 / RTSP
    │
    ▼
FFmpeg
avformat_open_input()
    │
    ▼
av_read_frame()
    │
    ▼
AVPacket
    │
    ▼
Rockchip MPP Decoder
H.264 / H.265 硬解码
    │
    ▼
NV12
    │
    ▼
RGA
NV12 → BGR
    │
    ▼
buffer.img
```

---

## 5.1 关键函数调用关系

```text
manager.load_stream(i)
        │
        ▼
创建 StreamLoader
        │
        ▼
StreamLoader::open()
        │
        ├─ FFmpeg 打开 RTSP / MP4
        ├─ 查找视频流
        └─ 初始化 MppDecoder
        │
        ▼
启动独立解码线程
        │
        ▼
StreamLoader::operator()()
        │
        ▼
read_frame()
        │
        ▼
av_read_frame()
        │
        ▼
AVPacket
        │
        ▼
MppDecoder::Decode()
        │
        ▼
mpp_decoder_frame_callback()
        │
        ▼
RGA：NV12 → BGR
        │
        ▼
buffer.img
```

---

## 5.2 每路一个解码线程

每一路视频独立维护：

```text
Decode Thread
     │
     ▼
buffer.img
```

推理线程通过 mutex 读取：

```text
解码线程
   │ 写
   ▼
buffer.img
   ▲
   │ 读 + clone
inferenceLoop
```

---

## 5.3 最新帧覆盖策略

项目没有为所有解码帧建立无限队列，而是只保留：

```text
当前最新帧
```

如果：

```text
解码速度 = 30 FPS
推理速度 = 10 FPS
```

旧帧允许被新帧覆盖。

这样避免：

```text
F1 → F2 → F3 → F4 → ... → 延迟不断累积
```

而是：

```text
始终优先处理最新画面
```

### 阶段作用

> **FFmpeg 负责视频接入和解封装，MPP 负责硬解码，RGA 负责图像格式转换，最终以 `buffer.img` 作为解码线程与 AI 推理线程之间的数据接口。**

---

# 6. 阶段 4 · 自适应级联 AI 推理

## `inferenceLoop()`：先判断当前帧是否值得调用 NPU

每一路视频启动一个：

```text
inferenceLoop(stream_id)
```

核心流程：

```text
buffer.img
    │
    ▼
clone 当前最新帧
    │
    ▼
AdaptiveTracker::shouldInfer()
    │
    ├── infer = true  → runCascade()
    │
    └── infer = false → tracker.predict()
```

---

## 6.1 自适应推理调度

核心代码逻辑：

```cpp
tracker.shouldInfer(
    frame,
    scheduler.totalQueueDepth()
)
```

判断依据主要包括：

```text
当前画面运动评分
        +
NPU 任务队列深度
```

因此新版不再采用固定：

```text
每 N 帧执行一次推理
```

而是动态改变推理频率。

### 两条路径

```text
                  shouldInfer()
                       │
             ┌─────────┴─────────┐
             │                   │
           true                false
             │                   │
             ▼                   ▼
        runCascade()        tracker.predict()
         调用 NPU             不调用 NPU
```

#### infer = true

执行完整级联检测。

#### infer = false

跳过 NPU，通过 Tracker 根据历史目标状态预测当前帧目标位置。

### 设计意义

```text
画面稳定
   ↓
降低推理频率

运动明显
   ↓
提高推理频率

NPU 队列积压
   ↓
减少新任务提交
```

这比固定跳帧更接近：

> **自适应推理调度。**

---

# 7. `runCascade()` · Person → ROI → Helmet / CallPlay

新版 AI 推理不是三个模型都对整张图执行。

完整结构：

```text
整帧
 │
 ▼
Person Detection
 │
 ▼
cleanPersons()
 │
 ▼
cascadeEligible()
 │
 ▼
最多选择 4 个 Person
 │
 ├─────────────────┐
 ▼                 ▼
Head ROI          Body ROI
 │                 │
 ▼                 ▼
Helmet            CallPlay
Core1              Core2
 │                 │
 └────────┬────────┘
          ▼
appendBestSecondary()
          │
          ▼
DetectionFusionManager
```

---

## 7.1 Stage 1：Person 整帧检测

Person 模型先对完整视频帧执行检测：

```text
Frame
  │
  ▼
scheduler.submit(Person)
  │
  ▼
NPU Core 0
  │
  ▼
Person detections
```

随后：

```text
cleanPersons()
```

负责：

- 低置信度人员框过滤；
- 过小人员框过滤；
- 面积过滤；
- IoU / IoM 重复人员框过滤。

---

## 7.2 `cascadeEligible()` · 二级任务筛选

并不是所有 Person 都进入 Helmet / CallPlay 推理。

通过：

```text
cascadeEligible()
```

筛选具有较高价值的人员目标。

同时限制：

```text
max_cascade_rois = 4
```

即：

> **每帧最多选择 4 个 Person 进入二级模型。**

这样避免高密度场景下产生过多 Helmet / CallPlay 推理任务。

---

## 7.3 Helmet Head ROI

```text
Person Box
    │
    ▼
helmetRoi()
    │
    ▼
Head ROI
    │
    ▼
scheduler.submit(Helmet)
    │
    ▼
NPU Core 1
```

---

## 7.4 CallPlay Body ROI

```text
Person Box
    │
    ▼
callplayRoi()
    │
    ▼
Body ROI
    │
    ▼
scheduler.submit(CallPlay)
    │
    ▼
NPU Core 2
```

---

## 7.5 `appendBestSecondary()`

二级模型结果产生后需要将：

```text
ROI 内部坐标
```

重新映射回：

```text
原始完整视频帧坐标
```

同时根据 Person 的几何位置关系进行过滤：

```text
Helmet
  ↓
是否位于头部合理区域？

CallPlay
  ↓
是否位于人体 / 手部合理区域？
```

最终只保留几何上合理且置信度更高的二级检测结果。

---

# 8. 阶段 5 · 融合、跟踪、OSD 与多路拼图

## `DetectionFusionManager::fuseDetections()`

输入：

```text
Person
+
Helmet
+
CallPlay
```

输出：

```text
std::vector<FusedDetection>
```

主要职责：

- 统一不同模型输出结构；
- 根据空间位置关联结果；
- 处理置信度；
- 消除明显重复框；
- 为 Tracker 和 OSD 提供统一检测结果。

---

## 8.1 AdaptiveTracker 更新 / 预测

如果当前帧执行真实检测：

```text
runCascade()
    │
    ▼
FusedDetection
    │
    ▼
tracker.update()
```

Tracker 更新内部目标状态。

如果当前帧不执行 NPU：

```text
tracker.predict()
```

根据历史轨迹预测当前目标位置。

因此：

```text
检测帧：
NPU Detection → Tracker Update

非检测帧：
Tracker Predict
```

---

## 8.2 OSD 可视化

最终结果通过：

```text
drawFusedDetections()
```

叠加：

- 检测框；
- 类别；
- 状态；
- 置信度。

输出后保存到：

```cpp
images[stream_id]
```

形成：

```text
Stream0 → images[0]
Stream1 → images[1]
Stream2 → images[2]
...
```

---

## 8.3 `combineImages()` 多路拼图

独立合成线程读取：

```text
images[0...N]
```

将多路视频 resize 后合成为：

```text
1280 × 720
```

### 布局策略

```text
≤ 4 路
→ 2 列

5 ～ 6 路
→ 3 列
```

四路示例：

```text
┌──────────────┬──────────────┐
│   Stream 0   │   Stream 1   │
├──────────────┼──────────────┤
│   Stream 2   │   Stream 3   │
└──────────────┴──────────────┘
```

输出节奏：

```text
24 FPS
```

---

# 9. 阶段 6 · 独立推流线程与 RTMP 输出

## 网络 I/O 与前端 AI 流水线解耦

多路合成画面生成后：

```text
combineImages()
      │
      ▼
addStreamingData()
      │
      ▼
streaming_queue_
      │
      ▼
streamingWorker()
```

---

## 9.1 `addStreamingData()`

作用：

> 将已经完成 OSD 和多路拼接的视频帧放入线程安全推流队列。

---

## 9.2 队列水位与丢旧帧

如果：

```text
视频生产速度 > 网络发送速度
```

队列会积压。

项目通过：

```text
队列过长
    │
    ▼
丢掉最旧帧
    │
    ▼
优先保留最新帧
```

保证：

> **宁可适当丢帧，也避免 RTMP 延迟持续累积。**

---

## 9.3 `streamingWorker()`

独立消费者线程：

```text
streaming_queue_
      │
      ▼
streamingWorker()
      │
      ▼
MPP Encoder
      │
      ▼
H.264
      │
      ▼
FFmpeg AVPacket
      │
      ├─ PTS
      └─ DTS
      │
      ▼
FLV Mux
      │
      ▼
RTMP Server
      │
      ▼
播放器
```

### 模块职责

| 模块 | 作用 |
|---|---|
| MPP Encoder | 视频帧 → H.264 硬件编码 |
| FFmpeg | AVPacket、PTS / DTS、FLV 封装 |
| RTMP | 实时网络输出 |

### 设计意义

网络 I/O 被隔离在独立 `streamingWorker` 中，因此网络抖动不会直接阻塞：

```text
解码
↓
NPU 推理
↓
Tracker
↓
OSD
↓
拼图
```

---

# 10. 五个关键数据交接点

整个系统最值得记住的是以下五个数据接口。

---

## ① `AVPacket`

```text
FFmpeg
   │
   ▼
AVPacket
   │
   ▼
MPP Decoder
```

作用：

> FFmpeg 解封装后的 H.264 / H.265 压缩码流进入 MPP 硬件解码器。

---

## ② `buffer.img`

```text
解码线程
   │
   ▼
buffer.img
   │
   ▼
inferenceLoop
```

作用：

> 解码模块和 AI 推理模块之间的数据接口。

---

## ③ Scheduler Task

```text
多个 inferenceLoop
        │
        ▼
scheduler.submit()
        │
        ▼
NpuTaskScheduler
        │
        ▼
RKNN / NPU
```

作用：

> 多路视频推理需求和有限 NPU 资源之间的统一任务接口。

---

## ④ `images[i]`

```text
单路推理 / OSD
      │
      ▼
images[i]
      │
      ▼
combineImages()
```

作用：

> 单路 AI 视频与多路拼图线程之间的数据接口。

---

## ⑤ `streaming_queue_`

```text
combineImages()
      │
      ▼
streaming_queue_
      │
      ▼
streamingWorker()
```

作用：

> 图像处理流水线与网络推流流水线之间的解耦接口。

---

# 11. 系统线程关系

以 4 路视频为例：

```text
                           main()
                              │
            ┌─────────────────┼─────────────────┐
            │                 │                 │
            ▼                 ▼                 ▼
     streamingWorker      Decode Thread     inferenceLoop
                          × 4 路            × 4 路
                                               │
                                               ▼
                                       NpuTaskScheduler
                                      ┌────────┼────────┐
                                      ▼        ▼        ▼
                                   Person   Helmet   CallPlay
                                   Core0    Core1     Core2

                              +
                              │
                              ▼
                       combineImages Thread
```

主要分为：

1. **多路解码线程**
2. **多路 inferenceLoop 推理控制线程**
3. **全局 NpuTaskScheduler**
4. **一个多路画面合成线程**
5. **一个独立 streamingWorker 推流线程**

---

# 12. 完整数据流

```text
MP4 / RTSP
    │
    ▼
FFmpeg
拉流 / 解封装
    │
    ▼
AVPacket
    │
    ▼
MPP Decoder
H.264 / H.265 硬解码
    │
    ▼
NV12
    │
    ▼
RGA
NV12 → BGR
    │
    ▼
buffer.img
    │
    ▼
inferenceLoop()
    │
    ▼
AdaptiveTracker::shouldInfer()
    │
    ├──────────── false ──────────────┐
    │                                ▼
    │                         tracker.predict()
    │
   true
    │
    ▼
runCascade()
    │
    ▼
Person 整帧检测
    │
    ▼
cleanPersons()
    │
    ▼
cascadeEligible()
    │
    ▼
最多 4 个 Person ROI
    │
    ├────────────────┐
    ▼                ▼
Head ROI          Body ROI
    │                │
    ▼                ▼
Helmet           CallPlay
Core1             Core2
    └───────┬────────┘
            ▼
appendBestSecondary()
            │
            ▼
DetectionFusionManager
            │
            ▼
AdaptiveTracker::update()
            │
            ▼
           OSD
            │
            ▼
       images[i]
            │
            ▼
     combineImages()
            │
            ▼
       1280 × 720
            │
            ▼
   streaming_queue_
            │
            ▼
    streamingWorker()
            │
            ▼
       MPP Encoder
            │
            ▼
          H.264
            │
            ▼
      FFmpeg / FLV
            │
            ▼
           RTMP
            │
            ▼
     Server / Player
```

---

# 13. 一句话主线

> **多路 MP4 / RTSP 经 FFmpeg 解封装和 MPP 硬解码后，由全局 NpuTaskScheduler 执行 Person → ROI → Helmet / CallPlay 级联推理；AdaptiveTracker 根据运动状态和 NPU 队列压力动态决定当前帧进行真实检测还是跟踪预测，结果经 DetectionFusionManager、OSD 和多路拼接后，通过线程安全队列交给独立 streamingWorker，最终由 MPP 完成 H.264 硬编码，并经 FFmpeg 完成 FLV 封装和 RTMP 实时输出。**

---

# 14. 面试版 1 分钟流程

```text
输入侧：
MP4 / RTSP
→ FFmpeg 解封装
→ MPP H264/H265硬解码
→ RGA NV12→BGR
→ 最新帧 buffer.img

AI侧：
每路 inferenceLoop
→ AdaptiveTracker 判断是否调用 NPU
→ NpuTaskScheduler 全局调度
→ Person整帧检测
→ Person ROI
→ Helmet / CallPlay级联检测
→ DetectionFusionManager
→ Tracker

输出侧：
OSD
→ images[i]
→ 多路拼图
→ streaming_queue_
→ 独立 streamingWorker
→ MPP H.264硬编码
→ FFmpeg FLV封装
→ RTMP
```

---

# 15. 项目关键词

`RK3588` · `C++` · `FFmpeg` · `Rockchip MPP` · `RGA` · `RKNN Runtime` · `NPU Core Binding` · `NpuTaskScheduler` · `AdaptiveTracker` · `Cascade Inference` · `Detection Fusion` · `OpenCV OSD` · `Producer-Consumer` · `RTMP`

---

# 16. 性能问题定位与优化

> **四路并发时 RTMP 只有 18.3 FPS，问题不在 NPU 算力，而在串行链路和各段之间的相互等待。把一条串行链拆成多线程流水线，配合全局 NPU 调度、有界队列、自适应跳帧和减少整帧拷贝之后，同样测试条件下输出升到 23.7 FPS，三核 NPU 平均负载从 84.5% 降到 68.2%。**

---

## 16.1 现象：单路正常，四路掉到 18.3 FPS

| 场景 | RTMP 输出 | 画面表现 |
|---|---|---|
| 单路运行 | 24 FPS，达到目标帧率 | 实时 |
| 四路并发 | 18.3 FPS | 各路处理相互等待，画面实时性下降 |

真正值得注意的不是“变慢了”，而是**慢的方式**。如果只是算力被四路平分，各路会独立退化；实际是稳定在 18.3 FPS，并且四路互相牵制。这说明大量时间花在**排队和等待**上，而不是 CPU / NPU 一直在满负荷计算。

这一条判断决定了后面所有动作的方向：先查整条链路，不先换模型、不先降分辨率、不先加核。

---

## 16.2 排查方法：先分清“在算”还是“在等”

### 三级证据

| 证据 | 采集位置 | 回答的问题 |
|---|---|---|
| 每帧时间戳 | 解码、推理、合成、编码、发送各阶段入口 | 一帧在各段各花多久 |
| 队列水位 | `NpuTaskScheduler::totalQueueDepth()`、`streaming_queue_.size()` | 任务是在算，还是在排队 |
| 资源占用 | CPU 各核、NPU 三核负载 | 是算力饱和，还是线程空转 |

### 代码里已有的两处打点

`npu_scheduler.cpp` 的 worker 循环给每个任务记录 `enqueued_at`，完成后分别统计两个时间：

```text
wait_ms  = 开始执行 - 入队时间      // 排队等待
infer_ms = 执行结束 - 开始执行      // 真实推理
```

`main.cpp` 每 120 帧打印一次调节状态：

```text
[adaptive] stream=0 interval=2 motion=0.041 tracks=3 npu_queue=0
[npu] avg infer ms: person=… helmet=… callplay=…; avg wait ms: …/…/…
```

### 判据

```text
infer_ms 稳定、wait_ms 很高    →  NPU 在排队，瓶颈在提交侧或消费侧
infer_ms 与 wait_ms 同时升高   →  确实算不过来，才考虑减模型 / 降分辨率 / 降帧率
infer_ms 很低、端到端延迟仍大  →  瓶颈不在 NPU，查合成、编码和发送
```

排查结果落在第一类：负载 84.5% 已经不低，但队列水位和各段耗时对不上——帧更多是在等上一段交付，而不是在 NPU 里算。时间消耗在串行等待的放大上。

---

## 16.3 对照实验：先把变量分开

四组对照，每次只改变一个维度：

| 维度 | 对照组 | 要排除的误判 |
|---|---|---|
| 路数 | 单路 vs 四路 | 并发放大效应 |
| 出口 | 本地落盘 vs RTMP 推流 | 把网络问题当成推理问题 |
| 输入 | 保持分辨率、帧率、模型完全一致 | 用降规格换来的“变快” |
| 内存 | 整帧拷贝次数、运行 30 分钟后 RSS 与队列长度 | 泄漏或队列只涨不降 |

判读方式：

| 现象 | 结论 |
|---|---|
| 本地 24 FPS、RTMP 只有 18 FPS | 发送段阻塞，查编码与网络，不查推理 |
| 本地与 RTMP 同时掉到 18 FPS | 前端流水线（解码 / 推理 / 合成） |
| 运行越久越慢，队列只涨不降 | 消费能力不足，或有资源未释放 |

这一步的价值在于**避免误判**：网络问题、内存问题都会表现为“FPS 低”，如果不分开测，很容易把发送端阻塞误判成 NPU 算力不足，从而去改模型。

---

## 16.4 改造一：串行链路 → 多线程流水线

```text
改造前：一条串行链，慢一段，全链等

解码 ──► 推理 ──► 合成 ──► 编码 ──► 发送
  ▲                                    │
  └────────── 同一线程依次执行 ◄────────┘
```

```text
改造后：段与段之间只交接“最新帧 / 队列”

Decode Thread × N ──► buffer.img ──► inferenceLoop × N ──► images[i]
                                                                │
                                                       combineImages
                                                        （24 FPS 节拍）
                                                                │
                                                       streaming_queue_
                                                                │
                                                       streamingWorker
```

| 线程 | 数量 | 职责 | 与相邻段的接口 |
|---|---|---|---|
| 解码线程 | 每路 1 | FFmpeg 解封装 + MPP 解码 + RGA 转 BGR | `buffer.img`（只保留最新帧） |
| inferenceLoop | 每路 1 | 跳帧判断、级联推理、跟踪、OSD | `images[i]` |
| 合成线程 | 1 | 多路 resize、拼图 1280×720 | `streaming_queue_` |
| 推流线程 | 1 | MPP 编码、FLV 封装、RTMP 发送 | 网络 |

关键不在“多开几个线程”，而在于**每一段都有自己的消费节奏**：解码慢不会把推理线程挂在 `av_read_frame` 上，推流慢不会把合成线程挂在 socket 上。合成本身用 `sleep_until` 对齐绝对时间，24 FPS 节拍不会随处理耗时累积漂移。

---

## 16.5 改造二：全局 NPU 调度，复用 RKNN Context

```text
改造前：每路各自持有 3 个模型

4 路 × 3 模型 = 12 个 RKNN Context
```

```text
改造后：3 个全局模型绑定 3 个 NPU Core，所有流共享

Stream0..5 ──► submit(slot, stream_id, image)
                        │
                        ▼
                 队列[slot]  ──►  worker[slot]  ──►  Core[slot]
```

三点收益：

| 变化 | 效果 |
|---|---|
| Context 从 12 个降到 3 个 | 初始化时间、内存占用线性下降 |
| 每个模型一条队列 + 一个 worker | 任务天然按核隔离，不会出现多路争抢同一个核 |
| `submit()` 返回 `future` | 调用方等的是“结果”，而不是独占 NPU；提交即返回，预处理与推理重叠 |

`cv::Mat` 入队时是浅拷贝，靠引用计数把整帧或 ROI 保活到 worker 用完为止，不需要给每个排队任务做一次深拷贝。

---

## 16.6 改造三：实时性优先——有界队列 + 丢旧帧 + 自适应跳帧

### 丢旧帧

```cpp
if (streaming_queue_.size() > 10) {
    streaming_queue_.pop();     // 丢最旧的一帧
    stats_.frames_dropped++;
}
```

```text
生产 > 消费 且队列无界  →  延迟随运行时间线性增长（越看越“落后”）
生产 > 消费 但有界队列  →  延迟有上界，代价是丢帧
```

实时视频的第一指标是延迟，不是“一帧都不能少”。队列设上限、满了丢最旧帧，画面始终停在最新时刻附近。

### 自适应跳帧

`AdaptiveTracker::shouldInfer()` 只吃两个信号：

```text
运动评分（160×90 灰度帧差）  →  画面变化快，多推理
NPU 队列深度                 →  已经积压，少提交
```

| 运动评分 | 推理间隔 | 典型画面 |
|---|---|---|
| > 0.075 | 每帧 | 剧烈运动 |
| > 0.030 | 每 2 帧 | 一般运动 |
| > 0.012 | 每 3 帧 | 轻微变化 |
| 其余 | 每 4 帧 | 近似静止 |

队列深度 ≥ 1 再退一档，≥ 3 退到最大间隔。不推理的帧走 `tracker.predict()`，用上一帧速度外推目标框，不占 NPU。

代价要说清楚：静止场景下框的位置由预测给出，可能出现轻微漂移，验收时不能只看 FPS，还要看跟踪框的抖动和漏跟。

---

## 16.7 改造四：减少整帧深拷贝与所有权混乱

| 环节 | 改造前 | 改造后 |
|---|---|---|
| 解码 → 推理 | 每帧拷贝整帧 | 仍保留 1 次 `clone()`：推理期间解码线程会继续覆盖 `buffer.img`，这一份必须独立持有 |
| 推理 → 合成 | 再拷贝一次进 `images[i]` | `std::move` 移交所有权，拷贝为 0 |
| 合成 → 推流 | 拷贝进队列 | 队列持有 `cv::Mat` 引用，编码前才按需克隆 |
| ROI 入队 | 每个任务克隆 ROI | 浅拷贝头 + 引用计数保活，拷贝为 0 |

原则上只付**必须付**的那一次：推理线程拿到的帧必须与解码缓冲解耦，否则 NPU 还在读、解码线程已经写进去了。其余环节全部改成移交所有权或共享引用计数。

对应的两个约定：

```text
images[i] 由合成线程 move 取走并 release 槽位  →  同一帧不会被两个消费者读到
所有跨线程帧都靠 cv::Mat 引用计数保活         →  不用手工管理裸指针和释放时机
```

---

## 16.8 结果

测试条件：4 路输入，输出 1280×720、目标 24 FPS，三模型与输入分辨率前后一致。

| 指标 | 改造前 | 改造后 | 变化 |
|---|---|---|---|
| RTMP 输出帧率 | 18.3 FPS | 23.7 FPS | +29.5% |
| 三核 NPU 平均负载 | 84.5% | 68.2% | −16.3 个百分点 |

两个数字要一起看：

- **帧率涨、负载降**，说明单位帧的计算成本下降，是流水线效率提升，而不是把 NPU 压得更满。
- **23.7 FPS 已经贴着发送端的节拍上限**：`streamingWorker` 每帧编码后再 `sleep_for(1000/fps)`，这个固定间隔本身就把上限压在 24 FPS 附近。也就是说，四路推理不再是瓶颈，瓶颈转移到了发送端。

---

## 16.9 归因边界：四项改造叠加，单项贡献未知

这组数字能证明“整条流水线变快了”，不能证明“每一项各贡献多少”。要拆开，需要逐项开关的对照矩阵：

| 组 | 流水线 | 全局调度 | 队列 / 跳帧 | 拷贝优化 | 观察目标 |
|---|---|---|---|---|---|
| A | ✗ | ✗ | ✗ | ✗ | 基线 18.3 FPS |
| B | ✓ | ✗ | ✗ | ✗ | 解耦带来的收益 |
| C | ✓ | ✓ | ✗ | ✗ | Context 复用的收益 |
| D | ✓ | ✓ | ✓ | ✗ | 实时性策略的收益（负载下降的主因） |
| E | ✓ | ✓ | ✓ | ✓ | 最终 23.7 FPS / 68.2% |

测量条件：

- 输入固定：同一批视频源、同分辨率、同帧率、同模型版本；
- 每组运行不少于 5 分钟，取三次中位数；
- 指标不只看 FPS：端到端延迟 P50 / P95、丢帧率、`wait_ms`、三核负载一起记；
- 24 FPS 的发送节拍会掩盖流水线收益，对照组需要先把 `fps` 提高或改成不节流落盘，**先解锁上限，再比较差异**。

---

## 16.10 复盘：三条可复用的判断

> **一、先量再猜。** 队列长度、`wait_ms` 与 `infer_ms` 的比值，比“负载 80% 多”这类单一数字更能定位问题；先分清在算还是在等，再决定动哪里。
>
> **二、实时系统的第一指标是延迟，不是吞吐。** 有界队列 + 丢旧帧 + 自适应跳帧，牺牲的是“每一帧都算”，换来的是画面始终跟得上当前时刻。
>
> **三、优化必须可归因。** 四项改造一起上线只能得到“变快了”；要回答“哪一项值钱”，只能靠逐项开关的对照实验。

一句话总结这一节：

> **四路 18.3 FPS 的瓶颈不是 NPU 算力，而是串行链路；拆流水线、统一调度、有界队列加自适应跳帧、减少整帧拷贝之后，输出升到 23.7 FPS，NPU 负载降到 68.2%，并且瓶颈已经从推理段转移到发送端节拍。**
