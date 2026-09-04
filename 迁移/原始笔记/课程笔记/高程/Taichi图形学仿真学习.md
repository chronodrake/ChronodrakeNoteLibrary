# Taichi图形学仿真学习

## 基础概念

### 目的性的规约

- 图形学程序的要求：
  - 生产力
  - 可移植性
  - 易读性、可维护性
- 而当前的情况存在这种问题，我们可以通过引入一个中间层，让大伙只用专注上层的逻辑
- 所以我们引入了taichi这个中间层解决

### 数据类型

- 我们可以使用`@ti.kernel`作为一个装饰器修饰函数，使其变成TaiChi计算核函数
- ti本身有很多经典的矩阵，向量，数据类型，同时还有特殊的数据类型场`ti.field`
- Taichi 提供精度明确的数值类型，需根据需求平衡性能与精度：
#### 基本数据类型
  - **整数类型**：`ti.i8`/`ti.i16`/`ti.i32`/`ti.i64`（有符号），`ti.u8`/`ti.u16`/`ti.u32`/`ti.u64`（无符号）
  - **浮点数类型**：`ti.f16`/`ti.f32`/`ti.f64`
  - 可通过 `ti.init(default_fp=ti.f32, default_ip=ti.i32)` 设置全局默认精度
#### 复合数据类型

- **向量 `ti.Vector`**：
  - 定义：`v = ti.Vector([x, y, z])`（Python 层面）或 `ti.Vector.field(n, dtype, shape)`（向量场）
  - 访问：`v[0]`/`v.x`（2D/3D 向量支持 `.x`/`.y`/`.z`/`.w` 语义）
- **矩阵 `ti.Matrix`**：
  - 定义：`m = ti.Matrix([[a, b], [c, d]])` 或 `ti.Matrix.field(n, m, dtype, shape)`（矩阵场）
  - 常用操作：`m.transpose()`（转置）、`m.determinant()`（行列式）、`m.inverse()`（逆矩阵）

同时我们做物理仿真自然离不开场

- **标量场**：`x = ti.field(dtype=ti.f32, shape=(width, height))`（2D 网格标量场）
- **向量场/矩阵场**：`v = ti.Vector.field(3, dtype=ti.f32, shape=(n,))`（n 个 3D 向量的场）
- **稀疏场**：通过 `ti.root.pointer()`/`ti.root.dense()` 等构建稀疏结构，节省内存（适用于大规模稀疏场景）
- 访问方式：通过索引 `x[i, j]`、`v[k].x` 直接读写场元素


### 计算核（`@ti.kernel`）
Taichi 的性能核心，通过装饰器将 Python 函数编译为高效并行代码：

可以省去并行计算复杂的底层逻辑，只关注上层的东西

计算核是并行的强类型的语言

####  定义
- 定义：用 `@ti.kernel` 装饰函数，内部逻辑会被 JIT 编译为并行执行的机器码

  ```python
  @ti.kernel
  def add(x: ti.field(ti.f32), y: ti.field(ti.f32), z: ti.field(ti.f32)):
      for i in x:  # 自动并行化循环
          z[i] = x[i] + y[i]
  ```

#### 特性
- **自动并行**：核函数内的 `for` 循环（如 `for i in x`）会被自动拆分为多线程/多线程块执行（CPU/GPU 透明切换）
- **类型严格**：参数需明确类型（标量/`ti.Vector`/`ti.Matrix`/场），返回值仅支持标量
- **Python 特性限制**：核内不可用任意 Python 语法（如 `print` 需用 `ti.print`，不支持列表推导式、类定义等）

#### 作用域管理与并行化处理

- 核函数的**最外层（例如函数内的第一个for循环）**会被并行化处理
- 我们尽量把最复杂的for循环写在最外层方便并行
- 在并行部分

  - **并行执行的for循环无法break**
  - 并行时的计算操作最好需要原子化：使用`+=`与`ti.atumic_add`

  - 可以使用for遍历二维场的下标（只有最外层支持）

- 在传参部分

  - kernel函数最多只能传8个参数
  - kernel的所有参数必须是标量
  - kernel的参数必须**显式声明类型**
  - kernel所有传参都是深拷贝！！
  - kernel必须返回一个标量（显式类型声明）

- 函数嵌套部分：

  - **核函数（`@ti.kernel`）之间的嵌套调用**，Taichi 不支持此类操作：

    - **编译模型**：核函数是 JIT 编译的**顶层并行单元**，编译器需对核内逻辑进行整体优化（如并行拆分、内存融合）。若允许核内调用核，会破坏编译时的全局分析与优化。

    - **执行模型**：核函数被设计为在设备（CPU/GPU）上独立执行的并行任务，嵌套核调用会导致并行上下文混乱（如无法管理线程层级、内存分配冲突）。


Taichi 提供 `@ti.func` 装饰器，用于定义**可在核内调用的辅助函数**，支持链式调用（func 之间可互相调用）：
```python
@ti.func
def square(x):
    return x * x

@ti.func
def add_square(a, b):
    return square(a) + square(b)  # func 链式调用

@ti.kernel
def compute(x: ti.field(ti.f32), y: ti.field(ti.f32)):
    for i in x:
        y[i] = add_square(x[i], 2.0)  # 核内调用 func
```

- 核函数（`@ti.kernel`）只能被 Python 调用，不能链式调用；但辅助函数（`@ti.func`）可在核内/func 间自由调用，实现逻辑复用。

- `ti.func`是用**内联**的方式实现的，自然不支持递归

- **需要注意的是，哪怕是内联函数实现，其也区分作用域！！！！仍然是通过拷贝传参的！！**

- 在变量作用域部分：

  - 由于GPU没有堆栈，**所有的数据都是静态的**，第一次声明确定类型
    - 在语义上类似于局部静态变量，只有**语义上作用域的限制**，没有实际的压栈的动态传递过程
    - 同名函数可以调用Python作用域的全局变量，第一次使用就会传递到kernel作用域上面，此后视为kernel作用域的静态变量
    - 只有field的类型的数据是支持共享Python全局作用域和kernel的静态作用域的
  - 具体来说，我们可以
  - 可以理解为提供了一个中间层但还是需要考虑CUDA的特点

- `ti.kernel`与`ti.func`实际上是对cuda的一个封装

  

