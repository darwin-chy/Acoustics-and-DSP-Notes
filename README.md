# Acoustics & DSP Notes / 声学与信号处理技术笔记

Personal engineering notes, simulation experiments, and embedded benchmarks covering **acoustics, real-time audio signal processing, vibration analysis, and applied deep learning**.  
个人在**声学、实时音频信号处理、振动信号分析与深度学习应用**方向的技术笔记、算法仿真与嵌入式实测记录。

> *Note: Articles are written in Chinese with bilingual index summaries. `acoustics/` is actively updated (ordered from recent / engineering-focused notes to foundational topics), while `dsp/` and `ai/` archive earlier signal processing and fault diagnosis work.*  
> *注：正文为中文，目录采用英中双语对照。`acoustics/` 为当前持续更新板块（按“新近/工程实战 → 底层基础”排序）；`dsp/` 与 `ai/` 为早期信号处理与故障诊断工作的归档记录。*

---

### 🎧 1. Acoustics & Audio Signal Processing / 声学与音频信号处理 (`acoustics/`)

> *Actively maintained. Covers embedded real-time filtering, spatial sound field control, acoustic simulation, active noise control (ANC), speech front-end (3A), and digital filter design.*  
> *持续更新中。涵盖嵌入式实时滤波、空间声场控制、物理声学仿真、主动降噪（ANC）、语音前端（3A）及数字滤波器设计。*

| Topic / 主题 | Article / 文章 | Focus / 核心要点 |
| :--- | :--- | :--- |
| Phased-Array & WFS<br>相控阵空间音频 | **[Phased-Array Spatial Audio: Hybrid WFS & ERB Diffuse Bed](acoustics/spatial_wfs_diffuse_bed.md)**<br>相控阵空间音频：WFS 与弥散声床解析 | Hybrid WFS + VBAP, STFT 2×2 PCA separation, ERB diffuse bed, and 5 binaural D2 HRIR benchmarks (companion repo: [phased-array-spatial-audio](https://github.com/darwin-chy/phased-array-spatial-audio)).<br>混合 WFS+VBAP、STFT 2×2 PCA 分离、ERB 弥散声床及 5 组 D2 HRIR 双耳实测对比（配套数据仓库见上）。 |
| Psychoacoustics<br>心理声学与调音 | **[Acoustic Principles of Good Sound: Timbre, Space, and Dynamics](acoustics/acoustics_good_sound_principles.md)**<br>好音效的声学原理：音色、空间与动态 | Quantifiable timbre (Harman target), spatial cues (ITD/ILD/Haas/IACC/D-R), dynamics, and 6-stem remixing case study.<br>音色（哈曼目标曲线）、空间（ITD/ILD/哈斯效应/IACC/干湿比）与动态三维度拆解及 6 轨老歌重混案例。 |
| Filter Design<br>FIR 进阶与阶数 | **[Advanced FIR Filter Usage and Tap-Order Selection](acoustics/embedded_fir_advanced_order_selection.md)**<br>FIR 滤波器的进阶用法与阶数选择 | Fractional delay, low-frequency resolution (`fs/N`), arbitrary magnitude/phase decoupling, and tap-order trade-offs.<br>亚采样小数延时、低频频率分辨率、任意幅相解耦校准及 48 kHz 阶数工程取舍。 |
| Embedded DSP<br>嵌入式实时滤波 | **[Long FIR Filtering: Time-Domain vs. Frequency-Domain Partitioned Convolution](acoustics/embedded_long_fir_partitioned_convolution.md)**<br>长 FIR 滤波器：时域卷积与频域分段卷积的性能对比 | 1024-tap 32-ch FIR overlap-save benchmark on PC and RK3576 (single-core A72/A53).<br>32 通道 1024 阶 FIR 分段卷积的 PC 与 RK3576（单核 A72/A53）真机耗时及误差实测。 |
| Sound Field Control<br>空间声场控制 | **[From Wave Field Synthesis to Sound Zones: WFS, ACC, and IWS](acoustics/spatial_wfs_acc_iws_sound_zones.md)**<br>从波场合成到声学分区：WFS、ACC 与 IWS 如何重塑我们的听觉空间？ | Multi-zone acoustic contrast control, WFS principles, and bright/dark zone trade-offs.<br>多音区声学对比度控制（ACC）、波场合成（WFS）及亮暗区权衡分析。 |
| Acoustic Simulation<br>物理声学仿真 | **[Overview of Acoustic Simulation Methods: GA, FEM, and BEM](acoustics/sim_acoustic_ga_fem_bem.md)**<br>声学仿真方法梳理：从几何声学到有限元 / 边界元 | Physical assumptions, frequency boundaries, and applicability of GA, FEM, and BEM.<br>几何声学（GA）、有限元（FEM）与边界元（BEM）的物理假设、频段边界与适用场景。 |
| Spatial Audio<br>空间音频 | **[Ambisonics Fundamentals and Encoding/Decoding](acoustics/spatial_ambisonics_fundamentals.md)**<br>Ambisonics 技术详解 | Spherical harmonics, FOA/HOA representation, and Python simulation examples.<br>球谐函数基础、FOA/HOA 编解码原理及 Python 仿真实验。 |
| Array Processing<br>阵列信号处理 | **[SVD in Spatial Audio: Decoupling Multi-Channel Sound Fields](acoustics/spatial_svd_audio_modes.md)**<br>SVD 与空间音频：解开多通道声场耦合的“万能钥匙” | Acoustic modes, steering vector extraction, HOA compression, and Python demos.<br>声学模态解耦、空间导向矢量盲提取、HOA 降维原理及 Python 实验代码。 |
| Active Noise Control<br>主动降噪 | **[ANC Secondary Path Measurement Methods](acoustics/anc_secondary_path_modeling.md)**<br>ANC 主动降噪：次级路径测量方法 | Offline/online secondary path identification and practical measurement considerations.<br>次级路径离线/在线辨识方法及实测中的工程注意事项。 |
| Active Noise Control<br>主动降噪 | **[Active Noise Control (ANC) Fundamentals](acoustics/anc_fundamentals.md)**<br>ANC 主动降噪技术详解 | Feedforward/feedback architectures, FxLMS, and physical latency constraints.<br>前馈/反馈架构、FxLMS 核心算法与物理延迟约束分析。 |
| Speech Front-End<br>语音前端（3A） | **[Beamforming for Speech Enhancement](acoustics/speech_beamforming_ns.md)**<br>波束成形语音降噪技术详解 | Delay-and-sum, MVDR, and microphone array spatial filtering.<br>延时求和、MVDR 及麦克风阵列空域滤波原理。 |
| Speech Front-End<br>语音前端（3A） | **[Dereverberation (DR) Techniques](acoustics/speech_dereverberation_dr.md)**<br>去混响（DR）技术详解 | Late reverberation modeling, WPE, and dereverberation pipelines.<br>晚期混响建模、WPE 算法及去混响处理流程。 |
| Speech Front-End<br>语音前端（3A） | **[Acoustic Echo Cancellation (AEC) Analysis](acoustics/speech_aec_fundamentals.md)**<br>声学回声消除（AEC）技术解析 | Adaptive echo path modeling, double-talk detection, and residual echo suppression.<br>自适应回声路径建模、双讲检测及残留回声抑制。 |
| Speech Front-End<br>语音前端（3A） | **[Speech Noise Suppression (NS) Analysis](acoustics/speech_ns_fundamentals.md)**<br>语音降噪（NS）技术解析 | Spectral subtraction, Wiener/MMSE estimators, and noise tracking.<br>谱减法、维纳滤波/MMSE 估计与噪声谱跟踪。 |
| Filter Design<br>滤波器体系 | **[Layered Overview of Audio Filter Architectures](acoustics/filter_audio_architecture.md)**<br>音频处理常用滤波器体系分层梳理 | Taxonomy of EQ, crossover, adaptive, and spatial filters in audio systems.<br>音频系统中均衡、分频、自适应及空域滤波器的分层梳理。 |
| Filter Design<br>滤波器基础 | **[FIR and IIR Filters in Audio Systems](acoustics/filter_fir_and_iir.md)**<br>音频系统中的 FIR 与 IIR 滤波器 | Phase response, stability, group delay, and implementation trade-offs.<br>相位特性、稳定性、群延迟与工程实现取舍。 |

---

### 📊 2. Digital Signal Processing & Vibration Analysis / 数字信号处理与振动分析 (`dsp/`)

> *Archived notes from earlier mechanical fault diagnosis and classical time-frequency signal processing work.*  
> *早期机械故障诊断与经典时频信号处理工作的归档笔记。*

#### Second-Generation Wavelet Transform (SGWT) / 第二代小波分析

| Topic / 主题 | Article / 文章 | Focus / 核心要点 |
| :--- | :--- | :--- |
| Case Study<br>故障诊断实例 | **[SGWT for Bearing Fault Diagnosis](dsp/sgwt_bearing_fault_diagnosis.md)**<br>第二代小波分析--轴承故障诊断实例 | Impulse feature extraction on rolling bearing vibration data.<br>滚动轴承振动信号的冲击特征提取与故障诊断实例。 |
| Case Study<br>故障诊断实例 | **[SGWT for Gear Fault Diagnosis](dsp/sgwt_gear_fault_diagnosis.md)**<br>第二代小波分析--齿轮故障诊断实例 | Gear meshing modulation and local fault separation.<br>齿轮啮合调制特征与局部故障分离实例。 |
| Denoising<br>工程降噪 | **[SGWT in Industrial Signal Denoising](dsp/sgwt_industrial_denoising.md)**<br>第二代小波分析--工业降噪应用 | Practical thresholding under strong industrial background noise.<br>强工业背景噪声环境下的阈值降噪实践。 |
| Theory & Pitfalls<br>难点剖析 | **[Frequency Aliasing in Second-Generation Wavelets](dsp/sgwt_frequency_aliasing.md)**<br>第二代小波分析--频带交错问题 | Cause of spectral aliasing in lifting schemes and mitigation strategies.<br>提升格式中小波频带交错的成因与抑制思路。 |
| Extension<br>算法拓展 | **[Redundant Second-Generation Wavelet Transform](dsp/sgwt_redundant_wavelet.md)**<br>第二代小波分析--冗余小波 | Shift-invariance via redundant lifting without downsampling.<br>无下采样冗余提升方案与平移不变性分析。 |
| Extension<br>算法拓展 | **[Second-Generation Wavelet Packet Transform](dsp/sgwt_wavelet_packet_transform.md)**<br>第二代小波分析--小波包变换 | Finer high-frequency band decomposition.<br>高频频带的精细划分与小波包分解。 |
| Denoising<br>降噪基础 | **[Wavelet Denoising Basics with SGWT](dsp/sgwt_denoising.md)**<br>第二代小波分析--降噪应用 | Hard/soft thresholding and reconstruction workflow.<br>硬/软阈值去噪与信号重构流程。 |
| Fundamentals<br>基础原理 | **[Principles of Second-Generation Wavelet Analysis](dsp/sgwt_principles.md)**<br>第二代小波分析--原理介绍 | Split, predict, and update steps in the lifting scheme.<br>提升小波分裂、预测与更新核心步骤解析。 |

#### Vibration & Spectral Analysis / 振动与频谱分析

| Topic / 主题 | Article / 文章 | Focus / 核心要点 |
| :--- | :--- | :--- |
| Envelope Analysis<br>包络解调 | **[Hilbert Demodulation in Vibration Signal Processing](dsp/hilbert_demodulation_vibration.md)**<br>Hilbert 解调在振动信号处理中的应用 | Analytic signal, envelope spectrum, and Python implementation.<br>解析信号构造、包络谱提取与 Python 实现示例。 |
| Fault Diagnosis<br>故障诊断 | **[Introduction to the Shock Pulse Method (SPM)](dsp/shock_pulse_method.md)**<br>故障诊断技术：冲击脉冲法介绍 | High-frequency resonance detection for early bearing wear.<br>基于高频共振的轴承早期磨损检测原理。 |
| Spectral Analysis<br>频谱分析 | **[Harmonics and Subharmonics in Vibration Signals](dsp/vibration_harmonics_subharmonics.md)**<br>振动信号中的谐波与次谐波 | Characteristic spectral patterns of rotating machinery faults.<br>旋转机械常见故障的谐波与次谐波频谱特征。 |
| Spectral Analysis<br>机理分析 | **[Physical Causes of Vibration Harmonics](dsp/vibration_harmonic_causes.md)**<br>振动谐波分析—谐波产生原因 | Nonlinearity, misalignment, and looseness mechanisms.<br>非线性刚度、不对中与松动等谐波产生机理。 |
| Feature Extraction<br>特征指标 | **[Common Time- and Frequency-Domain Vibration Indicators](dsp/mechanical_vibration_indicators.md)**<br>机械振动信号中的常用指标 | RMS, kurtosis, crest factor, and impulse factor.<br>均方根、峭度、峰值指标与脉冲指标等统计特征。 |
| Fundamentals<br>信号基础 | **[Principles of Frequency Modulation](dsp/frequency_modulation_principles.md)**<br>频率调制原理 | Sideband structure and modulation index analysis.<br>调频信号的边带分布与调制指数解析。 |

---

### 🧠 3. Applied Deep Learning Notes / 深度学习与信号诊断实践 (`ai/`)

> *Notes on representative neural architectures and earlier experiments applying deep learning to public mechanical fault datasets.*  
> *典型神经网络架构梳理，以及早期在公开机械故障数据集上的深度学习实验记录。*

| Topic / 主题 | Article / 文章 | Focus / 核心要点 |
| :--- | :--- | :--- |
| Architecture<br>模型架构 | **[U-Net Architecture Notes](ai/unet_architecture.md)**<br>AI 大模型介绍：U-Net | Encoder-decoder structure and skip connections (relevant to audio separation).<br>编解码结构与跳跃连接机制（与音频源分离网络密切相关）。 |
| Architecture<br>模型架构 | **[Deep Speech Architecture Notes](ai/deep_speech_architecture.md)**<br>AI 大模型介绍 - Deep Speech | End-to-end speech recognition pipeline and CTC loss.<br>端到端语音识别架构与 CTC 损失函数解析。 |
| Experiment<br>数据集实验 | **[Neural Network Fault Diagnosis on SEU Gearbox Dataset](ai/nn_fault_diagnosis_seu_gearbox.md)**<br>基于东南大学齿轮箱数据集的神经元网络故障诊断 | 1D-CNN, 2D-CNN, and Transformer comparison in PyTorch.<br>东南大学齿轮箱数据集上的 1D-CNN、2D-CNN 与 Transformer 对比实验。 |
| Experiment<br>数据集实验 | **[Neural Network Fault Diagnosis on XJTU Bearing Dataset](ai/nn_fault_diagnosis_xjtu_bearing.md)**<br>基于西安交通大学轴承数据集的神经元网络故障诊断 | 1D-CNN and LSTM experiments on run-to-failure bearing data.<br>西交大轴承全寿命数据集上的 1D-CNN 与 LSTM 实验。 |
| Experiment<br>数据集实验 | **[Neural Network Fault Diagnosis on CWRU Bearing Dataset](ai/nn_fault_diagnosis_cwru_bearing.md)**<br>基于西储大数据集的神经元网络故障诊断 | Baseline neural models on the Case Western Reserve University dataset.<br>西储大学轴承数据集上的多模型神经网络基线实验。 |
