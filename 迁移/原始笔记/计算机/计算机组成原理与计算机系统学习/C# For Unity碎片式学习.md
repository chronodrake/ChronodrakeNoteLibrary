# C# For Unity碎片式学习

## 特性学习

### out 输出参数修饰符

#### 内涵
`out` 是 C# 原生的参数修饰符，核心作用是**将参数标记为“输出通道”**，让方法可以通过参数向外返回数据。
它本质是**按引用传递变量**（传递变量的内存地址），但通过编译器规则强制了「只输出、不输入」的语义，是 C# 中实现「单方法返回多个结果」的经典手段，在 Unity 高性能数学、物理、原生交互代码中极为常见。

#### 规约
`out` 有两条编译器强制的硬性规则，违反会直接编译报错，这也是它和普通参数、`ref` 参数最本质的区别：

1. **方法内部约束：必须在所有返回路径中为 out 参数赋值**
   - 方法内部在赋值完成前，不允许读取 `out` 参数的值（编译器默认其进入方法时处于未初始化状态）；
   - 赋值完成后方可正常读取，且方法的所有分支返回前都必须完成赋值，不能带着未赋值状态结束。

2. **调用方约束：传入前无需初始化变量**
   - 调用侧的变量不需要提前赋值，其值完全由方法内部填充；
   - 调用时必须显式写出 `out` 关键字，与方法签名对应。

#### 实现
##### 基础语法
```csharp
// 方法定义：用 out 标记输出参数
public static void GetResult(out int value)
{
    value = 100; // 必须在返回前完成赋值
}
```

##### 两种调用写法
1. **C# 7.0+ 内联声明（推荐，Unity 2018+ 支持）**
调用时直接在参数位置声明变量，代码紧凑，是当前主流写法：
```csharp
GetResult(out int num);
Debug.Log(num); // 输出 100
```

2. **传统写法：先声明，再传入**
C# 7.0 之前的标准写法，兼容所有 Unity 版本：
```csharp
int num;
GetResult(out num);
Debug.Log(num); // 输出 100
```

##### 典型用法1：Try 模式（.NET 经典范式）
方法返回 `bool` 表示操作是否成功，用 `out` 返回实际结果，是 .NET 基类库和 Unity API 最广泛的用法。
```csharp
// 系统原生示例：字符串转整数
if (int.TryParse("123", out int result))
{
    Debug.Log($"转换成功：{result}");
}

// Unity 原生示例：射线检测
if (Physics.Raycast(ray, out RaycastHit hitInfo))
{
    Debug.Log($"击中物体：{hitInfo.collider.gameObject.name}");
}
```

##### 典型用法2：多结果返回（高性能数学场景）
当方法需要返回多个大体积值类型（矩阵、向量）时，用 `out` 可避免值拷贝，适配 Burst 编译优化，也就是你遇到的场景：
```csharp
// 对应 3x3 对称矩阵特征分解
public static void EigenSymmetric3X3(float3x3 symCov, out float3 lambda, out float3x3 V)
{
    // 内部计算特征值与特征向量
    lambda = ...;
    V = ...;
}

// 调用
float3x3 covariance = ...;
EigenSymmetric3X3(covariance, out float3 eigenValues, out float3x3 eigenVectors);
```

#### 体系拓展
##### out vs ref：核心区别
二者底层都是按引用传递，区别仅在于编译器约束与语义方向：

| 对比维度     | `out` 输出参数                   | `ref` 引用参数                   |
| ------------ | -------------------------------- | -------------------------------- |
| 数据传递方向 | 仅**输出**：数据从方法内流向外部 | **双向**：数据既可传入，也可传出 |
| 调用前初始化 | 不需要，调用时可直接声明         | **必须**提前赋值                 |
| 方法内约束   | 方法返回前必须给参数赋值         | 无强制赋值要求，可读可写         |
| 语义意图     | “这个参数用来返回结果”           | “这个参数需要修改外部变量”       |

##### out vs 元组返回：现代 C# 的选择
C# 7.0 之后引入了轻量元组 `ValueTuple`，也可实现多返回值，二者适用场景不同：

| 场景                                         | 推荐方案   | 原因                                 |
| -------------------------------------------- | ---------- | ------------------------------------ |
| 普通业务逻辑、小体积返回值                   | 元组返回   | 写法直观，代码可读性强               |
| 高性能数学、大结构体、Burst 编译、原生互操作 | `out` 参数 | 可复用内存、减少值拷贝、适配底层优化 |

##### Unity 场景的特殊价值
1. **值类型零拷贝优化**：Unity 中大量使用 `float3`、`float4x4` 等值类型结构体，`out` 允许调用方直接在已有变量内存上写入结果，避免返回值带来的栈拷贝。
2. **Burst 编译器兼容**：`out` 参数的内存布局明确，Burst 编译器可以更轻松地生成高效 SIMD 指令，性能优于托管元组。
3. **原生插件互操作**：与 C++ 原生插件交互时，`out` 参数对应 C++ 的指针输出参数，语法映射更直接。

##### 常见注意事项
1. **不能仅靠 `out`/`ref` 区分方法重载**
两个方法如果只有 `out` 和 `ref` 的区别，C# 编译器会判定为签名重复，不允许此类重载。

2. **异步 / 迭代器方法不可使用**
`async` 方法和 `yield return` 迭代器方法，均不能声明 `out`/`ref` 参数，由其执行模型决定。

3. **避免过度使用**
普通业务代码中，优先使用元组或自定义结构体返回结果；`out` 更适合底层高性能代码与 Try 模式，滥用会降低代码可读性。



### IComparer<T> 自定义比较器

#### 内涵
`IComparer<T>` 是 .NET 基类库中定义排序规则的标准泛型接口，用于为指定类型自定义大小比较逻辑，可直接对接 `Array.Sort`、`List.Sort`、Unity `NativeArray.Sort` 等所有标准排序 API。在 Unity 高性能开发中，通常以 `struct` 值类型形式实现，零 GC 分配，广泛用于空间哈希排序、网格块排序等高频计算场景。

#### 规约
该接口仅约定一个核心方法 `Compare`，返回值遵循统一的整数语义规则，所有排序算法均按此约定执行排序：
1. 返回负数：左侧参数小于右侧参数，升序排序时左侧在前
2. 返回零：两侧参数相等，相对顺序不保证
3. 返回正数：左侧参数大于右侧参数，升序排序时右侧在前

实现该接口时，方法参数类型必须与泛型参数一致，且必须保证比较逻辑具备一致性（自反、对称、传递）。

#### 实现
##### 标准完整写法
```csharp
/// <summary>
/// 用于空间哈希排序的比较器，按哈希值升序排序
/// </summary>
public struct Int2Comparer : IComparer<int2>
{
    public int Compare(int2 lhs, int2 rhs)
    {
        return lhs.x - rhs.x;
    }
}
```
- `lhs` = left hand side（左操作数），`rhs` = right hand side（右操作数），是算法领域通用命名。

##### 表达式体简写（C# 6.0+）
对于仅含单行返回语句的方法，可使用 `=>` 表达式体成员语法，省略大括号与 `return` 关键字，编译效果完全等价，也就是示例中的精简写法：
```csharp
/// <summary>
/// 用于空间哈希排序的比较器，按哈希值升序排序
/// </summary>
public struct Int2Comparer : IComparer<int2>
{
    public int Compare(int2 lhs, int2 rhs) => lhs.x - rhs.x;
}

/// <summary>
/// 用于网格块排序的比较器，按颜色索引排序
/// </summary>
public struct BlockComparer : IComparer<int4>
{
    public int Compare(int4 lhs, int4 rhs) => lhs.w - rhs.w;
}
```

##### 调用方式
将比较器实例作为参数传入排序方法即可生效：
```csharp
// 原生数组排序：按 x 分量升序排列空间哈希键
int2[] hashKeys = ...;
Array.Sort(hashKeys, new Int2Comparer());

// Unity NativeArray 排序：按 w 分量升序排列网格块
NativeArray<int4> blocks = ...;
blocks.Sort(new BlockComparer());
```

#### 体系拓展
##### 为什么用 struct 而非 class
这是 Unity 高性能编程的标准实践，核心收益有三点：
1. **零 GC 分配**：`struct` 为值类型，在栈上分配，不会产生堆内存垃圾，避免高频排序带来的 GC 卡顿；
2. **Burst 友好**：值类型比较器配合 Burst 编译器、`NativeArray` 时，可直接生成高效原生 SIMD 代码，性能远高于引用类型；
3. **轻量无状态**：比较器仅承载逻辑、无内部状态，非常适合用轻量结构体实现，内存开销可忽略。

##### 配套的 Unity.Mathematics 类型
示例中的 `int2`、`int4` 均来自 Unity.Mathematics 数学库，为内存对齐的值类型整型向量：
- `int2`：包含 x、y 两个整型分量，常用于二维网格坐标、纹理像素坐标、空间哈希键；
- `int4`：包含 x、y、z、w 四个整型分量，常用于三维网格索引+属性打包、颜色索引、区块分组标记。

这类类型内存布局紧凑，支持 SIMD 向量化，是空间哈希、体素、程序化网格系统的常用数据结构。

##### 减法实现比较的注意事项
示例中用「分量相减」实现升序是整型比较的经典简写，代码简洁、执行高效，但存在**整型数值溢出风险**。在网格索引、哈希值等常规数值场景下可安全使用；若数值范围接近 `int` 上下限，建议改为条件判断形式避免溢出。

##### 相关扩展接口
- `IEqualityComparer<T>`：用于自定义相等性比较规则，常配合字典、哈希集使用，同样推荐用结构体实现以获得高性能；
- `Comparison<T>`：委托形式的临时比较器，写法灵活但会产生 GC 分配，仅适合低频调用场景，高性能主线程逻辑不推荐。


## 工程实践积累

### 计时器功能实现

```cs
public class Timer : MonoBehaviour
{
    // Start is called before the first frame update
    private bool isRunning;
    private float currentTime;
    public string FormattedTime => FormatTime(currentTime);
    void Start()
    {
        StartTimer();
    }

    // Update is called once per frame
    void Update()
    {
        currentTime += isRunning ? Time.deltaTime : 0f;
    }

    public void StartTimer()
    {
        isRunning = true;
        currentTime = 0f;
    }

    public void StopTimer()
    {
        isRunning = false;
    }
    private string FormatTime(float time)
    {
        int minutes = Mathf.FloorToInt(time / 60);
        int seconds = Mathf.FloorToInt(time % 60);
        int milliseconds = Mathf.FloorToInt((time * 1000) % 1000);
        return $"{minutes:00}:{seconds:00}:{milliseconds:000}";
    }

}
```

- 可以使用Time.deltaTime属性递增秒数
- 可以使用取整取余的方法计算分钟和秒

- CS语法糖：
  - `public string FormattedTime => FormatTime(currentTime);`直接用lambda构建读取`get`框架



