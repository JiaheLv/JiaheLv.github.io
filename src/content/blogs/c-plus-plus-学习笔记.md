---
title: C++ 学习笔记
pubDate: 2026-08-14
updateDate: 2026-08-14
description: 主要记录个人对于C++编程语言的学习
heroImage: ""
tags:
  - 计算机
  - 编程语言
  - Cpp
categories:
  - 笔记
subject: 计算机
location: Haikou, China
draft: true
---
## 基本数据类型

|                                            类型                                             |                   描述                    | 字节  | 数值范围 |
| :---------------------------------------------------------------------------------------: | :-------------------------------------: | :-: | :--: |
|                                    (signed) int signed                                    |                  正、负整数                  |  4  |      |
|                                   (signed) short (int)                                    |                   短整型                   |  2  |      |
|                                    (signed) long (int)                                    |                   长整型                   |  4  |      |
|                                 (signed) long long (int)                                  |                  超长整型                   |  8  |      |
| unsigned (int)<br>unsigned short (int)<br>unsigned long (int)<br>unsigned long long (int) |              将以上类型限制为大于0的值              |     |      |
|                                           float                                           |                 单精度浮点型                  |     |      |
|                                          double                                           |                 双精度浮点型                  |     |      |
|                                        long double                                        |                 长双精度浮点型                 |     |      |
|                           char<br>signed char<br>unsigned char                            |                   字符                    |     |      |
|                              char8_t<br>char16_t<br>char32_t                              | n 位 UTF-n 编码的Unicode 字符，n 可以是 8、16 或 32 |     |      |
|                                          wchar_t                                          |             单个宽字符;大小取决于编译器              |     |      |
|                                           bool                                            |           布尔类型，可能值为true或false           |     |      |

## 复合数据类型

复合数据类型（Compound Types）是由其他类型组合或派生而来的类型。按 C++ 的类型分类，主要包括数组、函数、指针、指向成员的指针、引用、枚举、类和联合体。`std::string`、`std::vector` 等是类类型，而不是语言内建的独立类型类别。

### 数组

数组用于存储**固定大小**、类型相同的元素的集合，元素在内存中连续存放。

#### 声明与初始化

```cpp
// 声明一个包含 5 个 int 的数组
int numbers[5];

// 声明并初始化
int numbers[5] { 1, 2, 3, 4, 5 };

// 省略大小：由初始化列表推导
int numbers[] { 1, 2, 3, 4, 5 };

// 部分初始化：剩余元素默认初始化为 0
int numbers[5] { 1, 2 };

// 初始化列表长度不能超过数组大小
// int numbers[2] { 1, 2, 3 };  // 错误！
```

数组的大小必须是**编译期常量**，不能是变量。

```cpp
int n { 5 };
int arr[n];  // 错误！n 不是编译期常量
```

#### 访问元素

数组下标从 0 开始：

```cpp
int numbers[5] { 1, 2, 3, 4, 5 };
numbers[0] = 10;                       // 修改第一个元素
std::println("{}", numbers[2]);        // 输出 3
```

#### 遍历数组

```cpp
// 使用范围 for 循环（C++11 起）
for (int value : numbers) {
    std::println("{}", value);
}

// 修改元素需使用引用
for (int& value : numbers) {
    value *= 2;
}
```

#### 获取数组大小

```cpp
std::size_t size { std::size(numbers) };            // C++17 推荐
// 或者
std::size_t size { sizeof(numbers) / sizeof(numbers[0]) };
```

#### 多维数组

```cpp
int matrix[3][4] {
    { 1, 2, 3, 4 },
    { 5, 6, 7, 8 },
    { 9, 10, 11, 12 }
};
std::println("{}", matrix[1][2]);  // 输出 7
```

#### std::array（现代 C++ 推荐）

`std::array` 是固定大小的数组容器，提供了更安全、更方便的接口：

```cpp
#include <array>

std::array<int, 5> arr { 1, 2, 3, 4, 5 };
arr.size();        // 获取大小
arr.at(2);         // 带边界检查的访问
arr.front();       // 第一个元素
arr.back();        // 最后一个元素
```

注意：C 风格数组本身是对象，但没有成员函数；作为函数形参或传给大多数函数时，数组表达式会**退化为指向首元素的指针**，丢失长度信息，因此常配合 `std::span`（C++20）或模板按引用传递大小。

#### std::vector（动态数组）

`std::vector` 是连续存储、大小可变的序列容器，适合元素数量在运行时变化的场景：

```cpp
#include <vector>

std::vector<int> values { 1, 2, 3 };
values.push_back(4);                  // 末尾添加元素
values.resize(10);                    // 调整元素数量
values.reserve(100);                  // 预留容量，不改变 size()
std::println("{} {}", values.size(), values.capacity());
```

`size()` 表示当前元素数量，`capacity()` 表示无需重新分配即可容纳的数量。重新分配可能使已有的指针、引用和迭代器失效；需要边界检查时使用 `at()`。

### 函数类型

函数类型由返回类型和参数类型决定。函数本身不能被复制，函数名在多数表达式中会转换为指向该函数的指针。

#### 函数声明与调用

```cpp
int add(int left, int right) {
    return left + right;
}

int result { add(1, 2) };
```

#### 函数指针

函数指针保存函数的地址，可以指向签名匹配的函数：

```cpp
int (*operation)(int, int) { add };
std::println("{}", operation(2, 3));
```

`using` 可以让复杂的函数指针声明更易读：

```cpp
using BinaryOperation = int(int, int);
using BinaryOperationPointer = BinaryOperation*;

BinaryOperationPointer operation { add };
```

#### std::function 与 lambda

`std::function` 可以保存函数、函数指针、函数对象和 lambda，但可能产生额外开销；不需要类型擦除时，通常优先使用模板或 `auto`：

```cpp
#include <functional>

std::function<int(int, int)> operation { [](int a, int b) {
    return a * b;
} };
std::println("{}", operation(2, 3));
```

lambda 表达式可以捕获外部变量。按引用捕获时，必须保证被捕获对象的生命周期长于 lambda 的使用时间，否则会产生悬垂引用。

#### 函数参数

函数参数可以是值、指针、引用或函数指针。函数类型作为参数时会自动调整为函数指针类型：

```cpp
void apply(int value, int transform(int)) {
    std::println("{}", transform(value));
}
```

### 指向成员的指针

指向成员的指针保存的是类的非静态数据成员或非静态成员函数在类中的成员信息。它不是普通对象指针，必须结合具体对象使用。

#### 指向数据成员

```cpp
struct Point {
    int x { 0 };
    int y { 0 };
};

int Point::* member { &Point::x };
Point point { 1, 2 };
point.*member = 10;                   // 通过对象访问成员

Point* pointer { &point };
pointer->*member = 20;                // 通过对象指针访问成员
```

#### 指向成员函数

```cpp
struct Calculator {
    int add(int a, int b) const { return a + b; }
};

using MemberFunction = int (Calculator::*)(int, int) const;
MemberFunction function { &Calculator::add };
Calculator calculator;
std::println("{}", (calculator.*function)(1, 2));
```

指向成员的指针不等同于普通地址，不能直接解引用；访问时必须使用 `.*` 或 `->*`。

### 枚举

枚举类型用一组命名常量表示有限的取值集合。枚举变量不会自动转换为整数，使用 `enum class` 可以避免枚举项泄漏到外层作用域和不同枚举之间发生冲突。

#### 无作用域枚举

```cpp
enum Color { Red, Green, Blue };

Color color { Red };
int value { color };                // 可以隐式转换为 int
```

无作用域枚举的枚举项会进入外层作用域；可以显式指定底层类型和枚举值：

```cpp
enum Status : unsigned char {
    Ok = 0,
    NotFound = 404
};
```

#### 有作用域枚举

```cpp
enum class HttpStatus : int {
    Ok = 200,
    NotFound = 404
};

HttpStatus status { HttpStatus::Ok };
if (status == HttpStatus::Ok) {
    // 枚举项通过枚举类型限定
}
```

`enum class` 的值不能隐式转换为整数，需要显式转换：

```cpp
int code { static_cast<int>(status) };
```

枚举的底层类型通常是整数类型。只有在枚举定义已经可见，并且值适合底层类型时，才应将整数转换为枚举；外部输入转换前应先验证取值范围。

### 字符串

#### C 风格字符串

C 风格字符串是以空字符 `'\0'` 结尾的字符数组：

```cpp
char str[] { "Hello" };       // 实际包含 6 个字符（含 '\0'）
const char* str { "World" };
```

#### std::string（现代 C++ 推荐）

`std::string` 位于 `<string>` 头文件，是动态增长的字符容器：

```cpp
#include <string>

std::string s1 { "Hello" };
std::string s2 { "World" };
```

##### 常用操作

```cpp
// 拼接
std::string s { "Hello" };
s += " World";                          // "Hello World"
std::string s2 { s + "!" };

// 长度
s.size();                               // 或 s.length()

// 访问
s[0];                                   // 不检查越界
s.at(0);                                // 带边界检查
s.front();  s.back();                   // 首尾字符

// 查找
if (s.find("World") != std::string::npos) {
    // 找到了，find 返回下标；找不到返回 std::string::npos
}

// 子串
std::string sub { s.substr(0, 5) };     // "Hello"

// 比较
s == "Hello World";                     // 支持直接与字符串比较
s.compare("Hello");                     // 返回 <0、0、>0

// 插入、删除、替换
s.insert(5, " Beautiful");
s.erase(5, 10);
s.replace(0, 5, "Hi");

// 数值与字符串互转
int n { std::stoi("42") };
std::string str { std::to_string(3.14) };
```

#### std::string_view（C++17）

`std::string_view` 是对字符串的**只读视图**，不拥有数据，零拷贝，适合作为只读参数：

```cpp
#include <string_view>

void print(std::string_view sv) {
    std::println("{}", sv);
}

std::string s { "Hello" };
print(s);                 // 隐式转换，无拷贝
```

注意：`string_view` 不保证以 `'\0'` 结尾，且它指向的数据必须比视图本身存活得更久。

### 指针

指针保存的是另一个对象的**内存地址**。

#### 声明与基本操作

```cpp
int value { 42 };
int* ptr { &value };        // & 取地址操作符
std::println("{}", *ptr);   // * 解引用操作符，输出 42

*ptr = 100;                 // 通过指针修改原对象
```

#### 空指针

```cpp
int* ptr { nullptr };       // C++11 起使用 nullptr，不要使用 NULL 或 0
if (ptr != nullptr) {
    // 安全使用
}
```

#### 指针与数组

数组名可隐式退化为指向首元素的指针：

```cpp
int arr[] { 1, 2, 3 };
int* ptr { arr };           // 等价于 &arr[0]
ptr[1];                     // 2
```

#### 指针运算

```cpp
int arr[] { 10, 20, 30 };
int* ptr { arr };
ptr++;                      // 指向下一个元素（偏移 sizeof(int) 字节）
ptr + 1;                    // 指向下一个元素
ptr - 1;                    // 指向前一个元素
```

#### const 与指针

```cpp
const int* p1;              // 指向 const 的指针：不能通过 p1 修改指向的值，但可以改指向
int* const p2;              // const 指针：不能修改 p2 本身，但可以修改指向的值
const int* const p3;        // 两者都不能修改
```

#### 动态内存与智能指针（现代 C++ 推荐）

```cpp
#include <memory>

// 独占所有权
std::unique_ptr<int> uptr { std::make_unique<int>(42) };

// 共享所有权
std::shared_ptr<int> sptr { std::make_shared<int>(42) };

// 弱引用，避免循环引用
std::weak_ptr<int> wptr { sptr };
```

现代 C++ 应优先使用智能指针，避免裸指针 `new`/`delete`，以防范内存泄漏与悬垂指针。

#### 指针的有效性

解引用空指针、悬垂指针或未初始化指针都是未定义行为。指针算术只能在同一个数组对象（或其尾后位置）范围内进行，不能把任意整数地址当作可访问的对象地址。

### 引用

引用（Reference）是已存在对象的**别名**，必须在声明时初始化，且**不能重新绑定**。

#### 基本使用

```cpp
int value { 42 };
int& ref { value };         // ref 是 value 的别名
ref = 100;                  // value 变为 100
```

#### 引用 vs 指针

|        对比项        |     引用      |        指针        |
| :----------------: | :----------: | :--------------: |
|     必须初始化      |      是      |        否         |
|     能否重新绑定      |      否      |        是         |
|     是否可以为空      |      否      | 是（nullptr） |
|     是否需要解引用      | 否，直接使用 |      是（*）       |
|   能否进行指针运算    |      否      |        是         |

#### 引用作为函数参数（避免拷贝）

```cpp
void swap(int& a, int& b) {
    int temp { a };
    a = b;
    b = temp;
}
```

#### const 引用

`const 引用` 可以绑定到临时对象，常用于只读参数，可接受字面量和右值：

```cpp
void print(const std::string& s) {
    std::println("{}", s);
}
print("Hello");   // 允许：绑定到临时对象
```

引用本身没有“空引用”或“重新绑定”操作。不要通过返回局部变量的引用，或保存已销毁临时对象的引用来延长对象生命周期；这会产生悬垂引用。

#### 右值引用与移动语义（C++11）

```cpp
int&& rref { 42 };              // 右值引用，只能绑定右值

// 移动构造函数示例
class MyClass {
public:
    MyClass(MyClass&& other) noexcept { /* 转移资源而非拷贝 */ }
};

std::vector<int> v1 { 1, 2, 3 };
std::vector<int> v2 { std::move(v1) };   // 转移而非深拷贝
```

`std::move()` 将左值转换为右值，从而触发移动语义而不是深拷贝，可显著减少大对象的拷贝开销。

### 结构体

结构体（struct）用于将不同类型的成员组合成一个整体。

#### 声明与定义

```cpp
struct Point {
    double x;
    double y;
};

Point p { 1.0, 2.0 };   // 聚合初始化
p.x = 3.0;              // 成员访问
```

#### 默认成员初始化（C++11）

```cpp
struct Point {
    double x { 0.0 };
    double y { 0.0 };
};
Point p;   // x、y 默认为 0.0
```

#### 成员函数

```cpp
struct Point {
    double x { 0.0 };
    double y { 0.0 };

    double distance() const {
        return std::sqrt(x * x + y * y);
    }
};
```

#### 操作符重载

```cpp
struct Point {
    double x { 0.0 };
    double y { 0.0 };

    Point operator+(const Point& other) const {
        return { x + other.x, y + other.y };
    }
    // C++20 可自动生成比较操作符
    auto operator<=>(const Point&) const = default;
};
```

#### 位域

```cpp
struct Flags {
    unsigned int read  : 1;   // 仅占 1 位
    unsigned int write : 1;
    unsigned int exec  : 1;
};
```

#### 内存对齐

结构体大小可能大于成员大小之和，因为编译器会进行**内存对齐**以提升访问效率：

```cpp
struct A {
    char c;      // 1 字节
    int  i;      // 4 字节（对齐到 4 字节边界）
};               // sizeof(A) 通常为 8，而非 5
```

#### struct vs class

在 C++ 中，`struct` 与 `class` 几乎等价，唯一区别是**默认访问权限**：`struct` 默认为 `public`，`class` 默认为 `private`。

### 联合体

联合体（union）的**所有成员共享同一块内存**，其大小等于最大成员的大小。

#### 基本使用

```cpp
union Value {
    int    i;
    double d;
    char   c;
};

Value v;
v.i = 42;        // 激活 int 成员
std::println("{}", v.i);

v.d = 3.14;      // 激活 double 成员，会覆盖之前写入的字节
```

#### 特性与注意事项

- 同一时刻只能激活**一个**成员，写入一个成员会覆盖其他成员的字节。
- 联合体的大小等于**最大成员**的大小（可能存在对齐填充）。
- 读取当前未被激活的成员通常会产生未定义行为；某些实现允许通过不同成员检查对象表示，但这不是可移植的类型转换方式。
- 联合体可以声明具有非平凡构造、析构或赋值操作的成员，但此时相关的特殊成员函数可能被隐式删除，通常需要手动管理当前激活的成员和生命周期。
- 如果成员是类类型，不能用普通赋值语句随意切换成员；应通过显式构造和析构，或直接使用 `std::variant`。

#### 匿名联合体

```cpp
struct Widget {
    int type;
    union {
        int    ivalue;
        double dvalue;
    };            // 匿名联合体：成员可以直接访问
};

Widget w;
w.ivalue = 10;    // 无需通过 w.union_name.ivalue
```

#### 判别式联合（Tagged Union）

手动记录当前激活了哪个成员，提高安全性：

```cpp
struct Variant {
    enum class Type { Int, Double } type;
    union {
        int    ivalue;
        double dvalue;
    };
};
```

#### std::variant（现代 C++ 推荐）

C++17 提供了类型安全的 `std::variant`，自动追踪当前持有的类型：

```cpp
#include <variant>

std::variant<int, double, std::string> v;
v = 42;              // 持有 int
v = 3.14;            // 持有 double
v = std::string { "Hello" };  // 持有 string

if (std::holds_alternative<int>(v)) {
    std::println("{}", std::get<int>(v));
}
// std::visit 可基于当前持有的类型自动分派
std::visit([](auto&& value) {
    std::println("{}", value);
}, v);
```

在绝大多数场景下，应优先使用 `std::variant` 而不是裸 `union`。


## 操作符

### 算数操作符（按运算优先级排序）

1. ++ −− (后置)
2. ! ++ −− (前置)
3. \* / %
4. \+ −
5. << >>
6. &
7. ^
8. |
9. = += -= *= /= %= &= |= ^= <<= >>=

### 逻辑操作符

|    操作符    |               描述               |
| :-------: | :----------------------------: |
| < <= >= > |   确定左边是否小于、小于或等于、大于或大于或等于右边。   |
|    ==     |          确定左边是否等于右边。           |
|    !=     |          确定左边是否不等于右边。          |
|    <=>    | 三向比较操作符，也称为太空飞船操作符。用来确定两个值的顺序。 |
|     !     |              逻辑非。              |
|    &&     |              逻辑与。              |
|   \|\|    |              逻辑或。              |

#### 三向比较操作符

它返回一个在 `std` 命名空间中 `<compare>` 定义的类枚举类型。

1. 强序关系：若操作数是整型，结果是一个强序。
	1. strong_ordering::less: 第一个操作数小于第二个
	2. strong_ordering::greater: 第一个操作数大于第二个
	3. strong_ordering::equal: 第一个操作数等于第二个
2. 偏序关系：某些类型没有顺序关系。非数（NaN）浮点值永远不会等于、小于或大于浮点数，所以这种比较结果是一个偏序关系。
	1. partial_ordering::less: 第一个操作数小于第二个
	2. partial_ordering::greater: 第一个操作数大于第二
	3. partial_ordering::equivalent: 第一个操作数相当于第二个操作数，!(a<b) && !(b<a); 例如，-0.0 等于 +0.0，但它们其实不相等
	4. partial_ordering::unordered: 若一个或两个操作数都不是数字
3. 弱序关系：可以用来为自定义类型实现三向比较的排序类型。弱序关系中，所有值都有序，即没有无序结果，但排序不是强序，所以可能存在实际不等，但使用时等价的值。一个例子是对字符串进行不区分大小写的比较，字符串“Hello World”和“hello world”显然不相等，但它们等价。
	1. weak_ordering::less: 第一个操作数小于第二个
	2. weak_ordering::greater: 第一个操作数大于第二个
	3. weak_ordering::equivalent: 第一个操作数等同于第二个

若需要浮点值的强排序，比较的两个数是数字，可以使用 std::strong_order()，会产生一个 std::strong_ordering 结果。

三种不同类型的排序支持某些隐式转换。强排序（strong_ordering）可以隐式转换为偏排序（partial_ordering）或弱排序（weak_ordering），弱排序（weak_ordering）可以隐式转换为偏排序（partial_ordering）。

对于基本类型来说，使用三向比较操作符相比于直接使用 `==`、`<` 和 `>` 操作符进行单个比较，并没有带来太多优势。但当涉及到比较成本较高的对象时，三向比较操作符就变得非常有用了。使用三向比较操作符，这类对象可以通过单个操作符进行排序，而不需要调用两个单独的比较操作符，从而进行两次昂贵的比较。

最后，`<compare>` 提供了命名比较函数来解释排序的结果。这些函数是 `std::is_eq()`, `is_neq()`, `is_lt()`, `is_lteq()`, `is_gt()` 和 `is_gteq()`，如果排序代表 `==`，`!=`，`<`，`<=`，`>` 或 `>=`，则分别返回 `true`，否则返回 `false`。

示例：

```cpp
#include <iostream>
#include <compare>

int main(int argc, char* argv[]) {

    // 强序关系
    int a { 10 }, b { 20 };
    std::strong_ordering result { a <=> b };
    if (result == std::strong_ordering::less) {
        std::cout << "a is less than b" << std::endl;
    } else if (result == std::strong_ordering::equal) {
        std::cout << "a is equal to b" << std::endl;
    } else if (result == std::strong_ordering::greater) {
        std::cout << "a is greater than b" << std::endl;
    }

    // 偏序关系
    double c { 10.5 }, d { 20.5 };
    std::partial_ordering result2 { c <=> d };
    if (result2 == std::partial_ordering::less) {
        std::cout << "c is less than d" << std::endl;
    } else if (result2 == std::partial_ordering::equivalent) {
        std::cout << "c is equal to d" << std::endl;
    } else if (result2 == std::partial_ordering::greater) {
        std::cout << "c is greater than d" << std::endl;
    } else if (result2 == std::partial_ordering::unordered) {
        std::cout << "c and d are unordered" << std::endl;
    }

    // 弱序关系
    std::string e { "hello" }, f { "world" };
    std::weak_ordering result3 { e <=> f };
    if (result3 == std::weak_ordering::less) {
        std::cout << "e is less than f" << std::endl;
    } else if (result3 == std::weak_ordering::equivalent) {
        std::cout << "e is equal to f" << std::endl;
    } else if (result3 == std::weak_ordering::greater) {
        std::cout << "e is greater than f" << std::endl;
    }

    // 浮点数的强序关系
    std::strong_ordering result4 { std::strong_order(c, d) };
    if (result4 == std::strong_ordering::less) {
        std::cout << "c is less than d" << std::endl;
    } else if (result4 == std::strong_ordering::equal) {
        std::cout << "c is equal to d" << std::endl;
    } else if (result4 == std::strong_ordering::greater) {
        std::cout << "c is greater than d" << std::endl;
    }

    return 0;
}
```

### 条件操作符

`[表达式] ? [为真时执行] : [为假时执行]`

```cpp
std::println("{}", (i > 2) ? "True" : "False");
```

## 流程控制

### 分支

#### if-else

#### switch-case

### 循环

#### while

#### do-while

#### for

## 函数

若一个函数只有函数声明，却没有相匹配的实际定义，使用该函数的代码将会调用不存在的代码，编译过程的**链接**阶段将会失败。

### main()函数

main()函数是程序的入口。返回值类型为int，表示程序的结束状态。main()函数可以没有参数，或有两个参数：

```cpp
int main(int argc, char** argv)
```

`argc`给出传递给程序的参数数量，而`argv`包含这些参数。其中，`argv[0]`可能是程序名称，也可能是空字符串，所以不要依赖它，而应该使用特定于平台的函数来获取程序名称。另外，包含在`argv`中的实际参数，需要从索引`1`开始计算。