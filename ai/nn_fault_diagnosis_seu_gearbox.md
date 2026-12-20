# 基于东南大学齿轮箱数据集的神经元网络故障诊断

## 1、概述

在公开的数据集中，我们见到的大多数都是轴承数据集，而很少见到齿轮数据集。其原因可能有以下几点：

- 应用普遍性：轴承作为机械设备中非常基础且广泛应用的组件，其故障频发且对设备运行影响显著。几乎所有的旋转机械都依赖轴承，因此，对轴承故障的研究具有广泛的应用价值。

- 故障特征明显：相比于齿轮，轴承故障产生的振动、声音等信号特征更为明显且易于识别，这使得轴承故障诊断成为故障诊断研究的典型对象。

- 诊断技术成熟：轴承故障诊断技术较为成熟，相应的数据采集与处理方法也较为标准化，这降低了创建高质量数据集的难度。相比之下，齿轮故障的诊断可能涉及更复杂的啮合动力学，故障模式多样且诊断难度较高，导致公开数据集较少。

我们今天来介绍一个齿轮箱数据集：东南大学齿轮箱数据集。期中既包含轴承数据，也包含齿轮数据，我们分别对其进行神经元网络故障诊断。

## 2、数据集介绍

### 2.1、数据集介绍

该数据集为东南大学齿轮箱故障诊断数据集。齿轮箱试验台由电机、电机控制器、行星齿轮箱、减速齿轮箱、制动器和制动控制器（控制负载），几个部分组成。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image1.png)

行星齿轮箱和减速齿轮箱的内部结构如下图所示。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image2.png)

该数据集包括轴承数据集bearingset和齿轮箱数据集gearset。这意味着系统中包括故障轴承和故障齿轮，但是数据集介绍中没有指出故障的具体位置。作者认为故障轴承和齿轮应该在行星齿轮箱或减速齿轮箱中。

系统包含两种工况：20hz-0v和30hz-2v。

- 20hz-0v：转速20Hz（1200rpm）-负载0V

- 30hz-2v：转速30Hz(1800rpm)-负载2V

轴承数据集故障（5种类型）：

- 滚子故障（Ball fault）：滚珠出现裂纹

- 内圈故障（Inner ring fault）：内圈存在裂纹

- 外圈故障（Outer ring fault）：外圈存在裂纹

- 复合故障（Combination fault on both inner ring and outer ring）：内外圈均有裂纹

- 正常运行（Health working state）：健康运行状态

齿轮数据集故障（5种类型,）：

- 缺损（Chipped tooth）：齿轮出现裂纹

- 断齿（Missing tooth）：齿轮上出现断齿

- 齿根磨损（Root fault）：齿根出现裂纹

- 齿面磨损（Surface fault）：齿轮表面有磨损

- 正常运行（Health working state）：健康运行状态

我们来看一下数据集中的文件。文件命名方式为每一种故障类型+工况对应一个文件，这样每个文件夹下包含10个文件。

- 轴承数据集bearingset

\[‘ball_20_0.mat’,‘comb_20_0.mat’,‘health_20_0.mat’,‘inner_20_0.mat’,‘outer_20_0.mat’,‘ball_30_2.mat’,‘comb_30_2.mat’,‘health_30_2.mat’,‘inner_30_2.mat’,‘outer_30_2.mat’\]

- 齿轮箱数据集gearset

\[ 'Chipped_20_0.mat', 'Health_20_0.mat', 'Miss_20_0.mat', 'Root_20_0.mat', 'Surface_20_0.mat', 'Chipped_30_2.mat', 'Health_30_2.mat', 'Miss_30_2.mat', 'Root_30_2.mat', 'Surface_30_2.mat' \]

每个文件中包含8列，表示8个通道信号，这意味着有8个传感器采样点。第1列对应电机振动信号；第2、3、4列分别对应行星齿轮箱x，y、z三个方向的振动信号；第5列对应电机扭矩；第6、7、8列分别对应减速齿轮箱x，y、z三个方向的振动信号。第5列用的可能是扭矩传感器，其他列用的是608A11单向振动传感器（来源于东南大学博士论文）。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image3.png)

数据的采样频率为5120Hz（来源于东南大学博士论文）。

数据集下载地址：[<u>东南大学齿轮箱数据集</u>](https://pan.baidu.com/share/init?surl=Qm9NEn11qrILwis5Lkq-0Q)，提取码：kvfc

### 2.2、数据集分析

我们取其中一个轴承滚动体故障数据文件进行分析：bearingset\ball_20_0.csv。文件中前16行为配置信息，不能用，因此我们过滤掉这些数据。有效数据有8列。

用第一列数据画图，波形如下所示，符合振动波形。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image4.png)

该数据集适合用于故障分类问题，我们可以把问题做以下分类。

- 第一组轴承故障分类：5种状态分类

  - ball_20_0.mat

  - comb_20_0.mat

  - health_20_0.mat

  - inner_20_0.mat

  - outer_20_0.mat

- 第二组轴承故障分类：5种状态分类，也可以和上面的数据合并为10分类。

  - ball_30_2.mat

  - comb_30_2.mat

  - health_30_2.mat

  - inner_30_2.mat

  - outer_30_2.mat

- 第一组齿轮故障分类：5种状态分类

  - Chipped_20_0.mat

  - Health_20_0.mat

  - Miss_20_0.mat

  - Root_20_0.mat

  - Surface_20_0.mat

- 第二组齿轮故障分类：5种状态分类，也可以和上面的数据合并为10分类。

  - Chipped_30_2.mat

  - Health_30_2.mat

  - Miss_30_2.mat

  - Root_30_2.mat

  - Surface_30_2.mat

轴承故障和齿轮故障我们分别取第一组，训练5分类模型。每个文件中都有8列数据，我们只选择1列用于训练，我这里选的是第1列，这一列的效果最好。

## 3、1D-CNN建模

对于一维振动数据进行故障分类，使用卷积神经网络（CNN）是非常合适的。CNN擅长于从时间序列数据中提取局部特征和模式。在分析振动数据的时候，CNN能够捕捉到与不同故障类型相关的特定频率特征和时间结构，这对于区分正常工作状态与各种故障状态至关重要。

CNN处理振动数据的优势：

- 局部相关性捕获：振动信号中相邻的数据点往往具有高度的相关性，CNN的局部连接特性能够有效提取这些局部特征。

- 权值共享：卷积核在整个输入序列上滑动时，其权重保持不变，这不仅减少了参数数量，也使模型能够更好地泛化到未见过的数据。

- 多层结构：通过堆叠多个卷积层和池化层，CNN可以学习到更复杂的特征组合，有助于提高分类的准确性。

- 适应多种故障类型：无论是二分类（如正常/异常）还是多分类问题（如区分多种特定故障），CNN都可以通过调整输出层的设计来适应。

我们的1D-CNN模型如下：包含三个卷积层、三个池化层、一个展平层和一个输出层。

```python
class CNN1D(nn.Module):
def __init__(self, input_dim, num_classes, num_layers=3, num_channels=[32, 64, 128],
kernel_size=3, stride=1, padding=2, dropout_p=0.2):
super().__init__()
if len(num_channels) != num_layers:
raise ValueError("The length of num_channels must match num_layers.")
self.convs = nn.ModuleList()
self.relu = nn.ReLU()
self.dropout = nn.Dropout(p=dropout_p)
self.maxpool = nn.MaxPool1d(kernel_size=2)
in_channels = 1
for i in range(num_layers):
out_channels = num_channels[i]
conv_layer = nn.Conv1d(in_channels, out_channels, kernel_size, stride, padding)
self.convs.append(conv_layer)
in_channels = out_channels
features_dim = self._calculate_feature_map_dim(input_dim, num_layers, kernel_size, stride, padding)
features_dim = features_dim * num_channels[-1]
self.fc = nn.Linear(features_dim, num_classes)
def forward(self, x):
for conv in self.convs:
x = conv(x)
x = self.relu(x)
x = self.dropout(x)
x = self.maxpool(x)
x = x.view(x.size(0), -1)
x = self.fc(x)
return x
```

数据我们选择第一组轴承数据。

第一组轴承故障分类：5种状态分类

ball_20_0.mat

comb_20_0.mat

health_20_0.mat

inner_20_0.mat

outer_20_0.mat

超参数如下：我们训练1000个epoch。

```python
input_dim = 512
out_dim = 5
num_epochs = 1000
learning_rate = 0.0001
model = CNN1D(input_dim, out_dim, num_layers=3, num_channels=[32, 64, 128],
              kernel_size=7, stride=2, padding=2, dropout_p=0.2)
```

gpu训练速度很快，大约166秒，训练集准确率达到了99.17%，测试集准确率达到了98.73%。尝试过多种超参数调整，kernel_size卷积核大小对过拟合影响很大。

```text
idx: 56/64, 1000 , loss: 0.041109416633844376
idx: 57/64, 1000 , loss: 0.003003892255946994
idx: 58/64, 1000 , loss: 0.017038492485880852
idx: 59/64, 1000 , loss: 0.021154828369617462
idx: 60/64, 1000 , loss: 0.012715470045804977
idx: 61/64, 1000 , loss: 0.01853790506720543
idx: 62/64, 1000 , loss: 0.024579621851444244
idx: 63/64, 1000 , loss: 0.03504782170057297
Epoch 1000/1000, Loss: 0.0217, Accuracy: 99.17%
model train use 166.9490 seconds.
Test Accuracy: 98.73%
```

看损失曲线和准确率曲线，中间稍微有些波动，整体还是比较稳定的。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image5.png)

看测试集的混淆矩阵，大多数是准确的，准确率98.73%。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image6.png)

我们再来看一下齿轮第一组数据。

第一组齿轮故障分类：5种状态分类

Chipped_20_0.mat

Health_20_0.mat

Miss_20_0.mat

Root_20_0.mat

Surface_20_0.mat

训练效果：训练时间194秒，训练集准确率99.36%，测试集准确率99.27%。齿轮分类效果比轴承分类效果好很多。

```text
idx: 59/64, 1000 , loss: 0.0011813401943072677
idx: 60/64, 1000 , loss: 0.01323577668517828
idx: 61/64, 1000 , loss: 0.024290218949317932
idx: 62/64, 1000 , loss: 0.008926226757466793
idx: 63/64, 1000 , loss: 0.03668973222374916
Epoch 1000/1000, Loss: 0.0152, Accuracy: 99.36%
model train use 194.4873 seconds.
Test Accuracy: 99.27%
```

![](assets/nn_fault_diagnosis_seu_gearbox/media/image7.png)

![](assets/nn_fault_diagnosis_seu_gearbox/media/image8.png)

## 4、2D-CNN建模

下面我们尝试一种新的方法，这种方法是基于一种将时频分析图作为2D-CNN数据集的训练方法（参考东南大学博士论文）。

时频图是一种将信号在时间和频率上的变化可视化的图像。它结合了时域和频域的信息，能够同时展示信号随时间变化的频率成分。在时频图中，横轴表示时间，纵轴表示频率，而每个点的亮度或颜色则代表该时刻和频率下信号的强度或能量。因此，时频图可以为我们提供信号在不同频率和时间上的能量分布，帮助我们识别信号中的频率分量以及它们如何随时间变化。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image9.png)

这种方法认为时频图比一维振动信号包含更多的信号特征，因此以这种数据构建数据源将具有更好的故障分类效果。

我们的2D-CNN模型如下：包含三个卷积层、三个池化层、一个展平层和一个输出层。

```python
class CNN2D(nn.Module):
def __init__(self, input_channels, input_height, input_width, num_classes, num_layers=3, num_channels=[32, 64, 128],
kernel_size=3, stride=1, padding=1, dropout_p=0.2):
super().__init__()
if len(num_channels) != num_layers:
raise ValueError("The length of num_channels must match num_layers.")
self.convs = nn.ModuleList()
self.relu = nn.ReLU()
self.dropout = nn.Dropout(p=dropout_p)
self.maxpool = nn.MaxPool2d(kernel_size=2)
in_channels = input_channels
for i in range(num_layers):
out_channels = num_channels[i]
conv_layer = nn.Conv2d(in_channels, out_channels, kernel_size, stride, padding)
self.convs.append(conv_layer)
in_channels = out_channels
features_dim = self._calculate_feature_map_dim(input_height, input_width, num_layers, kernel_size, stride, padding)
features_dim = features_dim * num_channels[-1]
self.fc = nn.Linear(features_dim, num_classes)
def forward(self, x):
for conv in self.convs:
x = conv(x)
x = self.relu(x)
x = self.dropout(x)
x = self.maxpool(x)
x = x.view(x.size(0), -1)
x = self.fc(x)
return x
```

超参数如下：因为2D-CNN训练速度比较慢，我们这里只训练100个epoch。

```python
input_channels = 1
input_height = 127
input_width = 512
out_dim = 5
num_epochs = 100
learning_rate = 0.0001
model = CNN2D(1, input_height, input_width, out_dim, num_layers=3, num_channels=[32, 64, 128],
              kernel_size=7, stride=2, padding=2, dropout_p=0.1)
```

数据我们选择第一组轴承数据。

第一组轴承故障分类：5种状态分类

ball_20_0.mat

comb_20_0.mat

health_20_0.mat

inner_20_0.mat

outer_20_0.mat

gpu训练速度很快，大约314秒，训练集准确率达到了惊人的99.68%，测试集准确率也达到了惊人的99.27%。事实证明这种方法效果非常好！

```text
idx: 54/64, 100 , loss: 0.007669707294553518
idx: 55/64, 100 , loss: 0.007336622104048729
idx: 56/64, 100 , loss: 0.017899394035339355
idx: 57/64, 100 , loss: 0.020048558712005615
idx: 58/64, 100 , loss: 0.003750425297766924
idx: 59/64, 100 , loss: 0.009796692058444023
idx: 60/64, 100 , loss: 0.010414806194603443
idx: 61/64, 100 , loss: 0.0036717301700264215
idx: 62/64, 100 , loss: 0.00993809662759304
idx: 63/64, 100 , loss: 0.012288086116313934
Epoch 100/100, Loss: 0.0100, Accuracy: 99.68%
model train use 314.4203 seconds.
Test Accuracy: 99.27%
```

看损失曲线和准确率曲线，整体非常稳定。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image10.png)

## 5、Transformer建模

使用Transformer网络对一维振动数据进行故障分类也是很好的方案。虽然Transformer最初是为自然语言处理任务设计的，但其强大的注意力机制使得它能够灵活地捕获序列数据中的长距离依赖关系，这同样适用于包含复杂时间序列特征的振动信号。

Transformer处理一维振动数据故障分类的一些优势：

- 长距离依赖捕获：Transformer的自注意力机制可以有效捕捉振动信号中的长程模式，这对于识别不同故障类型中可能存在的非局部特征非常重要。

- 并行计算：Transformer模型的计算更加并行化，这有助于加速训练过程，特别是在处理大规模数据集时。

- 灵活的输入序列长度：Transformer不像循环神经网络那样受限于输入序列的固定长度，这对于长度变化较大的振动信号序列来说是一个优势。

- 强大的表达能力：Transformer结构通过多头注意力机制和位置编码，能够学习到序列中的复杂模式和结构，这对于故障特征的精细区分非常有用。

下面我们来看看Transformer模型的实际效果如何。我们的Transformer只包含encoder，不含decoder，因为我们的模型不是序列到序列的预测模型，不需要decoder。

```python
class TransformerVibration(torch.nn.Module):
def __init__(self, embed_dim: int, out_dim: int, num_heads: int, num_layers: int, dropout: float = 0.1):
super().__init__()
self.embedding_layer = torch.nn.Linear(1, embed_dim)
self.dropout = torch.nn.Dropout(dropout)
self.positional_encoding = PositionalEncoding(embed_dim)
encoder_layer = torch.nn.TransformerEncoderLayer(embed_dim, num_heads)
self.encoder = torch.nn.TransformerEncoder(encoder_layer, num_layers=num_layers)
self.fc_out = torch.nn.Linear(embed_dim, out_dim)
def forward(self, src: torch.Tensor):
src = self.embedding_layer(src.unsqueeze(-1))
src = self.positional_encoding(src)
output = self.encoder(src, src_key_padding_mask=None)
output = output.max(dim=1)[0].float()
output = self.dropout(output)
output = self.fc_out(output)
return output
```

我们再来看一下齿轮第一组数据。

第一组齿轮故障分类：5种状态分类

Chipped_20_0.mat

Health_20_0.mat

Miss_20_0.mat

Root_20_0.mat

Surface_20_0.mat

设置一组简单超参数：encoder层数只有1层，训练100个epoch。

```python
embed_dim = 64
out_dim = 5
num_heads = 4
num_layers = 1
num_epochs = 100
learning_rate = 0.0001
model = TransformerVibration(embed_dim, out_dim, num_heads, num_layers, dropout=0.1)
```

训练结果如下：耗时359秒，训练集准确率71.73%，测试集准确率55.79%，效果非常不理想。

```text
idx: 59/64, 100 , loss: 0.7659067511558533
idx: 60/64, 100 , loss: 1.0090198516845703
idx: 61/64, 100 , loss: 0.7825560569763184
idx: 62/64, 100 , loss: 0.8954945206642151
idx: 63/64, 100 , loss: 0.8103592395782471
Epoch 100/100, Loss: 0.7466, Accuracy: 71.73%
model train use 361.6693 seconds.
Test Accuracy: 55.79%
```

![](assets/nn_fault_diagnosis_seu_gearbox/media/image11.png)

调整超参数如下：encoder层数调整为4层，训练100个epoch。

```python
embed_dim = 64
out_dim = 5
num_heads = 4
num_layers = 4
num_epochs = 100
learning_rate = 0.0001
model = TransformerVibration(embed_dim, out_dim, num_heads, num_layers, dropout=0.1)
```

训练速度非常慢，耗时1388秒，训练集准确率92.09%，测试集准确率81.44%，过拟合现象比较明显。

```text
idx: 59/64, 100 , loss: 0.29233095049858093
idx: 60/64, 100 , loss: 0.242902010679245
idx: 61/64, 100 , loss: 0.31139469146728516
idx: 62/64, 100 , loss: 0.3344838619232178
idx: 63/64, 100 , loss: 0.19046761095523834
Epoch 100/100, Loss: 0.2948, Accuracy: 92.09%
model train use 1388.1974 seconds.
Test Accuracy: 81.44%
```

损失曲线和准确率曲线还比较稳定。

![](assets/nn_fault_diagnosis_seu_gearbox/media/image12.png)

## 6、总结

本文我们用东南大学齿轮箱数据集训练了故障诊断分类模型。对比了CNN模型与Transformer模型在故障诊断分类模型上的优劣。实验证明CNN模型更适合用于故障诊断分类模型，且2D-CNN模型的效果好的有些惊人。

我们之前用西储大学轴承数据集做了类似的实验，结果也是CNN模型占优：[<u>基于西储大数据集的神经元网络故障诊断</u>](https://zhuanlan.zhihu.com/p/691126478)。不过就此得出Transformer模型不适合用于故障诊断，还为时尚早，也许在今后我们可以找到更好的优化方案。而且Transformer模型在序列预测上有很好的效果，可能只是在分类问题上效果不佳，对寿命预测问题也许有很好的效果，我们后面再验证这个结论。
