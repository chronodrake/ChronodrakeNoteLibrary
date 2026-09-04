# Python语法碎片学习

## Python底层概念

### 异常处理

Python 的异常处理是一种用于**捕获和处理程序运行时错误**的机制，能让程序在遇到意外情况时不会直接崩溃，而是优雅地处理问题并继续执行（或安全退出）。

#### 规约

在 Python 中，**异常（Exception）** 是程序运行时发生的错误（如除以零、文件不存在、索引越界等）的对象化表示。当错误发生时，Python 会自动抛出一个对应类型的异常对象；如果没有代码处理这个异常，程序会终止并打印**回溯信息（Traceback）**，显示错误发生的位置和原因。

异常处理的核心目标是：

- 捕获预期内的错误并合理处理；
- 避免程序因非致命错误直接崩溃；
- 提供清晰的错误信息，便于调试。

#### 实现

Python 用 `try`、`except`、`else`、`finally` 四个关键字组合实现异常处理，语法如下

```python
try:
    # 可能抛出异常的代码
except 异常类型1:
    # 处理异常类型1的代码
except 异常类型2:
    # 处理异常类型2的代码
else:
    # try 块无异常时执行的代码
finally:
    # 无论是否异常，都会执行的代码（通常用于资源清理）
```

##### 捕获单个异常

```python
try:
    num = int(input("请输入一个整数: "))
    print("输入的整数是:", num)
except ValueError:
    print("错误：输入不是有效的整数！")
```

- 若用户输入 `abc`，`int()` 会抛出 `ValueError`，被 `except ValueError` 捕获，执行错误提示；

- 若输入正常，`except` 块跳过。

##### 捕获多个异常

可以用**多个 `except` 块**分别处理不同异常，或用**元组**在一个 `except` 中捕获多个异常：

```python
# 方式1：多个 except 块
try:
    a = int(input("输入被除数: "))
    b = int(input("输入除数: "))
    result = a / b
    print("结果:", result)
except ValueError:
    print("错误：请输入整数！")
except ZeroDivisionError:
    print("错误：除数不能为零！")

# 方式2：一个 except 捕获多个异常（元组形式）
try:
    # 同上代码
except (ValueError, ZeroDivisionError) as e:
    print(f"发生错误: {e}")  # e 是异常对象，可打印具体错误信息
```

##### 捕获异常对象并获取详情

用 `as 变量名` 可以获取异常对象本身，从而打印错误详情：

```python
try:
    open("不存在的文件.txt")
except FileNotFoundError as e:
    print(f"文件未找到：{e}")  # 输出：文件未找到：[Errno 2] No such file or directory: '不存在的文件.txt'
```

`else` 块**仅在 `try` 块没有抛出任何异常时执行**，适合放置 “只有成功执行 `try` 后才需要运行” 的代码：

```python
try:
    num = int(input("输入整数: "))
except ValueError:
    print("输入无效！")
else:
    print(f"输入的整数是 {num}，平方是 {num**2}")  # 仅输入有效时执行
```

`finally` 块**无论 `try` 块是否抛出异常，甚至 `except`/`else` 中有 `return` 语句，都会执行**，通常用于**资源清理**（如关闭文件、释放数据库连接等）：

```python
file = None
try:
    file = open("test.txt", "r")
    content = file.read()
    print(content)
except FileNotFoundError:
    print("文件不存在")
finally:
    if file:
        file.close()  # 无论是否出错，都会关闭文件
```

#### 体系拓展

##### 异常的层次

Python 的异常是**类继承结构**，顶层基类是 `BaseException`，常见内置异常的继承关系如下（简化版）：

```
BaseException
├── Exception          # 大多数内置异常的基类
│   ├── ValueError     # 值错误（如 int('abc')）
│   ├── TypeError      # 类型错误（如 1 + 'a'）
│   ├── IndexError     # 索引越界（如 list[5] 但列表只有3个元素）
│   ├── KeyError       # 字典键不存在（如 dict['不存在的键']）
│   ├── FileNotFoundError  # 文件未找到
│   └── ...
├── KeyboardInterrupt  # 用户按 Ctrl+C 中断
└── SystemExit         # 程序退出
```

- 不要用 `except:`（无类型）或 `except BaseException:`，因为这会捕获 `KeyboardInterrupt`（Ctrl+C 退出）等系统级异常，导致程序无法正常终止；

- 尽量捕获**具体的异常类型**（如 `ValueError`），或在必要时捕获 `Exception`（但仍需谨慎），避免隐藏真实错误。

##### 自定义异常

###### 主动抛出异常：`raise`

可以用 `raise` 语句**主动抛出异常**，用于在代码中显式标记错误情况：

```python
def divide(a, b):
    if b == 0:
        raise ValueError("除数不能为零")  # 主动抛出 ValueError
    return a / b

try:
    result = divide(10, 0)
except ValueError as e:
    print(f"错误：{e}")  # 输出：错误：除数不能为零
```

###### 自定义异常：继承Exception

可以通过**继承 `Exception` 类**定义自己的异常类型，用于表示业务逻辑中的特定错误：

```python
# 自定义异常类
class AgeError(Exception):
    def __init__(self, age, message="年龄必须在 0-120 之间"):
        self.age = age
        self.message = message
        super().__init__(self.message)

# 使用自定义异常
def check_age(age):
    if not 0 <= age <= 120:
        raise AgeError(age)  # 抛出自定义异常
    print("年龄有效")

try:
    check_age(150)
except AgeError as e:
    print(f"年龄错误：{e.age} 不在有效范围内，{e.message}")
```

###### 异常链：`raise ... from ...`

当在处理一个异常时抛出另一个异常，可以用 `from` 关键字**保留原始异常的上下文**，方便调试：

```python
try:
    num = int(input("输入整数: "))
except ValueError as e:
    raise RuntimeError("输入处理失败") from e  # 新异常关联原始异常
```

### 魔法方法

#### 内涵

- 加了`____`包围的方法定义为魔法方法

- 魔法方法一般由Python解释器底层调用


## Python数据结构学习

### 字典Dir

#### 字典的定义

Python的字典是使用HashMap实现的

- 键的要求：必须是Hashable的（即可以求哈希函数，元组、字符串）
- 键可以是不同数据类型
- 对值的要求：可以是不同的数据类型

我们惊讶地发现Python对于数据类型的限制相当宽松（显然是因为Python动态数据类型的特色）

#### 字典的迭代

```python
dir = {key1 : value}
for k in dir:#这样子默认迭代的是字典的键
for k in dir.values() #这样子可以在值里面迭代
for k in dir.items() #这样子得到的是键值对的元组
```

- 对于任何可迭代容器，可以使用`k in dir`判断某个元素是否**作为键**在这个容器里面
- 可以使用`k in dir.Value()`判断某个元素作为**值**是否在字典里面

```python
other_side = {"r": "l", "l": "r"}[side]
```

- 神秘小焚诀：利用这种奇奇怪怪的方式实现了类似于Switch Case的小方式

### 可迭代对象

- 可迭代对象（Iterable）：实现了迭代器 `__iter__()` 方法的对象（如列表、元组、字符串、`range` 等），可通过 `iter()` 函数获取其迭代器

- 迭代器（Iterator）：实现了 `__next__()` 方法的对象，通过 `next()` 函数逐个返回元素，直到抛出 `StopIteration` 异常表示遍历结束。

```python
lst = [1, 2, 3]
it = iter(lst)  # 获取迭代器
print(next(it))  # 输出 1
print(next(it))  # 输出 2
print(next(it))  # 输出 3
# next(it)  # 再次调用会抛出 StopIteration
```

#### 可迭代对象生成列表

Python提供的小小语法糖，可以实现类似`map`的效果

```python
my_list = [a * 2 for a in range(0,5)]
```

等价于这样子的写法：

```python
my_list = []
for a in range(0,5):  # 这里的 for 循环内部就是在使用迭代器
    my_list.append(a * 2)
```

- 可以使用`enumerate()`投入迭代器对象返回一个可以得到（下标索引,迭代器返回值）的二元组
- 可以比较方便的记录下标

## Python面向对象编程学习

我们首先假定Python有OOP

### Super关键字

Python需要手动调用父类的构造函数，具体实现使用`super`关键字

- super关键字本质是一个类，返回一个代理的`super`对象
- 这个对象的作用是「**在 MRO 序列中，找到当前类的下一个类，并代理调用其方法**」

#### MRO序列

- `super` 能工作的底层基石是 Python 的 **MRO（Method Resolution Order，方法解析顺序）**。MRO 是一个类的「继承顺序链表」，Python 使用 **C3 线性化算法** 生成这个链表，确保在多重继承中，每个类只会被调用一次

即super提供了一个父类的代理



### 虚方法

- 软约束虚方法：
  - Python没有虚方法，但是可以通过`Raise NotImplementedError`来约束子类必须重写父类的这个方法，否则就抛出异常，这样就约束了子类必须重写父类的方法
- ABC约束虚方法
  - Python 提供了 `abc` 模块（Abstract Base Class）来更严格地实现抽象方法，本质上也是基于 `raise` 的逻辑，但约束更强（**实例化子类时就报错**，而非调用方法时）

```python
from abc import ABC, abstractmethod

# 抽象基类（必须继承 ABC）
class Animal(ABC):
    # 用 @abstractmethod 装饰器标记抽象方法
    @abstractmethod
    def make_sound(self):
        # 即使写了实现，子类也必须重写（通常这里仍会加 raise 兜底）
        raise NotImplementedError("子类必须实现 make_sound 方法！")

# 正确子类：实现抽象方法
class Dog(Animal):
    def make_sound(self):
        return "汪汪汪"

# 错误子类：未实现抽象方法
class Cat(Animal):
    pass

# 测试：实例化错误子类时直接报错（比单纯 raise 更严格）
cat = Cat()  # 报错：TypeError: Can't instantiate abstract class Cat with abstract method make_sound
dog = Dog()
print(dog.make_sound())  # 正常输出：汪汪汪
```



## Python函数式编程学习

### 装饰器

#### 装饰无参数的函数

```python 
# 1. 定义装饰器函数
def log_decorator(func):
    # 内层函数：实现额外功能 + 调用原函数
    def wrapper():
        print(f"[日志] 函数 {func.__name__} 开始执行")  # 额外功能：打印日志
        result = func()  # 调用原函数
        print(f"[日志] 函数 {func.__name__} 执行结束")
        return result  # 返回原函数的执行结果
    return wrapper  # 返回内层函数

# 2. 使用装饰器（@语法糖）
@log_decorator
def say_hello():
    print("Hello, 装饰器!")
    return "执行完成"

# 3. 调用被装饰后的函数
result = say_hello()
print("返回值:", result)
```

- 在工厂的设计范式里面，我们需要定义一些工厂函数，来实现输出我们期望使用的函数
- 装饰器是一个投入函数，返回函数的函数，在函数式编程里面非常有用啊
- `@log_decorator`是语法糖，标注了这个函数经过装饰器装饰

#### 装饰带参数的函数

```PYTHON 
import functools

def log_decorator(func):
    # 使用 functools.wraps 保留原函数的元信息（如 __name__），否则 func.__name__ 会变成 wrapper
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        print(f"[日志] 函数 {func.__name__} 开始执行，参数：{args}, {kwargs}")
        result = func(*args, **kwargs)  # 传递参数给原函数
        print(f"[日志] 函数 {func.__name__} 执行结束，结果：{result}")
        return result
    return wrapper

# 装饰带参数的函数
@log_decorator
def add(a, b):
    return a + b

# 调用
print(add(2, 3))
print(add(a=5, b=7))  # 关键字参数也支持
```

- 如果被装饰的函数有参数，需要让装饰器的内层函数支持 `*args`（位置参数）和 `**kwargs`（关键字参数），保证通用性。
- 使用`@functools.wraps(func)`保留函数元信息

#### 需要参数的装饰器

```python 
import functools

# 带参数的装饰器：接收日志级别
def log_decorator(level="info"):
    # 第二层：接收被装饰函数
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            print(f"[{level.upper()}] 函数 {func.__name__} 执行，参数：{args}")
            result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

# 使用带参数的装饰器
@log_decorator(level="warning")
def delete_data(id):
    print(f"删除 ID 为 {id} 的数据")
    return "删除成功"

# 调用
delete_data(100)
```

- 使用三重嵌套，可以指定参数生成的函数的最大参数
- `@log_decorator(level="warning")` 等价于：
  1. 先执行 `log_decorator(level="warning")`，返回 `decorator` 函数；
  2. 再执行 `decorator(delete_data)`，返回 `wrapper` 函数；
  3. 最后 `delete_data = wrapper`。



装饰器与函数式编程的lambda演算和闭包息息相关，是程序语言不得不品的一环

- 装饰器依赖闭包实现
- 内层函数可以记录外部变量

~~至于内存管理？不是图灵机何来内存管理！~~





## Python项目管理学习

### 包的封装

- 可以使用`__init__.py`封装一个包，使用`__all__`封装一个包并暴露一些可以使用的外部接口

例如神经网络的封装：

```python
"""
SS-DPE networks 模块初始化
"""
from .ResNet_encoder import ResnetEncoder, resnet_multiimage_input
from .depth_decoder import DepthDecoder
from .pose_decoder import PoseDecoder
from .pose_cnn import PoseCNN
from .optical_flow_decoder import OpticalFlowDecoder

__all__ = [
    'ResnetEncoder',
    'resnet_multiimage_input',
    'DepthDecoder',
    'PoseDecoder',
    'PoseCNN',
    'OpticalFlowDecoder'
]
```

- 这里从其同级文件中导入了一些神经网络的模型，并且封装在了`__all__`里面可以直接使用

- 在同级文件下建立这个包，可以实现



## Python原生模块学习

### Python字符串处理

Python 提供了丰富的字符串处理函数和方法，以下是核心内容的分类总结：

#### 内置函数（通用函数）

- `len(s)`：返回字符串 `s` 的长度。
- `str(obj)`：将对象 `obj` 转换为字符串表示。
- `ord(c)`：返回字符 `c` 的 Unicode 码点。
- `chr(n)`：返回 Unicode 码点 `n` 对应的字符。
- `max(s)` / `min(s)`：返回字符串 `s` 中最大 / 最小的字符（按 Unicode 码点）。

#### 字符串方法（需通过 `s.方法名()` 调用）

#####  大小写转换

- `s.upper()`：将所有字符转为大写。
- `s.lower()`：将所有字符转为小写。
- `s.capitalize()`：首字母大写，其余小写。
- `s.title()`：每个单词首字母大写。
- `s.swapcase()`：大小写互换。

#####  去除空白 / 指定字符

- `s.strip([chars])`：去除两端空白（或指定字符集 `chars`）。
- `s.lstrip([chars])`：去除左端空白 / 指定字符。
- `s.rstrip([chars])`：去除右端空白 / 指定字符。

#####  查找与替换

- `s.find(sub, [start, end])`：查找子串 `sub`，返回起始索引（未找到返回 `-1`）。
- `s.index(sub, [start, end])`：类似 `find`，但未找到时抛出 `ValueError`。
- `s.count(sub, [start, end])`：统计子串 `sub` 出现的次数。
- `s.replace(old, new, [count])`：将 `old` 替换为 `new`，`count` 限制替换次数（默认全部）。

##### 分割与连接

- `s.split([sep], [maxsplit])`：按 `sep` 分割字符串（默认按空白字符），`maxsplit` 限制分割次数。
- `s.rsplit([sep], [maxsplit])`：从右侧开始分割。
- `s.splitlines([keepends])`：按行分割，`keepends=True` 保留换行符。
- `sep.join(iterable)`：用 `sep` 连接可迭代对象（如列表）中的字符串元素。

##### 判断类（返回布尔值）

- `s.isalpha()`：是否全为字母。
- `s.isdigit()`：是否全为数字（0-9）。
- `s.isalnum()`：是否为字母或数字。
- `s.isspace()`：是否全为空白字符。
- `s.startswith(prefix, [start, end])`：是否以 `prefix` 开头。
- `s.endswith(suffix, [start, end])`：是否以 `suffix` 结尾。

##### 格式化与对齐

- `s.format(*args, **kwargs)`：通过 `{}` 占位符格式化字符串。
- `s.center(width, [fillchar])`：居中对齐，`fillchar` 为填充字符（默认空格）。
- `s.ljust(width, [fillchar])`：左对齐。
- `s.rjust(width, [fillchar])`：右对齐。
- `s.zfill(width)`：左侧补 `0` 至指定宽度。

#### 编码与解码

- `s.encode([encoding], [errors])`：将字符串编码为字节串（默认 `utf-8`）。
- `b.decode([encoding], [errors])`：将字节串 `b` 解码为字符串（`bytes` 类型的方法）。

### OS板块

`os` 模块是 Python 与操作系统交互的核心库，提供了大量文件 / 目录管理、进程控制、环境变量等功能。

方法总结：

#### 文件管理

##### 文件路径操作（os.path）

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.path.abspath(path)</code></td><td>返回路径的<strong>绝对路径</strong>（如 <code>os.path.abspath("file.txt")</code>）。</td></tr><tr><td><code>os.path.basename(path)</code></td><td>返回路径的<strong>文件名部分</strong>（如 <code>os.path.basename("/a/b/c.txt")</code> → <code>"c.txt"</code>）。</td></tr><tr><td><code>os.path.dirname(path)</code></td><td>返回路径的<strong>目录部分</strong>（如 <code>os.path.dirname("/a/b/c.txt")</code> → <code>"/a/b"</code>）。</td></tr><tr><td><code>os.path.exists(path)</code></td><td>判断路径<strong>是否存在</strong>（返回 <code>True</code>/<code>False</code>）。</td></tr><tr><td><code>os.path.isfile(path)</code></td><td>判断是否为<strong>文件</strong>。</td></tr><tr><td><code>os.path.isdir(path)</code></td><td>判断是否为<strong>目录</strong>。</td></tr><tr><td><code>os.path.join(path, *paths)</code></td><td>智能拼接路径（见上文示例）。</td></tr><tr><td><code>os.path.split(path)</code></td><td>分割路径为 <code>(目录, 文件名)</code> 元组（如 <code>os.path.split("/a/b/c.txt")</code> → <code>("/a/b", "c.txt")</code>）。</td></tr><tr><td><code>os.path.splitext(path)</code></td><td>分割路径为 <code>(文件名, 扩展名)</code> 元组（如 <code>os.path.splitext("c.txt")</code> → <code>("c", ".txt")</code>）。</td></tr><tr><td><code>os.path.getsize(path)</code></td><td>返回文件大小（字节）。</td></tr></tbody></table>

##### 文件/目录操作

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.listdir(path=".")</code></td><td>返回指定目录下的<strong>所有文件和目录名列表</strong>（默认当前目录）。</td></tr><tr><td><code>os.mkdir(path)</code></td><td>创建<strong>单级目录</strong>（若目录已存在则报错）。</td></tr><tr><td><code>os.makedirs(path)</code></td><td>创建<strong>多级目录</strong>（递归创建，如 <code>os.makedirs("a/b/c")</code>）。</td></tr><tr><td><code>os.remove(path)</code></td><td>删除<strong>文件</strong>（不能删除目录）。</td></tr><tr><td><code>os.rmdir(path)</code></td><td>删除<strong>单级空目录</strong>（目录非空则报错）。</td></tr><tr><td><code>os.removedirs(path)</code></td><td>递归删除<strong>多级空目录</strong>（如 <code>os.removedirs("a/b/c")</code>）。</td></tr><tr><td><code>os.rename(src, dst)</code></td><td>重命名文件 / 目录（<code>src</code>→<code>dst</code>）。</td></tr><tr><td><code>os.replace(src, dst)</code></td><td>强制替换文件 / 目录（若<code>dst</code>存在则覆盖）。</td></tr><tr><td><code>os.getcwd()</code></td><td>返回当前工作目录的绝对路径（如 <code>os.getcwd()</code> → <code>"/home/user"</code>）。</td></tr><tr><td><code>os.chdir(path)</code></td><td>切换当前工作目录到 <code>path</code>（如 <code>os.chdir("/home/user/project")</code>）。</td></tr></tbody></table>

#### 进程管理

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.system(command)</code></td><td>执行<strong>系统命令</strong>（如 <code>os.system("ls -l")</code>，返回命令退出码）。</td></tr><tr><td><code>os.popen(command)</code></td><td>执行系统命令并返回<strong>文件对象</strong>（可读取命令输出，如 <code>os.popen("ls").read()</code>）。</td></tr><tr><td><code>os.getpid()</code></td><td>返回当前进程的<strong>PID</strong>（进程 ID）。</td></tr><tr><td><code>os.getppid()</code></td><td>返回父进程的<strong>PID</strong>。</td></tr><tr><td><code>os.kill(pid, signal)</code></td><td>向指定 PID 进程发送信号（如 <code>os.kill(1234, 9)</code> 强制终止进程）。</td></tr></tbody></table>

#### 环境变量管理

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.environ</code></td><td>字典对象，包含<strong>所有环境变量</strong>（如 <code>os.environ["PATH"]</code>）。</td></tr><tr><td><code>os.getenv(key, default=None)</code></td><td>获取指定环境变量的值（不存在则返回<code>default</code>）。</td></tr><tr><td><code>os.putenv(key, value)</code></td><td>设置环境变量（注意：部分系统不生效，推荐直接修改 <code>os.environ</code>）。</td></tr><tr><td><code>os.unsetenv(key)</code></td><td>删除环境变量（同样推荐修改 <code>os.environ</code>）。</td></tr></tbody></table>

#### 常用属性与方法

<table><thead><tr><th>方法 / 属性</th><th>功能说明</th></tr></thead><tbody><tr><td><code>os.name</code></td><td>返回操作系统名称（<code>"nt"</code>→Windows，<code>"posix"</code>→Unix/Linux/macOS）。</td></tr><tr><td><code>os.sep</code></td><td>路径分隔符（Windows→<code>\</code>，Unix→<code>/</code>）。</td></tr><tr><td><code>os.linesep</code></td><td>行终止符（Windows→<code>\r\n</code>，Unix→<code>\n</code>）。</td></tr><tr><td><code>os.stat(path)</code></td><td>获取文件 / 目录的<strong>状态信息</strong>（如大小、修改时间等）。</td></tr><tr><td><code>os.utime(path, times)</code></td><td>修改文件的<strong>访问时间和修改时间</strong>。</td></tr></tbody></table>

#### 工作流

##### 智能路径拼接

- 通过 `os.path.dirname` + `os.path.join` 实现**跨平台的安全路径拼接**

```python
 fpath = os.path.join(os.path.dirname(__file__), "splits", self.opt.split, "phantom_all_{}_fw.txt")
```

- `os.path.join`可以实现文件路径的智能拼接：自动略去分隔符，适配不同系统 

- 魔法属性`__file__`可以获得当前运行Python脚本的路径（包含文件）
  - 可以使用`{}`+`format`格式化更改字符串

- 字符串方法：`str.format()`自动替换字符串的内容，实现字符串的格式化输出（可以加控制字符）

##### 打开文件与智能分割字符串

```python
def readlines(filename):
    """
    读取文本文件，返回去除换行符的行列表
    :param filename: 文件路径
    :return: 行内容列表
    """
    with open(filename, 'r') as f:
        # read().splitlines() 比 f.readlines() 更方便，因为会自动去掉 \n
        lines = f.read().splitlines()
    return lines
```

- **`with open(...) as f`**：Python 的上下文管理器，自动处理文件的打开和关闭，避免忘记关闭文件导致资源泄漏
- **`f.read().splitlines()`**：
  - `f.read()`：一次性读取文件全部内容为一个字符串；
  - `.splitlines()`：按换行符（`\n` 或 `\r\n`）分割字符串，并自动去掉每行末尾的换行符。
  - 对比：如果用 `f.readlines()`，返回的列表中每个元素会保留末尾的 `\n`，需要额外处理。

### IO板块

Python的IO流主要是对文件的IO流

#### open()函数与文件对象

`open()` 用于打开文件并返回**文件对象**，语法如下：

```python
f = open(file, mode='r', encoding=None)
```

- `file`：文件路径（相对或绝对路径）。
- `mode`：文件打开模式（如读、写、追加等）。
- `encoding`：文件编码（如 `'utf-8'`，处理中文时建议指定）。

<table><thead><tr><th>模式</th><th>说明</th><th>注意</th></tr></thead><tbody><tr><td><code>'r'</code></td><td>只读</td><td>文件必须存在，否则报错。</td></tr><tr><td><code>'w'</code></td><td>只写</td><td>文件不存在则创建；存在则<strong>覆盖</strong>原内容。</td></tr><tr><td><code>'a'</code></td><td>追加</td><td>文件不存在则创建；存在则在<strong>末尾追加</strong>内容。</td></tr><tr><td><code>'r+'</code></td><td>读写</td><td>可读可写，文件必须存在。</td></tr><tr><td><code>'w+'</code></td><td>读写</td><td>可读可写，文件不存在则创建，存在则覆盖。</td></tr><tr><td><code>'a+'</code></td><td>读写</td><td>可读可写，文件不存在则创建，写入时追加到末尾。</td></tr></tbody></table>

注：加 `'b'` 表示二进制模式（如 `'rb'`、`'wb'`），用于处理非文本文件（图片、视频等）

#### 文件对象的行为

##### 读文件（模式需含 `'r'`）

- `f.read()`：一次性读取**全部内容**，返回字符串。
- `f.readline()`：读取**一行**内容（包括换行符 `\n`）。
- `f.readlines()`：读取所有行，返回**列表**（每行是一个元素，含 `\n`）。

```python
with open('data.txt', 'r', encoding='utf-8') as f:
    content = f.read()  # 读取全部内容
    print(content)
```

#####  写文件（模式需含 `'w'`/`'a'`）

- `f.write(s)`：将字符串 `s` 写入文件（**不会自动加换行**，需手动加 `\n`）。
- `f.writelines(lines)`：将字符串列表 `lines` 写入文件（同样不会自动加换行）。

```python
with open('output.txt', 'w', encoding='utf-8') as f:
    f.write('第一行\n')
    f.write('第二行\n')
```

##### 安全关闭文件：`with` 语句

文件操作后需调用 `f.close()` 关闭文件，否则可能导致资源泄漏。更推荐用 **`with` 语句**，它会在代码块结束后**自动关闭文件**（即使发生异常也能安全关闭）。

- `with` 方式（推荐）：

  ```
  with open('file.txt', 'w') as f:
      f.write('hello')
  # 离开 with 块，文件自动关闭
  ```



- 文件对象是一个实现了获取迭代器方法的可迭代对象
- 迭代器返回的每一个迭代对象是按照换行符分割的文本字符串

### Threading板块

`threading` 是 Python 标准库中用于**多线程编程**的核心模块，通过创建多个线程并发执行任务，提升程序在 I/O 密集型场景（如网络请求、文件读写）下的效率。


#### 核心背景：GIL（全局解释器锁）
- CPython 解释器中存在 GIL，同一时刻**仅允许一个线程执行 Python 字节码**，因此多线程无法实现真正的“并行计算”（仅能“并发”）。
- 适用场景：**I/O 密集型任务**（线程等待 I/O 时会释放 GIL，让其他线程执行）；
- 不适用场景：**CPU 密集型任务**（建议使用 `multiprocessing` 多进程模块）。


#### 线程创建与启动
通过 `threading.Thread` 类创建线程，核心参数：
- `target`：线程执行的目标函数；
- `args`/`kwargs`：传递给目标函数的参数（元组/字典）；
- `name`：线程名称（可选）。

##### 方式1：直接实例化 `Thread`
```python
import threading
import time

def task(name, delay):
    for i in range(3):
        print(f"线程 {name} 执行，第 {i+1} 次")
        time.sleep(delay)

# 创建线程
t1 = threading.Thread(target=task, args=("A", 1), name="Thread-A")
t2 = threading.Thread(target=task, args=("B", 0.5), name="Thread-B")

# 启动线程
t1.start()
t2.start()

print("主线程执行完毕")
```

##### 方式2：继承 `Thread` 类，重写 `run()` 方法
```python
import threading
import time

class MyThread(threading.Thread):
    def __init__(self, name, delay):
        super().__init__(name=name)
        self.delay = delay

    def run(self):
        # 线程执行的逻辑写在 run() 中
        for i in range(3):
            print(f"线程 {self.name} 执行，第 {i+1} 次")
            time.sleep(self.delay)

t1 = MyThread("A", 1)
t2 = MyThread("B", 0.5)
t1.start()
t2.start()
```


#### 线程常用方法与属性
| 方法/属性                    | 功能说明                                                   |
| ---------------------------- | ---------------------------------------------------------- |
| `t.start()`                  | 启动线程（调用 `run()` 方法），**每个线程只能调用一次**    |
| `t.run()`                    | 线程执行的逻辑（直接调用不会启动新线程，仅在当前线程执行） |
| `t.join([timeout])`          | 等待线程 `t` 执行完毕（`timeout` 为最大等待秒数）          |
| `t.is_alive()`               | 判断线程是否存活（返回 `True`/`False`）                    |
| `t.name`                     | 线程名称                                                   |
| `t.ident`                    | 线程 ID（操作系统分配的唯一标识符）                        |
| `threading.current_thread()` | 获取当前执行的线程对象                                     |

示例：`join()` 等待线程结束
```python
import threading
import time

def task():
    time.sleep(1)
    print("子线程执行完毕")

t = threading.Thread(target=task)
t.start()
t.join()  # 主线程等待 t 执行完毕
print("主线程执行完毕")  # 等子线程结束后才会打印
```


#### 线程同步：锁（Lock）
多线程共享全局变量时，可能因 GIL 切换导致**竞争条件**（数据不一致），需用 `threading.Lock` 保证同一时刻仅一个线程操作共享数据。

##### 基本使用
```python
import threading

# 共享变量
count = 0
lock = threading.Lock()  # 创建锁

def add():
    global count
    for _ in range(100000):
        lock.acquire()  # 获取锁（若锁被占用则阻塞）
        try:
            count += 1
        finally:
            lock.release()  # 释放锁（务必执行，避免死锁）

t1 = threading.Thread(target=add)
t2 = threading.Thread(target=add)
t1.start()
t2.start()
t1.join()
t2.join()
print(count)  # 加锁后结果稳定为 200000，不加锁可能小于 200000
```

##### 用 `with` 语句简化锁操作
`with` 会自动调用 `acquire()` 和 `release()`，更安全：
```python
def add():
    global count
    for _ in range(100000):
        with lock:  # 自动获取/释放锁
            count += 1
```


#### 守护线程（Daemon Thread）
守护线程是“后台线程”，**主线程结束时，守护线程会被强制终止**（无论是否执行完毕）。通过 `daemon=True` 或 `setDaemon(True)` 设置。

```python
import threading
import time

def daemon_task():
    while True:
        print("守护线程运行中...")
        time.sleep(1)

t = threading.Thread(target=daemon_task, daemon=True)
t.start()
time.sleep(2)
print("主线程结束，守护线程将被终止")
```
注：守护线程中避免执行需要安全关闭的操作（如文件写入）。


#### 线程通信：队列（Queue）
线程间传递数据推荐使用 `queue.Queue`（线程安全的队列），无需手动加锁。

示例：生产者-消费者模型
```python
import threading
import queue
import time

q = queue.Queue(maxsize=5)  # 最大容量为5的队列

def producer():
    for i in range(5):
        q.put(i)
        print(f"生产者放入数据：{i}")
        time.sleep(0.5)

def consumer():
    while True:
        data = q.get()
        print(f"消费者取出数据：{data}")
        q.task_done()  # 标记任务完成

# 启动线程
t_producer = threading.Thread(target=producer)
t_consumer = threading.Thread(target=consumer, daemon=True)
t_producer.start()
t_consumer.start()
t_producer.join()
q.join()  # 等待队列中所有任务处理完毕
print("所有数据处理完毕")
```

- **这里的生产者-消费者模型类似生物学中对生态系统的生产者-消费者建模，只不过生物学中在生命系统间流动的能量，这里流动的是信息、任务**

#### 其他同步工具（扩展）

| 工具类                | 功能说明                                                 |
| --------------------- | -------------------------------------------------------- |
| `threading.RLock`     | 可重入锁（允许同一线程多次获取锁，需对应多次释放）       |
| `threading.Condition` | 条件变量（实现更复杂的线程同步，如“等待-通知”模式）      |
| `threading.Semaphore` | 信号量（限制同时执行的线程数量，如连接池）               |
| `threading.Event`     | 事件（线程间传递信号，如一个线程触发事件，其他线程等待） |

### argparse板块

`argparse` 是 Python 标准库中用于**解析命令行参数**的核心模块，可快速构建用户友好的命令行接口，自动生成帮助文档与错误提示。

#### 核心使用流程

1. **创建解析器**：`argparse.ArgumentParser(description="程序描述")`
2. **添加参数**：`parser.add_argument(...)`
3. **解析参数**：`args = parser.parse_args()`

#### `add_argument()` 关键参数

| 参数         | 功能说明                                                     |
| ------------ | ------------------------------------------------------------ |
| `name/flags` | 位置参数名（如 `'input'`）或选项（如 `'-i', '--input'`）     |
| `action`     | 参数动作（如 `'store'`存值、`'store_true'`/`'store_false'`存布尔值） |
| `nargs`      | 参数值数量（如 `'+'`≥1个、`'*'`≥0个、`'?'`0或1个）           |
| `default`    | 参数默认值                                                   |
| `type`       | 参数类型转换（如 `int`、`float`、`open`）                    |
| `choices`    | 参数允许值集合（如 `choices=['A', 'B']`）                    |
| `required`   | 可选参数是否必填（`True`/`False`）                           |
| `help`       | 参数帮助文本                                                 |
| `dest`       | 解析后属性名（如 `dest='output_path'`）                      |

#### 常见参数类型

##### 1. 位置参数
按顺序传递，无需前缀：
```python
import argparse
parser = argparse.ArgumentParser(description="计算平方")
parser.add_argument("num", type=int, help="输入整数")
args = parser.parse_args()
print(args.num ** 2)
```
运行：`python script.py 5` → 输出 `25`

##### 2. 可选参数
以 `-`/`--` 开头，顺序灵活：
```python
import argparse
parser = argparse.ArgumentParser(description="问候程序")
parser.add_argument("-n", "--name", default="World", help="姓名")
parser.add_argument("-v", "--verbose", action="store_true", help="详细模式")
args = parser.parse_args()
greeting = f"Hello, {args.name}!"
print(f"[详细] {greeting}" if args.verbose else greeting)
```
运行：`python script.py -n Alice -v` → `[详细] Hello, Alice!`

#### 子命令（Subparsers）
实现类似 `git commit`/`git push` 的层级命令：
```python
import argparse
parser = argparse.ArgumentParser(description="简易工具")
subparsers = parser.add_subparsers(dest="cmd")

# 子命令：add
add_parser = subparsers.add_parser("add", help="添加文件")
add_parser.add_argument("file", help="文件名")

# 子命令：commit
commit_parser = subparsers.add_parser("commit", help="提交")
commit_parser.add_argument("-m", required=True, help="提交信息")

args = parser.parse_args()
if args.cmd == "add":
    print(f"添加文件：{args.file}")
elif args.cmd == "commit":
    print(f"提交：{args.m}")
```
运行：`python script.py commit -m "init"` → `提交：init`

#### 实用特性
- **自动帮助**：通过 `-h`/`--help` 查看生成的帮助文档；
- **错误提示**：参数无效时自动输出清晰错误信息（如类型错误、缺失必填项）。



