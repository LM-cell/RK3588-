# RK3588 多路视频 AI 项目资源

## Knowledge

- [Rockchip RKNN Toolkit2 README](https://github.com/airockchip/rknn-toolkit2/blob/master/README.md)
  RKNN 官方软件栈概览。用于理解 RKNN Runtime、C/C++ API 与 NPU 推理的边界。
- [Rockchip RKNN C API：RK3588](https://github.com/airockchip/rknpu2/blob/master/runtime/RK3588/Linux/librknn_api/include/rknn_api.h)
  官方 API 定义。用于核对 `rknn_set_core_mask`、`rknn_run`、输出获取与释放的生命周期。
- [Rockchip MPP 开发参考（中文）](https://github.com/rockchip-linux/mpp/blob/develop/doc/Rockchip_Developer_Guide_MPP_CN.md)
  官方媒体处理文档。用于理解 MPP/MPI、硬件视频编解码、MppPacket 与 MppFrame；也用于纠正“MPP 编码属于 NPU”的误解。
- [FFmpeg Demuxing API](https://ffmpeg.org/doxygen/trunk/group__lavf__decoding.html)
  官方输入/解封装 API。用于理解 `avformat_open_input`、流探测和 `av_read_frame`。
- [FFmpeg Muxing API](https://ffmpeg.org/doxygen/trunk/group__lavf__encoding.html)
  官方输出/封装 API。用于理解输出上下文、写头、写包与写尾的生命周期。
- [OpenCV `cv::Mat` Reference](https://docs.opencv.org/4.x/d3/d63/classcv_1_1Mat.html)
  官方矩阵与引用计数说明。用于理解浅拷贝、`clone()`、ROI 视图和跨线程图像所有权。

## Wisdom (Communities)

- [Rockchip MPP Issues](https://github.com/rockchip-linux/mpp/issues)
  MPP 平台差异、编解码格式和缓冲区问题的真实案例；遇到板端行为与文档不一致时查询。
- [RKNN Toolkit2 Issues](https://github.com/airockchip/rknn-toolkit2/issues)
  RKNN Runtime、模型兼容性与 NPU 核分配问题的真实案例；提交问题前先带上 SDK/驱动版本和最小复现。

## Gaps

- 仓库没有记录板端系统镜像、RKNN Runtime、NPU 驱动和 MPP 库的精确兼容版本。
- 仓库没有一份可重复执行的板端部署与端到端验收步骤。
