# 频率调制原理

## 0、概述

调制：利用某种低频信号来控制或改变一高频振荡信号的某个参数的过程。调制分为调幅、调频和调相三种情况，调相和调频的现象类似，所以本文只介绍调幅和调频两种情况。

- 幅值调制：当被控制的量是高频振荡信号的幅值时，称为幅值调制或调幅（AM）。

- 频率调制：当被控制的量是高频振荡信号的频率时，称为频率调制或调频（FM）。

- 相位调制：当被控制的量是高频振荡信号的相位时，称为相位调制或调相（PM）。

## 1、调幅

幅度调制是由调制信号去控制高频载波的幅度。幅度调制又可以分为普通调幅（AM），双边带调幅（DSB-AM），单边带调幅（SSB-AM）与残留边带调幅（VSB-AM）几种不同方式。

幅度调制的数学表达式可以用下式来表达：

$$
u(t)= Am(t)cos(\omega_{c}t +\varphi_{0})
$$

其中A-载波幅值， $\omega_{c}$ -载波角频率， $\varphi_{0}$ -载波初始相位，m(t)-调制信号。

调制信号m(t)就是信号处理中真正要传送的信号，这个信号在实际应用中可能会比较复杂，但基本上都是周期信号。根据傅立叶级数展开原理，任何周期性信号，只要满足一定条件都可以分解为若干正弦函数之和，可以参考我之前的文章《振动谐波分析—谐波产生原因》。所以一个复杂信号是可以分解为若干简单信号的，因此在这里我们假设m(t)就是一个简单信号。

m(t)、载波信号和u(t)之间的振幅关系可以用下图来表示，其中红色曲线为m(t)波形图，蓝色曲线为u(t)波形图。调制过程可以形象的理解为：用调整信号的波形作为幅值，来改变载波信号的幅值。

![](assets/frequency_modulation_principles/media/image1.png)

设调制信号为：

$$
u_{\Omega}(t)=U_{\Omega}cos(\Omega t)=U_{\Omega}cos(2\pi Ft)
$$

设载波信号为：

$$
u_{c}(t)=U_{c}cos(\omega_{c}t)=U_{c}cos(2\pi f_{c}t)
$$

普通调幅（AM）

普通调幅波幅值的数学表达式为：

$$
u_{m}(t)=U_{c}+k_{a}u_{\Omega}(t)
$$

调幅信号数学表达式为：

$$
\begin{matrix}
u_{AM}(t) & =u_{m}(t)\cos(\omega_{c}t) \\
 & =U_{c}(1 +m_{a}\cos(\Omega\mathrm{t}))\cos(\omega_{c}t) \\
 & =U_{c}\cos(\omega_{c}t)+\frac{1}{2}m_{a}U_{c}\cos(\omega_{c}+ \Omega)t +\frac{1}{2}m_{a}U_{c}\cos(\omega_{c}- \Omega)t \\
 & =U_{c}\cos(2\pi f_{c}t)+\frac{1}{2}m_{a}U_{c}\cos\lbrack2\pi(f_{c}+ F)\rbrack t +\frac{1}{2}m_{a}U_{c}\cos\lbrack2\pi(f_{c}- F)\rbrack t
\end{matrix}
$$

$$
m_{a}=\frac{k_{a}U_{\Omega}}{U_{c}}
$$

从上式我们可以看到，信号中包含三个频率成分： $f_{c}，f_{c}+ F，f_{c}- F$

![](assets/frequency_modulation_principles/media/image2.png)

**matlab仿真-普通AM调幅**

```matlab
% 基本信息
fs=1000;
Ts=1/fs;
T=1;
N=T/Ts;
t=0:Ts:T-Ts;
t1=0:fs/N:fs/2-fs/N;

% y1为调制信号，y2为载波信号
y1=cos(2*pi*10*t);
y2=cos(2*pi*100*t);

% y3为普通AM调幅
y3=(1+y1).*y2;

% 画图
subplot(2,1,1);
plot(t, y3);
title('时域波形图');
f = fft(y3);
fabs = abs(f);
subplot(2,1,2);
plot(t1, fabs(1:N/2)*2/N);
title('频谱图');
```

![](assets/frequency_modulation_principles/media/image3.png)

双边带调幅（DSB-AM）

调幅信号数学表达式为：

$$
\begin{matrix}
u_{DSB}(t) & =k_{a}u_{\Omega}(t)\cos(\omega_{c}t) \\
 & =k_{a}U_{\Omega}\cos(\Omega\mathrm{t})\cos(\omega_{c}t) \\
 & =\frac{1}{2}k_{a}U_{\Omega}\cos\lbrack(\omega_{c}+ \Omega)t\rbrack+\frac{1}{2}k_{a}U_{\Omega}\cos\lbrack(\omega_{c}- \Omega)t\rbrack \\
 & =\frac{1}{2}k_{a}U_{\Omega}\cos\lbrack2\pi(f_{c}+ F)t\rbrack+\frac{1}{2}k_{a}U_{\Omega}\cos\lbrack2\pi(f_{c}- F)t\rbrack
\end{matrix}
$$

从上式我们可以看到，信号中包含两个频率成分： $f_{c}+ F，f_{c}- F$

![](assets/frequency_modulation_principles/media/image4.png)

**matlab仿真-DSB调幅**

```matlab
% 基本信息
fs=1000;
Ts=1/fs;
T=1;
N=T/Ts;
t=0:Ts:T-Ts;
t1=0:fs/N:fs/2-fs/N;

% y1为调制信号，y2为载波信号
y1=cos(2*pi*10*t);
y2=cos(2*pi*100*t);

% y3为双边带调幅
y3=y1.*y2;

% 画图
subplot(2,1,1);
plot(t, y3);
title('时域波形图');
f = fft(y3);
fabs = abs(f);
subplot(2,1,2);
plot(t1, fabs(1:N/2)*2/N);
title('频谱图');
```

![](assets/frequency_modulation_principles/media/image5.png)

## 2、调频

频率调制和相位调制合称为角度调制(简称调角)。 因为相位是频率的积分， 故频率的变化必将引起相位的变化, 反之亦然。 所以调频信号与调相信号在时域特性、频谱宽度、调制与解调的原理和实现方法等方面都有密切的联系。

设调制信号为：

$$
u_{\Omega}(t)=U_{\Omega}cos(\Omega t)=U_{\Omega}cos(2\pi Ft)
$$

设载波信号为：

$$
u_{c}(t)=U_{c}cos(\omega_{c}t)=U_{c}cos(2\pi f_{c}t)
$$

调频数学表达式为：

$$
\begin{matrix}
u_{FM}(t) & =U_{c}\cos(\omega_{c}t +m_{f}sin\Omega t) \\
 & =U_{c}Re\lbrack\sum_{n = - \infty}^{\infty}{J_{n}(m_{f})e^{j(\omega_{c}t + n\Omega t)}}\rbrack \\
 & =U_{c}\sum_{n = - \infty}^{\infty}{J_{n}(m_{f})\cos(\omega_{c}+ n\Omega)t} \\
 & =U_{c}\lbrack J_{0}(m_{f})\cos\omega_{c}t +J_{1}(m_{f})\cos(\omega_{c}+ \Omega)t -J_{1}(m_{f})\cos(\omega_{c}- \Omega)t \\
 & +J_{2}(m_{f})\cos(\omega_{c}+ 2\Omega)t -J_{2}(m_{f})\cos(\omega_{c}- 2\Omega)t \\
 & +J_{3}(m_{f})\cos(\omega_{c}+ 3\Omega)t -J_{3}(m_{f})\cos(\omega_{c}- 3\Omega)t + ...\rbrack
\end{matrix}
$$

从上式我们可以看到，信号中包含多个频率成分： $\omega_{c}，\omega_{c}+\Omega ，\omega_{c}-\Omega ，\omega_{c}+ 2\Omega ，\omega_{c}- 2\Omega$ 等

**matlab仿真**

```matlab
% 基本信息
fs=1000;
Ts=1/fs;
T=0.5;
N=T/Ts;
t=0:Ts:T-Ts;
t1=0:fs/N:fs/2-fs/N;

% y1为调频信号，mf=1
y1=cos(2*pi*100*t + 1*sin(2*pi*10*t));
% y2为调频信号，mf=2
y2=cos(2*pi*100*t + 2*sin(2*pi*10*t));
% y3为调频信号，mf=3
y3=cos(2*pi*100*t + 3*sin(2*pi*10*t));
% y4为调频信号，mf=5
y4=cos(2*pi*100*t + 5*sin(2*pi*10*t));

% 画图
subplot(3,1,1);
plot(t, y1);
title('时域波形图');

f = fft(y1);
fabs = abs(f);
subplot(3,2,3);
plot(t1, fabs(1:N/2)*2/N);
title('频谱图mf=1');

f = fft(y2);
fabs = abs(f);
subplot(3,2,4);
plot(t1, fabs(1:N/2)*2/N);
title('频谱图mf=2');

f = fft(y3);
fabs = abs(f);
subplot(3,2,5);
plot(t1, fabs(1:N/2)*2/N);
title('频谱图mf=3');

f = fft(y4);
fabs = abs(f);
subplot(3,2,6);
plot(t1, fabs(1:N/2)*2/N);
title('频谱图mf=5');
```

![](assets/frequency_modulation_principles/media/image6.png)

## 3、调频与调幅相结合

构造两个调幅+调频仿真信号：

```matlab
y = (1 + cos(2*pi*12*t)) .* cos(2*pi*100*t + 2*sin(2*pi*10*t));
```

![](assets/frequency_modulation_principles/media/image7.png)

```matlab
y = cos(2*pi*12*t) .* cos(2*pi*100*t + 3*sin(2*pi*10*t));
```

![](assets/frequency_modulation_principles/media/image8.png)

从这两组信号频谱图上我们可以看到以下两个特点：

- 载波信号的频率幅值不一定是最大值。

- 频谱图整体上具有对称性。

## 4、工业振动信号中的调制现象

下面我们来看一个工业现场真实调制现象，如下图所示，右侧区域出现了明显的调制现象。但是图形和我们上面看到的模拟调制信号差异很大，不具有对称性，频率幅值参差不齐，且看不出来中心频率是多少。为了确定调制频率和载波频率，需要将这些频率和设备频率表进行对比才能确定。

![](assets/frequency_modulation_principles/media/image9.png)

![](assets/frequency_modulation_principles/media/image10.png)

## 5、总结

本文讲解了信号处理幅值调制和频率调制的基本原理，并用matlab进行了仿真，最后对比了工业现场调制现象和理想模型之间的差异。其实我个人是希望能用模拟实验仿真出工业现场真实调制现象的，但最终还是没有模拟出来，如果将来实现了我会再发文章来说明。
