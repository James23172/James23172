# 赵骁枭

华北电力大学 · 软件工程 · 2027 届

求职方向为 Java 后端开发。做过 Java 多模块系统联调，也在用 Python 开发 AI 应用，实践大模型 SDK 接入和自动化验收。

## 项目

### [BlackBox · 多车协作地图探索仿真](https://github.com/James23172/blackbox)

Java 团队课程项目。Redis 保存地图、车辆状态和探索路线，RabbitMQ 传递调度指令。我参与公共模块、联调和测试，沿移动指令、障碍判断和 Redis 状态更新排查车辆受阻与位置未更新的问题。

### [医院预约挂号系统](https://github.com/James23172/hospital-booking-system)

基于 Java、Spring Boot 和 Vue 的本地演示项目。我完善了预约扣号和取消退号流程，修复最后一个号源无法预约的问题，并让重复取消只退号一次。

- 回归验证覆盖预约扣号、取消退号、重复取消和最后一号的并发竞争。发布前复跑的 **7 项回归测试全部通过**。
- 本地演示记录中，**29 项接口检查通过**，并用 Playwright 驱动 Edge 走通从登录、预约到取消的完整流程。

### [Agent Dev Platform · 本地 AI 开发工作台](https://github.com/James23172/agent-dev-platform)

基于 OpenHands SDK 和 FastAPI，支持创建或导入项目、用自然语言迭代代码并查看变更。Agent 完成修改后，工作台用 Playwright 或 Python 单元测试检查已配置的规则，支持单独重跑验收。当前实现和运行指南见 [开发分支](https://github.com/James23172/agent-dev-platform/tree/feat/sdk-runner)。

### [钢材表面缺陷检测 · YOLOv8n / ONNX](https://github.com/James23172/steel-defect-detection)

基于 NEU-DET 完成标注转换、固定数据划分、训练预算对比和 ONNX 本地 CPU 推理核验。独立测试集 270 张图，mAP50 为 **72.8%**，mAP50–95 为 **42.7%**。仓库保留实验报告和裂纹漏检样例。
