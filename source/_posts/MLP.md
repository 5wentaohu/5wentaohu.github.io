---
title: MLP
date: 2026-11-14 18:15:53
tags:
  - 深度学习
categories:
  - 深度学习
---

# MLP

在单层神经网络里面加入一个或多个隐藏层，这就是多层感知机
由于如果每一层都是线性层，那么和一层线性层区别不大，只是权重有所差距
因此我们引入激活函数，来让数据变化不是线性的，以ReLU函数为例子
```python
def relu(X):
    a = torch.zeros_like(X)
    return torch.max(X, a)
```
这样引入之后，样本输入后不会再因为权重而线性变化。
## 欠拟合，过拟合
欠拟合指训练集的误差还很大
![[Pasted image 20261114182238.png|246]]
过拟合指训练误差已经足够小，但是验证集误差还很大的情况，这通常是由于模型太过复杂或者样本数量太小，导致模型通过大权重拟合出了变化，但实际上非常不稳定，而导致它的泛化能力很差。
![[Pasted image 20261114182509.png|211]]
## k折交叉验证
通常情况下，我们只能拿到训练集的数据，而导致我们无法直到模型在验证集或者测试集上有什么样的表现，但是我们可以通过将训练集划分k份，k-1份数据当作训练集，1份当作验证集
```python
def get_k_fold_data(k,i,x,y):
    assert k>1
    fold_size=x.shape[0]//k
    x_train,y_train=None,None
    for j in range(k):
        idx=slice(j*fold_size,(j+1)*fold_size)
        x_part,y_part=x[idx,:],y[idx]
        if j==i:
            x_valid,y_valid=x_part,y_part
        elif x_train is None:
            x_train,y_train=x_part,y_part
        else:
            x_train=torch.cat([x_train,x_part],0)
            y_train=torch.cat([y_train,y_part],0)
    return x_train,x_valid,y_train,y_valid
```
这是数据划分操作，训练时只需对划分好的数据进行训练，记录下每一折的损失就行了
#### 权重衰减 正则化
我们以L2范数正则化为例子
```python
def l2_penalty(w):
    return torch.sum(w.pow(2)) / 2
```
这是对L2范数的定义
```python
def train(lambd):
    w, b = init_params()
    net, loss = lambda X: d2l.linreg(X, w, b), d2l.squared_loss
    num_epochs, lr = 100, 0.003
    animator = d2l.Animator(xlabel='epochs', ylabel='loss', yscale='log',
                            xlim=[5, num_epochs], legend=['train', 'test'])
    for epoch in range(num_epochs):
        for X, y in train_iter:
            # 增加了L2范数惩罚项，
            # 广播机制使l2_penalty(w)成为一个长度为batch_size的向量
            l = loss(net(X), y) + lambd * l2_penalty(w)
            l.sum().backward()
            d2l.sgd([w, b], lr, batch_size)
        if (epoch + 1) % 5 == 0:
            animator.add(epoch + 1, (d2l.evaluate_loss(net, train_iter, loss),
                                     d2l.evaluate_loss(net, test_iter, loss)))
    print('w的L2范数是：', torch.norm(w).item())
```
这是是用了L2范数的训练函数
==🔵l = loss(net(X), y) + lambd * l2_penalty(w)==
其实能观察到正则化，是把和权重有关的范数加到了损失上，这样就防止了权重过大，也就防止了模型用大权重所带来的巨大变化来拟合训练集，是缓解过拟合的一个方法
#### dropout
暂退法，对隐藏层里的神经元随机置0，这样就能防止模型依赖某个权重所带来的变化，从而提高模型的泛化能力，来应对过拟合
```python
def dropout_layer(X, dropout):
    assert 0 <= dropout <= 1
    # 在本情况中，所有元素都被丢弃
    if dropout == 1:
        return torch.zeros_like(X)
    # 在本情况中，所有元素都被保留
    if dropout == 0:
        return X
    mask = (torch.rand(X.shape) > dropout).float()
    return mask * X / (1.0 - dropout)
```
mask最终是得到一个列表里面都是1和0，0则丢弃神经元，1则保留，注意预测阶段是不会用暂退法的。