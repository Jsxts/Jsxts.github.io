---
title: 'RLHF笔记'
date: 2026-11-22T20:08:25+08:00
draft: false
math: true
author: "Jsxts"
description: ""
summary: ""
tags: []
categories: []
showToc: true
TocOpen: false
hidemeta: false
comments: false
---

为了 Data Science 的大作业来学习 RLHF，记录学习中的一些知识点以及学习过程。

# 学习过程

## 11.22

开工！

RLHF 好像是从 SFT 来的，SFT 又是在预训练之后的步骤，预训练的 Base Model 又是基于 Transformer 架构的······

于是先从 Transformer 开始学起。前路漫长啊····· 希望 pre 晚一点。

## 一些概念

### softmax

一个函数，可以将一个向量映射到一个概率分布上。

$$
softmax(z)_i=\dfrac{e^{z_i}}{\sum_{j=1}^n e^{z_j}}
$$

容易看出：映射之后向量的所有分量的总和是 $1$，并且每个分量都介于 $(0,1]$ 之间。

### 泛化能力

指的是一个模型经过训练数据训练之后在测试数据中的表现。过拟合的参数会导致训练表现很好，但是泛化能力很弱。

### NLP

即 Nature Language Processing，自然语言处理。

## Transformer

重要的基础！

### 激活函数

从线性到非线性的重要函数！一般有 ReLU、sigmoid 等等。

### 损失函数

衡量当前预测结果与观测结果的差距（即拟合得有多好）

其中一种为均方误差（MSE）：$\frac{1}{N}\sum_{i=1}^N(y_i-\hat{y_i})^2$。

损失函数的参数就是神经网络中的参数，即 $w,b$，记作 $L(w,b)$。我们的目标即为最小化损失函数的值。

最小化的过程：一开始的参数值是随机的，我们计算完损失函数之后，对每一个变量求偏导，偏导数再乘上一个学习率

### 正则化

怎样防止过拟合？过拟合的时候通常参数会变得很大，于是我们在损失函数中增加一项 $\sum |w_i|$ 或 $\sum w_i^2$ 就可以做到防止训练过程中参数失控。这个新增的项叫做惩罚项，这个添加惩罚项或权重来抑制参数野蛮生长的方法叫做正则化。前面两个惩罚项分别叫做 L1,L2 正则化。

当然，类似于学习率，我们也在惩罚项之前加一个参数 $\lambda$，这类用来控制参数的参数叫做超参数。

### Dropout

是一种正则化的方法，核心思路是在每次训练的前向传播的过程中给某些层的输出以伯努利掩码的方式给每个输出乘上一个权值使得某些 w 参数在这轮训练里失去贡献（注意到正则化只需要关注 w 而不用关注 b），进而避免整体表现过于依赖某些特定参数从而导致过拟合。

### CNN

卷积神经网络，相比于普通的神经网络加入了卷积层和池化层，好处有两点：

- 大幅降低参数的数量，之前的全连接层每两个点之间就有一条边，参数众多。现在参数只有若干个卷积核中的参数，数量大大降低。

- 卷积核通过相邻像素的运算，能够以某种方式利用到图片的像素位置上相邻的信息。

卷积核：一个 $K\times K$ 矩阵，参数需经过训练得出。通常一层卷积层会有多个卷积核来提取出图片的多种特征。

CNN 的优点：处理静态信息，但是无法处理文字、音视频等信息。

原因：

- CNN 的局部感受野默认了相邻像素的相关性，这与图片完美契合，同时 CNN 在像素平移的时候算出的值不变，使得模型对物体的位置变化具有鲁棒性。

- CNN 的池化层在降维的时候会丢失位置信息，并且 CNN 的小滑动窗口难以建立起长距离依赖关系，这与文本处理时长距离依赖和注重文字顺序的特点不符，因此不适用于文本等。

### Word Embedding

将词语映射到一个大小适中的向量空间中，并保留词语语义的关联（从向量距离可以体现）。方法：深度学习。

### RNN

循环神经网络。

一串词产生的一串词向量想要让后面的词语和前面的词语产生关联，那么就要将前面的向量运算得到的中间结果单独拿出来，参与到下一个向量的神经网络中。这样前面的向量的信息就会一个个词地往后传递下去。但是这样有问题：信息的影响会随着传递的距离而逐渐消失，无法实现长距离依赖。同时，更严重的问题是 RNN 会导致串行运算，即后面的词向量必须等待前面运算的结果才能算，无法发挥 GPU 的优势。

## RL

在学 RLHF 之前，先来学学 RL。RL 主要分为两种方向，一种是 value-based，也就是基于当前的 $Q_{\pi}(a,s)$ （即在当前策略 $\pi$ 下，在当前状态 $s$ 下，每个动作 $a$ 的期望价值）做出决策。另一种是  policy-based，即根据 $\pi(a,s)$ 的概率分布来做出决策。两种方向各有若干种算法。

RL 的模型基本元素：状态 $s$，动作 $a$，回报 $r(a,s)$，转移概率分布 $P(s'|a,s)$，策略 $\pi(a,s)$，以及折扣因子$\gamma$（为了让短期回报的权重更大）。由此可以推导出 Bellman 方程，并对每个动作和每个状态都给出一个价值函数：

$$
V^{\pi}(s)=\sum_a \pi(a,s)[r(a,s)+\gamma \sum_{s'}P(s'|a,s)V^{\pi}(s')]
$$

$$
Q^{\pi}(a,s)=r(a,s)+\gamma \sum_{s'}P(s'|a,s)\sum_{a'}\pi(a',s')Q^{\pi}(a',s')
$$

这两个函数并不难理解。

由此，我们可以较为轻松地设计一个 value-based 算法。

### Temporal Difference

时序差分算法，区别于 Monte Carlo 算法，不需要先真的将状态一直进行下去。

Monte Carlo：

- 跑一个完整的 episode（也就是一次采样）。

- 记录每个状态产生的累计回报。

- 对同一状态的所有回报取平均，估计动作价值，并由此更新策略。

这样需要等一次完整的 episode 结束才能更新策略，而且需要大量采样，速度较慢，样本方差较大。

时序差分：每走一步即更新，因为理论上当一步动作确定地被执行后，对未来的预测将会更准确（毕竟游戏多进行了一些，不确定数少了一些），于是我们可以用走一步后的估计值加上这部的实际回报来更新原来状态的价值。

这是 TD 预测（即策略已经确定时）中状态价值函数的更新表达式：

$$
V(S_t)\leftarrow V(S_t)+\alpha (R_{t+1}+\gamma V(S_{t+1})-V(S_t))
$$

### SARSA

以 TD 更新中的五个关键参数 $S_t,A_t,R_{t+1},S_{t+1},A_{t+1}$ 命名。

SARSA 算法是 value-based 算法，也就是需要更新 $Q(a,s)$ 并以其作为策略的依据，其核心算法为 TD。

具体步骤是：从当前状态，以 $\epsilon -greedy$ 策略（基于当前的 $Q(A_t,S_t)$）挑选下一步动作 $A_{t+1}$，并用下一步动作的预测值来更新当前的预测值：

$$
Q(A_t,S_t)\leftarrow Q(A_t,S_t)+ \alpha (R_{t+1}+\gamma Q(A_{t+1},S_{t+1})-Q(A_t,S_t))
$$

### 基于策略的 RL 算法

### REINFORCE

首先是基本原理：

我们想让策略最优，就得知道一个策略的期望回报是多少：$J(\theta)$，其中 $\theta$ 为神经网络中的所有参数。有公式：$J(\theta)=\mathbb{E}_S(V_\pi(S))$，其中 $\mathbb{E}_S$ 在不同任务场景下的意思不同，但大致上是表示对所有初始状态求平均价值（如果是长期任务，就是所有可能经过的状态的平均值）。

注意这里的 $\theta$ 和 $\pi$ 虽然一个是参数一个是策略，本质上都是由神经网络产生的东西。

然后我们的目标自然是最大化 $J(\theta)$，按神经网络的反向传播思路，自然是要求 $\nabla_\theta J(\theta)$，让所有参数向着梯度方向上升。

那么问题就转为怎么求 $\nabla_\theta J(\theta)$。考虑枚举一个路径 $\tau$（$\tau$ 实际上包含了一整条路径：$s_0,a_0,s_1,a_1,\dots,s_{T-1},a_{T-1},s_T$）：

$$
\nabla_\theta J(\theta)=\sum_\tau\nabla_\theta p_\theta(\tau)R(\tau)
$$

这里 $R(\tau)$ 表示这条路径的回报，与 $\theta$ 无关。把路径产生的概率 $p_\theta(\tau)$展开：

$$
=\sum_\tau R(\tau)\nabla_\theta\prod_{t=0}^{T-1}\pi(a_t|s_t;\theta)
$$

使用对数求导技巧：$d \ln x=\frac{dx}{x}$，则  $dx=xd\ln x$，回代：

$$
=\sum_\tau \prod_{t=0}^{T-1}\pi(a_t|s_t;\theta)R(\tau)\sum_{t=0}^{T-1}\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

注意到前面的求和符号乘以概率就是期望的算式，于是改写成期望：

$$
=\mathbb{E}_{\tau\sim p_\theta} R(\tau)\sum_{t=0}^{T-1}\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

于是，这个本来要求和才能算的梯度，变为了一个期望表达式，而我们知道期望是可以通过采样近似的！于是，我们更新梯度的方式变为了做一次采样（即采样出一个 $\tau$），算出 $R(\tau)$ 与梯度值，然后就可以反向传播了！这就是 REINFORCE 算法！

### Actor-Critic

然而，我们发现如此采样实在是太慢了（因为一整条路径相当于玩一把游戏），并且由于每次采样出来一整个路径然后再更新参数，导致方差很大，不利于参数的快速稳定。于是就有了这个更强力的算法。名字翻译过来是行动者-评论家，也就是有两个神经网络分别扮演两个角色，一个是 Actor（即生成策略的神经网络，也就是我们要求的那个原来的网络），另一个是 Critic（即生成评估价值的神经网络，是与之前不同的新网络）。那么 Critic 网络是怎么冒出来的呢？

回到 REINFORCE 算法最后推出的公式：

$$
\nabla_\theta J(\theta)=\mathbb{E}_{\tau\sim p_\theta} R(\tau)\sum_{t=0}^{T-1}\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

这里我们交换一下求和顺序，改为先对每一步求和：

$$
=\sum_{t=0}^{T-1}\mathbb{E}_{\tau\sim p_\theta} R(\tau)\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

然后我们把 $R(\tau)$ 拆成两部分，一部分是 $a_0\sim a_{t-1}$ 产生的奖励 $R_t(\tau)$，一部分是 $a_t\sim a_{T-1}$ 产生的奖励 $G_t(\tau)$。

$$
=\sum_{t=0}^{T-1}\mathbb{E}_{\tau\sim p_\theta} R_t(\tau)\nabla_\theta \log \pi(a_t|s_t;\theta)+\sum_{t=0}^{T-1}\mathbb{E}_{\tau\sim p_\theta} G_t(\tau)\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

重点看前面一项的每个求和项：$\mathbb{E}_{\tau\sim p_\theta} R_t(\tau)\nabla_\theta \log \pi(a_t|s_t;\theta)$。这里 $a_t$ 之后的路径已经对这一项产生不了影响，我们可以把 $\tau$ 保留到 $a_t$，并对 $a_t$ 的期望展开：

$$
=\mathbb{E}_{s_0,\dots,s_t\sim p_\theta} R_t(\tau)\sum_{a_t}\pi(a_t|s_t;\theta)\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

$$
=\mathbb{E}_{s_0,\dots,s_t\sim p_\theta} R_t(\tau)\sum_{a_t}\nabla_\theta \pi(a_t|s_t;\theta)
$$

$$
=\mathbb{E}_{s_0,\dots,s_t\sim p_\theta} R_t(\tau)\nabla_\theta\sum_{a_t} \pi(a_t|s_t;\theta)
$$

$$
=\mathbb{E}_{s_0,\dots,s_t\sim p_\theta} R_t(\tau)\nabla_\theta1=0
$$

我们惊人地发现：前面这一项为 $0$，所以，我们可以把梯度的公式再改写一下（将 $G_t(\tau)$ 记为 $G_t$）：

$$
\nabla_\theta J(\theta)=\sum_{t=0}^{T-1}\mathbb{E}_{\tau\sim p_\theta} G_t\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

好的，现在问题是采样出来的数据方差大，那么怎么减小方差呢？答案是让每个 $G_t$ 减去 $s_t$ 状态下的平均价值 $V(s_t)$，这样能做到期望不变（减去这个数不改变期望，与上面的推导同理），同时优化的效果更好（因为不是回报为正的动作就是好的，而是回报大于平均的才是真的好）。于是公式变为：

$$
\nabla_\theta J(\theta)=\mathbb{E}_{\tau\sim p_\theta}\sum_{t=0}^{T-1} (G_t-V(s_t))\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

我们记 $G_t-V(s_t)=A_t$，即第 $t$ 步的优势（advantage）。现在我们的目标是求出 $A_t$ 。然而我们还是得完整采样才能求 $G_t$，这样会方差很大，这是另一个 REINFORCE 的缺点。于是我们把 TD 拿回来，考虑用时序差分的方法每走一步就更新一下 $G_t$。更具体地：从 $s_t$ 经过 $a_t$ 到 $s_{t+1}$ 之后，我们用 $r_t+\gamma V(s_{t+1})$ 来估计 $G_t$（也就是说这个 $G_t$ 和 $V({s_t})$ 的差距其实是这一步确实走出去了，优势函数就是衡量这一步走出去到底好不好）。

但是我们还不知道 $V(s_t)$ 等于多少，而这个就是 Critic 网络需要计算的东西了。如果我们能训练出一个网络，它满足输入为状态 $s$，输出能给出这个状态的价值估计 $V(s)$，那我们就可以调用这个网络算出优势函数 $A_t$，再用它算出来的梯度更新 Actor 网络。那么这个 Critic 网络怎么更新呢？

由 Bellman 方程，我们可以得到 $V(s_t)$ 的表达式：

$$
V(s_t)=\sum_{a_t} \pi(a_t|s_t;\theta)[r_t+\gamma \sum_{s_{t+1}}P(s_{t+1}|a_t,s_t)V(s_{t+1})]
$$

事实上这可以看成两个期望套起来：外层对 $a_t$ 求期望，内层对环境的随机因素求期望。因此，这两个期望都可以用采样来近似！所以我们每次走一步之后，由于走一步正好是一次采样得到的真实情况，正好可以用 $G_t=r_t+\gamma V(s_{t+1})$ 作为 Target 来更新 $V(s_t)$！（如此神奇）于是我们将损失函数定为 MSE，即 $loss=(r_t+\gamma V(s_{t+1})-V(s_t))^2$，每走一步之后都可以做一次反向传播。至此，Actor-Critic 的最核心算法流程和原理就完成了。我们只需要在游戏里不断采样、不断更新参数，就能成功训练出两个网络。（当然和实际应用场景依然有区别）。

（在实际的代码实现中，我们需要先对原来的求梯度的公式变一下形方便后续推导：我们知道当把期望用采样近似之后我们可以重新把 $J(\theta)$ 的表达式写一下，这个表达式虽然和原来不一样，但是求导之后的梯度是近似之后的梯度。我去这真对吗）

$$
J(\theta)=\sum_{t=0}^{T-1}A_t\log \pi(a_t|s_t;\theta)
$$

由于 pyTorch 封装了自动求梯度的功能，我们只需要把 $J(\theta)$ 按照表达式算出来，然后对它求梯度就可以自动求对每个参数的偏导。（我去太方便了）

### PPO（Proximal Policy Optimization）

终于到最终阶段了。

那么我们接着从之前的 Actor-Critic 算法的缺点开始。Actor-Critic 算法能做到减小方差，但是仍然避免不了大量的采样。我们希望一次采样得到的数据（也就是玩的一局游戏）能被反复用来训练。当然，同一组数据训练太多次价值就会很小，但是牺牲一些训练效率，对同一份数据多训练几次来“榨干”里面的信息换来采样的减少，这就是 PPO 的思想。

那么 PPO 的名字”近端策略优化”是什么意思呢？我们先从 Actor-Critic 开始。

首先我们想要对同一组数据训练很多次，那么问题来了：我们知道新、旧策略的概率分布 $\pi_{new},\pi_{old}$，和一批之前采样的数据，怎样才能利用这个采样呢？对于一步动作 $s_t,a_t,s_{t+1}$，显然新旧策略都有可能选中这个动作，只是概率不同。我们在采样的时候是按照旧策略的概率 $\pi_{old}(a_t|s_t,\theta_{old})$ 采样出的 $a_t$。这里用到的方法是重要性采样，也就是我们对式子做一个变形（将旧的参数和策略记为 $\pi',\theta'$）：

$$
\nabla_{\theta} J(\theta)=\mathbb{E}_{\tau\sim p_\theta}\sum_{t=0}^{T-1} A_t\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

我们把这个求和符号往前放，然后把期望对第 $t$ 步的具体影响展开：

$$
=\sum_{t=0}^{T-1} \mathbb{E}_{s_t\sim d^\pi}\mathbb{E}_{a_t\sim \pi_{\theta}}A_t(\tau)\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

然后对求和的每一项单独看：这里注意我们要忽略外层对 $s$ 的期望，假装外层的期望和旧策略的完全相同（因为如果不忽略式子没法推了），然后把内层期望展开：

$$
=\mathbb{E}_{s_t\sim d^{\pi'}}\sum_{a_t}\pi(a_t|s_t;\theta) A_t\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

$$
=\mathbb{E}_{s_t\sim d^{\pi'}}\sum_{a_t}\pi'(a_t|s_t;\theta')\frac{\pi(a_t|s_t;\theta)}{\pi'(a_t|s_t;\theta')} A_t\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

$$
=\mathbb{E}_{s_t\sim d^{\pi'}}\mathbb{E}_{a_t\sim \pi'_{\theta'}}\frac{\pi(a_t|s_t;\theta)}{\pi'(a_t|s_t;\theta')} A_t\nabla_\theta \log \pi(a_t|s_t;\theta)
$$

$$
=\mathbb{E}_{s_t\sim d^{\pi'}}\mathbb{E}_{a_t\sim \pi'_{\theta'}}\frac{\nabla_\theta\pi(a_t|s_t;\theta)}{\pi'(a_t|s_t;\theta')} A_t
$$

于是一通神奇操作之后，我们发现新策略的梯度用的数据期望完全是基于老数据的！所以采样的时候就沿用老数据的采样即可。这个技巧叫做重要性采样。

当然，和 Actor-Critic 结束时的变形一样，我们再次重写 $J(\theta)$（记 $r_t(\theta)=\frac{\pi(a_t|s_t;\theta)}{\pi'(a_t|s_t;\theta')}$）：

$$
J(\theta)=\sum_{t=0}^{T-1}r_t(\theta) A_t
$$

于是我们就可以用这个公式，用同一批采样反复更新参数。当然更新个 $10$ 次差不多就不能用了，要换一批采样。

现在还有一个问题没有解决：如果一次更新参数时幅度太大，容易让网络的参数崩溃掉（更何况我们对同一批数据反复训），当然这个崩溃比较玄学，只能感受一下（总之就是效果不好）。于是我们要给每次更新参数一个限制，让它不能偏离原参数太多。这终于看起来和这个算法的名字有点关系了！我们不改变 Critic 网络的更新方式，考虑对 Actor 网络的 Loss 函数做一下修改：

$$
L(\theta)=\sum_{t=0}^{T-1}\min (r_t(\theta)A_t,clip(r_t(\theta),1-\epsilon,1+\epsilon)A_t)
$$

这里的 $\epsilon$ 是一个超参数，一般为 $0.1\sim 0.2$。$clip(x,l,r)$ 函数的意思就是返回把 $x$ 截到 $[l,r]$ 区间之内的值（就是小于 $l$ 返回 $l$，大于 $r$ 返回 $r$，中间不变）。 那么这个东西干了什么呢？

我们考虑策略改变幅度很大的意思，也就是一次更新之后新策略和旧策略在某个动作的概率上出现的较大差异使得其比值 $r_t(\theta)$ 过大或过小，所以 $clip$ 正是为了防止这一情况，把它截到区间里面来。那为什么要取 $\min$ 呢？这其实是因为避免 $clip$ 函数反而”纠正“了那些错误的方向。比如 $A_t$ 是正的，但是 $r_t(\theta)$ 远远小于 $1$，意味着这个动作不对，但是 $clip$ 会把它拉回去，所以要取 $\min$ 来防止这个情况。（分类讨论一下就清楚了）

啊，似乎一切的细节都讨论完了（吗？），自然是看伪代码会对整个流程更清楚的（generated by ds）：

```python
# ==========================================
# 1. 初始化阶段
# ==========================================
初始化 Actor 网络 π_θ (参数 θ) 和 Critic 网络 V_φ (参数 φ)
初始化优化器: optimizer_actor, optimizer_critic
设置超参数: 
    采样步数 N (例如 2048)
    更新轮数 K (例如 10 个 Epoch)
    小批量大小 batch_size (例如 64)
    截断范围 ε (例如 0.2)
    折扣因子 γ，学习率 α

for iteration = 1, 2, ... do:
    # ==========================================
    # 2. 收集数据阶段 (Rollout) —— 攒钱
    # ==========================================
    清空数据缓存区 Buffer
    s = env.reset() # 重置游戏
    
    # 让当前策略去环境里跑 N 步（通常开并行环境加速）
    for t = 1, 2, ..., N do:
        # (1) 采样动作：动作是随机的，不能直接求导
        with torch.no_grad():
            a, log_prob_old = π_θ(s)  # log_prob_old 是旧策略的动作 log 概率
            v_s = V_φ(s)              # 旧策略对当前状态的估值
            
        # (2) 与环境交互
        s_next, r, done = env.step(a)
        
        # (3) 存下这一帧的所有信息（我们不立刻更新网络！）
        Buffer.store(s, a, r, done, log_prob_old, v_s)
        
        s = s_next
        if done:
            s = env.reset() # 游戏结束就重开
            
    # ==========================================
    # 3. 计算优势函数阶段 —— 算账
    # ==========================================
    提取 Buffer 中的所有数据
    # 用最后一步的 V(s_next) 做 Bootstrap
    last_v = V_φ(s)
    
    # 用 GAE (广义优势估计) 或 TD 误差，算出这 N 步数据的优势 A_t 和 目标回报 Returns
    # 这一步相当于计算了带 Baseline 的 TD Error
    A_t, Returns = calculate_GAE(Buffer, last_v, γ)
    
    # 把 A_t 标准化（减去均值除以标准差，进一步降方差）
    A_t = (A_t - mean(A_t)) / (std(A_t) + 1e-8)
    
    # ==========================================
    # 4. 更新网络阶段 (Optimization) —— 花钱
    # ==========================================
    # 把这 N 步数据打乱，跑 K 个 Epoch，反复压榨
    for epoch = 1, ..., K do:
        将 Buffer 的 N 条数据切成多个小批次 (Mini-batches)
        
        for each mini_batch in Buffer do:
            # (1) 新策略前向传播
            log_prob_new = π_θ(s)  # 新策略的 log 概率
            v_s_pred = V_φ(s)      # 新策略的估值
            
            # (2) 算重要性采样比值 r(θ)
            # 注意：用 exp(log - log) 比 probs/probs 更稳定
            ratio = exp(log_prob_new - log_prob_old) 
            
            # (3) 算 Actor Loss（带 Clip 和 min 防倒车）
            surr1 = ratio * A_t
            surr2 = clamp(ratio, 1 - ε, 1 + ε) * A_t
            actor_loss = -min(surr1, surr2).mean() # 取负号是为了做梯度下降
            
            # (4) 算 Critic Loss（均方误差，注意 Target 要 detach）
            critic_loss = MSE(v_s_pred, Returns.detach()) 
            
            # (5) 可选：加入策略熵奖励 (Entropy Bonus)，鼓励探索
            # entropy_loss = -entropy_bonus * entropy(π_θ)
            # actor_loss += entropy_loss
            
            # (6) 反向传播，更新参数
            optimizer_actor.zero_grad()
            actor_loss.backward()
            optimizer_actor.step()
            
            optimizer_critic.zero_grad()
            critic_loss.backward()
            optimizer_critic.step()

    # ==========================================
    # 5. 结束，进入下一次大循环
    # ==========================================
    # 此时策略已经变强，之前 Buffer 里的旧数据作废，回到开头重新采样新数据
```

这里的所有阶段基本都和我们推导过的公式相符，除了估计 $A_t$ 用了 GAE（广义优势估计）的算法（简单理解就是一个兼顾 TD 单步预测和 Monte Carlo 跑完全部的两种估计方式的算法，通过调整超参数来调整二者的比例来平衡方差问题和估计偏差问题）。

完结撒花！！！（并没有）



# RLHF

在理解了 PPO 之后，我们可以看看 RLHF 的整个过程了。这里主要针对大模型的 RLHF。

顾名思义，基于人类反馈的强化学习，我们要把强化学习里面的打分环境换成一个训练好的 reward model，而这个 reward model 的训练方法正是以一堆偏好对作为数据，告诉它哪个回答更好，让它自行更新。

RLHF 分为 $4$ 个阶段：

- Pre-Train：预训练，即将海量文本抛给一个 LLM 让它自己学习里面文字组织的规律。

- SFT：有监督微调，即用一些特定的、质量较高的数据（一般是一问一答数据），让 LLM 从里面学习正常说话的规律。

- 训练 Reward Model：让这个 Model 学习到人类认为可读性强的回答特征，便于在后续阶段打分。

- RL：强化学习，其过程大致与 PPO 算法过程相同，但有一些针对性优化，这时让大模型成为 Actor 网络，来不断训练强化其回答的质量。

### Reward Model

在 RLHF 中，reward model 负责代替 RL 阶段的环境，为每个动作（在大模型语境下就是每个输出的 token）给出打分。

于是，reward model 的输入为一段 prompt 加上一个回答，输出为一个数作为评分。

怎么训练这个模型呢？我们现在有的数据是很多个偏好对（同一模型生成的两个回答，以及人类对这两个回答做出的选择）。也就是说，我们可以获得当前模型对这两个回答的得分 $r(x,y_w)$ 和 $r(x,y_l)$ （$x$ 为问题，$y_w,y_l$ 分别是获胜和输掉的回答）。那么我们采用 Bradley-Terry 模型，假设模型在问题为 $x$ 的条件下，回答 $y_w$ 战胜 $y_l$ 的概率为

$$
P(y_w\succ y_l|x)=\sigma(r(x,y_w)-r(x,y_l))
$$

我们现在想训练出一个模型，使得这个模型对回答的打分满足所有数据中这个概率的乘积最大，也就是最大化以下表达式：

$$
\prod_i \sigma(r(x_i,y_{i,w})-r(x_i,y_{i,l}))
$$

取对数使乘积变为求和：

$$
\sum_i\log \sigma(r(x_i,y_{i,w})-r(x_i,y_{i,l}))
$$

因此我们设计单条样本的损失函数

$$
L_i(\phi)=-\log \sigma(r(x_i,y_{i,w})-r(x_i,y_{i,l}))
$$

最大化上面的表达式就是最小化这个损失函数。于是建模完成。

### Reward Model 如何在下一阶段给出评分？

我们把 PPO 的算法流程搬过来，发现一个问题：Reward Model 只会给整个回答打分，而不会给中间的每个 token 打分。

于是中间的 token 的分数如何定义？直接全部定义为 $0$ ，靠 GAE 算优势函数来把最后一步的得分分到前面每个 token 上。但这还不够。

由于 Reward Model 针对的只是那些有明确意义的回答，如果 Actor 生成一堆乱码，Reward Model 打分准确性和参考性将没有保证，很容易被 Reward Hacking。

我们采用 PPO 的思想，引入一个 $\pi_{ref}$ 即参考策略，一般为 SFT 微调之后得到的模型。我们给每个生成的 token 的分数中加入一个 KL 惩罚，衡量其偏离 $\pi_{ref}$ 的程度，避免其偏离 SFT 微调后“稍微会说话”的模型太远。

具体地，我们引入一个超参 $\beta$ 控制惩罚力度，将每一步的 $r_t$ 改写：

$$
r_t\leftarrow r_t-\beta (\log \pi_\theta(a_t|s_t)-\log \pi_{ref}(a_t|s_t))
$$

这就是完整的打分标准。
