# 基于西安交通大学轴承数据集的神经元网络故障诊断

## 1、概述

现如今，我们已经见过许多故障诊断数据集。这些数据集基本都是围绕滚动轴承和齿轮构建的，且基本都是分类数据集。

今天我们介绍一个比较有特色的数据集：西安交通大学轴承数据集。为什么说这个数据集很特殊呢？因为这个数据集，不但适合构造分类模型，还适合构造回归模型。

对于设备故障诊断来说，分类模型和回归模型都是非常重要的。分类模型主要用来判断设备是否出现了故障；回归模型主要用来做设备寿命预测，预测设备还能使用多长时间。对于任何一家工厂，只要能把这两个问题做好，可以说安全生产就有了保障。

## 2、数据集介绍

西安交通大学轴承公共数据集来自于雷亚国教授团队所做的滚动轴承加速寿命试验。该试验的测试对象为滚动轴承，历时两年完成。本次实验所用的轴承加速退化测试平台由联合实验室设计，昇阳科技制造。该平台可以开展各类滚动轴承或滑动轴承的加速退化实验，获取轴承的全寿命周期监测数据。

这个数据集共包含3种工况下15个滚动轴承的全寿命周期振动信号，具有采样频率高、数据量大、失效类型丰富、记录信息详细等特点。

这个数据集非常特殊，也非常珍贵。因为普通数据集构造时间不会这么长，且仅适合做分类模型。而这个数据集构造时间长，记录了不同故障轴承的完整生命周期，不仅适合构造分类模型，也适合构造回归模型，是研究故障诊断与剩余寿命预测的绝佳数据集。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image1.png)

**轴承参数**

试验轴承为LDK UER204滚动轴承，其参数如表所示。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image2.png)

**工况参数**

实验台包括三种工况，参数如下表所示。三种工况对应三个数据文件夹。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image3.png)

**数据采集**

实验台安装了两个PCB 352C33 单向加速度传感器，通过磁座固定于测试轴承的水平和垂直方向上。试验中使用 DT9837 便携式动态信号采集器采集振动信号。采样频率为 25.6 kHz，采样间隔为 1 min，每次采样时长为 1.28 s。

采样数据文件格式为csv，其中包括两列数据，第一列为水平方向的振动信号，第二列为竖直方向的振动信号。文件以数值方式命名，1.csv，2.csv，…， n.csv，按时间顺序排列。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image4.png)

**故障分类**

三种工况中，每种工况按不同故障类型，测试了五个轴承，其分类如下表所示。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image5.png)

**轴承故障图**

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image6.png)

## 3、1D-CNN建模-分类模型

### 3.1、1D-CNN模型介绍

对于一维振动数据进行故障分类，使用卷积神经网络（CNN）是非常合适的。CNN擅长于从时间序列数据中提取局部特征和模式。在分析振动数据的时候，CNN能够捕捉到与不同故障类型相关的特定频率特征和时间结构，这对于区分正常工作状态与各种故障状态至关重要。

CNN处理振动数据的优势：

- 局部相关性捕获：振动信号中相邻的数据点往往具有高度的相关性，CNN的局部连接特性能够有效提取这些局部特征。

- 权值共享：卷积核在整个输入序列上滑动时，其权重保持不变，这不仅减少了参数数量，也使模型能够更好地泛化到未见过的数据。

- 多层结构：通过堆叠多个卷积层和池化层，CNN可以学习到更复杂的特征组合，有助于提高分类的准确性。

- 适应多种故障类型：无论是二分类（如正常/异常）还是多分类问题（如区分多种特定故障），CNN都可以通过调整输出层的设计来适应。

### 3.2、分类建模

该数据集首先适合做分类数据集。我们选择第二种工况的5种故障构建分类模型，如下表所示。虽然失效位置有3个属于外圈，但是因为轴承不是同一个，所以即使都是外圈，故障特征也会有所差别，做分类模型无碍。我们也可以在上层将三种外圈故障合并成一个，统一为外圈故障也是可以的。

|              |              |              |          |
|:------------:|:------------:|:------------:|:--------:|
| **故障名称** | **实际寿命** | **失效位置** | **标签** |
|  Bearing2_1  |  8 h 11 min  |     内圈     |    0     |
|  Bearing2_2  |  2 h 41 min  |     外圈     |    1     |
|  Bearing2_3  |  8 h 53 min  |    保持架    |    2     |
|  Bearing2_4  |    42 min    |     外圈     |    3     |
|  Bearing2_5  |  5 h 39 min  |     外圈     |    4     |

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

数据选用第一列：水平方向数据。

超参数如下：我们训练100个epoch。

```python
input_dim = 512
out_dim = 5
num_epochs = 100
learning_rate = 0.0003
model = CNN1D(input_dim, out_dim, num_layers=3, num_channels=[32, 64, 128],
              kernel_size=7, stride=2, padding=2, dropout_p=0.1)
```

gpu训练速度很快，大约212秒，训练集准确率达到了99.99%，测试集准确率达到了99.66%。

```text
idx: 622/627, 100 , loss: 0.08607875555753708
idx: 623/627, 100 , loss: 5.599098949460313e-05
idx: 624/627, 100 , loss: 0.00040200588409788907
idx: 625/627, 100 , loss: 0.002514404244720936
idx: 626/627, 100 , loss: 0.0002707273233681917
Epoch 100/100, Loss: 0.0004, Accuracy: 99.99%
model train use 212.8223 seconds.
Test Accuracy: 99.66%
```

看损失曲线和准确率曲线，整体非常平稳。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image7.png)

看测试集的混淆矩阵，大多数是准确的，准确率99.66%。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image8.png)

我们再来看一下第二列：垂直方向数据。

训练效果更好，训练集准确率100%，测试集准确率99.98%，结果好的有些不可思议！这说明数据集构造的太好了！

```text
idx: 309/314, 100 , loss: 8.238886039180215e-06
idx: 310/314, 100 , loss: 6.647886948485393e-06
idx: 311/314, 100 , loss: 2.084199877572246e-06
idx: 312/314, 100 , loss: 3.5200995625928044e-05
idx: 313/314, 100 , loss: 2.5319291125924792e-06
Epoch 100/100, Loss: 0.0000, Accuracy: 100.00%
model train use 110.6129 seconds.
Test Accuracy: 99.98%
```

## 4、LSTM建模-时间序列预测模型

### 4.1、LSTM模型介绍

LSTM 是一种特殊的循环神经网络（RNN），旨在解决传统 RNN 在处理长序列时遇到的梯度消失或梯度爆炸问题。LSTM 通过其内部的“门”结构（如输入门、遗忘门和输出门）来记住长期依赖关系，并有效地忽略不相关的信息。这种特性使得 LSTM 在处理时间序列数据时具有天然的优势，因为它可以捕捉数据中的长期和短期模式。

LSTM网络在时间序列预测中的主要优势包括：

- 捕捉长期依赖关系：传统的RNN在处理长序列时容易遇到梯度消失或梯度爆炸的问题，这限制了它们捕捉长期依赖关系的能力。而LSTM通过其内部的“门”结构（输入门、遗忘门和输出门）以及记忆单元，能够记住并有效地利用过去的重要信息，从而捕捉到时间序列数据中的长期依赖关系。

- 处理变长的输入序列：时间序列数据的一个特点是其长度通常是可变的。LSTM网络能够处理任意长度的输入序列，而不需要像传统神经网络那样需要固定大小的输入。这使得LSTM能够灵活地适应不同长度的时间序列数据。

- 减轻过拟合问题：LSTM网络中的多个参数和门结构使得它能够学习复杂的模式，同时也具有一定的正则化效果，从而减轻了过拟合问题。这意味着LSTM网络可以在较小的数据集上训练，而不需要大量的数据来避免过拟合。

- 适应非线性关系：时间序列数据中的变量之间通常存在非线性关系。LSTM网络作为一种深度学习模型，具有强大的非线性映射能力，能够处理这种复杂的非线性关系。

LSTM模型在金融领域，可以用于预测股票价格或货币汇率；在气象领域，它可以用于预测未来的天气模式；在交通领域，它可以用于预测交通流量或拥堵情况等。

### 4.2、时间序列建模

数据集选择Bearing3_1文件夹下的文件。随便选择一个文件，画出其波形图、频谱图。可以看出图形符合振动波形特征。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image9.png)

对每一个文件计算其有效值（rms），连接成趋势图。我们看到趋势从某一点开始出现了陡增，这应该是轴承在那个时刻出现了故障，且一旦出现故障，轴承很快就会报废。

根据有效值曲线图，我们可以得出结论，该数据集适合做时间序列预测模型，适合做寿命预测分析。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image10.png)

本文不研究寿命预测的具体方法，但为了做演示，给出一个简单的示例模型。

我们的寿命预测模型如下：假设当振动RMS值达到10时表示轴承应立即更换，否则会导致严重后果。在本例中RMS到12的时候轴承就报废了，但是作为寿命预测我们不应该让轴承报废，而应当提前更换，因此我们将RMS=10设置为极限值。

基于以上假设，我们的模型只要能够拟合RMS曲线，预测出RMS=10时的时间点，就可以给出寿命预测的诊断报告，通知工厂即使更换设备。

对原始序列、一阶差分序列、二阶差分序列，用ADF检测序列平稳性。可以看出，原始序列、一阶差分序列、二阶差分序列都是不平稳的，说明序列的平稳性非常差，序列预测存在很大的不确定性。

```text
Data RMS: ADF Statistic: 2.916862
p-value: 1.000000
Critical Values:
  1%: -3.433
  5%: -2.863
  10%: -2.567

Diff-1 RMS: ADF Statistic: 13.355461
p-value: 1.000000
Critical Values:
  1%: -3.433
  5%: -2.863
  10%: -2.567

Diff-2 RMS: ADF Statistic: 3.058899
p-value: 1.000000
Critical Values:
  1%: -3.433
  5%: -2.863
  10%: -2.567
```

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image11.png)

模型训练数据使用一阶差分后的序列数据（比原始序列效果好）。

我们的LSTM模型定义如下：

```python
class SimpleLSTM(nn.Module):
def __init__(self, input_size: int, hidden_size: int, output_size: int, num_layers: int = 1, dropout: int = 0.2):
super().__init__()
self.lstm = nn.LSTM(input_size, hidden_size, num_layers=num_layers, batch_first=True, dropout=dropout)
self.dropout = nn.Dropout(dropout)
self.fc = nn.Linear(hidden_size, output_size)
def forward(self, x):
lstm_out, _ = self.lstm(x)
last_time_step = lstm_out[:, -1, :]
dropout_output = self.dropout(last_time_step)
output = self.fc(dropout_output)
return output
```

超参数如下：用滑动窗口法预测序列走势。

```python
# 滑动窗口参数
window_size = 127
target_size = 1
stride = 1

# 参数设置
input_dim = window_size
hidden_dim = 512
out_dim = target_size
num_layers = 1
dropout = 0.2
num_epochs = 100
learning_rate = 0.0001

# 实例化模型
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = SimpleLSTM(input_dim, hidden_dim, out_dim, num_layers, dropout)
model = model.to(device)

# 定义损失函数和优化器
criterion = nn.L1Loss()
optimizer = optim.Adam(model.parameters(), lr=learning_rate)
```

预测后续5个点的走势，效果较为理想。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image12.png)

局部放大看，预测效果还不错。最后5个点的走势太陡峭了，且前两个点取值比训练数据还小，模型很难预测到这种行为。因此，总体来说LSTM的预测效果已经很不错了。

![](assets/nn_fault_diagnosis_xjtu_bearing/media/image13.png)

预测得到第5个点幅值已经达到10，对于之前提到的寿命预测假设，此时应该立即发出报警，提醒工厂进行设备检修。

LSTM模型训练效果较其他模型都好，效果对比参考：[<u>时间序列预测概述</u>](https://zhuanlan.zhihu.com/p/703074884)

## 5、总结

本文我们介绍了一个非常好的数据集，该数据集最接近于真实应用场景。本文介绍的方法对工厂的日常故障诊断和寿命预测有一定的参考价值。今后，我们会介绍更多实用的方法用于工业企业的日常故障诊断。
