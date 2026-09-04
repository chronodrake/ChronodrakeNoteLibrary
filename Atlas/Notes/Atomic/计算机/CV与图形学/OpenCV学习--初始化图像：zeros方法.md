---
topic: "初始化图像：zeros方法"
source: "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
source_path: "计算机/CV与图形学/OpenCV学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]"
---
# 初始化图像：zeros方法

> [!source] 原始来源：[[迁移/原始笔记/计算机/CV与图形学/OpenCV学习]]

返回值：**全为0的Mat图像矩阵**，传入实参：（尺寸，图形类型）

此外，可以通过`ones`方法初始化一个值为1的矩阵（但是需要注意多通道图形矩阵只能让第一个通道为1）

![image-20251017181849371](OpenCV学习.assets/image-20251017181849371.png)

**此外，opencv还重载了等于赋值运算符（给一个图形矩阵Mat赋值一个数就是让他的首个通道的某个具体数值变成对应的数值）**

可以使用`Scalar`方法给多个通道赋值，类似于给所有像素的所有通道加值

同时Opencv库给Mat类重载了很多运算符，可以尽管试试，编译失败再说

例如：

```cpp
img = cv::Scalar(127, 127, 127);
img = img + cv::Scalar(50,50,50);//相当于增加图片亮度
```



 #### 读取图像：imread方法

返回值：**Mat图像矩阵**，传入实参：（图像文件路径，读取方式）*不输入实参读取方式默认是彩色图片*

例子：

```cpp
cv::Mat img = cv::imread("image.jpg",cv::IMREAD_COLOR);
```

另：Mat类对象的`empty`方法，返回布尔值展示图形矩阵是否为空（未读取到）

```cpp
if (img.empty()) {
	std::cout << "错误，无法加载图像！" << std::endl;
	return 0;
}
```
