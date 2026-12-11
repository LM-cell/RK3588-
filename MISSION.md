# Mission: 掌握 RK3588 多路视频 AI 项目流程

## Why
通过当前工程建立一套可复用的代码阅读方法，能够从入口追踪多路视频的解码、推理、跟踪、拼接和推流流程，并能区分架构设计、真实可运行代码与尚未完成的优化。

## Success looks like
- 能不看文档讲清一帧图像从输入文件到 RTMP 输出的完整路径
- 能说明 FFmpeg、MPP、RGA/OpenCV、RKNN 各自负责什么
- 能按线程、缓冲区和数据所有权定位性能问题与并发问题
- 能判断一项代码属于已运行、优化中、预留或未使用状态

## Constraints
- 目标程序依赖 RK3588、AArch64 Linux 和本地 `.so`，当前 Windows 工作区只能做静态检查
- 保留用户现有未提交代码，不在本次学习整理中修改业务实现
- 第一阶段聚焦 `demo_multhread_decode_infer_mulmodel`

## Out of scope
- 模型训练与 RKNN 模型转换
- RTMP 服务器部署
- 本轮直接修复检查中发现的问题
