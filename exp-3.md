# 实验报告三
## 实验目的
#### 了解图像拼接的基本流程，掌握 SIFT 特征点检测与描述的方法。
## 实验步骤
### 对图像处理：
#### 1. 准备图像和环境：安装 OpenCV、NumPy，将 a.jpg 和 b.jpg 放在程序运行目录中，确认两图有重叠区域。2. 读取并预处理：调用 cv2.imread 分别读取两张图片，再使用 cv2.cvtColor 将彩色图像转换为灰度图像。3. 检测 SIFT 特征：通过 cv2.SIFT_create 创建检测器，使用 detectAndCompute 得到每幅图像的关键点及对应描述子。4. 匹配与筛选：创建 FLANN 匹配器，调用 knnMatch 并设置 k=2；根据 0.7 的距离比阈值筛选匹配，再使用 cv2.drawMatches 绘制匹配连线。5. 计算单应性矩阵：从筛选结果中提取 b 图的匹配点作为源点、a 图的匹配点作为目标点，使用 cv2.findHomography 和 RANSAC 估计变换矩阵。6. 计算输出画布：变换 b 图的四个角点，与 a 图的角点合并，计算边界范围，并构造平移矩阵以容纳可能出现的负坐标。
<img width="1517" height="1197" alt="cdae04136d6be929a8856a1c6b0b59d6" src="https://github.com/user-attachments/assets/4bf48245-388f-4ff0-9968-1c38fd1c3c34" />
### 对图像拼接
#### 7. 图像拼接：使用 cv2.warpPerspective 将 b 图映射到新画布，再将 a 图放入画布中对应的位置。8. 显示和保存：显示特征匹配图及拼接图，按键后关闭窗口；调用 cv2.imwrite 将拼接图保存为 c.jpg。
<img width="1536" height="864" alt="baa44734c070c0df0e56682fb1f3219e" src="https://github.com/user-attachments/assets/67cfa06d-46c3-4c9a-8663-237a37fcd1e4" />

#### 结果
<img width="1737" height="297" alt="1bb9fea9e08415f8eabf75dba53cc9f1" src="https://github.com/user-attachments/assets/86b67083-b2fe-4666-b4f3-495afe4ac49f" />

## 实验总结
#### 本实验通过 SIFT 特征提取、FLANN 特征匹配、RANSAC 变换估计和透视变换，构建了两幅图像的基本拼接流程。
