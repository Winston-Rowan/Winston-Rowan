[![Winston · 从像素到动作 — From Pixels to Actions](assets/banner.svg)](https://winston-rowan.github.io/Winston-Rowan/)

![Typing SVG](https://readme-typing-svg.demolab.com?font=Noto+Serif+SC&weight=700&size=24&duration=3200&pause=1200&color=C2410C&center=true&vCenter=true&repeat=true&width=680&lines=%F0%9F%A4%96+%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%85%A8%E6%A0%88+%7C+%E6%84%9F%E7%9F%A5%C2%B7%E5%86%B3%E7%AD%96%C2%B7%E6%89%A7%E8%A1%8C;%F0%9F%8F%8E+%E4%BB%8E%E5%83%8F%E7%B4%A0%E5%88%B0%E5%8A%A8%E4%BD%9C+%C2%B7+From+Pixels+to+Actions;%F0%9F%94%97+Winston-Rowan.github.io)

---

## 👋 你好，我是 Winston

> **算法工程师 · 机器人感知 · 决策 · 执行** / 计算机视觉 / 具身智能
>
> 🎓 东北大学 (985·211·双一流) 硕士 · 📍 中国 · 深圳
>
> 🤖 主要工作：**人形机器人 + 轮式底盘**双平台全栈 —— 定位建图 · Nav2 导航 · 视觉感知 · 6D 抓取 · 行为树调度 · VLA 双臂操作 · 运动控制
>
> ✨ 从算法研究到端侧部署、从仿真训练到真机落地
>
> 🌐 个人主页：[winston-rowan.github.io/Winston-Rowan](https://winston-rowan.github.io/Winston-Rowan/)

**27 个项目 · 8 个技术领域 · 2 个机器人平台**

---

## 🧬 工具清单 · Tech Arsenal

**🤖 机器人 · 导航**

![ROS2 Humble](https://img.shields.io/badge/ROS2_Humble-22314E?style=for-the-badge&logo=ros&logoColor=white)
![Nav2](https://img.shields.io/badge/Nav2-00B8D4?style=for-the-badge&logo=ros&logoColor=white)
![FAST-LIVO2](https://img.shields.io/badge/FAST--LIVO2-00D2A0?style=for-the-badge)
![Super-LIO](https://img.shields.io/badge/Super--LIO-FF2D95?style=for-the-badge)
![BehaviorTree.CPP](https://img.shields.io/badge/BehaviorTree.CPP-FFD700?style=for-the-badge&logoColor=black)
![RTDE](https://img.shields.io/badge/RTDE-00F5FF?style=for-the-badge&logoColor=black)

**🧠 AI · 视觉**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![SAM2](https://img.shields.io/badge/SAM2-FF6B6B?style=for-the-badge)
![GroundingDINO](https://img.shields.io/badge/GroundingDINO-615FFF?style=for-the-badge)
![FoundationPose](https://img.shields.io/badge/FoundationPose-00D2A0?style=for-the-badge)
![Qwen](https://img.shields.io/badge/Qwen-615FFF?style=for-the-badge)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

**🛠️ 工程 · 工具**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## 🔬 技术领域

| 方向 | 关键技术 |
| :--- | :--- |
| 🤖 **机器人平台** | `人形机器人` · `轮式底盘` · `ROS2` · `AimRT` |
| 🗺️ **导航与规划** | `Nav2` · `MPPI / RPP` · `PSO / Theta*` · `行为树` |
| 🧭 **定位与建图** | `FAST-LIVO2` · `Super-LIO` · `FAST-LIO` · `Point-LIO` |
| 👁️ **感知与分割** | `DINOv3` · `GroundingSAM` · `SAM2 / SAM3` · `开放词汇` |
| 🎯 **抓取与 6D 位姿** | `FoundationPose` · `GraspNet` · `6D Pose` · `灵巧手` |
| 🧩 **决策与任务** | `BehaviorTree.CPP` · `任务调度` · `VLA` · `语音意图` |
| ⚙️ **控制与执行** | `UR / RTDE` · `双臂控制` · `底盘` · `强化学习控制` |
| 🧠 **大模型与部署** | `VLM / VLA` · `微调` · `量化` · `TensorRT` |

---

## 🤖 机器人核心工作 · Robotics Stack

### 🧍 机器人平台

| 项目 | 技术栈 | 关键工作 |
| :--- | :--- | :--- |
| 🦾 人形机器人平台 · 灵犀 X1 | AimRT · 强化学习运动控制 · 双臂控制 · 臂跟随 | AimRT 中间件与整机软硬件集成（硬件 / 推理 / 训练）；强化学习运动控制策略部署与联调；双臂控制、臂跟随，以及语音 / 行为树 / 云桥接入 |
| 🚗 轮式底盘机器人 | 松灵 Tracer 2.0 · Livox MID360 · FAST-LIVO2 / Super-LIO · Nav2 | 阿克曼 / 差速底盘与激光雷达、IMU 整车集成；FAR Planner 自主驾驶、地形分析与多点导航；激光-惯性定位、Nav2 规划与底盘执行链路落地 |

### 🗺️ 导航 · 定位 · SLAM

| 项目 | 技术栈 | 关键工作 |
| :--- | :--- | :--- |
| 🧭 Nav2 导航栈自研改造 | ROS2 Humble · Nav2 · PSO / Voronoi / Theta* · MPPI / RPP | 自研 nav2_voronoi / theta_star / pso 规划器插件；RetainedObstacleLayer 静态障碍保持与代价地图改造；MPPI / RPP / DWB 调参迭代、行为树导航与规划器切换 |
| 🎯 navi_server 导航服务 | Action Server · 电梯 / 充电对接 · 避障 · 模式切换 | 业务 action 入口：goThroughPoses 驱动行为树导航；电梯入梯、充电对接、障碍处理、模式切换与侧向偏好模块；由 Python 现役版演进到 C++ 重构版，含性能对比 |
| 📡 多传感器定位与 SLAM | FAST-LIVO2 · Super-LIO · FAST-LIO · LIO-SAM · Point-LIO | 激光-惯性 SLAM 多套算法集成与真机定位；点云降维 (/scan)、重定位、TF 链路与 Nav2 对接；定位漂移排查、参数调试与稳定运行保障 |
| 🛰️ 3D 导航与学习型规划 | SCAN-Planner · PCT-Planner · NeuPAN · LightNav | SCAN-Planner 代码导读与 scan_replan_fsm 调用框架；3D 导航算法参考集：SCAN / PCT / 3d-navi / Super-LIO 等 15 套；NeuPAN 神经网络规划器真机部署、LightNav-0 视觉语言导航与 MPC |
| 🗺️ NavRL++ 强化学习导航 | NavRL++ · Sim-to-Real · 端到端策略 | 基于 NavRL++ 系统级框架的导航训练；RL 导航策略 Sim-to-Real 迁移优化；视觉感知 + 决策执行端到端打通 |

### 👁️ 感知 · 抓取

| 项目 | 技术栈 | 关键工作 |
| :--- | :--- | :--- |
| 🔍 开放词汇视觉感知 | DINOv3 · GroundingSAM · SAM2 / SAM3 · Rex-Omni | DINOv3 / YOLO-DINOv2 目标检测；GroundingSAM / OnlineSAM / Lang2SegTrack 开集分割与跟踪；Rex-Omni + SAM2 / SAM3 开放词汇检测分割 |
| 🤏 抓取与 6D 位姿估计 | FoundationPose · GraspNet · 灵巧手 · 边缘部署 | FoundationPose 6D 位姿估计与 GraspNet 抓取；灵巧手（dexterous hand）与抓取调度链路；边端部署与机械臂抓取联调（Piper / AgiRobot） |
| 🧊 3D 场景图与多模态感知 | HOVSG / DOVSG · mmdetection3d · 立体视觉 · 人脸 | 点云 → 开放词汇 3D 场景图（HOVSG / DOVSG）；mmdetection3d 多传感器 3D 检测 + auto_sam；人脸识别 / 卡尔曼跟踪 / 轨迹预测、双目视差与监控节点 |
| 🧺 托盘检测与调度交付 | 俯视视觉计数 · ROS2 Action · WebSocket · 事件引擎 | 俯视托盘实时检测与 taken / returned 事件引擎；action 协议收敛、调度桥接、监视台与语音播报；历经多轮迭代交付与问题闭环修复 |
| 🕹️ 占据栅格感知与跟随 | 4 路鱼眼 · Occupancy · TensorRT · 跟随 / 迎宾 | 四路鱼眼 occupancy 张量推理（TensorRT fp16）；跟随服务、激光 / 视觉核对与迎宾交互；aarch64 预构建发版包与现场集成验证 |
| 🧠 大模型微调与部署 | Qwen · SAM2 · 量化加速 | 视觉大模型指令微调 (LoRA/QLoRA)；模型量化 (GPTQ/AWQ) 与推理加速；云边端协同部署 |

### ⚙️ 决策 · 控制

| 项目 | 技术栈 | 关键工作 |
| :--- | :--- | :--- |
| 🌳 任务调度与具身决策 | BehaviorTree.CPP · FunASR · 任务规划 · 具身智能体 | BehaviorTree.CPP 行为树与多节点任务调度；FunASR 语音识别 + 意图分类 + 任务规划 + LiveKit；知识库 + LLM 具身智能体，接入相机 / 触觉 / 运动控制 |
| 🦿 VLA 双臂操作 | VLA 推理 · 推理编排 · 双臂控制器 · 部署联调 | VLA 推理核心与推理编排（inference_core / orchestrator）；双臂控制器、动作与参数整理；机器人操作服务部署、联调与测试验证 |
| 🦾 UR 双臂控制算法 | UR · RTDE · ROS2 · RealSense D405 · Robotiq | RTDE 直连 + ROS2 驱动，双臂基座 / TCP / 手眼标定；RealSense D405 视觉 + Robotiq 夹爪自动抓取流水线；C++ 主包、pybind11 / Conan 与多平台 CI |
| 🦾 机械臂控制与端云服务 | Piper 机械臂 · EmbodyMind · 端云一体 | Piper 机械臂控制与运动接口；EmbodyMind 端云一体服务（倒水等操作任务）；机械臂子系统与整机调度联调 |
| 📐 传感器标定与部署工程 | SensorX2car · 相机-雷达标定 · TSCM · Isaac ROS | 传感器到车体标定（相机 / 雷达 / 鱼眼内外参）；TSCM 标定与极线校正、相机-雷达外参标定；现场部署包、ROS2 / Isaac ROS 集成与 OpenCV 构建 |
| 🤖 人形机器人操作 | ROS2 · 坐标对齐 · 抓取决策 | 多模态感知融合与实时决策；手眼标定与坐标系对齐；路径规划与灵巧抓取执行 |
| 🦿 工业机械臂智能控制 | 视觉伺服 · 轨迹规划 · ROS2 | 6-DOF 机械臂运动学建模；视觉引导精密装配；实时碰撞检测与避障 |
| 🚀 机器人强化学习控制 | PPO · SAC · 模仿学习 · Sim2Real | 仿真训练到真机迁移 (Sim2Real)；机械臂与移动机器人策略学习；强化学习与传统控制混合决策 |

---

## 🚀 更多项目 · 视觉与医学

### 👁️ 视觉 · 医学

| 项目 | 技术栈 | 关键工作 |
| :--- | :--- | :--- |
| 👀 眼动追踪系统 | YOLO · pix2pix · 多模态交互 | 50+ 患者数据采集；注视点回归模型；多模态人机交互 |
| 🔬 胃黏膜病理分割 | ResU-Net · LBP 增强 | 全流程自动化标注 & 分割；已应用于临床教学；封装为独立软件工具 |
| 🫁 腹部 CT 多器官分割 | DA-Unet · Swin Transformer | 弱监督学习流程；封装供医生日常使用；胰腺病灶精准定位 |
| 🩻 3D 肺部 CT 血管分割 | 3D-UNet · nn-UNet · 骨架化 | 末端血管分割优化；三维血管树重建；定量形态学分析 |
| 📹 智能监控系统 | 行为识别 · 异常检测 · 边缘部署 | 多路视频实时分析；人员行为轨迹追踪；模型量化加速与端侧部署 |
| 🔍 消化道图像拼接 | CycleGAN · SuperGlue | 全局粗配准 + 局部精配准；旋转算法自主设计；相机畸变自动校正 |

---

## 📫 联系 · Contact

[![🌐 个人主页 · 从像素到动作](https://img.shields.io/badge/🌐_个人主页-从像素到动作-C2410C?style=for-the-badge&labelColor=F3EEE1)](https://winston-rowan.github.io/Winston-Rowan/)
[![GitHub · Winston-Rowan](https://img.shields.io/badge/GitHub-Winston--Rowan-211C16?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Winston-Rowan)
[![📧 Email](https://img.shields.io/badge/📧_Email-ives.zh.wang@gmail.com-211C16?style=for-the-badge&labelColor=F3EEE1)](mailto:ives.zh.wang@gmail.com)

- 📧 邮箱：[ives.zh.wang@gmail.com](mailto:ives.zh.wang@gmail.com)
- 🌐 主页：[winston-rowan.github.io/Winston-Rowan](https://winston-rowan.github.io/Winston-Rowan/)

---

© 2026 Winston · 深圳印制 · 从像素到动作 · Built with ❤️
