
Sry, I'm used to **writing** in a bilingual style... 😆
Ask your AI to translate it.👻 Actually WeChat ScreenShot Translate is the most handy way.

### 🔍 Nutshell（简洁介绍）

Dual-mode simulation & analysis tool for drone–motor–propeller closed-loop systems, rooted in **signal processing and control theory**.

It supports both linear system analysis and engineering numerical iteration, with custom waveform editing and flight control blackbox data processing.

Used for disturbance capture, response/stability/energy analysis, thermal estimation and dynamic PID tuning, fully optimized for drone acro mode.

### 🏠 Hierarchy（知识架构）
```
1. 应用领域
   - 载体：无人机（Acro模式/动态PID）、电机、螺旋桨闭环系统
   - 学科：信号处理 + 控制理论

2. 系统模型层级（由理想→实际）
   - 线性时不变LTI：滤波器、连续传递函数H(s)、离散传递函数H(z)
   - 离散差分方程DEQ：H(z) ∈ DEQ；PID系统=DEQ（近似LTI）
   - 常微分方程ODE：电机理想标称模型
   - 非线性DEQ：实际工况（扰动、群延迟、非线性气动、物理约束）

3. 信号源体系
   - 自定义：波形注入、曲线编辑、叠加生成
   - 实测数据：飞控黑匣子全通道（setpoints/PID/gyro/motor占空比/RPM）
   - 数据再处理：黑匣子波形叠加、滤波
     低频逆向拟合Cubic/Bezier曲线控制点后修改原波形

4. 核心能力（双模式）
   - 分析模式：线性系统解析响应、稳定性、扰动、能量、热估算
   - 仿真模式：数值迭代、非线性工程仿真、动态PID参数优化
```

### 📊 Datashit（完整介绍）

Numerical iteration–based dual–mode simulator and analyzer for drone, motor and propeller systems, oriented to **signal processing and control theory**.

It supports both linear system analytical response and engineering–oriented numerical iteration, covering ideal model analysis and actual working condition simulation.

#### 🧩 System Modeling (Concept Clarified)

- **LTI (Linear Time-Invariant)**：Ideal linear systems, including all standard filters and transfer functions **H(s) / H(z)**
- **DEQ (Difference/Differential Equations)**：General form of dynamic equations; **ODE is a continuous special case of DEQ**
- **PID Control**：Typical discrete DEQ, with approximate LTI characteristics
- **Motor System**：Ideal state equivalent to **ODE**; transformed into **nonlinear DEQ** under real working conditions (disturbance, group delay, nonlinear aerodynamics, physical constraints)
- **H(z)**：Strictly belongs to discrete DEQ, fully compatible with numerical iteration framework

#### 📡 Signal Source System

- Support **custom injection & editing** of arbitrary waveforms and curves
- Directly import flight control blackbox data (multi-axis & multi-channel: setpoints, PID output, gyro, motor duty cycle, actual RPM, etc.)
- Blackbox waveforms support overlay, modification, filtering and post-processing
- Low-frequency components can be **reverse-fitted into cubic / Bezier curves**

#### 🎯 Core Analysis Capabilities

- Capture transient disturbance moments and calculate **signal energy**
- Compute dynamic response, system stability and convergence characteristics
- Estimate thermal behavior under continuous operation
- Optimize dynamic PID parameters and filter configurations

#### ✈️ Application Scenario

Fully optimized for **drone acro mode** and dynamic PID algorithms, serving as a professional tool that integrates linear theoretical analysis and nonlinear engineering practice for drone–motor–prop closed-loop control systems.









