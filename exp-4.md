# 实验报告四
## 实验目的
#### 了解手写数字识别任务及 MNIST 数据集的基本特点。掌握使用 PyTorch 加载数据、构建多层感知机、训练模型和评估分类效果的基本流程。
## 实验步骤 
#### 1.导入 torch、torchvision 等所需库，设置批量大小为 2048，并根据设备情况选择 CUDA 或 CPU。2. 使用 datasets.MNIST 读取训练集和测试集，使用 transforms.ToTensor 将图像转换为张量，再通过 DataLoader 按批加载数据。3. 查看训练集形状。截图显示训练集为 60000×28×28，即包含 60000 张大小为 28×28 的图像。
<img width="1893" height="924" alt="7df803ab7e592164cdd397bc61210d58" src="https://github.com/user-attachments/assets/ecbea919-ea6b-4e3d-b08c-56bf529dd0b5" />

#### 4. 定义继承 nn.Module 的 mlp 类，依次建立 Linear(784, 128) 和 Linear(128, 10)，并在前向传播中对隐藏层输出应用 ReLU。5. 实例化模型并迁移到选定设备，使用 optim.SGD 创建优化器，学习率设置为 0.01。
<img width="1893" height="656" alt="37098a133290dcec33ee339c758a2fc2" src="https://github.com/user-attachments/assets/5cfe390f-bc0c-459b-bc96-3bf87b1cb998" />

#### 6. 训练 30 轮：将每批图像展平，清空梯度，计算模型输出和交叉熵损失，执行反向传播及参数更新。7. 切换到评估模式，并在 torch.no_grad() 下遍历测试集；累计测试损失、统计预测正确的样本数，计算平均损失和准确率。8. 输出最终轮次、测试损失和测试准确率，并记录结果。
<img width="1917" height="857" alt="b335ba3c577474ee00f53d479bc3be95" src="https://github.com/user-attachments/assets/dfaf4585-f05d-4caf-8e0e-f954b675b75e" />
<img width="1773" height="513" alt="46b6b4e637510e15865daa12eb2edd9e" src="https://github.com/user-attachments/assets/cae7f575-518a-4727-b986-3a86538691ef" />

## 实验总结
#### 本实验完成了 MNIST 数据加载、多层感知机建模、模型训练和测试评估的基本流程。
