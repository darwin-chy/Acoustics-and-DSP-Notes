# 基于西储大数据集的神经元网络故障诊断

## 1、西储大数据集介绍

数据集简介

西储大数据集是由美国凯斯西储大学(CWRU)发布的轴承数据集。该数据集被广泛用于科研领域，并取得了许多卓越的成果。各大核心期刊的论文中，有很多都使用过这个数据集。

数据集是通过下图这套实验装置获取的，其原理也比较简单。很多科研院所其实都做过类似的实验（本人就亲自做过），一部分学院也公开了自己的数据集。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image1.png)

轴承试验装置的核心部件有三个：一个1.5KW（2马力）的电动机（图左侧）；一个扭矩传感器/ 译码器（图中间连接处）；一个功率测试计（图右侧）。

故障轴承位于左侧电动机驱动端，轴承型号为SKF6205。为了模拟不同位置和损失程度，实验准备了很多个轴承，每个轴承的故障位置和损失程度都不一样。将故障轴承放到电动机内部，当电动机转动时轴承的故障信号将会以振动的形式传播，这样就可以被传感器捕捉到。

传感器安装位置有三个：电动机风扇端和驱动端的轴承座上，底部黄色基座上。三个传感器都是加速度传感器，同一时间采集到的数据会存储到同一个文件中，作为三个数据通道存在。三个数据通道表示如下：

- DE - fdrive end accelerometer data 驱动端加速度数据；

- FE - fan end accelerometer data 风扇端加速度数据；

- BA - base accelerometer data 基座加速度数据；

轴承故障位置包括：内圈故障、滚动体故障、外圈故障，其中外圈故障又分为三种情况。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image2.png)

故障损伤为四种不同程度的人造故障点，单位为英寸，1英寸=25.4mm。

- 0.007英寸=7 mils =0.177 8 mm

- 0.014英寸=14 mils =0.355 6 mm

- 0.021英寸=21 mils =0.533 4 mm

- 0.028英寸=28 mils =1.016 mm

数据集包含的数据文件一共有161个，详细信息如下：

- 12kHz采样率下电机端轴承的故障数据（DE）60个

- 12kHz采样率下风扇端轴承的故障数据（FE）45个

- 48kHz采样率下电机端轴承的故障数据（DE）52个

- 正常运转的轴承数据4个

数据集分析

我们随便选择一个mat文件，解析数据文件，内容大致如下。

X278_DE_time，X278_FE_time，X278_BA_time为三个采样点的数据波形文件。这三个文件是同一时间的三个采样，因此被放到同一个mat文件中。DE、FE、BA是三个测点在同一时间范围内的数据采样。X278RPM为输入轴的转速，其他字段都没什么用。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image3.png)

下面我们用matlab来画出波形及其频谱图（python画图不能标注点，很不方便）。

```matlab
% 载入一个数据文件，分三次加载，每次一个数据
load('/work/CRWU/12k Drive End Bearing Fault Data/Inner Race/0007/IR007_0.mat');
x = X105_DE_time;
% x = X105_FE_time;
% x = X105_BA_time;

% 画波形图
N = length(x);
fs = 12000;
t = 0:1/fs:(N/fs-1/fs);
plot(t, x);
grid on
xlim([0 1]) % 横坐标时间太长，我们只保留1秒
xlabel('时间（s）')
ylabel('振动加速度(m/s^2)')
title('振动信号时域波形');

% 画频谱图
% 数据归一化
x = x - mean(x);
x = x / max(x);
f = fft(x);
fa = abs(y) * 2 / N;
t1 = ([1:N] - 1) * fs / N;
figure(2)
plot(t1(1:N/2), fa(1:N/2));
grid on
xlim([0 1000])
xlabel('频率(Hz)');
ylabel('幅值(r/min)');
title('幅度-频率曲线图-DE');
```

我们看到三个测点的频谱图几乎一样，频谱幅值大致相等，因此任选一个分析即可。造成这样的原因其实也很简单，实验装置中三个测点的位置太近了，振动信号传递到三个传感器的能量差不多。因为转速和轴承零部件的信息是已知的，所以我们其实是可以计算出轴承的故障频率的，但是我们还是不计算了，因为这个故障频率不是我们今天要讲的关键。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image4.png)

## 2、构造模型

数据集分析

西储大数据集是按故障位置和故障严重程度来划分的，因此比较适合用于分类模型。我们把这两个维度进行组合，可以得到很多种故障分类。

我们首先通过逻辑来分析一下这个数据集为什么能做分类。我们从正常、轻微故障、中等故障、重度故障中分别选择一个内圈数据做频谱分析，看一下有什么差别。

- 正常

![](assets/nn_fault_diagnosis_cwru_bearing/media/image5.png)

- 轻微故障（0.007英寸内圈故障）

![](assets/nn_fault_diagnosis_cwru_bearing/media/image6.png)

- 中等故障（0.014英寸内圈故障）

![](assets/nn_fault_diagnosis_cwru_bearing/media/image7.png)

- 重度故障（0.021英寸内圈故障）

![](assets/nn_fault_diagnosis_cwru_bearing/media/image8.png)

从这四张图中我们可以看出，波形图和频谱图是有一定差异的，且差异比较大，因此对数据做分类处理是完全可行的。

下面我们构造一下分类结果。由于数据集中的数据较多，作为演示模型，我们只取其中十种数据，作为十个故障分类。

1.  正常

2.  0.007英寸内圈故障

3.  0.007英寸滚动体故障

4.  0.007英寸外圈故障

5.  0.014英寸内圈故障

6.  0.014英寸滚动体故障

7.  0.014英寸外圈故障

8.  0.021英寸内圈故障

9.  0.021英寸滚动体故障

10. 0.021英寸外圈故障

数据载入

由于原始数据比较长（采集时间较长），且不同文件数据长度不同。因此，我们可以把原始数据进行切块，增加数据的规范性。数据长度我们选择512，选择这个值有两个原因，一个是512已经足够长能容纳多个完整的周期波形，另一个原因是间歇性采样一般都是512的整数倍（NB传感器的瞬时采样长度）。

我们先来构造一个数据读取函数，载入10个数据文件（电机端DE）。

```python
# 设置数据载入路径
os.chdir('E:\work\dataset\CRWU')

# filename and label
file_names = [
    ['Normal Baseline/normal_0.mat', 0],
    ['12k Drive End Bearing Fault Data/Inner Race/0007/IR007_0.mat', 1],
    ['12k Drive End Bearing Fault Data/Ball/0007/B007_0.mat', 2],
    ['12k Drive End Bearing Fault Data/Outer Race/Centered/0007/OR007@6_0.mat', 3],
    ['12k Drive End Bearing Fault Data/Inner Race/0014/IR014_0.mat', 4],
    ['12k Drive End Bearing Fault Data/Ball/0014/B014_0.mat', 5],
    ['12k Drive End Bearing Fault Data/Outer Race/Centered/0014/OR014@6_0.mat', 6],
    ['12k Drive End Bearing Fault Data/Inner Race/0021/IR021_0.mat', 7],
    ['12k Drive End Bearing Fault Data/Ball/0021/B021_0.mat', 8],
    ['12k Drive End Bearing Fault Data/Outer Race/Centered/0021/OR021@6_0.mat', 9]
]
```

```python
def load_data(files):
data_file = []
data_label = []
for (names, label) in files:
print(names, label)
data_dic = scio.loadmat(names)
for key in data_dic:
if 'DE' not in key:
continue
data_key = data_dic[key].transpose()[0]
# 截断尾部数据
data_key = data_key[0 : len(data_key) - len(data_key) % block_size]
# 按block_size切分数据块，每一个block表示一个输入数据
data_key = data_key.reshape(int(len(data_key) / block_size), block_size)
data_file.extend(data_key)
data_label.extend([label for i in range(0, int(len(data_key)))])
return data_file, data_label
# 数据切片长度
block_size = 512
# 定义数据
data = []
# 定义标签0-9为十种分类
label = []
data, label = load_data(file_names)
```

训练模型选择

为了验证哪一种模型对信号处理数据集的效果最好，我们用三种不同的神经元网络模型和框架对数据集进行训练。

- CNN神经元网络：比较经典的神经元网络，过去用的比较多。

- LSTM神经元网络：对有序数据具有长段时记忆功能，理论上应该很好。

- Transformer神经元网络：当下效果最好的神经元网络，我们看看适不适合信号处理数据。

## 3、用CNN神经元网络训练模型

CNN神经元网络介绍

CNN（Convolutional Neural Networks）是一种专门用于处理具有类似网格结构数据的神经网络。CNN由多个卷积层和池化层组成，卷积层能够自动提取输入数据中的局部特征，而池化层则能够降低数据的维度，减少参数数量和计算复杂度。

CNN在处理一维振动信号时，通常被称为一维卷积神经网络（1D CNN）。1D CNN可以有效地提取一维信号中的特征，如音频、文本和生物序列等。与传统的时序分析方法相比，它可以通过学习更高级别的特征来更好地表示输入信号。这种网络结构在深度学习中集成了软阈值化，可以自动设置阈值，适合强噪声数据的特征学习。

CNN的基本结构包括输入层、卷积层、池化层、全连接层和输出层。

- 输入层：输入层用于接收输入数据，通常是二维的图像或一维的序列数据。

- 卷积层：卷积层是 CNN 的核心部分，它由一系列的卷积核对输入数据进行卷积操作。每个卷积核在输入数据上滑动，并与相应位置的像素进行元素级乘法和求和，得到一个输出特征图。

- 池化层：池化层用于对卷积层的输出进行下采样，减少特征图的大小，同时保留重要的信息。常见的池化操作包括最大池化和平均池化。

- 全连接层：全连接层通常位于 CNN 的最后部分，它将前面的卷积层和池化层的输出转换为一维向量，并通过全连接神经网络进行分类或回归任务。全连接层有时候会直接作为输出层，且可以有多个全连接层并存。

- 输出层：输出层根据具体任务的需求，产生相应的输出结果，如分类标签或预测值。输出层是一个概念，它不一定独立存在，有时候全连接层就是输出层，也可以出现多个输出层。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image9.png)

更多CNN神经元网络内容参考我之前发的博客：[<u>神经元网络概述</u>](https://zhuanlan.zhihu.com/p/684100370)

模型训练

**数据预处理**

```python
# 数据预处理：归一化
data = np.array(data)
data_mean = np.mean(data)
data_max = np.max(data)
data -= data_mean
data /= data_max

# 对label进行One-Hot编码
one_hot_label = np.eye(10)[label]
one_hot_label = np.array(one_hot_label)

# 训练集维度修改成CNN网络的3维结构
data_cnn = data.reshape(-1, block_size, 1)

# 划分数据集为训练集和测试集
data_train, data_test, label_train, label_test = train_test_split(data_cnn, one_hot_label, test_size=0.2, random_state=42)
```

接下来我们构造1D CNN网络来对故障进行分类，用tensorflow框架来训练模型。我们的模型构造了3个卷积层和池化层，1个展平层，1个全联接层，1个输出层。

```python
# 构造CNN神经网络模型，3个卷积池层和池化层，1个展平层，1个全联接层，1个输出层
def CreateModel():
model = models.Sequential([
# 第一个卷积层
layers.Conv1D(filters=32, kernel_size=3, strides=1, padding='same', activation='relu'),
# 第一个池化层
layers.MaxPool1D(pool_size=2),
layers.Conv1D(filters=64, kernel_size=3, strides=1, padding='same', activation='relu'),
layers.MaxPool1D(pool_size=2),
layers.Conv1D(filters=128, kernel_size=3, strides=1, padding='same', activation='relu'),
layers.MaxPool1D(pool_size=2),
# 展平层
layers.Flatten(),
# 全连接层
layers.Dense(128, activation='relu'),
# 输出层（10个类别）
layers.Dense(10, activation='softmax')
])
model.compile(optimizer='adam', loss='categorical_crossentropy', metrics=['accuracy'])
return model
# 训练模型，迭代100次
model = CreateModel()
history = model.fit(data_train, label_train, verbose=1, epochs=100)
```

输出结果：迭代100次，模型训练的效果还是不错的，训练集的准确率已经到1了，测试集上的准确率也很不错，经多次实验，准确率在91%-96%之间波动。测试集准确率总是比预测集差一些，但CNN网络的差距还不算太大。

```text
Epoch 96/100
66/66 [==============================] - 1s 15ms/step - loss: 5.8522e-05 - accuracy: 1.0000
Epoch 97/100
66/66 [==============================] - 1s 14ms/step - loss: 5.2625e-05 - accuracy: 1.0000
Epoch 98/100
66/66 [==============================] - 1s 15ms/step - loss: 5.1041e-05 - accuracy: 1.0000
Epoch 99/100
66/66 [==============================] - 1s 16ms/step - loss: 4.9396e-05 - accuracy: 1.0000
Epoch 100/100
66/66 [==============================] - 1s 15ms/step - loss: 4.6401e-05 - accuracy: 1.0000
17/17 [==============================] - 0s 3ms/step - loss: 0.3422 - accuracy: 0.9541
test loss: 0.342233806848526 test accuracy: 0.9541109204292297
```

训练过程除了中间有些波动，整体还算是平稳。左图为损失曲线，中图为准确率，右图为梯度范数曲线。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image10.png)

下图为测试集的混淆矩阵，绝大多数的预测还是准的，准确率在95%左右。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image11.png)

总结

CNN模型处理西储大轴承数据集的效果还是不错的，我们迭代了100次，训练集和测试集的准确率就超过了95%。从原理上来讲，CNN能够通过卷积层自动提取数据的局部特征，并通过池化层进行特征选择和降维。这种层次化的特征提取方式使得CNN能够捕捉到振动信号中的复杂模式，从而实现对轴承故障的准确识别。

## 4、用LSTM神经元网络训练模型

LSTM神经元网络介绍

LSTM神经元网络，即长短期记忆网络（Long Short-Term Memory Networks），是一种特殊的循环神经网络（RNN）。RNN在处理长序列时会遇到梯度消失和梯度爆炸问题，这些问题限制了RNN捕捉长距离依赖关系的能力。LSTM网络能够避免RNN网络的缺陷，主要是因为它通过引入门控机制和细胞状态的设计，从而解决了原始RNN的长期依赖性问题。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image12.png)

**LSTM中的关键部分**

- 细胞状态（Cell State）：这是LSTM的核心，类似于传送带，直接在整个链上运行。细胞状态贯穿了整个“循环网络”，将历史的信息顺畅地向后传递。由于信息在细胞状态中流动时使用的是“+”而不是“×”，这使得链式求导时避免了连乘的出现，从而解决了梯度爆炸和梯度消失的问题。

- 门控机制：LSTM通过引入三种门（遗忘门、输入门和输出门）来控制信息的流动。这些门使用sigmoid函数和逐点相乘的操作来实现选择性地让信息通过。

  - 遗忘门：决定是否忘记细胞状态中的某些信息。

  - 输入门：决定是否将新的信息添加到细胞状态中。

  - 输出门：控制细胞状态中的信息如何输出到LSTM的当前输出。

- 隐藏状态（Hidden State）：LSTM还有一个隐藏状态，通常被称为短期记忆。它在每个时间步都会被更新，并用于计算输出和下一个时间步的细胞状态。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image13.png)

更多LSTM神经元网络内容参考我之前发的博客：[<u>神经元网络概述</u>](https://zhuanlan.zhihu.com/p/684100370)

模型训练

**数据预处理**

```python
# 将数据转化为tensor
data = torch.tensor(data).type(torch.float32)
label = torch.tensor(label)

# 数据预处理：归一化
data_mean = torch.mean(data)
data_max = torch.max(data)
data -= data_mean
data /= data_max

# 划分数据集为训练集和测试集
data_train, data_test, label_train, label_test = train_test_split(data, label, test_size=0.2, random_state=42, shuffle=True)
data_train = data_train.reshape(data_train.shape[0], 1, data_train.shape[1])
data_test = data_test.reshape(data_test.shape[0], 1, data_test.shape[1])
```

下面我们用pytorch框架来训练模型。我们分别构造一个简单网络结构和一个复杂网络结构对模型进行训练，看一下效果对比。

简单LSTM网络

```python
class SimpleLSTM(nn.Module):
def __init__(self, input_dim, hidden_dim, output_size):
super().__init__()
self.lstm = nn.LSTM(input_dim, hidden_dim,batch_first=True)
self.fc = nn.Linear(hidden_dim, output_size)
def forward(self, x):
out, _ = self.lstm(x)
# 我们只有一个时间步，取最后一个时间步
out = self.fc(out[:, -1, :])
return out
```

复杂LSTM网络

```python
class ComplexLSTM(nn.Module):
def __init__(self, input_size, hidden_size, num_layers, num_classes, dropout):
super().__init__()
self.hidden_size = hidden_size
self.num_layers = num_layers
# LSTM层
self.lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=True, dropout=dropout)
# 全连接层
self.fc = nn.Linear(hidden_size, num_classes)
# Dropout层
self.dropout = nn.Dropout(dropout)
def forward(self, x):
# 初始化隐藏状态和细胞状态
h0 = torch.zeros(self.num_layers, x.size(0), self.hidden_size).to(x.device) # hidden state
c0 = torch.zeros(self.num_layers, x.size(0), self.hidden_size).to(x.device) # cell state
# LSTM前向传播
out, _ = self.lstm(x, (h0, c0))
out = out[:, -1, :]
# 应用dropout
out = self.dropout(out)
# 全连接层
out = self.fc(out)
return out
```

**训练模型**

```python
# 超参数设置
input_dim = block_size # 输入特征维度
hidden_dim = 64 # LSTM层的隐藏状态维度
num_classes = 10 # 10个类别
num_layers = 1 # 1层lstm网络效果最好
dropout = 0.1 # 防过拟合，丢弃比例10%
batch_size = 32 # 批处理大小
# 构建模型，简单模型和复杂模型
model = SimpleLSTM(input_dim, hidden_dim,num_classes)
#model = ComplexLSTM(input_dim, hidden_dim, num_layers,num_classes,dropout)
# 创建PyTorch数据加载器
train_dataset = TensorDataset(data_train, label_train)
train_loader = DataLoader(train_dataset, batch_size=batch_size, shuffle=True)
# 定义损失函数和优化器
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.01
# 训练模型
num_epochs = 100
train_losses = []
train_accuracies = []
for epoch in range(num_epochs):
running_loss = 0.0
correct = 0
total = 0
for inputs, labels in train_loader:
# 前向传播
outputs = model(inputs)
loss = criterion(outputs, labels)
# 反向传播和优化
optimizer.zero_grad()
loss.backward()
optimizer.step()
# 统计损失
running_loss += loss.item()
# 计算准确率
_, predicted = torch.max(outputs, 1)
total += labels.size(0)
correct += (predicted == labels).sum().item()
# 打印统计信息
train_loss = running_loss / len(train_loader)
train_acc = 100 * correct / total
train_losses.append(train_loss)
train_accuracies.append(train_acc)
if (epoch + 1) % 10 == 0:
print(f'Epoch {epoch + 1}/{num_epochs}, Loss: {train_loss:.4f}, Accuracy: {train_acc:.2f}%')
```

简单模型输出结果：可以看出训练集的效果非常好，测试集效果较差，应该是过拟合了！

```text
Epoch 10/100, Loss: 0.0491, Accuracy: 99.52%
Epoch 20/100, Loss: 0.0008, Accuracy: 100.00%
Epoch 30/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 40/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 50/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 60/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 70/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 80/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 90/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 100/100, Loss: 0.0000, Accuracy: 100.00%
Train Accuracy of the model on the 523 train samples: 80.69%
```

![](assets/nn_fault_diagnosis_cwru_bearing/media/image14.png)

复杂模型输出结果：训练集效果也很好，测试集效果一般，也存在一定过拟合问题。

```text
Epoch 10/100, Loss: 0.1123, Accuracy: 98.14%
Epoch 20/100, Loss: 0.0124, Accuracy: 99.81%
Epoch 30/100, Loss: 0.0082, Accuracy: 99.86%
Epoch 40/100, Loss: 0.0039, Accuracy: 99.95%
Epoch 50/100, Loss: 0.0014, Accuracy: 99.95%
Epoch 60/100, Loss: 0.0009, Accuracy: 100.00%
Epoch 70/100, Loss: 0.0009, Accuracy: 100.00%
Epoch 80/100, Loss: 0.0008, Accuracy: 100.00%
Epoch 90/100, Loss: 0.0006, Accuracy: 100.00%
Epoch 100/100, Loss: 0.0003, Accuracy: 100.00%
Train Accuracy of the model on the 523 train samples: 81.64%
```

![](assets/nn_fault_diagnosis_cwru_bearing/media/image15.png)

为了解决过拟合问题，我做了以下尝试：

- 调整了模型层数：增加了Lstm层，增加了Dropout层，均无效。

- 更换优化算法：试过了SGD、RMSProp、Adagrad，均无效。

- 调整了学习率：lr=0.01，lr=0.001，lr=0.002，均无效。

- 变更了批次大小：batch_size=8、16、32、64，均无效。

- 增加了随机噪声：无效。

- 增加了正则化参数：weight_decay=0.001，无效。

- 增加了数据量：数据量增加三倍，**有效**。

- 变更了数据长度：block_size=256、512、1024，**有效**。

优化1：当我们把数据量增加三倍时，测试集的准确率有了一定提升。数据集的大小对过拟合影响还是很大的，真实场景下数据集会更大，准确率肯定会更高。

```text
Epoch 10/100, Loss: 0.0176, Accuracy: 99.84%
Epoch 20/100, Loss: 0.0038, Accuracy: 99.92%
Epoch 30/100, Loss: 0.0005, Accuracy: 99.99%
Epoch 40/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 50/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 60/100, Loss: 0.0029, Accuracy: 99.92%
Epoch 70/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 80/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 90/100, Loss: 0.0000, Accuracy: 100.00%
Epoch 100/100, Loss: 0.0003, Accuracy: 99.99%
Train Accuracy of the model on the 2564 train samples: 84.48%
```

![](assets/nn_fault_diagnosis_cwru_bearing/media/image16.png)

优化2：当block_size=256时，测试集的准确率又提升了一大截，这似乎和长短期记忆有关系，短一些效果更好，这个问题以后再分析。

```text
Epoch 10/100, Loss: 0.0927, Accuracy: 97.03%
Epoch 20/100, Loss: 0.0142, Accuracy: 99.73%
Epoch 30/100, Loss: 0.0046, Accuracy: 99.91%
Epoch 40/100, Loss: 0.0027, Accuracy: 99.94%
Epoch 50/100, Loss: 0.0017, Accuracy: 99.95%
Epoch 60/100, Loss: 0.0014, Accuracy: 99.95%
Epoch 70/100, Loss: 0.0009, Accuracy: 99.99%
Epoch 80/100, Loss: 0.0007, Accuracy: 99.98%
Epoch 90/100, Loss: 0.0013, Accuracy: 99.96%
Epoch 100/100, Loss: 0.0007, Accuracy: 99.98%
Train Accuracy of the model on the 5132 train samples: 89.79%
```

![](assets/nn_fault_diagnosis_cwru_bearing/media/image17.png)

总结

LSTM模型比CNN模型更复杂，具有更多的参数，因此也更容易过拟合（曲线比直线参数多，拟合度更高）。LSTM模型拥有长短期记忆功能，但是这种能力似乎更适合做预测，当用于分类时效果值得再探讨，在本例中分类效果不如CNN模型。

## 5、用Transformer神经元网络训练模型

Transformer神经元网络介绍

Transformer模型是一种基于注意力机制（Attention Mechanism）的深度学习模型，它主要用于处理自然语言处理（NLP）中的序列数据。Transformer是Google的团队在2017年提出的一种NLP经典模型，模型使用了Self-Attention机制，使得模型可以并行化训练，而且能够拥有全局信息。

注意力机制能够直接对输入序列的不同位置进行关注和处理。这使得模型能够更好地处理长距离依赖关系，捕捉句子中不同词语之间的关联，从而提升对语义的理解。因此Transformer模型处理NLP问题具有一定的优势。

Transformer模型的核心组成部分包括编码器（Encoder）和解码器（Decoder），它们都是由多层的自注意力（Self-Attention）和前馈神经网络（Feed-Forward Neural Network）组成的。编码器负责将输入序列转换为一个高维的表示向量，而解码器则基于这个表示向量来生成输出序列。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image18.png)

上图中包含6个Encoder和6个Decoder，Encoder和Decoder的数量根据模型的复杂度来定。理论上数量越多，模型的表达能力就越强。

更多Transformer神经元网络内容参考我之前发的博客：[<u>神经元网络概述</u>](https://zhuanlan.zhihu.com/p/684100370)

训练模型

**数据预处理**

```python
# 将数据转化为tensor
data = torch.tensor(data, dtype=torch.float32)
label = torch.tensor(label, dtype=torch.long)

# 数据预处理：归一化
data_mean = torch.mean(data)
data_max = torch.max(data)
data -= data_mean
data /= data_max

# 划分数据集为训练集和测试集
data_train, data_test, label_train, label_test = train_test_split(data, label, test_size=0.5, random_state=42, shuffle=True)
data_train = data_train.reshape(data_train.shape[0], 1, data_train.shape[1])
data_test = data_test.reshape(data_test.shape[0], 1, data_test.shape[1])
```

**网络模型**

我们的Transformer模型只包含encoder，不包含decoder，因为我们只做简单的分类模型，而不是序列到序列的复杂模型。

```python
class TransformerModel(nn.Module):
def __init__(self, d_model, nhead, num_layers, output_dim, dropout=0.1):
super(TransformerModel, self).__init__()
# Transformer编码器层
encoder_layer = nn.TransformerEncoderLayer(
d_model=d_model,
nhead=nhead,
dim_feedforward=d_model * 4,
dropout=dropout,
activation='relu'
)
self.encoder = nn.TransformerEncoder(encoder_layer, num_layers=num_layers)
# 分类器层
self.classifier = nn.Linear(d_model, output_dim)
# 归一化层（可选）
self.norm = nn.LayerNorm(d_model)
# Dropout层
self.dropout = nn.Dropout(dropout)
def forward(self, src, src_mask=None):
# Transformer编码器处理输入序列
output = self.encoder(src, src_key_padding_mask=src_mask)
# 取编码器输出的最后一个时间步
output = output[:, -1, :]
# 应用层归一化
output = self.norm(output)
# 应用dropout
output = self.dropout(output)
# 分类器层
output = self.classifier(output)
return output
```

**训练模型**

```python
# 超参数设置
d_model = block_size # Transformer模型的输入维度
nhead = 8 # 多头注意力机制的头数
num_layers = 1 # Transformer编码器的层数，1层效果最好
output_dim = 10 # 输出类别的数量
dropout = 0.1
num_epochs = 100
learning_rate = 0.001
# 实例化模型
model = TransformerModel(d_model, nhead, num_layers, output_dim, dropout)
# 损失函数和优化器
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=learning_rate)
# 训练模型
train_losses = []
train_accuracies = []
for epoch in range(num_epochs):
model.train()
running_loss = 0.0
correct = 0
total = 0
for batch in train_loader:
input_ids = batch[0]
labels = batch[1]
# 前向传播
outputs = model(input_ids, src_mask=None)
loss = criterion(outputs, labels)
# 反向传播和优化
optimizer.zero_grad()
loss.backward()
optimizer.step()
# 统计损失
running_loss += loss.item()
# 计算准确率
_, predicted = torch.max(outputs, 1)
total += labels.size(0)
correct += (predicted == labels).sum().item()
# 打印统计信息
train_loss = running_loss / len(train_loader)
train_acc = 100 * correct / total
train_losses.append(train_loss)
train_accuracies.append(train_acc)
if (epoch + 1) % 10 == 0:
print(f'Epoch {epoch + 1}/{num_epochs}, Loss: {train_loss:.4f}, Accuracy: {train_acc:.2f}%')
```

模型输出：Transformer模型的效果还是不错的，中间有些波动，测试集的效果不算太差，但也不如cnn网络效果好。

```text
Epoch 10/100, Loss: 0.2285, Accuracy: 92.11%
Epoch 20/100, Loss: 0.0414, Accuracy: 98.53%
Epoch 30/100, Loss: 0.0804, Accuracy: 97.21%
Epoch 40/100, Loss: 0.1867, Accuracy: 93.67%
Epoch 50/100, Loss: 0.5970, Accuracy: 81.58%
Epoch 60/100, Loss: 0.0628, Accuracy: 97.97%
Epoch 70/100, Loss: 0.1608, Accuracy: 94.57%
Epoch 80/100, Loss: 0.0279, Accuracy: 99.00%
Epoch 90/100, Loss: 0.0610, Accuracy: 97.91%
Epoch 100/100, Loss: 0.0773, Accuracy: 97.43%
Test Accuracy: 87.71%
```

![](assets/nn_fault_diagnosis_cwru_bearing/media/image19.png)

从混淆矩阵可以看出，绝大部分预测还是准的，但bad case也不少。

![](assets/nn_fault_diagnosis_cwru_bearing/media/image20.png)

总结

Transformer模型比LSTM模型更复杂，具有更多的参数，因此也更容易过拟合（容易过拟合不代表一定过拟合）。Transformer模型做分类不一定具有优势，本例中效果不如CNN，Transformer更适合去做一些复杂的序列到序列预测模型。

## 6、总结

本文用三种常用神经元网络对西储大轴承数据集进行了训练。在本文中，最简单的CNN网络反而取得了最佳效果。对于一些比较简单的分类任务，模型复杂度太高反而会适得其反。西储大数据集是一个理想数据集，可用于实验室场景的学习与研究，工厂中真实数据会复杂的多，同样做10分类模型就不一定行了，我们以后会继续分析真实工厂的数据。

本文模型输入数据为原始波形数据，没有做特征工程，后续作者会尝试将输入数据改成时域特征如：均值、标准差、最大值、最小值等统计量以及频域的频谱特征，判断什么样的数据更适合作为模型的输入数据。
