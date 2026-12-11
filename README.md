# Hi, I'm casey 👋

微电子 / 集成电路方向，主修模拟 IC 设计与数字逻辑实现 —— 习惯把一个电路从原理图推导、参数手算，一路做到仿真收敛、能上板验证。

**当前关注**：CMOS 带隙基准电压源 · 两级运算放大器 · Verilog / FPGA 数字系统

---

## 🔭 正在做的事

- 设计 SMIC 0.18 µm、1.8 V 的**一阶温度补偿带隙基准源**，目标 −40~100 ℃ 内 TC < 15 ppm/℃、双路可调输出
- 用 Verilog 实现**带总线结构的 16 位处理器**，并在 Cyclone IV E 上完成按键、拨码、数码管的人机接口
- 补课：噪声与失配分析、版图寄生对基准精度的影响

---

## 🛠 技能

**模拟 / 混合信号**

![Cadence Virtuoso](https://img.shields.io/badge/Cadence-Virtuoso-1F6FEB?style=flat-square)
![Spectre](https://img.shields.io/badge/Spectre-SPICE-1F6FEB?style=flat-square)
![SMIC 0.18µm](https://img.shields.io/badge/Process-SMIC%200.18%C2%B5m-555555?style=flat-square)
![Bandgap](https://img.shields.io/badge/Circuit-Bandgap%20%2F%20OpAmp-1F6FEB?style=flat-square)

**数字 / FPGA**

![Verilog](https://img.shields.io/badge/Verilog-2001-8E44AD?style=flat-square)
![Quartus II](https://img.shields.io/badge/Quartus%20II-13.1-0071C5?style=flat-square&logo=intel&logoColor=white)
![ModelSim](https://img.shields.io/badge/ModelSim-Simulation-0071C5?style=flat-square)
![Cyclone IV](https://img.shields.io/badge/FPGA-Cyclone%20IV%20E-0071C5?style=flat-square)

**软件 / 工具**

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## 📌 项目

### 🔬 0.18 µm CMOS 带隙基准电压源 · [仓库](https://github.com/wcaseyyy/Bandgap-Reference-SMIC0.18um)

- **电流模一阶温补**：ΔV_BE 在 R1 上生成 PTAT 电流，V_BE 在 81.3 kΩ 上生成 CTAT 电流，两路相加后镜像输出
- **两级密勒补偿运放**做深度负反馈（PMOS 输入对 + NMOS 镜像负载 + 共源第二级 + 100 fF 补偿），目标开环增益 > 70 dB
- **双路可调输出** 0.83 V / 0.95 V（差值 0.12 V），靠单独调整输出电阻实现调压而不破坏温补
- 环境：SMIC 0.18 µm · 1.8 V · Cadence Spectre

### 🖥 简单 16 位处理器 · [仓库](https://github.com/wcaseyyy/simple-16bit-processor)

- **单总线数据通路**：8 × 16 bit 寄存器堆、A/G 暂存、10 选 1 总线复用器
- **9 位指令域 `IIIXXXYYY`**，支持 `mv / mvi / add / sub / and / or` 六条指令
- **2 位节拍计数器 + 组合控制单元**，T0~T3 多拍执行，`Done` 握手结束
- **上板验证**：Cyclone IV E，按键消抖、12 位拨码输入、8 位数码管动态扫描显示寄存器组
- 环境：Quartus II 13.1 · ModelSim · Verilog-2001

### 其他

- [ebike-safety-assistant](https://github.com/wcaseyyy/ebike-safety-assistant) — C 语言实现的小工具
- [life](https://github.com/wcaseyyy/life) — Python 脚本与练习

---

## 📫 联系

- GitHub：[@wcaseyyy](https://github.com/wcaseyyy) —— 有问题或想讨论电路，直接开 issue
- 代码与文档以中文为主，欢迎交流模拟电路设计与 FPGA 实现

> 保持好奇，把每一个 dB、每一个 ppm 都算清楚。
