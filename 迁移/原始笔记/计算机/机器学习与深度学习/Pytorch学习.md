# Pytorch学习

## Dataset抽象类

Dataset是每一个Pytorch神经网络每一个数据集对象都应该继承的类

 ### 虚方法：`__getitem__`

Dataset父类重载了[]运算符

要求：投入实参idx