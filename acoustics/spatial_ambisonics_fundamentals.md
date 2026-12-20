# Ambisonics技术详解

## 1、概述

### 1.1、什么是 HOA？

Ambisonics（“环绕声” 或 “空间声”）是一种三维空间音频编码与重放技术，核心是通过数学模型（球谐函数）对声场进行精确描述，实现 “沉浸式” 的声音定位 —— 不仅能还原水平方向的声音方位，还能精准呈现垂直方向（如头顶、地面）的声场信息，广泛应用于 VR/AR、影视、游戏、录音棚等领域。

Ambisonics由 Michael Gerzon 等人于1970年代在英国提出。其最初的形式是 “一阶Ambisonics” (First-Order Ambisonics, FOA)，只有4个通道 (W, X, Y, Z)。HOA是高阶Ambisonics（High-Order Ambisonics），特指使用二阶及以上的球谐函数的Ambisonics系统。

![](assets/spatial_ambisonics_fundamentals/media/image1.png)

**Ambisonics 的核心思想：从 “声道” 到 “声场”**

传统音频技术（如立体声、5.1）的本质是 “声道导向”：每个声道对应一个固定扬声器，声音的定位通过调节不同声道的音量比例实现（如左声道音量大 = 声音在左侧）。这种方式的缺陷是：

- 依赖固定扬声器布局，换一套设备（如从音箱换耳机）定位会失真；

- 无法精准还原三维空间（尤其是垂直方向）的声场细节。

Ambisonics 则采用 “声场捕获 - 编码 - 解码 - 重放” 的链路，核心突破是：

- 捕获：用多麦克风阵列记录空间中任意点的声压信息；

- 编码：用球谐函数 将声场分解为 “空间基函数” 的叠加（类似傅里叶变换将信号分解为正弦波）；

- 解码：根据重放设备（如耳机、24 声道音箱）的位置，将球谐函数表示的声场 “映射” 到实际扬声器 / 耳机；

- 重放：通过设备输出，还原三维空间中的原始声场。

**HOA的两大主要应用场景**

1\. 声场重构（捕捉与还原）

这是Ambisonics的原始目标，旨在“全息”般地记录和回放一个真实空间的声场。

- 录制：使用特殊麦克风（如SoundField, Eigenmike等），其多个胶囊头阵列可以捕捉来自全方位的声音信息，编码成称为“B-Format”的信号流（通常包含W、X、Y、Z四个基础分量）。

- 目标：在回放时，尽可能真实地还原录制点处的声场体验，包括所有方向的声音和空间感。听众仿佛“穿越”到了录制现场。

- 挑战：完美的重构需要理想的播放条件（如扬声器均匀分布在球面上），这在家庭中难以实现，但在实验室或专业视听室中效果惊人。

- 举例：演唱会现场录制音乐，在家里播放体验身临其境的演唱会效果。

![](assets/spatial_ambisonics_fundamentals/media/image2.png)

2\. 空间声学渲染（创作与合成）

这是目前应用最广泛、最具活力的领域。Ambisonics在这里作为中间传输格式和渲染引擎。

- 创作与编码：在数字音频工作站中，可以将单个单声道或立体声音源（如鸟鸣、汽车驶过、人声）通过插件放置到3D空间的任意一个精确坐标（方位角、俯仰角、距离）。这个过程就是将离散音源编码成Ambisonics B-Format。

- 传输与存储：生成的Ambisonics流是一个完整的声场描述文件。相比基于声道的格式（如Dolby Atmos的ADM BWF），它在传输和存储时与最终的播放系统扬声器数量无关，灵活性极高。

- 解码与渲染：在播放端，根据实际可用的扬声器布局（可以是耳机、立体声、5.1、环绕阵列、甚至VR设备中的双耳渲染），实时将Ambisonics B-Format信号解码分配到各个扬声器上，使声音从正确的方向呈现。

**HOA的主要应用领域**

- 虚拟现实与增强现实：为VR视频提供360°环境声，结合头部追踪，创造真实的听觉体验。

- 电子游戏与互动媒体：作为游戏引擎（如Unity, Unreal）的音频中间件，动态渲染3D音效。

- 沉浸式艺术与音乐：用于音乐会、装置艺术、实验音乐，创造前所未有的声音空间体验。

- 汽车音响：针对车内不规则且不对称的扬声器布局，Ambisonics渲染算法可以优化出最佳的全景声效果。

- 远程通讯与遥在：未来有望用于高保真远程会议，让对方感觉“身临其境”。

### 1.2、为什么要用 HOA？

很多初学者（甚至资深音频工程师）最大的困惑就在这里：“Dolby Atmos 已经这么强了，为什么还要学这个听起来很数学的 HOA？在这个已经有了 5.1 环绕声和 Dolby Atmos 的时代，为什么我们还需要 HOA？”

在空间音频的世界里，存在三种截然不同的“世界观”。理解它们的区别，就能明白 HOA 无法被替代的价值。

**1. 基于声道 (Channel-based)**

- 代表：Stereo, 5.1, 7.1, 22.2

- 逻辑：“我明确告诉你，左后方的喇叭要响多大声。”

- 原理：混音师直接将声音映射到特定的物理扬声器上。

- 局限：不灵活，如果你把 5.1 的素材放到 7.1.4 的房间里放，新增的喇叭就没声音，或者需要粗糙的上混（Up-mix）。

**2. 基于对象 (Object-based)**

- 代表：Dolby Atmos, Apple Spatial Audio, Game Audio (Unity/Wwise)

- 逻辑：“这里有一个声音，它的坐标是 (x, y, z)，请播放系统自己看着办。”

- 原理：音频流 + 元数据（位置、大小、扩散度）。渲染器在播放的一瞬间，根据当前的扬声器布局计算出每个喇叭该出多少声。

- 优势：

  - 极高的精度：像狙击手一样，可以把声音精准地钉在空间中的某一点。

  - 自适应：同一份文件，在手机、回音壁、电影院都能播放。

- 局限：

  - 算力昂贵：如果有 100 个雨滴声，系统需要实时计算 100 次渲染位置。在移动端 VR 上，这会吃光 CPU。

  - 难以表达“环境”：它擅长表达“点”，不擅长表达“面”和“场”（如复杂的混响、漫反射）。

**3. 基于场景 (Scene-based) —— 这就是 HOA**

- 代表：Ambisonics (YouTube 360, Facebook 360, VR Standard)

- 逻辑：“我不管有多少个喇叭，也不管有多少个声源，我记录的是整个空间的声场指纹。”

- 原理：通过球谐函数将三维声场分解为一组正交的基（B-Format）。一阶Ambisonics记录一个“声场球”的四面信息，高阶Ambisonics（HOA）则用更多阶次的分量，像更高分辨率的镜头一样，捕捉声场更精细的细节和方向性。

- 优势：

  - 设备无关性：同一份HOA文件可在任何扬声器布局或耳机上优化播放，实现“一次编码，随处聆听”。

  - 高效的空间变换：声场旋转只需对一组固定系数进行数学运算，计算复杂度恒定，特别适合VR/AR实时头部跟踪。

  - 环境声场的最佳载体：天生擅长捕捉和再现弥漫的环境声景（如人群喧哗、森林雨声、音乐厅混响），是构建空间临场感的关键。

  - 制作流程简化：声音设计师专注于构建完整声场，无需考虑具体播放设备。

- 局限：

  - 点声源表现局限：对精确定位的点声源表现不如基于对象格式精确，特别是低阶Ambisonics方向分辨率有限。

  - 数据量随阶数增加：高阶HOA需要更多声道，数据量呈平方增长（n阶需要(n+1)²个声道）。

  - 编辑复杂度高：在编码后的声场中单独调整某个声源比较困难，通常需要在编码前处理。

  - 实时编码挑战：动态场景的实时HOA编码计算量较大，对硬件要求较高。

  - 平移处理复杂：声场平移需要额外处理，不像旋转那样直接。

HOA 并不是要取代 Dolby Atmos。

- 如果你要制作一部好莱坞动作大片，需要子弹从耳边精准擦过的效果，Object-based 是首选。

- 如果你要开发一个 VR 漫游体验，或者录制一场现场音乐会，需要让用户感受到被声音无缝包裹，且能随意转头，HOA 是目前唯一的王者。

## 2、HOA的基本原理

传统的音频技术大多是“基于声道”的。这意味着，录音师在混音时，必须预先知道用户家里有几个扬声器，摆在什么位置。一旦播放环境变了（比如从家庭影院变成了车载音响），原本精心设计的声场就会变形甚至崩塌。

HOA (High-Order Ambisonics) 的诞生，就是为了解决两个核心矛盾：

- 解耦（Decoupling）：我们希望记录“声音在空间中的物理分布”（比如：声波从哪里来，怎么扩散），而不是记录“哪个扬声器该出声”。这使得 HOA 文件可以适应从耳机到 22.2 声道的任何播放系统。

- 重建（Reconstruction）：我们不满足于简单的“左右声道欺骗大脑”，我们希望通过数学方法，在听众周围重构出真实的声波波前。我们希望捕捉的是一个“声场气泡”，而不仅仅是几个发声点。

HOA 的目标是：通过采集“某一个中心点”的空间物理量（声压及其各阶导数），从而在“该点周围的区域内”实现声场的物理重建。

- 起点：是“一个点”（原点），通常是球形麦克风阵列的中心点（采集端）。

- 终点：是“一个球形区域”（甜点区），这个区域的大小与HOA的阶数和声波波长有关，并非扬声器环绕组成的区域。

**起点**

HOA的起点通常指的就是球形麦克风阵列，麦克风个数与HOA的阶数一致，阶数越高采集精度越高，最终解码端播放的效果越真实。

![](assets/spatial_ambisonics_fundamentals/media/image3.png)

**终点**

这是我们最关心的“球体大小”。虽然我们只记录了原点的数据，但根据数学规律，如果我们知道了一点处的函数值、一阶导数、二阶导数...我们就能推算出它附近区域的值。

- 泰勒展开原理：知道了一个点的斜率，你就能画出它旁边一小段的线。

- HOA 原理：知道了原点的 N 阶导数，你就能推算出原点周围一个球形区域内的声场。这个球形区域（甜点区），就是被“推算”出来的有效范围。

由于我们不可能记录无限阶（l=∞）的 HOA，我们通常只记录到 1阶、3阶或 7阶。这就是一种“有损压缩”。这种“截断”带来的后果是：

- 在球心（原点）：声音非常准。

- 离开球心：相位误差开始增加。

球体（甜点区域）半径 (r) 公式：

$$
r \approx \frac{N \cdot c}{2\pi f}
$$

- N 是阶数。

- f 是频率。

- c 是声速。

根据上面的公式，我们可以推断出：

- 频率越低（低音），有效球体越大。

- 频率越高（高音），有效球体越小。

- 阶数越高，高频的有效范围才越大。

处理 1 kHz 的声音

|  |  |  |
|:---|:---|:---|
| **HOA阶数 (N)** | **甜点区半径 (r)** | **听觉感受** |
| 1阶 (N=1) | r≈0.055 m=5.5 cm | 只有耳朵精确位于原点时，才能听到正确的1kHz声像。头稍微一动就错了。 |
| 3阶 (N=3) | r≈0.164 m=16.4 cm | 半径约一个拳头大小。头在这个小范围内移动，声像基本稳定。 |
| 7阶 (N=7) | r≈0.382 m=38.2 cm | 半径约一个大水杯的高度。在这个区域内，1kHz的声像定位都很准确。 |

处理 10 kHz 的高频

|  |  |  |
|:---|:---|:---|
| **HOA阶数 (N)** | **甜点区半径 (r)** | **听觉感受** |
| 1阶 (N=1) | r≈0.0055 m=5.5 mm | 完全失效。甜点区比耳道还小，几乎没有实用价值。 |
| 3阶 (N=3) | r≈0.0164 m=1.64 cm | 仍然非常小，仅能保证耳朵鼓膜位置准确。 |
| 7阶 (N=7) | r≈0.0382 m=3.82 cm | 约一个高尔夫球大小。勉强允许头部有微小的晃动。 |

从上面的表格我们可以看出，对于低频来说高阶HOA重构的球体区域还是比较大的，但是对于高频来说即使是高阶HOA重构的球体区域还是比较小的，这意味着重构的效果会失真。

下面，我们用一个例子来说明HOA的基本原理：“如何把音乐厅里的声场打包带回家，让听众在家里能重现身处‘皇帝位’的听感。”这个案例也是HOA发明者最初的目标。

第一步：在现场“采样”声场（把皇帝位装进罐子）

- 假设演唱会现场有一个公认的“皇帝位”（比如第 10 排正中间），那里的直达声、墙壁反射声、天花板混响声的比例最完美。

- 1\. 放置麦克风：

  - 我们在这个皇帝位放一个 HOA 麦克风。这个麦克风只有拳头大小，它所在的这个“点”，就是我们要记录的原点。

- 2\. 捕捉什么？

  - 当乐队演奏时，声音从四面八方涌向这个球。麦克风不仅记录了“声音有多响”，还记录了：鼓声是从正前方直射过来的；观众的掌声是从后面包围过来的；等等。

  - HOA 编码的作用：它把这个“点”上接收到的所有方向信息和能量强弱，全部转化成了数学系数。这就好比给这个点的声场做了一个“全息快照”。

第二步：在家里“释放”声场（把罐子打开）

- 现在你拿着这个 HOA 文件回到了家。你的家里有 多 个扬声器（或者一套 5.1/7.1 系统，甚至是一副耳机）。你坐在家里的沙发上（家里的原点）。

- HOA 解码器开始工作，它的任务是“欺骗”你的耳朵：

  - 1\. 重建直达声：

    - 文件记录：演唱会现场，主唱的声音来自正前方 0 度。

    - 动作：解码器命令你家正前方的扬声器发声。

    - 效果：你感觉主唱就站在你家电视机前面。

  - 2\. 重建反射声与包围感：

    - 这是 HOA 最厉害的地方。

    - 文件记录：在演唱会现场，有一股吉他的反射声，是从左后上方 135 度传到皇帝位的。

    - 动作：你家左后上方并没有墙壁，只有空气。但解码器会利用左后方的扬声器和头顶的扬声器，通过干涉，发出一个波形。

    - 效果：虽然你是在小客厅里，但你闭上眼，会听到声音从很远的高处传过来。你的大脑被骗了，以为自己置身于一个巨大的体育馆里。

总结：

- HOA 做了什么？HOA 就像一个时空传送门。它把“演唱会现场第 10 排中间”那个点周围的空气振动模式（包括波的形状、方向、疏密），完整地复制，然后粘贴到了你家沙发的那个点上。

- 只要你的头在家里那个“点”的有效范围内（甜点区），你听到的波前就和你在现场听到的一模一样。

- 在现场，声波是从舞台传过来的。在家里，声波是扬声器“合成”出来的。但在那个“点”上，空气分子的振动方式是完全一致的。

## 3、HOA的技术原理

### 3.1、数学基础：球谐函数 (Spherical Harmonics)

如果你熟悉信号处理中的傅里叶变换（Fourier Transform），那么理解球谐函数就会非常容易。傅里叶变换是将一段随时间变化的信号分解成一系列不同频率的正弦波；而 HOA 的核心思想，就是将一个随空间方向变化的声场，分解成一系列不同形状的球谐函数。简单来说：球谐函数就是球面上的 “正弦波”，它是我们在球面上描述声场的正交基（Orthogonal Basis）。

**球坐标系定义**

在讨论球面上的一点时，笛卡尔坐标系 (x,y,z) 往往不够直观，我们通常使用球坐标系。

- $r$：观测点到声源的距离（单位：m）；

- $\theta$：方位角（Azimuth）：从“正前方（如人脸朝向）”向右测量的角度，范围 $\lbrack0,2\pi\rbrack$ （$\theta = 0$ 为正前， $\theta = \pi/2$ 为正右， $\theta = \pi$ 为正后）。

- $\phi$：俯仰角/天顶角（Elevation）：从“正上方（天顶，如头顶）”向下测量的角度，范围 $\lbrack0,\pi\rbrack$ （$\phi = 0$ 为天顶， $\phi = \pi/2$ 为水平面上， $\phi = \pi$ 为天底）；

- 注意：球坐标定义有两种不同约定，数学上约定的方位角和俯仰角为 $(\theta,\phi)$，图形学工程上约定的方位角和俯仰角为 $(\phi,\theta)$，正好相反。我们这里采用数学上的约定。

![](assets/spatial_ambisonics_fundamentals/media/image4.png)

**什么是球谐函数**

HOA模型由两部分组成：作为画布的“单位球”，和作为图案的“球谐函数”。

1\. 画布：数学上的“单位球” (The Unit Sphere)

我们需要一个坐标系来描述“声音从哪里来”。我们在空间中定义一个半径 r=1 的抽象球体。

- 物理意义： 它不代表房间的大小或声波传了多远，它只代表纯粹的方向。

- 坐标： 球面上的每一点 (θ,ϕ) 都对应一个唯一的方位（如：正前方、左后上方）。

- 作用： 这是一个空白的方向指示球（就像一个没有图案的白色地球仪）。

2\. 图案：球谐函数 $Y_{l^{m}}(\theta,\phi)$

我们要在这个空白的球面上描述声场（比如“左边声音大，右边没声音”）。我们需要一套标准的“涂装模版”，这就是球谐函数。

球谐函数 $Y_{l^{m}}(\theta,\phi)$ 本质上就是贴在单位球表面的一层能量起伏图案。这层图案的长相，完全由两个参数控制：

- l (Degree, 阶数)：决定图案的“精细度”

  - l=0：像一个光滑的气球。整个球面能量均匀，没有任何起伏（全指向）。

  - l=1：像一个哑铃。球面上分化出一正一负两个极，原本的球体被“捏”出了形状。

  - l≥2：像复杂的四叶草或多瓣花。随着 l 增大，球面上的褶皱和纹理越来越密集。

  - 结论： l 越高，能在单位球上描绘的细节（分辨率）就越高，定位就越准。

- m (Order, 级数)：决定图案的“朝向”

  - 取值范围是 −l≤m≤l。

  - 对于同一个形状（同一个 l），m 负责把这个形状旋转到不同的角度。

  - 例子： 在 1 阶 (l=1) 时，哑铃形状可以是横着放（指向左右， $Y_{1^{- 1}}$）、竖着放（指向上下， $Y_{1^{0}}$）或前后放（指向前后， $Y_{1^{1}}$）。

理解了 $l$ 和 $m$ 的关系，我们就能算出一个 N 阶的 HOA 系统需要传输多少个音频通道。每一阶 $l$ 都有 $2l + 1$ 个子分量（m 从 -l 到 l），所以总通道数 K 是所有阶数分量的总和：

$$
K =\sum_{l = 0}^{N}(2l + 1)=(N + 1)^{2}
$$

不同阶数对应的球谐函数：

<table style="width:88%;">
<colgroup>
<col style="width: 7%" />
<col style="width: 10%" />
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 12%" />
<col style="width: 15%" />
<col style="width: 20%" />
</colgroup>
<tbody>
<tr>
<td><p><strong>阶数l</strong></p></td>
<td><p><strong>总通道数</strong></p></td>
<td><p><strong>本阶新增</strong></p></td>
<td><p><strong>级数m</strong></p></td>
<td><p><strong>典型通道名称</strong></p></td>
<td><p><strong>形状</strong></p></td>
<td><p><strong>物理/音频含义</strong></p></td>
</tr>
<tr>
<td><p>0阶</p></td>
<td><p>1</p></td>
<td><p>1</p></td>
<td><p>0</p></td>
<td><p>W</p>
<p>(ACN 0)</p></td>
<td><p>球体</p></td>
<td><p>声压，全指向</p></td>
</tr>
<tr>
<td><p>1阶</p></td>
<td><p>4</p></td>
<td><p>3</p></td>
<td><p>-1, 0, 1</p></td>
<td><p>Y, Z, X</p>
<p>(ACN 1-3)</p></td>
<td><p>哑铃形 / 8字形</p></td>
<td><p>声压梯度</p></td>
</tr>
<tr>
<td><p>2阶</p></td>
<td><p>9</p></td>
<td><p>5</p></td>
<td><p>-2, -1, 0, 1, 2</p></td>
<td><p>V, T, R, S, U</p>
<p>(ACN 4-8)</p></td>
<td><p>四叶草</p></td>
<td><p>聚焦波束</p></td>
</tr>
<tr>
<td><p>3阶</p></td>
<td><p>16</p></td>
<td><p>7</p></td>
<td><p>-3 ... +3</p></td>
<td><p>Q, O, M, K, L, N, P</p>
<p>(ACN 9-15)</p></td>
<td><p>八瓣花</p></td>
<td><p>极窄的波束</p></td>
</tr>
<tr>
<td><p>...</p></td>
<td><p>...</p></td>
<td><p>...</p></td>
<td><p>...</p></td>
<td><p>...</p></td>
<td><p>...</p></td>
<td><p>...</p></td>
</tr>
<tr>
<td><p>7阶</p></td>
<td><p>64</p></td>
<td><p>15</p></td>
<td><p>-7 ... +7</p></td>
<td><p>(ACN 49-63)</p></td>
<td><p>极其复杂的网格</p></td>
<td><p>准全息，人耳几乎无法分辨的超高空间分辨率</p></td>
</tr>
</tbody>
</table>

多阶球谐函数形态

![](assets/spatial_ambisonics_fundamentals/media/image5.png)

球谐函数就像是空间声场的 “积木”。

- 阶数 l 决定了积木的精细程度（分辨率）。

- 通过组合不同权重的球谐函数，我们可以重建出空间中任意方向的声场。

**一个简单的例子**

用一阶段HOA，如何造出一个“指向前方的麦克风”？

假设我们现在只要模拟一个简单的场景：声音从正前方传来，后面没有声音。

- 如果我们单听 W，四周都有声音（全向），不对。

- 如果我们单听 X，前后都有声音（8字型），也不对。

但是，如果我们把 W 和 X 的信号“混音”（相加）在一起，奇迹就发生了。

- A. 在正前方 (0°)：

  - W 的信号：是正的 (+1)。

  - X 的信号：因为声音在前方，X 也是正的 (+1)。

  - W + X：1+1=2。

  - 结果：信号变强了！

- B. 在正后方 (180°)：

  - W 的信号：还是正的 (+1)（因为它是全指向，不分前后）。

  - X 的信号：关键来了！因为声音在 8字型麦克风的背面，它录到的是反相信号 (−1)。

  - W + X：1+(−1)=0。

  - 结果：静音！声音消失了！

![](assets/spatial_ambisonics_fundamentals/media/image6.png)

- 右图正前方 (0°) 的对应

  - 当角度 theta = 0 时，np.cos(0) = 1。

  - 代码计算：0.5 + 0.5 \* 1 = 1.0。

  - 红色线条在正上方（0度）伸得最长，信号变强了。

- 右图正后方 (180°) 的对应

  - 当角度 theta = 180度时，np.cos(pi) = -1。

  - 代码计算：0.5 + 0.5 \* (-1) = 0。

  - 这就是那个“屁股沟”（凹陷点）！线条直接缩回了原点，距离为 0。

  - 这就意味着：在这个方向上，麦克风是“聋”的。

这就是“虚拟麦克风”的本质：利用 X, Y, Z 的正负相位特性，去和 W 进行加减，把不想听到的方向“抵消”掉，把想听到的方向“增强”。

### 3.2、声场表示：B-Format——HOA的通用数据语言

B-Format是HOA声场数据的一种标准编码形式。我们可以这样理解：

- 球谐函数是用于描述声场的数学理论。

- HOA 是使用高阶球谐函数的技术框架。

- B-Format 则是这个框架下，按照特定规则将理论系数排列成的实际数据流。

因此，当我们说“一个B-Format文件”时，我们指的是一个已经按照球谐函数系数编码好的多声道音频文件，它可以是1阶（4通道）、3阶（16通道）或任何阶数。

在纯数学定义中，球谐函数通常是复数形式。但在音频处理中，我们处理的是实数信号（声压），因此 HOA 使用的是实数球谐函数。

Y_l^m(\theta, \phi) = N_l^m \cdot P_l^{\|m\|}(\sin\phi) \cdot  \begin{cases}  \cos(m\theta) & \text{if } m \geq 0 \\\\ \sin(\|m\|\theta) & \text{if } m \< 0\end{cases}

其中

- $\theta$ = 方位角 (Azimuth) - 水平方向角度

- $\phi$ = 俯仰角/天顶角 (Elevation) - 垂直方向角度

- $N_{l^{m}}$ 是归一化系数（Normalization Factor）。

- $P_{l^{m}}$ 是勒让德多项式 (Associated Legendre Polynomials) 。

对于来自方位角 θ、俯仰角 φ 的一个单声道声源信号 S，一阶B-Format编码公式为：

W = S \* (1 / sqrt(2))        // 全向分量，所有方向贡献相同

X = S \* cos(θ) \* cos(φ)      // 前后分量

Y = S \* sin(θ) \* cos(φ)      // 左右分量

Z = S \* sin(φ)               // 上下分量

假设：声源信号 S 是一个振幅为 1.0 的正弦波测试音，位于左前方45度的方位（θ = 45°），并且与听众在同一水平高度（φ = 0°）。

代入公式：

W = 1.0 \* (1 / sqrt(2)) ≈ 0.707 \* 1.0 ≈ 0.707

X = 1.0 \* cos(45°) \* cos(0°) = 1.0 \* 0.707 \* 1 = 0.707

Y = 1.0 \* sin(45°) \* cos(0°) = 1.0 \* 0.707 \* 1 = 0.707

Z = 1.0 \* sin(0°) = 0

所以，编码后的B-Format四个通道的瞬时值（或说增益系数）为：

\[W, Y, Z, X\] ≈ \[0.707, 0.707, 0.0, 0.707\]

**ACN排序规则**

球谐函数用二维索引 (l, m) 标识，但音频文件需要一维的通道序列。为此，业界采用 ACN（Ambisonic Channel Numbering） 方案，将(l, m) “展平”为线性索引 i。

核心规则：通道索引 i = l² + l + m

- l 是阶数（从0开始）。

- m 是次数（在 -l 到 +l 之间）。

这意味着B-Format数据总是从低阶到高阶、在每一阶内按m递增的顺序存储的。例如：

- 1阶 (HOA)：4个通道，顺序是 i=0(W), 1(Y), 2(Z), 3(X)。注意，这是 (l=0,m=0) 后跟着 (l=1,m=-1), (l=1,m=0), (l=1,m=1)。

- 3阶：16个通道，顺序为 W, Y, Z, X, 然后是5个2阶通道，再是7个3阶通道。

在现代应用中（如VR、YouTube 360），当你听到 AmbiX格式，指的就是采用 ACN排序 和 SN3D归一化 的B-Format。这是确保不同系统间能正确解读声场数据的“通用语”。

除此以外还有一种旧的FuMa（Furse-Malham）格式。它与AmbiX的主要区别在于通道顺序（FuMa顺序是 W, X, Y, Z）和归一化方式。

### 3.3、编码：从声源到球谐域 (Encoding / Panning)

编码（Encoding）在音频制作中通常被称为声像定位（Panning）。它的任务非常明确：把一个单声道的音频信号 $S(t)$，放置在三维空间中的某个特定方向 $(\theta,\phi)$ 上，并生成对应的 B-Format 多通道信号。

**核心原理：球谐函数即 “增益”**

在立体声中，如果我们想把声音放在正左边，我们会把左声道增益设为 1，右声道设为 0；放在中间，则两边都是 0.707。

在 HOA 中，逻辑完全一样，只是通道变多了。对于一个位于方向 $(\theta,\phi)$ 的声源信号 $S(t)$，它在第 $i$ 个 Ambisonics 通道中的信号 $B_{i}(t)$ 计算公式为：

$$
B_{i}(t)= S(t)\cdot Y_{i}(\theta,\phi)
$$

球谐函数 $Y_{i}(\theta,\phi)$ 的值，直接充当了该通道的 “增益系数（Gain）”。

- 如果声源方向恰好正对着第 $i$ 个球谐函数的 “波峰”，那么 $Y_{i}$ 的值很大，该通道的信号就强。

- 如果声源方向在第 $i$ 个球谐函数的 “零点”，那么 $Y_{i}$ 为 0，该通道就没有声音。

- 如果声源在 “负波瓣” 方向，信号相位就会反转（乘以负数）。

通过计算所有 $K =(N + 1)^{2}$ 个通道的增益，我们就成功地把这个单点声源 “编码” 进了球谐域。

**编码矩阵 (The Encoding Matrix)**

在实际的程序实现中，我们通常处理多个声源。这时使用矩阵运算效率最高。

假设我们有 $M$ 个单声道声源，想把它们编码成 $N$ 阶 HOA 信号。我们可以构建一个球谐矩阵 (Spherical Harmonic Matrix) $Y$，其维度是 $K \times M$，如果一次处理 T 个采样点（例如 

T=1024）。

$$
B = Y \cdot S
$$

其中：

- $B$ 是输出的 B-Format 信号矩阵（维度 $K \times T$）。

- $S$ 是输入的源信号向量（维度 $M \times T$）。

- $Y$ 是编码矩阵（维度 $K \times M$），每一列对应一个声源的方向球谐系数向量（第 $j$ 列是第 $j$ 个声源在所有 $K$ 个通道上的增益系数）。

### 3.4、解码：从球谐域到重放系统 (Decoding)

解码（Decoding）的任务，就是将这份 “与扬声器无关” 的通用 B-Format 数据，翻译成 “特定扬声器布局” 的驱动信号。

解码过程是一个线性变换：

$$
s(t)= D \cdot b(t)
$$

其中：

- b(t)：长度为K的B-Format信号向量（K = (N+1)²，N为阶数）

- s(t)：长度为L的扬声器信号向量（L为扬声器数量）

- D：L×K的解码矩阵，决定了B-Format如何分配到各扬声器

解码矩阵D的设计是关键，它直接影响声场重建的质量和听感。

解码矩阵的设计方法有以下几种方案。不存在“完美”解码，需要我们在方向精度、听音范围、音色自然度之间权衡。

目前业界主流的解码策略主要有以下三类：

1\. 基础策略：模式匹配解码 (Mode Matching / Basic)

这是最直观的数学解法，旨在让物理扬声器在中心点产生的合成声场，严格匹配目标球谐函数。

- 原理： 利用摩尔-彭若斯伪逆（Moore-Penrose Pseudoinverse）求解方程组。

$$
D =G^{+}
$$

- （其中 G 是由扬声器位置决定的球谐矩阵）

<!-- -->

- 局限性： 这种方法虽然在数学上使得中心点误差最小，但在高频部分极不稳定。它往往会产生大量的反相信号（负增益）。这意味着当你稍微偏离中心点（皇帝位）时，不同扬声器发出的反相声波会相互抵消，导致严重的梳状滤波效应，听感空洞且不自然。

2\. 改良策略：加权解码 ($Max_{rE}$ / In-Phase)

为了解决基础策略中“听感不自然”和“甜点区过小”的问题，业界引入了加权系数来修整高阶球谐分量。这是一种“牺牲少许方向精度，换取更好音质”的工程妥协。

- $Max_{rE}$ 解码（最大方向性因子）：

  - 地位： 目前最常用的工业标准。

  - 原理： 通过特定的权重函数衰减高阶球谐系数，使指向性波瓣的旁瓣最小化。

  - 效果： 极大地平滑了重放音色，显著扩大了最佳听音区域，虽然声像聚焦度略有降低，但听感更加扎实、悦耳。

- In-Phase 解码（同相）：

  - 原理： 强制所有扬声器的贡献均为正值（完全消除负波瓣）。

  - 效果： 声音极其扎实，无相位干扰，但声像会显著变宽、模糊。通常用于大型场馆或听众位置极不固定的场景。

3\. 终极策略：AllRAD (All-Round Ambisonic Decoding)

前两种方法通常要求扬声器必须均匀分布在球面上（如正十二面体布局）。然而，现实中的家庭影院布局（如 5.1, 7.1.4）往往是不均匀且不规则的。AllRAD 算法完美解决了这个问题。

- 核心思想（两步法）： 既然真实扬声器摆得乱，那就先解码给“虚拟的完美扬声器”，再映射回来。

  - 虚拟层解码： 先使用成熟的 $Max_{rE}$ 准则，将 B-Format 信号解码到一个数学上完美均匀分布的虚拟扬声器阵列（t-design，例如 50 个虚拟点）。

  - VBAP 映射： 利用 向量基幅值平移 (VBAP) 算法，将这 50 个虚拟扬声器的信号，映射分配给真实房间里摆放的 5.1.4 或其他任意布局的扬声器。

- 数学形式：

$$
D_{allrad}=G_{vbap} \cdot D_{virtual}
$$

- 优势： 它是目前兼容性最强的方案。无论你的音箱怎么摆，AllRAD 都能保证声像能量的均匀分布，同时避免因布局缺陷导致的声场畸变。现代的游戏引擎和 DAW 插件大多采用此方案。

实践选择指南

|  |  |  |  |
|:---|:---|:---|:---|
| 方法 | 适用场景 | 优点 | 缺点 |
| 伪逆解码 | 学术研究、均匀扬声器阵列 | 数学精确，中心点完美 | 听音范围极小，反相严重 |
| Max rₑ | 大多数VR、音乐播放 | 听感平衡，应用广泛 | 轻微降低定位精度 |
| In-Phase | 大型场地、非固定座位 | 无相位问题，声音扎实 | 声像模糊，定位差 |
| AllRAD | 家庭影院(5.1.4)、不规则布局 | 适应性强，能量均匀 | 计算稍复杂 |

### 3.5、进阶：近场效应补偿 (NFC-HOA)

高阶Ambisonics（HOA）理论建立在声波为平面波的理想远场假设之上，这一核心前提决定了它在物理世界中的根本局限。近场补偿高阶Ambisonics（NFC-HOA）的出现，正是为了解决当声源靠近时，传统HOA理论模型与现实物理声场之间的显著断裂。

**HOA的核心局限：远场假设**

标准 HOA 的数学大厦建立在一个极度简化的假设之上：所有声音都来自无穷远处（像太阳光一样）。

- 物理图景：它假设声波到达时是平面波（光线平行，没有曲率）。

- 现实冲突：在现实的回放环境中，扬声器离听众往往只有 1\~2 米。扬声器发出的不是“太阳光（平面波）”，而是“台灯光（球面波）”。

- 后果：用描述“平面”的数学去驱动发出“球面”波的扬声器，会导致严重的曲率失配。这就好比你试图用平整的墙纸去贴一个球体，必然会起皱褶（失真）。

当声源靠近时发生了什么？

- 当声源进入近场（距离 r 接近或小于波长 λ），“平面波模型”会彻底崩塌：

- 波前弯曲：声音不再是平着推过来的，而是像水波纹一样扩散。标准 HOA 忽略了这种相位弯曲，导致声像聚焦模糊。

- 低频爆炸（近讲效应）：物理学告诉我们，离点声源越近，低频能量相对于高频提升得越剧烈。标准 HOA 根本不知道这一点的存在，导致重构出的声音低频可能缺失或过量，音色不自然。

总而言之，HOA在近场的失败，是其数学模型（平面波分解）无法描述物理现实（球面波传播）的直接结果。

![](assets/spatial_ambisonics_fundamentals/media/image7.png)

如上图HOA模型中：

- 远场声源必须足够远，且必须在扬声器阵列之外，对应上图绿色声源。

- 扬声器也必须足够远，对应上图橙色扬声器。

**NFC-HOA的出现：从平面波回归球面波**

NFC-HOA不是对HOA的小修小补，而是一次理论基础的扩展。其核心思想是：放弃单一的平面波模型，重新采用更能描述物理现实的球面波作为声场分解的基元。

NFC-HOA引入了“距离”这一维度。它通过严格区分两个距离参数，解决了上述问题。

A. 编码端：创造距离感（处理 $r_{s}$）

- 任务：告诉系统“这个虚拟声音离圆心有多远”。

- 手段：引入球汉克尔函数 $h_{n^{(2)}}(kr)$。

  - 这个函数是球面波的数学描述，它天然包含了 1/r 的衰减规律和近场相位特性。

  - 效果：如果你想模拟“耳边低语”，NFC 编码器会在信号中注入该距离特有的低频提升和波前曲率。

B. 解码端：消除硬件误差（处理 R）

- 任务：告诉系统“物理扬声器离圆心有多远”。

- 手段：逆向滤波。

  - 解码器知道扬声器在有限距离 R（比如 1.5m）发出的球面波带有不需要的低频和曲率。

  - 效果：系统会在信号送入扬声器前，预先切掉这些由硬件摆位带来的物理误差。

总而言之，NFC-HOA 在编码时模拟你想要的声源距离特性，在解码时抵消扬声器距离带来的物理缺陷。

![](assets/spatial_ambisonics_fundamentals/media/image8.png)

如上图NFC-HOA模型中：

- 远场声源可以很远，也可以靠近扬声器阵列，但必须在扬声器阵列之外。

- 扬声器可以距离圆心较远，也可以距离圆心较近，如橙色和紫色扬声器阵列。

**NFC-HOA重构效果**

NFC-HOA重构平面波（远场点声源）：可以看到，无论半径R=1.9米，还是R=1.0米，扬声器阵列范围内的重构效果都比较好。相对于HOA，NFC-HOA的甜点区似乎非常大，近似于扬声器阵列范围。

![](assets/spatial_ambisonics_fundamentals/media/image9.png)

![](assets/spatial_ambisonics_fundamentals/media/image10.png)

NFC-HOA重构近场点声源：可以看到扬声器阵列范围内，重构效果还是

![](assets/spatial_ambisonics_fundamentals/media/image11.png)

**数学原理的演进**

1\. 标准 HOA：假定“波从无穷远处来”

标准 HOA 假设声场是由一系列平面波叠加而成的。

$$
p_{HOA}(r,\mathrm{\theta},\mathrm{\phi})=\sum_{n = 0}^{N}{\sum_{m = - n}^{n}B_{nm}}Y_{n^{m}}(\theta,\phi)
$$

- $B_{nm}$：这是球面谐波系数，它只记录了方向信息（声音从哪边来）。

- $j_{n}(kr)$ （球贝塞尔函数）：这是问题的核心。

  - 在物理上，它描述的是一种驻波或者穿过原点的波。

  - 直观理解：它假设波像一堵墙一样平推过来，经过圆心继续往前走。它不包含能量随距离衰减（1/r）的信息，也不包含从某个点向外扩散的“发散感”。

  - 潜台词：数学上默认声源在无穷远，到达这里时只是一个背景场。

2\. NFC-HOA：承认“波从有限点发出”

NFC-HOA 承认声源在有限距离 $r_{s}$，声波是以球面波形式向外辐射的。

$$
p_{NFC}(r,\mathrm{\theta},\mathrm{\phi})=\sum_{n = 0}^{N}{\sum_{m = - n}^{n}S_{nm}}Y_{n^{m}}(\theta,\phi)
$$

$S_{nm}$：这里面的系数不仅包含方向，还通过编码滤波器隐含了源距离  $r_{s}$ 的信息。

$h_{n^{(2)}}(kr)$ （第二类球汉克尔函数）：这是 NFC 的灵魂。

- 在物理上，它描述的是一个向外行进的波（Outgoing Traveling Wave）。

- 直观理解：它不仅描述了波的波动，还强制包含了 1/r 的幅度衰减 和 随距离变化的相位延迟（曲率）。

- 潜台词：数学上明确表示“声音是从某一个具体的点发出来的，并随着距离传播而变弱、变弯”。

**核心差异对比表**

|  |  |  |  |
|----|----|----|----|
| **特征** | **标准 HOA** | **NFC-HOA** | **物理含义直觉** |
| 波的形态 | 平面波 | 球面波 | HOA 像阳光（平行、均匀）；NFC 像灯泡光（发散、近强远弱）。 |
| 距离衰减 | 无 | 有 (1/r) | HOA 认为声音在 1米 和 10米 处一样响；NFC 知道近处震耳欲聋。 |
| 相位曲率 | 忽略 (平直) | 精确 (弯曲) | HOA 的波前是平的；NFC 的波前是弯的。 |
| 适用场景 | 仅限远场 (r≫λ) | 全距离覆盖 | HOA 是 NFC 在距离趋近于无穷大时的特例。 |

**适用情况对比表**

|  |  |  |  |  |
|----|----|----|----|----|
| **情况** | **虚拟声源距离 (rs)** | **物理扬声器距离 (R)** | **NFC 系统在做什么？** | **结果** |
| 1\. 理想状况 | 无穷远 | 无穷远 | 无需 NFC | 标准 HOA (平面波重构) |
| 2\. 常见错误 | 无穷远 | 近 (如 1.5m) | 只做解码补偿 | 这是一个远处的虚拟声音。NFC 解码器会移除扬声器自身的近场效应，让听众觉得声音真的很远。 |
| 3\. 全功能开启 | 近 (如 0.5m) | 近 (如 1.5m) | 编码加入特征 + 解码消除误差 | 编码器加入 0.5m 处的低频提升；解码器移除 1.5m 扬声器带来的物理影响。最终听众准确听到了 0.5m 处的距离感。 |
| 4\. 虚实结合 | 极近 (如 0.2m) | 远 (如 10m) | 编码加入特征 | 编码器加入了极强的近场特征。虽然扬声器很远，但通过特殊的波束合成，让中心点听起来像是在耳边响。 |

**革命性突破：从“听方向”到“听距离”**

- 真正的距离感：你不再只能听到声音“在左边”，还能清晰分辨它是“在左边 10 米”还是“在左边 10 厘米”。这是传统 HOA 无法做到的。

- 物理正确性：即便是在近距离扬声器阵列（如家庭影院或车载音响）中，也能重构出物理上正确的波前，不再受制于“平面波假设”带来的音色失真。

**无法回避的代价**

虽然 NFC-HOA 很强大，但它对物理环境的要求也更苛刻：

- “甜蜜点”依然受限：

  - 虽然 NFC 修正了波前，但它并没有突破 $r \approx \frac{N \cdot c}{2\pi f}$ 物理极限。

  - 更敏感：因为近场波前的曲率很大，一旦听众偏离中心（甜蜜点），相位误差会比远场平面波更明显。也就是说，NFC 让中心点听感完美，但可能让偏离中心的听感下降得更快。

- 对校准的极度依赖：

  - 系统必须精确知道每个扬声器的距离 R。如果参数填了 1.5m，实际摆放是 1.4m，解码器计算出的“抵消量”就会出错，反而引入新的失真。

- 算力消耗：

  - 每个距离都需要不同的滤波器计算，处理球面波函数比简单的平面波增益要消耗更多的 CPU 资源。

## 4、HOA的应用案例

### 案例1：HOA 声场重构与甜点区可视化

理想的声波应如海浪般平推，呈现完美的笔直平面波。而 HOA 本质上是利用一组圆形波（球谐函数）去逆向拟合这种直线波。受限于阶数，这种拟合仅在中心区域（甜点区）是精准的。

从下面这个案例我们可以看到：随着阶数越高，中心的直线区域越宽广；而在甜点区之外，由于数学逼近的误差，声波会不可避免地出现弯曲和畸变。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import jv
def get_grid(limit=2.5, grid_res=150):
x = np.linspace(-limit, limit, grid_res)
y = np.linspace(-limit, limit, grid_res)
X, Y = np.meshgrid(x, y)
R = np.sqrt(X ** 2 + Y ** 2)
PHI = np.arctan2(Y, X)
return X, Y, R, PHI
def plot_field(ax, field, title, circle_radius=None):
im = ax.imshow(np.real(field), extent=[-2.5, 2.5, -2.5, 2.5],
origin='lower', cmap='RdBu', vmin=-1, vmax=1)
ax.set_title(title, fontsize=11)
ax.set_xlabel("Meters")
# 如果有甜点区半径，画个圈
if circle_radius:
circle = plt.Circle((0, 0), circle_radius, color='yellow',
fill=False, linewidth=2, linestyle='--')
ax.add_patch(circle)
ax.text(0, -2.2, "Distortion Area", color='black', ha='center', fontsize=8, fontweight='bold')
ax.text(0, 0, "Sweet Spot", color='yellow', ha='center', va='center', fontsize=9, fontweight='bold')
# --- 参数设置 ---
freq_hz = 1000
c = 343.0
k = 2 * np.pi * freq_hz / c
source_angle = 0 # 0度，代表来自正右方，波面向左推
X, Y, R, PHI = get_grid()
# --- 1. 计算【理想平面波】
# 公式：e^(i * k * x) -> 沿着x轴传播的标准平面波
# 因为声源在0度(右)，波向左传，波面是垂直于x轴的竖线
ideal_wave = np.exp(1j * k * (X * np.cos(source_angle) + Y * np.sin(source_angle)))
# --- 2. 计算【HOA 重建波】
def calculate_hoa(order):
pressure_field = np.zeros_like(R, dtype=complex)
for m in range(-order, order + 1):
radial = jv(m, k * R)
angular = np.exp(1j * m * (PHI - source_angle))
phase_shift = (1j) ** m
pressure_field += phase_shift * radial * angular
return pressure_field
hoa_order_1 = calculate_hoa(order=1)
hoa_order_7 = calculate_hoa(order=7)
# --- 3. 画图对比 ---
fig, axes = plt.subplots(1, 3, figsize=(16, 5))
# 图1：理想情况
plot_field(axes[0], ideal_wave, "1. Ideal Plane Wave\n(What we want)")
axes[0].text(0, 0, "Perfectly Straight\nEverywhere", color='black', ha='center', fontweight='bold',
bbox=dict(facecolor='white', alpha=0.5))
# 图2：1阶 HOA
r1 = 1 / k
plot_field(axes[1], hoa_order_1, f"2. 1st Order HOA\n(Low Resolution)", circle_radius=r1)
# 图3：7阶 HOA
r7 = 7 / k
plot_field(axes[2], hoa_order_7, f"3. 7th Order HOA\n(High Resolution)", circle_radius=r7)
plt.tight_layout()
plt.show()
```

子图含义解释：

- 图1：表示从正右方向（0度）传来的平面波。

- 图2：1阶HOA重构后的声场效果。

- 图3：7阶HOA重构后的声场效果。

![](assets/spatial_ambisonics_fundamentals/media/image12.png)

1000hz平面波重构（freq_hz = 1000），看那个黄色的虚线圆圈。

- 左图 (N=1, 低阶)： 看到只有中心一点点区域的波纹是直的，周围全是扭曲的。

- 右图 (N=7, 高阶)： 看到一个较大的、清晰的“声场气泡”，波纹在很大范围内都是完美的。

- 对比：N=7 的圈明显比 N=1 大得多。

![](assets/spatial_ambisonics_fundamentals/media/image13.png)

200hz平面波重构（freq_hz = 200），看那个黄色的虚线圆圈。

- 左图 (N=1, 低阶)： 中心区大了很多，可以认为中心区是准确的吧。

- 右图 (N=7, 高阶)： 重构区域非常大，在这个区域内基本上是准确的。

- 对比：根据甜点区半径计算公式，频率越低，半径越大。

案例分析：我们看到甜点区内HOA声场重构是准确的，但区域外是完全混乱的。不过，HOA 的设计初衷并不是为了让整个 5米x5米 的房间每一个角落都完美。甜点区外声场乱了就乱了吧，反正那里只有空气，没有耳朵。这就好比相机的对焦。当你给一个人拍肖像时，你只需要人脸（甜点区）是清晰的。背景（甜点区外）是模糊的，这不仅没关系，反而节省了算力或突出了主体。

### 案例2：音频的“万能母带”

传统音频（如 5.1）把声音‘焊死’在了特定的喇叭上。而 HOA 是一种与扬声器无关的格式。这就好比我们只保存了声场的数学描述（万能母带）。当播放时，无论是 4 个喇叭，还是 6 个喇叭，系统只需要做一个简单的矩阵乘法，就能算出每个喇叭该出多少力。

在这个案例中我们构造了一个30°方向的声源，虽然4 个喇叭和6 个喇叭的摆位完全不同，喇叭的响度也不一样，但它们‘合力’产生的红色箭头（听感方向），都精准地指向了 30°。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import sph_harm
def get_real_sh(order, azi, ele):
    theta = azi
    phi = np.pi/2 - ele
    coeffs = []
    for n in range(order + 1):
        for m in range(-n, n + 1):
            Y = sph_harm(m, n, theta, phi)
            if m < 0:
                Y_real = np.sqrt(2) * (-1)**m * Y.imag
            elif m > 0:
                Y_real = np.sqrt(2) * (-1)**m * Y.real
            else:
                Y_real = Y.real
            coeffs.append(Y_real)
    return np.array(coeffs)
def get_decoder(layout, order):
    Y_spk = np.array([get_real_sh(order, azi, 0) for azi in layout])
    return np.linalg.pinv(Y_spk).T
# --- 1. 物理设置 ---
# 我们这里用 1阶 HOA 演示 (N=1, 4通道)
ORDER = 1 
src_deg = 30
src_azi = np.deg2rad(src_deg)
# 生成母带信号
hoa_signal = get_real_sh(ORDER, src_azi, 0)
# --- 2. 两种终端 ---
spk_layout_A = np.deg2rad([45, 135, -135, -45])  # Quad
spk_layout_B = np.deg2rad([0, 60, 120, 180, -120, -60]) # Hexagon
# --- 3. 解码 ---
dec_A = get_decoder(spk_layout_A, ORDER)
dec_B = get_decoder(spk_layout_B, ORDER)
gains_A = np.dot(dec_A, hoa_signal)
gains_B = np.dot(dec_B, hoa_signal)
# --- 4. 可视化函数 ---
def plot_speaker_system(ax, layout, gains, title):
    ax.set_theta_zero_location('N') # 0度朝北 (或改为E朝右)
    ax.set_theta_direction(-1)      # 顺时针
    ax.set_rlim(0, 1.2)
    ax.set_yticklabels([])
    ax.grid(True, alpha=0.3)
    ax.set_title(title, pad=20, fontsize=12)
    # A. 画目标方向 (真实的声源)
    ax.annotate("", xy=(src_azi, 1.1), xytext=(0, 0),
                arrowprops=dict(facecolor='black', edgecolor='black', arrowstyle='->', lw=2, linestyle='--'))
    ax.text(src_azi, 1.25, "Target", ha='center', color='black', fontweight='bold')
    # B. 画扬声器 (圆点)
    # 红色=正相(推)，蓝色=反相(拉)
    for ang, g in zip(layout, gains):
        color = 'red' if g >= 0 else 'blue'
        # 画圆点，大小代表音量
        size = np.abs(g) * 300 
        ax.scatter(ang, 1.0, s=size, c=color, alpha=0.7, edgecolors='black', zorder=10)
        # 画一根细线连向中心
        ax.plot([0, ang], [0, 1.0], color=color, alpha=0.3, lw=1)
    # C. 计算并画出“听感合力向量” (Vector Sum)
    # 将每个喇叭的增益作为权重，进行向量合成
    vx = np.sum(gains * np.cos(layout))
    vy = np.sum(gains * np.sin(layout))

    res_ang = np.arctan2(vy, vx)
    res_mag = np.sqrt(vx**2 + vy**2)

    # 归一化一下长度以便画图
    visual_mag = min(res_mag, 1.0) 

    # 画出这个红色的“合力箭头”
    ax.annotate("", xy=(res_ang, visual_mag), xytext=(0, 0),
                arrowprops=dict(facecolor='red', edgecolor='red', width=4, headwidth=12))
    ax.text(res_ang, visual_mag + 0.15, "Result", color='red', fontweight='bold', ha='center')
# --- 5. 执行画图 ---
fig = plt.figure(figsize=(12, 6))
ax1 = fig.add_subplot(121, projection='polar')
plot_speaker_system(ax1, spk_layout_A, gains_A, f"Terminal A: 4 Spk\nTarget: {src_deg}°")
ax2 = fig.add_subplot(122, projection='polar')
plot_speaker_system(ax2, spk_layout_B, gains_B, f"Terminal B: 6 Spk\nTarget: {src_deg}°")
plt.tight_layout()
plt.show()
```

![](assets/spatial_ambisonics_fundamentals/media/image14.png)

左图 (4声道)：

- 目标 (Target)：黑色虚线箭头指向 30°。

- 喇叭动作：你会发现右上角 (45°) 的红球很大，右下角 (-45°) 的红球较小。左边的两个可能没有圆点或者非常小。

- 结果 (Result)：那个粗壮的红色实心箭头，是根据这几个红球的拉力合成出来的，它精准地指到了 30°！

- 直觉含义：虽然喇叭在 45°，但通过控制音量比例，它把声像“拽”回了 30°。

右图 (6声道)：

- 喇叭动作：这次是 0° 和 60° 两个喇叭亮红灯（有音量）。因为 30° 正好夹在它们中间，所以两个红球一样大。

- 结果 (Result)：红色实心箭头依然精准指向 30°。

### 案例3：声场“变焦镜头”

普通麦克风录完音后，世界就定格了。但在 HOA 的世界里，我们可以像操作相机镜头一样进行“声场变焦”。

![](assets/spatial_ambisonics_fundamentals/media/image15.png)

假设你身处一个嘈杂的鸡尾酒会，正前方（红色点）是你想听的人，周围（蓝色点）全是噪音。

- 普通模式：噪音就在你耳边，很吵。

- 变焦模式：就像相机的长焦镜头拉近。这一刻，它扭曲了空间。正前方的声场被“拉大”了，而侧面和背后的噪音被狠狠地“挤”到了你的脑后。

结果： 你没动，麦克风也没动，但周围的噪音自动退散，正前方的声音变得格外清晰。

```python
import numpy as np
import matplotlib.pyplot as plt
def encode_foa(azimuth_deg):
    """ 生成标准的 1阶 HOA 信号 [W, X, Y] """
    rad = np.radians(azimuth_deg)
    # SN3D 归一化: W=1, X=cos, Y=sin
    return np.array([1.0, np.cos(rad), np.sin(rad)])
def apply_dominance(b_format, zoom_factor):
    """
    核心魔法：声场优势变换 (Dominance Effect)
    输入：[W, X, Y]
    输出：变形后的 [W', X', Y']
    """
    w, x, y = b_format
    g = zoom_factor

    # 这是一个保能变换矩阵 (Energy Preserving Matrix)
    # 数学源自 Gerzon 的 Dominance 理论
    # 变换仅影响 W 和 X (沿 X 轴变焦)

    term_plus  = (g + 1.0/g)
    term_minus = (g - 1.0/g)

    # 矩阵运算
    w_new = 0.5 * (term_plus * w + term_minus * x)
    x_new = 0.5 * (term_minus * w + term_plus * x)
    y_new = y # Y 轴方向不仅行变焦，只进行拉伸

    # 注意：为了保持Y的相对比例，通常还需要对Y进行增益调整
    # 但为了演示"角度变化"，最简模型只需变换W和X即可改变能量中心

    return np.array([w_new, x_new, y_new])
def decode_angle(b_format):
    """
    简单的声强矢量解码：分析 B-Format 现在的能量指向哪儿
    """
    w, x, y = b_format
    # 利用 X 和 Y 的比例恢复角度
    return np.degrees(np.arctan2(y, x))
# --- 主程序 ---
# 1. 设置场景：8个声源，均匀分布 (0, 45, 90, ..., 315)
original_angles = np.arange(0, 360, 45)
zoom_factors = [1.0, 2.0, 0.3] # 正常、向前变焦、向后变焦
plt.figure(figsize=(15, 5))
for i, zoom in enumerate(zoom_factors):
    ax = plt.subplot(1, 3, i+1, projection='polar')

    # 标题
    title = f"Zoom = {zoom}"
    if zoom == 1.0: title += " (Original)"
    elif zoom > 1.0: title += " (Focus Front)"
    else: title += " (Focus Back)"
    ax.set_title(title, fontsize=12, pad=20)

    # 对每个声源进行处理
    for ang in original_angles:
        # A. 编码：生成原始声场
        bf_source = encode_foa(ang)

        # B. 变换：应用变焦矩阵
        bf_warped = apply_dominance(bf_source, zoom)

        # C. 解码：看看现在声音跑到哪儿去了
        new_ang_deg = decode_angle(bf_warped)
        new_ang_rad = np.radians(new_ang_deg)

        # D. 画图

        # 画箭头：从原始位置 -> 新位置
        orig_rad = np.radians(ang)
        ax.annotate("", xy=(new_ang_rad, 1.0), xytext=(orig_rad, 1.0),
                    arrowprops=dict(arrowstyle="->", color='gray', linestyle='--'))

        # 画新位置的点
        # 颜色区分：红色是正前方的目标，蓝色是周围的"噪音"
        color = 'red' if ang == 0 else 'blue'
        size = 100 if ang == 0 else 50
        ax.scatter(new_ang_rad, 1.0, c=color, s=size, zorder=10)

        # 标记原始角度文字（方便对比）
        if zoom == 1.0:
            ax.text(orig_rad, 1.15, f"{int(ang)}°", ha='center', fontsize=8)
    # 设置极坐标方向
    ax.set_theta_zero_location("N")
    ax.set_theta_direction(-1)
    ax.set_yticks([]) # 隐藏半径刻度，只看角度

plt.tight_layout()
plt.show()
```

![](assets/spatial_ambisonics_fundamentals/media/image16.png)

1\. 原始状态 (Zoom = 1.0) —— 均匀的橡皮膜

- 场景： 8 个声源就像 8 个钉子，均匀地钉在一张圆形的橡皮膜上。

- 听感： 声音分布很平均，前、后、左、右都有，互不干扰。

2\. 调节参数 (Zoom = 2.0) —— 捏住前方，往里收

- 动作： 想象你用手捏住橡皮膜的正中心（正前方），然后把周围的膜用力往中间拽。

- 后果：

  - 原本在侧面（45°、90°）的钉子，被你拽到了正前方（10°、20°）。

  - 原本在后面（135°）的钉子，也被拽到了侧面（90°）。

- 听感：

  - “全景压缩”： 你不用转头，就能在正前方听到原本在侧面的声音。

3\. 调节参数 (Zoom = 0.3) —— 撑开前方，往外推

- 动作： 想象你钻到橡皮膜底下，用头顶住正中心（正前方），用力把膜撑开、撑大。

- 后果：

  - 原本挤在正前方（0°）附近的钉子，被撑开了，间距变大了。

  - 原本在侧面（45°）的钉子，被无情地挤到了后面（135°）。

- 听感：

  - 前方的声场被放大了，你会听得更清楚、细节更丰富。

  - 侧面的噪音被推到了脑后，实现了“降噪”。

### 案例4：HOA 房间声学雷达

核心原理：镜面反射

你是否有想过，我们闭上眼睛为什么也能感觉出房间的大小？是因为墙壁的反射。

- 物理直觉：声音撞墙反弹，就像台球撞库边一样。

- 数学原理：为了简化计算，我们不需要追踪复杂的反弹路线。把墙壁想象成镜子，把声源想象成站在镜子里的“虚像”。

- 结论：麦克风听到的第一声反射，就等于它隔着墙听到了“镜子里那个分身”发出的直达声。

下面这个程序不仅是一个房间模拟器，更是一个慢动作雷达。我们让时间变慢 1000 倍，观察一个声音脉冲是如何像烟花一样在房间里炸开的。

- 左图（上帝视角）：

  - 实线框：真实的物理房间。

  - 红星/红叉：真实的声源和它的“镜像分身”。

  - 绿色圆点：麦克风。

  - 黄色虚线：当虚线连通时，代表那个方向的反射声刚好撞到了麦克风。

- 右图（雷达视角）：

  - 这是 HOA 麦克风“看到”的景象。

  - 我们会看到一个蓝色的能量波不停地跳动。每一次跳动，都对应着墙壁的一次反射。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
# --- 1. 物理引擎 ---
class AcousticRoom:
def __init__(self, size, mic_pos, src_pos, wall_absorption=0.3):
self.size = np.array(size)
self.mic = np.array(mic_pos)
self.src = np.array(src_pos)
self.c = 343.0
self.absorption = wall_absorption # 墙壁吸收率 (0=全反射, 1=全吸收)
self.reflections = []
def compute_image_sources(self, order=2):
self.reflections = []
for x_idx in range(-order, order + 1):
for y_idx in range(-order, order + 1):
# 坐标计算
if x_idx % 2 == 0:
rx = x_idx * self.size[0] + self.src[0]
else:
rx = x_idx * self.size[0] + (self.size[0] - self.src[0])
if y_idx % 2 == 0:
ry = y_idx * self.size[1] + self.src[1]
else:
ry = y_idx * self.size[1] + (self.size[1] - self.src[1])
ghost_pos = np.array([rx, ry])
vec = ghost_pos - self.mic
dist = np.linalg.norm(vec)
if dist < 1e-6: continue
toa = dist / self.c
angle = np.arctan2(vec[1], vec[0])
# --- 核心修改：能量计算 ---
# 1. 距离衰减 (1/r)
dist_loss = 1.0 / dist
# 2. 墙壁吸收 (Reflection Loss)
# 反射次数 = |x_idx| + |y_idx|
reflection_count = abs(x_idx) + abs(y_idx)
# 剩余能量比例 = (1 - 吸收率) ^ 次数
reflection_loss = (1.0 - self.absorption) ** reflection_count
amp = dist_loss * reflection_loss
rtype = 'Direct' if reflection_count == 0 else f'Reflect-{reflection_count}'
self.reflections.append({
'pos': ghost_pos, 'toa': toa, 'angle': angle, 'amp': amp, 'type': rtype
})
self.reflections.sort(key=lambda x: x['toa'])
# --- 2. HOA 信号生成 (按 dB 输出) ---
def get_hoa_frame_db(current_time, reflections, duration=0.002):
angles = np.linspace(0, 2 * np.pi, 360)
# 基础底噪
noise_floor = 1e-4
total_pressure = np.ones_like(angles) * noise_floor
active_reflections = []
for ref in reflections:
if 0 <= (current_time - ref['toa']) < duration:
# 简单的 1阶心形指向性模拟
# Cardioid Pattern: 0.5 + 0.5*cos(theta - source_angle)
# 指向声源方向能量最大
directional_gain = 0.5 + 0.5 * np.cos(angles - ref['angle'])
# 叠加声压 (线性叠加)
total_pressure += directional_gain * ref['amp']
active_reflections.append(ref)
# 转换为分贝 (dB) ---
# 20 * log10(Pressure)
total_db = 20 * np.log10(total_pressure)
# 归一化/裁剪，为了画图好看
# 假设最大声压对应 0dB，最小显示到 -40dB
max_db = 0
min_db = -40
# 将 dB 值映射到 [0, 1] 区间以便极坐标画图 (0 = -40dB, 1 = 0dB)
visual_radius = (total_db - min_db) / (max_db - min_db)
visual_radius = np.clip(visual_radius, 0, 1.2) # 允许稍微爆表一点点
return angles, visual_radius, active_reflections
# --- 3. 动画主程序 ---
room_dim = [6, 4]
mic_pos = [3, 2] # 房间中心
src_pos = [1.5, 3] # 左上角声源
wall_abs = 0.2 # 墙壁吸收 20% 的能量
sim = AcousticRoom(room_dim, mic_pos, src_pos, wall_absorption=wall_abs)
sim.compute_image_sources(order=2)
fig = plt.figure(figsize=(14, 6))
# 黑色背景
fig.patch.set_facecolor('#1a1a1a')
# 地图
ax_map = plt.subplot(1, 2, 1)
ax_map.set_facecolor('black')
ax_map.set_title("Room Map (Visual Ray Tracing)", color='white')
ax_map.plot([0, 6, 6, 0, 0], [0, 0, 4, 4, 0], 'w-', lw=2)
ax_map.plot(mic_pos[0], mic_pos[1], 'go', ms=10, label='Mic')
ax_map.plot(src_pos[0], src_pos[1], 'r*', ms=15, label='Source')
ray_line, = ax_map.plot([], [], 'y--', alpha=0.9, lw=1.5)
ghost_dot, = ax_map.plot([], [], 'rx', ms=8)
ax_map.set_xlim(-2, 8);
ax_map.set_ylim(-2, 6)
ax_map.tick_params(colors='white')
# HOA 雷达 (dB 刻度)
ax_hoa = plt.subplot(1, 2, 2, projection='polar')
ax_hoa.set_facecolor('black')
ax_hoa.set_title("HOA Radar (Log Scale / dB)\nNow you can see reflections!", color='white', pad=20)
ax_hoa.set_theta_zero_location("E")
line_hoa, = ax_hoa.plot([], [], color='#00ffcc', lw=2)
# 画几个圈圈代表 dB 刻度
ax_hoa.set_yticks([0.25, 0.5, 0.75, 1.0])
ax_hoa.set_yticklabels(['-30dB', '-20dB', '-10dB', '0dB'], color='gray', fontsize=8)
ax_hoa.set_ylim(0, 1.0)
ax_hoa.grid(True, alpha=0.3)
ax_hoa.tick_params(axis='x', colors='white')
# 动画逻辑
max_time = 0.04 # 40ms
frames = np.linspace(0, max_time, 150)
def update(t):
angles, energy, active_refs = get_hoa_frame_db(t, sim.reflections, duration=0.002)
line_hoa.set_data(angles, energy)
if active_refs:
ref = active_refs[0]
# 画射线
ray_line.set_data([mic_pos[0], ref['pos'][0]], [mic_pos[1], ref['pos'][1]])
ghost_dot.set_data(ref['pos'][0], ref['pos'][1])
# 标题显示 dB 估算
# amp = ref['amp'], dB = 20log10(amp/max_amp)
# 这里简单估算一下
est_db = 20 * np.log10(ref['amp'] * 3.0) # *3.0是为了归一化大概值
ax_map.set_title(f"Event: {ref['type']} | Level: {est_db:.1f} dB", color='yellow')
else:
ray_line.set_data([], [])
ghost_dot.set_data([], [])
return line_hoa, ray_line
ani = FuncAnimation(fig, update, frames=frames, interval=50, blit=False)
plt.tight_layout()
plt.show()
```

运行代码后，请关注以下几个瞬间：

1\. 初始时刻 (t≈5ms) —— 直达声

- 左图（地图）： 一条黄线直接连接了红色星星（声源）和绿色圆点（麦克风）。

- 右图（HOA雷达）： 一个巨大的青色气球指向了左上方。

- 含义： 这是声音第一次直接打到麦克风上，能量最强，方向最准。

2\. 紧接着 (t≈10ms∼20ms) —— 一次反射

- 左图： 看到黄线突然指向了房间的墙壁外面。

  - 这就是“镜像声源”。在墙外面有一个“鬼魂声源”在发声。

  - 虽然物理上是声音撞墙反弹，但数学上等价于从墙外直线传过来。

- 右图： 巨大的气球消失了，取而代之的是指向不同墙壁的、较小的气球。

  - 指向上面（天花板反射）。

  - 指向左边（左墙反射）。

3\. 后期 (t\>20ms) —— 二次反射

- 左图： 连线指向了更远的地方。

- 右图： HOA 雷达上出现了一些微弱的、方向杂乱的小突起。

- 含义： 这就是混响的开始。声音在房间里弹了两次，能量衰减，方向感变得来自四面八方。

这个实验揭示了 HOA 在VR 和游戏音频中不可替代的作用：

- 在游戏里，我们不需要真的去录一个房间。

- 我们只需要算出墙壁的位置（左图），然后实时生成对应的 HOA 系数（右图）。

- 当玩家戴上耳机时，他就会觉得“哇，这个房间有回声，我能听出墙壁离我很近！”

![](assets/spatial_ambisonics_fundamentals/media/image17.png)

## 5、总结

HOA 不仅仅是一种音频技术，它更代表了空间音频从“基于声道（Channel-based）”向“基于场景（Scene-based）”的思维范式转变。

通过本文的探讨，我们从数学底层的球谐函数出发，理解了 HOA 如何用一组“积木”去逆向重构物理声场；通过编码与解码流程，见证了它“一次制作，适配所有重放终端”的万能母带特性；而NFC-HOA 的引入，则进一步修正了理想模型与物理现实的偏差，让近场听感得以回归真实。

虽然 HOA 依然受限于阶数与“甜点区”的物理法则，但在算力飞速提升和沉浸式媒体（VR/AR）爆发的今天，它凭借与硬件解耦的灵活性和可计算的数学特性，依然是目前构建三维声场最优雅的解决方案。掌握 HOA，本质上就是掌握了通往未来听觉体验的数学钥匙。
