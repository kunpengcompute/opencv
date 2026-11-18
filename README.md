# OpenCV介绍

本文档介绍鲲鹏OpenCV代码仓基于鲲鹏服务器对开源OpenCV进行性能优化的成果，涵盖优化函数清单、版本说明、环境部署与快速入门，适用于在鲲鹏服务器上进行计算机视觉开发的用户。

## 最新消息

* [2026.06.30]: 基于鲲鹏服务器的 OpenCV 历史函数优化回合代码仓，涉及函数包括：bitwise_and、bitwise_or、convertTo、copyMakeBorder、countNonZero、transpose、merge、cvtColor、erode、dilate、morphologyEx、remap、warpAffine、resize、contourArea、GaussianBlur、threshold。
* [2026.03.30]: 基于鲲鹏服务器对开源 OpenCV 常用函数进行性能优化，涉及函数包括：erode、Canny、HoughLines、HoughCircles、norm、mean、determinant、completeSymm、eigen、moments、minAreaRect、connectedComponents、connectedComponentsWithStats、minMaxLoc、warpPerspective、rotate、perspectiveTransform、transform。

## 简介

鲲鹏OpenCV代码仓是基于鲲鹏服务器对开源OpenCV进行优化的成果。存放OpenCV性能优化的相关补丁。补丁主要对超声医疗、AIGC、工业质检等领域的常用图像函数进行性能优化。

### 基本概念

OpenCV 是一个开源的计算机视觉库，提供丰富的图像和视频处理功能，包括图像滤波、边缘检测、特征提取、目标识别、人脸检测、相机校准以及运动跟踪等。它广泛应用于人脸识别、自动驾驶、增强现实、医学图像分析、安防监控和工业自动化等领域，支持多种编程语言（如 Python、C++）和跨平台部署，是计算机视觉开发中常用的核心工具之一。

## 目录结构

``` text
├── docs/                                             # 文档
    ├── zh                                            # 中文文档
        ├── installation_guide.md                     # 安装指南
        ├── quick_start.md                            # 快速入门    
        └── LICENSE                                   # 文档许可证    
├── 0001-opencv_4.10.0-optimize-core-v1.0.1.patch     # core模块优化补丁
├── 0002-opencv_4.10.0-optimize-imgproc-v1.0.1.patch  # imgproc模块优化补丁
├── 0003-opencv_4.10.0-optimize-v1.0.0.patch          # 函数优化补丁
├── LICENSE                                           # 开源许可证
└── README.md                                         # 项目说明文档
```

## 版本说明

| 版本   | 特性变更    |
| ------------ | ------------ |
|   1.0.0    |   新增bitwise_and、bitwise_or、convertTo、copyMakeBorder、countNonZero、transpose、merge、cvtColor、erode、dilate、morphologyEx、remap、warpAffine、resize、contourArea、GaussianBlur、threshold 函数 |
|   1.0.1    |   新增erode、Canny、HoughLines、HoughCircles、norm、mean、determinant、completeSymm、eigen、moments、minAreaRect、connectedComponents、connectedComponentsWithStats、minMaxLoc、warpPerspective、rotate、perspectiveTransform、transform 函数 |

### 版本配套说明

| GCC版本 |配套OpenCV版本 | 下载链接                                                     |
| -------- |-------------- | ------------------------------------------------------------ |
| 10.3.1   |4.10.0         | [OpenCV-V4.10.0下载链接](https://github.com/opencv/opencv/archive/refs/tags/4.10.0.zip) |

## 环境部署

鲲鹏OpenCV的环境部署详见《[安装指南](./docs/zh/installation_guide.md)》。

## 快速入门

以mean函数为例，求图像各通道的平均值，提供开始入门的步骤，详见《[快速入门](./docs/zh/quick_start.md)》。

## 功能介绍&特性介绍

本仓库的OpenCV性能优化的相关补丁主要对以下这些函数进行了性能优化。

| 函数名 | 函数功能描述（通用） |
| --- | --- |
| erode | 对图像执行形态学腐蚀操作，用于消除小物体、分离物体或缩小前景区域。 |
| Canny | 使用 Canny 算法检测图像中的边缘，输出二值边缘图。 |
| HoughLines | 利用霍夫变换在二值图像中检测直线，返回直线的极坐标表示（ρ, θ）。 |
| HoughCircles | 利用霍夫梯度法在灰度图像中检测圆形，返回圆心坐标和半径。 |
| norm | 计算数组（如图像或向量）的范数（如 L1、L2、无穷范数等），用于衡量大小或差异。 |
| mean | 计算图像或数组各通道的平均值（均值）。 |
| determinant | 计算方阵的行列式值，常用于判断矩阵是否可逆或几何体积缩放因子。 |
| completeSymm | 将一个下三角（或上三角）对称矩阵补全为完整的对称矩阵。 |
| eigen | 计算实对称矩阵的特征值和对应的特征向量。 |
| moments | 计算二值或灰度图像的图像矩（包括空间矩、中心矩、归一化中心矩等），用于形状分析和质心计算。 |
| minAreaRect | 计算点集的最小面积外接旋转矩形（带角度的包围框）。 |
| connectedComponents | 对二值图像执行连通域分析，标记所有4-连通区域或8-连通区域，并返回标签数量和标签图。 |
| connectedComponentsWithStats | 在连通域分析基础上，额外返回每个连通区域的统计信息（如边界框、面积、质心等）。 |
| minMaxLoc | 查找单通道数组（如灰度图）中的最小值、最大值及其对应的位置坐标。 |
| warpPerspective | 应用透视变换（基于3 x 3单应矩阵）将图像投影到新的视角或平面。 |
| rotate | 对图像进行90度倍数的旋转（如顺时针90°、180°、逆时针90°）。 |
| perspectiveTransform | 对二维或三维点集应用透视变换（使用3 x 3单应矩阵）。 |
| transform | 对点集应用仿射或线性变换（使用2 x 3或3 x 3变换矩阵），常用于坐标映射。 |
| bitwise_and | 对两个输入数组按位进行逻辑与运算，常用于图像掩膜操作。 |
| bitwise_or | 对两个输入数组按位进行逻辑或运算，常用于图像融合与掩膜操作。 |
| convertTo | 将图像或数组转换为指定的数据类型，可同时进行缩放和偏移变换。 |
| copyMakeBorder | 为图像添加边框（填充边缘像素），支持多种边界填充方式。 |
| countNonZero | 计算数组中非零元素的数量，常用于掩膜统计和区域分析。 |
| transpose | 对矩阵进行转置操作，将行和列互换。 |
| merge | 将多个单通道数组合并为一个多通道数组。 |
| cvtColor | 将图像从一种颜色空间转换为另一种颜色空间（如 BGR 转 Gray、BGR 转 RGB 等）。 |
| dilate | 对图像执行形态学膨胀操作，用于填充小孔洞、连接相邻区域或扩大前景区域。 |
| morphologyEx | 执行高级形态学操作（如开运算、闭运算、形态学梯度、顶帽、黑帽等）。 |
| remap | 根据指定的映射表对图像进行几何变换，实现任意形式的像素重映射。 |
| warpAffine | 对图像应用仿射变换（基于2 x 3变换矩阵），实现旋转、平移、缩放等操作。 |
| resize | 改变图像的尺寸大小，支持多种插值方法（如最近邻、双线性、双三次等）。 |
| contourArea | 计算轮廓的面积，用于形状分析和目标大小评估。 |
| GaussianBlur | 使用高斯核对图像进行平滑处理，有效降低图像噪声和细节层次。 |
| threshold | 对图像进行阈值处理，将灰度图像转换为二值图像，支持多种阈值化方式。 |

## 学习文档

详见《[OpenCV中文文档](https://docs.opencv.ac.cn/4.10.0/)》。

## License

本项目采用Apache License Version 2.0许可证。详见[LICENSE](./LICENSE)文件。  
本项目的文档适用CC-BY 4.0许可证，具体请参见[LICENSE](./docs/zh/LICENSE)文件

## 贡献声明

欢迎大家为社区做贡献，如果使用过程中有任何问题/建议，或者需要反馈特性需求和bug报告，可以提交[Issues](https://gitcode.com/boostkit/opencv/issues)联系我们，具体贡献方法可参考[贡献指南](https://gitcode.com/boostkit/community/blob/master/docs/contributor/contributing.md)。同时也欢迎大家在[讨论专区](https://gitcode.com/boostkit/community/discussions)展开讨论交流。感谢您的支持。

   ## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-06-30 | 第一次正式发布。 |
