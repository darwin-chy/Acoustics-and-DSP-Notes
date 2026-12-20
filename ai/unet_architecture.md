# AI 大模型介绍：U-Net

## 1、概述

U-Net 是一种基于卷积神经网络（CNN）的架构，最初由 Olaf Ronneberger等人在 2015 年提出，专门用于生物医学图像分割任务。U-Net 的设计灵感来源于经典的全卷积网络（FCN），通过引入跳过连接（skip connections）和对称的编码器-解码器结构，可以显著提升模型在小样本数据集上的性能。目前，U-Net及其变体已经成为许多计算机视觉任务中图像分割的首选方法之一。

![](assets/unet_architecture/media/image1.png)

什么是图像分割？图像分割是一种计算机视觉技术，它将数字图像划分为多个部分（像素集合），这些部分被称为片段。每个片段都对应于图像中的一组对象或区域，这有助于进行更高级别的图像分析，比如对象识别、场景理解等。图像分割的结果可以是一组边界框、轮廓线，或者是像素级别的掩膜，具体取决于应用需求和所使用的算法。下图为医学图像经过图像分割后的效果。

![](assets/unet_architecture/media/image2.png)

## 2、模型架构

### 2.1、U型架构

从下图中我们可以看到，U-Net 的架构呈“U”形，由三部分组成：左侧的编码器（Encoder）和右侧的解码器（Decoder），还有中间灰色的跳跃连接（Skip Connections）。

![](assets/unet_architecture/media/image3.png)

**紫色框中的箭头：**

- conv3×3,ReLU：3×3卷积核，stride=1，padding=0，ReLU激活。

- copy and crop：对编码器的特征进行裁剪，与解码器中上采样后的特征进行拼接。

- max pool 2×2：2×2池化核，stride=2，padding=0。

- up-conv 2×2：2×2反卷积核，stride=2，padding=0。

- conv 1×1：1×1卷积核，stride=1，padding=0，通道数变为2。

### 2.2、Encoder

下采样提取全局信息

下采样（Downsampling）：通过卷积和池化操作逐步减少特征图的空间分辨率（例如，时间或频率维度上的分辨率）。

提取全局信息的原因：

感受野增大：随着下采样的进行，每个神经元（或特征点）的感受野（receptive field）逐渐增大。感受野是指输入信号中影响该神经元输出的区域。感受野越大，神经元能够“看到”的输入信号范围越广，从而捕捉到更全局的特征。

高层次特征：下采样过程中，模型会逐步提取更高层次、更抽象的特征。这些特征通常对应输入信号的全局结构或整体模式（例如音频的整体节奏或频谱分布）。

压缩信息：下采样会丢弃一些细节信息（如高频细节），但保留更重要的全局信息。

举例：在音频信号中，下采样后的特征可能捕捉到整段音频的节奏、音高变化或整体频谱分布，而不是某个具体的音符或瞬态事件。

Encoder一共有5个编码器组成，包括5组卷积层和4个池化层。

![](assets/unet_architecture/media/image4.png)

第一个编码器：

conv操作：

```python
# 第一层卷积，形状从572*572*1 -> 570*570*64
nn.Conv2d(in_channels=1, out_channels=64, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(64),
nn.ReLU(inplace=True),

# 第二层卷积，形状从570*570*64 -> 568*568*64
nn.Conv2d(64, 64, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(64),
nn.ReLU(inplace=True)
```

max pool操作：

```python
# 形状从568*568*64 -> 284*284*64
nn.MaxPool2d(kernel_size=2, stride=2, padding=0)
```

以此类推，第五个编码器：

conv操作：

```python
# 第一层卷积，形状从32*32*512 -> 30*30*1024
nn.Conv2d(in_channels=512, out_channels=1024, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(1024),
nn.ReLU(inplace=True),

# 第二层卷积，形状从30*30*1024 -> 28*28*1024
nn.Conv2d(1024, 1024, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(1024),
nn.ReLU(inplace=True)
```

### 2.3、Decoder

上采样提取局部信息

上采样（Upsampling）：通过插值或转置卷积逐步恢复特征图的空间分辨率。

提取局部信息的原因：

恢复细节：上采样的目的是将低分辨率的特征图恢复到高分辨率，从而重建输出信号。在这一过程中，模型需要补充丢失的细节信息（如高频成分或瞬态事件）。

结合跳跃连接：U-Net通过跳跃连接将编码器中的低层次、高分辨率特征直接传递到解码器。这些低层次特征包含更多的局部细节信息（例如音频中的瞬态事件或高频谐波），与上采样后的特征结合，帮助解码器更好地恢复局部细节。

局部特征重建：上采样过程中，模型逐步重建输出信号的局部结构，例如音频中的具体音符、瞬态事件或频谱细节。

举例：在音频信号中，上采样后的特征可能捕捉到某个具体的音符、鼓点或人声的谐波细节。

Decoder一共有4个解码器组成，包括4组卷积操作、4个反卷积操作和4个拷贝剪切操作。

![](assets/unet_architecture/media/image5.png)

第一个解码器：

up-conv操作：

```python
# 形状从28*28*1024 -> 56*56*512
nn.ConvTranspose2d(in_channels=1024, out_channels=512, kernel_size=2, stride=2)
```

copy and crop操作：

```python
# 64×64×512裁剪成56×56×512，然后进行拼接，56×56×512变成56×56×1024
```

conv操作：

```python
# 第一层卷积，形状从56*56*1024 -> 54*54*512
nn.Conv2d(in_channels=1024, out_channels=512, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(512),
nn.ReLU(inplace=True),

# 第二层卷积，形状从54*54*512 -> 52*52*512
nn.Conv2d(512, 512, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(512),
nn.ReLU(inplace=True)
```

以此类推，第四个解码器：

up-conv操作：

```python
# 形状从196*196*128 -> 392*392*64
nn.ConvTranspose2d(in_channels=128, out_channels=64, kernel_size=2, stride=2)
```

copy and crop操作：

```python
# 568×568×64裁剪成392*392*64，然后进行拼接，392*392*64变成392*392*128
```

conv操作：

```python
# 第一层卷积，形状从392*392*128 -> 390*390*64
nn.Conv2d(in_channels=128, out_channels=64, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(64),
nn.ReLU(inplace=True),

# 第二层卷积，形状从390*390*64 -> 388*388*64
nn.Conv2d(64, 64, kernel_size=3, stride=1, padding=1),
nn.BatchNorm2d(64),
nn.ReLU(inplace=True)
```

### 2.4、output层

输出层是一个1×1卷积层，不改变图像尺寸，只改变输出通道数为2。

![](assets/unet_architecture/media/image6.png)

```python
# 形状从388*388*64 -> 388*388*2
nn.Conv2d(in_channels=64, out_channels=2, kernel_size=1, stride=1, padding=0)
```

1×1卷积层看上去有些奇怪，有种多余的感觉。但1×1卷积层可以在不改变特征图空间结构的前提下，通过调整卷积核的数量（即输出通道数）来实现对特征图的映射，从而得到与输入图像相同尺寸的分割结果。

### 2.5、Skip Connections

跳跃连接能够弥补卷积神经网络在特征提取过程中的信息损失，这也是U-net模型设计的关键独到之处。虽然反卷积操作可以扩大图片的尺寸，但它并不能完全还原原始图片的细节，因为卷积过程会导致信息的逐步丢失。为了减少这种数据丢失，跳跃连接被引入，它们将同一层下采样的图片裁剪到相同大小后，将这些特征层进行融合。

## 3、模型应用

### 3.1、模型训练

U-net的版本有很多，文本使用的版本代码下载地址：[<u>U-Net下载地址</u>](https://github.com/milesial/Pytorch-UNet/blob/master/unet/unet_model.py)

U-Net代码下载后，自带的脚本在执行数据集下载时会报错，原因是kaggle网站的数据需要注册账号，同时验证手机号，但外网又不支持国内手机验证，因此无法下载数据集。可以在国内找相关数据集进行训练。

**1、模型训练**

下载好数据集后，配置train.py中的三个目录：

- dir_img：图片存放路径。

- dir_mask：图片掩码存放路径。

- dir_checkpoint：模型及参数存放路径。

![](assets/unet_architecture/media/image7.png)

配置好后，模型就可以运行了。不过这份代码只能训练灰度图片(n_channels=1)，不能训练彩色图片(n_channels=3)，因为代码中有bug，需要修改后才可以训练。

需要修改的位置：data_loading.py。

```python
def unique_mask_values(idx, mask_dir, mask_suffix):
mask_file = list(mask_dir.glob(idx + mask_suffix + '.*'))[0]
mask = np.asarray(load_image(mask_file))
if mask.ndim == 2:
return np.unique(mask)
elif mask.ndim == 3:
#注释掉的部分为原代码
#mask = mask.reshape(-1, mask.shape[-1])
#return np.unique(mask, axis=0)
#下方为修改后的代码
gray_mask = mask[:, :, 0]
binary_mask = np.where(gray_mask > 0, 255, 0)
return np.unique(binary_mask)
else:
raise ValueError(f'Loaded masks should have 2 or 3 dimensions, found {mask.ndim}')
```

我的数据集之所以报错的原因是：掩码文件的颜色取值理论上应该和输出类别数相同。比如下方这张彩色图片的掩码图，看上去只有黑色和白色，因此颜色取值应该只有（0,0,0）和（255,255,255）。但实际上有很多（1,1,1），（245,245,245）这样的值，共82种。这就导致模型认为图像类别有82种。上方修改后的代码会将\>0的数值都标记为255，这样掩码文件的取值就只有（0,0,0）和（255,255,255），成为一个2分类模型。

![](assets/unet_architecture/media/image8.png)

**2、模型预测**

运行目录中的predict.py文件，需要带-i和-m两个参数。

```bash
python predict.py -i .\data\test -m .\checkpoints\checkpoint_epoch10.pth
```

### 3.2、彩色图片实验

训练集中有5000多张图，我们只选了32张input图片和32张target掩码图片，如下所示：

![](assets/unet_architecture/media/image9.png)

我们跑10个epoch，注意这里的n_channels要设置为3。

```python
model = UNet(n_channels=3, n_classes=args.classes, bilinear=args.bilinear)
```

测试集中有5张图片，预测效果如下所示，左边为input，右边为predict，整体来说还不错。

![](assets/unet_architecture/media/image10.png)

![](assets/unet_architecture/media/image11.png)

### 3.3、灰度图片实验

训练集中有30张input图片和30张target掩码图片，如下所示：

![](assets/unet_architecture/media/image12.png)

我们跑10个epoch，注意这里的n_channels要设置为1。

```python
model = UNet(n_channels=1, n_classes=args.classes, bilinear=args.bilinear)
```

测试集中有1张图片，预测效果如下所示，左边为input，右边为predict。

![](assets/unet_architecture/media/image13.png)

### 3.4、彩色多分类分割

上面两个实验都是2分类图像分割（黑白）。U-net其实是可以做多分类图像分割的，如下图所示，但是需要有训练集的配合。我这里没有训练集，因此没有做实验。

![](assets/unet_architecture/media/image14.png)

### 3.5、模型训练原理

在U-Net中，输入是一张或多张图像，而目标是一个或多个与输入图像具有相同尺寸的二值或多元掩码。这些掩码定义了哪些像素属于特定的类（例如，在医学图像中，肿瘤区域的像素标记为1，背景标记为0）。通过这种方式，模型的任务变成了学习从原始图像到其对应掩码的映射。

直观理解：想象一下，如果我们将一张图片和它的轮廓（即目标掩码）一起提供给一个孩子，并告诉他/她要画出同样的轮廓。一开始，孩子的画可能并不准确，但通过不断地观察和练习（类似于训练过程），他/她会逐渐提高技能，最终能够非常精确地复制出原始轮廓。U-Net的工作原理与此类似：它通过大量的训练样本（输入图像及其对应的掩码）学习如何“绘制”出正确的分割结果。

### 3.6、模型应用范围

U-Net网络因其强大的图像分割能力，在多个领域得到了广泛应用。以下是U-Net网络的主要应用领域：

- 医学影像分析：

  - 肿瘤检测与分割：U-Net被广泛用于识别和分割MRI、CT等医学影像中的肿瘤区域，帮助医生更准确地评估肿瘤的位置、大小和形状。

  - 细胞核分割：在显微镜图像中，U-Net能够有效地分割出单个细胞核，这对于研究细胞行为和疾病诊断具有重要意义。

  - 血管分割：U-Net可用于血管造影图像中血管结构的自动分割，对于心血管疾病的诊断和治疗规划至关重要。

  - 组织分割：在病理学研究中，U-Net能够帮助分割不同类型的组织，提高病理分析的效率和准确性。

- 遥感图像分析：

  - 土地覆盖分类：利用U-Net对卫星或航空图像进行土地覆盖类型（如森林、水域、农田等）的自动分类。

  - 建筑物检测：在城市规划和灾害评估中，U-Net可以用来自动检测和分割建筑物，辅助决策制定。

- 工业检测：

  - 缺陷检测：在制造过程中，使用U-Net可以自动检测产品表面的缺陷，如裂纹、划痕等，提高产品质量控制水平。

- 农业：

  - 作物健康监测：通过无人机拍摄的图像，U-Net可以用来监测作物的生长状态和健康状况，及时发现病虫害等问题。

- 环境监测：

  - 水质监测：U-Net可用于卫星图像中水体的分割，帮助监测水质变化，评估污染程度。

  - 森林火灾监测：在森林火灾监测中，U-Net可以快速识别火源位置及其扩散范围，为应急响应提供重要信息。

## 4、总结

本文介绍了图像分割领域的经典大模型U-net。U-Net的应用领域十分广泛，且已经有了很多实际应用案例。U-Net的价值不仅仅在于应用效果，许多其他领域的大模型也参考了U-net的设计思路，如音频轨道拆分模型demucs，取得了很好的效果。

## 5、参考文档

[<u>https://blog.nowcoder.net/n/eeb24c717a6743518812aea98e440294</u>](https://blog.nowcoder.net/n/eeb24c717a6743518812aea98e440294)

[<u>https://arxiv.org/pdf/1505.04597v1</u>](https://arxiv.org/pdf/1505.04597v1)

[<u>https://zhuanlan.zhihu.com/p/664377728</u>](https://zhuanlan.zhihu.com/p/664377728)
