---
title: Java 语法基础与易考点
---

# Java 语法基础与易考点

帮助 Java 初学者建立从语法到面向对象的完整认知，兼顾课程复习与期末考试。

💡 前置建议：有任意一门编程语言基础；零基础可先阅读本站[编程基础](./programming-basics)

📌 本文示例兼容 JDK8 \~ JDK21，推荐学习环境 JDK17 LTS，适配高校期末考点。

## 文档目录
- [环境准备](#环境准备)
- [第一个 Java 程序与 main 方法](#第一个-java-程序与-main-方法)
- [基础语法](#基础语法)
- [流程控制](#流程控制)
- [数组与字符串](#数组与字符串)
- [方法](#方法)
- [面向对象基础](#面向对象基础)
- [常用类与集合](#常用类与集合)
- [异常处理](#异常处理)
- [文件操作入门](#文件操作入门)
- [易考点整理](#易考点整理)

## 适合谁

- 学过变量、循环、函数等编程基础概念，想系统入门 Java 的新手
- 正在上 Java 课程，需要一份精简知识地图的同学
- 期末考前想快速过一遍易考点的复习者

## 学习目标

学完本文你应该能：

- 独立配置 JDK + IDE，写出并运行 Java 程序
- 理解 Java 的基本语法：变量、运算符、流程控制
- 使用数组、字符串、方法组织代码
- 掌握面向对象核心概念：封装、继承、多态、接口
- 使用 ArrayList / HashMap 等常用集合
- 处理异常并进行简单的文件读写
- 知道期末考试重点考什么、怎么考

## 环境准备

### 安装 JDK

去 [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) 或 [Adoptium](https://adoptium.net/) 下载 JDK 17+（推荐 LTS 版本），安装后验证：

```bash
java -version  # 应显示版本号
javac -version # 应显示版本号
```

- **JDK 是开发工具包**（含编译器 javac），JRE 只是运行环境，开发必须装 JDK
- **环境变量**：安装时勾选"添加到 PATH"，否则手动配 `JAVA_HOME`

> ✅考点：JDK > JRE > JVM
> - JVM：Java虚拟机，实现跨平台，负责把class字节码转为机器码
> - JRE：运行环境=JVM+系统基础类库，仅能运行class，无法编译源码
> - JDK：开发工具包=JRE+javac编译器+调试工具，Java开发必须安装JDK

### 选择 IDE

| IDE                      | 特点                   |
| ------------------------ | -------------------- |
| IntelliJ IDEA Community  | 功能最全，推荐。社区版免费。       |
| VS Code + Extension Pack | 轻量，适合已有 VS Code 的同学。 |
| Eclipse                  | 经典老牌，部分学校机房在用。       |

**建议**：新手直接用 IDEA，少折腾配置，把精力放在语法上。

## 第一个 Java 程序与 main 方法

```java
// HelloWorld.java — 文件名必须与 public 类名一致
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Java!");
    }
}
```

编译与运行：

```bash
javac HelloWorld.java   # 编译 → 生成 HelloWorld.class
java HelloWorld          # 运行（不要带 .class）
```

**main 方法签名拆解**：

| 关键字             | 含义                   | 易考点                  |
| --------------- | -------------------- | -------------------- |
| `public`        | 必须 public，JVM 要从外部调用 | 写错访问修饰符程序能编译但运行报错    |
| `static`        | JVM 无需创建对象即可调用       | 常考：为什么 main 是 static |
| `void`          | 没有返回值                |                      |
| `String[] args` | 接收命令行参数              | 数组名可以不叫 args，但类型不能变  |

```java
// 命令行参数示例
// 执行：java HelloWorld 你好 世界
// args[0] = "你好", args[1] = "世界"
```

## 基础语法

### 变量与数据类型

```java
// 8 种基本类型（primitive types）
byte b = 127;           // 1 字节，-128 ~ 127
short s = 32767;        // 2 字节
int i = 100;            // 4 字节，最常用
long l = 100L;          // 8 字节，必须加 L
float f = 3.14f;        // 4 字节，必须加 f
double d = 3.14;        // 8 字节，默认浮点类型
char c = 'A';           // 2 字节，Unicode
boolean flag = true;    // 只有 true / false
final double PI = 3.1415926; // final常量，全大写命名，不可修改

// 引用类型
String name = "Hello";  // String 不是基本类型，是对象
```

**易错点**：

- `float` 不加 `f` 编译报错，因为小数默认是 `double`
- `long` 不加 `L` 字面量在 int 范围内不报错，但超出就报错
- `char` 用单引号，`String` 用双引号

### 类型转换

```java
// 自动转换（小 → 大）
int a = 100;
long b = a;        // OK，int 自动转 long

// 强制转换（大 → 小），可能丢失数据
long c = 100L;
int d = (int) c;   // 需要强制转换

// String → int
int num = Integer.parseInt("123");

// int → String
String str = String.valueOf(123);
// 或：String str = 123 + "";
```

### 运算符

```java
// 算术：+ - * / %
// 注意：整数除法直接截断
int result = 5 / 2;     // 结果是 2，不是 2.5

double result2 = 5.0 / 2;  // 结果是 2.5

// 自增自减
int x = 1;
int y = x++;    // y=1, x=2（先赋值后自增）
int z = ++x;    // z=3, x=3（先自增后赋值）

// 比较：== != > < >= <=
// 逻辑：&& || !（短路运算）
// 赋值：= += -= *= /= %=

// 字符串拼接
System.out.println("结果是：" + 42);  // 结果是：42
```

**易错点**：
- `==` 比较基本类型是比值，比较引用类型是比地址。字符串比较用 `equals()`。
- `短路运算`：&& 前面为 false 时后面不执行；|| 前面为 true 时后面不执行。

## 流程控制

### 条件分支

```java
// if-else
int score = 85;
if (score >= 90) {
    System.out.println("优秀");
} else if (score >= 60) {
    System.out.println("及格");
} else {
    System.out.println("不及格");
}

// switch — 传统语法，兼容 JDK 8+
String day = "MON";
switch (day) {
    case "MON":
        System.out.println("周一");
        break;
    case "FRI":
        System.out.println("周五");
        break;
    default:
        System.out.println("其他");
}

// JDK 14+ 箭头语法（更简洁，无需 break）
switch (day) {
    case "MON" -> System.out.println("周一");
    case "FRI" -> System.out.println("周五");
    default   -> System.out.println("其他");
}
```

**易错点**：传统 switch 不加 `break` 会穿透（fall-through），执行后续所有 case 直到遇到 break。箭头语法自动 break，无需手动添加。

### 循环

```java
// for — 已知次数
for (int i = 0; i < 5; i++) {
    System.out.println(i);  // 0 1 2 3 4
}

// 增强 for（for-each）— 遍历数组/集合，不能修改索引
int[] arr = {1, 2, 3};
for (int num : arr) {
    System.out.println(num);
}

// while — 未知次数
while (condition) { }

// do-while — 至少执行一次
do { } while (condition);

// break：退出整个循环；continue：跳过本轮
```

**易错点**：增强 for 循环中修改 `num` 不影响原数组元素，因为 `num` 是副本。

## 数组与字符串

### 数组

```java
import java.util.Arrays;

// 声明 + 初始化
int[] nums = new int[5];        // 默认全是 0
int[] nums2 = {1, 2, 3, 4, 5}; // 直接赋值
int[] nums3 = new int[]{1, 2, 3}; // 完整静态写法
// 二维数组
int[][] matrix = {{1, 2}, {3, 4}};
// 遍历
for (int i = 0; i < nums.length; i++) {   // length 是属性，不是方法
    System.out.println(nums[i]);
}
// 排序
Arrays.sort(nums);
// 打印数组内容
System.out.println(Arrays.toString(nums));
```

**易错点**：

- `length` 是属性（无括号），字符串的 `length()` 是方法（有括号）
- 数组越界 `ArrayIndexOutOfBoundsException` 是运行时异常
- `Arrays.toString(arr)` 打印数组内容，直接 `System.out.println(arr)` 打印的是地址

### 字符串

```java
String s1 = "hello";
String s2 = "hello";
String s3 = new String("hello");

// 高频方法
s1.length();                    // 长度
s1.charAt(0);                   // 第 0 个字符 'h'
s1.substring(0, 2);            // "he"（左闭右开）
s1.indexOf("el");              // 1，找不到返回 -1
s1.equals(s2);                  // 比较内容，true
s1.equalsIgnoreCase("HELLO");  // 忽略大小写
s1.toUpperCase();               // "HELLO"
s1.trim();                      // 去首尾空格
s1.split(" ");                  // 拆分
s1.contains("ll");              // true
```

**易错点**：

- `==` 比较地址，`equals()` 比较内容 — 这是期末考试必考
- `String` 是不可变对象，所有方法返回新字符串，原字符串不变
- `substring(0, 2)` 取索引 0 和 1，不包含索引 2
- `常量池`：s1==s2 为 true 是因为复用了常量池中的同一个对象

**深入理解 `==` vs `equals()`**：

| 比较方式 | 基本类型 | 引用类型 | String 示例 |
| :--- | :--- | :--- | :--- |
| `==` | 比较值 | 比较内存地址 | `s1 == s2` → true（常量池），`s1 == s3` → false（new 创建新对象） |
| `equals()` | 不适用 | 比较内容（需重写） | `s1.equals(s3)` → true（内容相同） |

```java
String s1 = "hello";      // 存常量池
String s2 = "hello";      // 复用常量池同一对象
String s3 = new String("hello");  // 堆上新建对象
String s4 = s3.intern();  // 放入常量池并返回引用

s1 == s2;   // true（同一地址）
s1 == s3;   // false（不同地址）
s1 == s4;   // true（常量池）
s1.equals(s3); // true（内容相同）
```

### StringBuilder（可变字符串）

```java
// 频繁拼接时用 StringBuilder，比 String + 效率高
StringBuilder sb = new StringBuilder();
sb.append("Hello");
sb.append(" World");
String result = sb.toString();  // "Hello World"
```

## 方法

```java
// 完整方法签名
public static int add(int a, int b) {
    return a + b;
}
// 修饰符 静态 返回类型 方法名 (参数列表)

// 调用
int sum = add(3, 5);  // 8
```

### 方法重载（Overload）

同一个类中，方法名相同、参数列表不同（个数/类型/顺序）：

```java
public int max(int a, int b) { return a > b ? a : b; }
public double max(double a, double b) { return a > b ? a : b; }
public int max(int a, int b, int c) { /* ... */ }
```

**易错点**：重载只看参数列表，与返回值类型无关。两个方法只有返回值不同不是重载，编译报错。

### 参数传递

**Java 只有值传递**。基本类型传值，引用类型传地址的拷贝：

```java
public class Test {
    // 基本数据类型：拷贝数值，不影响实参
    public static void changeNum(int n) { n = 100; }
    // 引用类型：拷贝地址值，指向同一个堆对象，修改内部属性生效
    public static void changeArr(int[] arr) { arr[0] = 999; }
    
    public static void main(String[] args) {
        int a = 10;
        changeNum(a);
        System.out.println(a); // 10，不变
        
        int[] arr = {1, 2};
        changeArr(arr);
        System.out.println(arr[0]); // 999，修改成功
    }
}
```

### 可变参数
```java
// 可变参数本质是数组，必须放在参数列表最后一位
public static int sum(int... nums) {
    int res = 0;
    for (int i : nums) res += i;
    return res;
}
// 调用方式
sum(1);
sum(1, 2, 3);
sum(new int[]{1, 2, 3});
```

## 面向对象基础

### 类与对象

```java
public class Student {
    // 属性（成员变量）
    private String name;
    private int age;

    // 构造方法 — 与类同名，没有返回值
    public Student(String name, int age) {
        this.name = name;  // this 指当前对象
        this.age = age;
    }

    // 无参构造 — 如果不写，编译器自动生成；写了有参构造则必须手动写
    public Student() { }

    // getter / setter
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

// 使用
Student stu = new Student("张三", 20);
stu.getName();  // "张三"
```

**易错点**：

- 构造方法名与类名完全相同，大小写要一致
- 一旦自定义了有参构造，默认无参构造消失，需要时手动补上
- `this` 用于区分成员变量和局部变量同名的情况

### 封装

`private` 修饰属性 → `public` 的 getter/setter 控制访问。核心原则：数据隐藏，通过方法暴露。

| 修饰符         | 同类  | 同包  | 子类  | 任何  |
| ----------- | --- | --- | --- | --- |
| `private`   | ✓   |     |     |     |
| 默认（无修饰符）    | ✓   | ✓   |     |     |
| `protected` | ✓   | ✓   | ✓   |     |
| `public`    | ✓   | ✓   | ✓   | ✓   |

### 继承

```java
// extends：Java 单继承
class Animal {
    protected String name;
    public void eat() { System.out.println("吃东西"); }
}

class Dog extends Animal {
    public void bark() { System.out.println(name + "汪汪叫"); }
}

Dog dog = new Dog();
dog.eat();   // 继承来的方法
dog.bark();  // 子类特有方法
```

**易错点**：

- Java 不支持多继承（一个类只能有一个父类），但可以实现多个接口
- `private` 成员不被继承
- 子类构造方法默认调用父类无参构造 `super()`，如果父类没有无参构造则必须显式调用 `super(参数)`

**深入理解继承与 super**：

```java
class Animal {
    protected String name;
    
    public Animal(String name) {
        this.name = name;
        System.out.println("Animal 构造");
    }
    
    public void eat() { System.out.println(name + "吃东西"); }
}

class Dog extends Animal {
    public Dog(String name) {
        super(name);  // 必须放在第一行，调用父类构造
        System.out.println("Dog 构造");
    }
    
    @Override
    public void eat() {
        super.eat();   // 调用父类方法
        System.out.println("狗在吃骨头");
    }
}

// 创建对象时构造方法链：先父类后子类
Dog dog = new Dog("旺财");
// 输出：Animal 构造 → Dog 构造
dog.eat();
// 输出：旺财吃东西 → 狗在吃骨头
```

| 关键字 | 含义 | 使用场景 |
| :--- | :--- | :--- |
| `this` | 当前对象引用 | 区分同名变量、调用本类其他构造 |
| `super` | 父类对象引用 | 调用父类构造、访问父类成员 |

### 多态

```java
class Animal {
    protected String name;
    public void eat() { System.out.println("吃东西"); }
}

class Dog extends Animal {
    @Override
    public void eat() { System.out.println(name + "在吃骨头"); }
    public void bark() { System.out.println(name + "汪汪叫"); }
}

Animal dog = new Dog();   // 父类引用 → 子类对象（向上转型）
dog.eat();                 // 调用 Dog 重写的 eat()（多态）
// dog.bark();             // 编译错误！父类引用只能调用父类有的方法

// instanceof 判断实际类型
if (dog instanceof Dog) {
    Dog realDog = (Dog) dog;  // 向下转型
    realDog.bark();
}
```

**易错点**：

- 成员变量看左边（引用类型），方法看右边（实际对象）
- 向下转型前必须 `instanceof` 检查，否则可能 `ClassCastException`

### 方法重写（Override）

```java
@Override  // 注解，编译器帮你检查是否真的重写了
public void eat() {
    System.out.println("狗在吃骨头");
}
```

|      | 重载 Overload | 重写 Override |
| ---- | ----------- | ----------- |
| 位置   | 同一个类        | 父子类         |
| 方法名  | 相同          | 相同          |
| 参数   | 必须不同        | 必须相同        |
| 返回值  | 可以不同        | 相同或子类       |
| 访问权限 | 无限制         | 不能更严格       |

### abstract 与 interface

```java
// 抽象类：不能实例化，可以有普通方法
abstract class Shape {
    abstract double area();  // 抽象方法没有方法体
    public void describe() { System.out.println("这是一个形状"); }
}

// 接口：定义规范，JDK 8+ 可以有 default 方法
interface Drawable {
    void draw();             // 默认 public abstract
    default void print() {   // default 方法有实现
        System.out.println("打印");
    }
}

// 一个类可以实现多个接口
class Circle extends Shape implements Drawable {
    double radius;
    @Override double area() { return Math.PI * radius * radius; }
    @Override public void draw() { System.out.println("画圆"); }
}
```

|      | abstract 类  | interface         |
| ---- | ----------- | ----------------- |
| 实例化  | 不能          | 不能                |
| 构造方法 | 有           | 没有                |
| 普通方法 | 可以有         | JDK 8+ 可用 default |
| 继承   | 单继承 extends | 多实现 implements    |
| 用途   | "是什么"（is-a） | "能做什么"（can-do）    |

## 常用类与集合

### 包装类

每个基本类型对应一个包装类：`int` → `Integer`、`char` → `Character`、其余首字母大写。

```java
// 自动装箱 / 拆箱（JDK 5+）
Integer num = 100;      // 自动装箱：int → Integer
int n = num;            // 自动拆箱：Integer → int

// 字符串转换
int x = Integer.parseInt("42");
String s = Integer.toString(42);
```
> ⚠️易错：
> - Integer缓存范围：-128 ~ 127，超出范围会新建对象
> - `Integer num = null; int n = num;` 会抛出NullPointerException

### ArrayList — 可变数组

```java
import java.util.ArrayList;

ArrayList<String> list = new ArrayList<>();
list.add("Java");           // 追加
list.add(0, "Hello");      // 在索引 0 插入
list.get(0);                // 获取，不越界
list.set(0, "Hi");          // 修改
list.remove(0);             // 按索引删除
list.remove("Java");        // 按对象删除（只删第一个）
list.size();                // 大小（方法，不是属性！）

// 遍历
for (String item : list) {
    System.out.println(item);
}
```

**易错点**：

- `ArrayList` 不能存基本类型，必须用包装类：`ArrayList<Integer>` 而非 `ArrayList<int>`
- `size()` 是方法，数组的 `length` 是属性 — 考试经常混淆出题

### HashMap — 键值对

```java
import java.util.HashMap;

HashMap<String, Integer> map = new HashMap<>();
map.put("张三", 90);
map.put("李四", 85);
map.get("张三");           // 90
map.get("王五");           // null（key 不存在）
map.containsKey("张三");   // true
map.remove("张三");
map.size();

// 遍历
for (String key : map.keySet()) {
    System.out.println(key + ": " + map.get(key));
}
```

### 泛型简介

```java
// 尖括号里的类型参数，编译期检查类型安全
ArrayList<Integer> numbers = new ArrayList<>();
numbers.add(42);
// numbers.add("hello");  // 编译错误
```

## 异常处理

### try-catch-finally

```java
try {
    int result = 10 / 0;                   // ArithmeticException
} catch (ArithmeticException e) {
    System.out.println("不能除以零：" + e.getMessage());
} catch (Exception e) {
    System.out.println("其他异常");        // 范围大的放后面
} finally {
    System.out.println("无论是否异常都执行"); // 清理资源
}
```

**易错点**：

- catch 块顺序：子类异常在前，父类异常在后
- `finally` 在 `return` 之前执行（但 `System.exit(0)` 可以阻止）
- 考试常考：try 中有 return，finally 也会执行

### throws vs throw

```java
// throws：声明这个方法可能抛出的异常
public void readFile() throws IOException {
    // throw：手动抛出异常
    throw new IOException("文件不存在");
}
```

### 常见异常速查

| 异常                               | 场景             | 类型 |
| -------------------------------- | -------------- | --- |
| `NullPointerException`           | 对 null 调用方法/属性 | unchecked |
| `ArrayIndexOutOfBoundsException` | 数组索引越界         | unchecked |
| `ArithmeticException`            | 除以零（整数）        | unchecked |
| `NumberFormatException`          | 字符串转数字格式不对     | unchecked |
| `ClassCastException`             | 类型转换错误         | unchecked |
| `IOException`                    | IO 操作失败          | checked |
| `SQLException`                   | 数据库操作失败        | checked |

**深入理解异常分类**：

| 类型 | 继承关系 | 处理要求 | 示例 |
| :--- | :--- | :--- | :--- |
| **Checked（编译时异常）** | `Exception`（不含 RuntimeException） | 必须捕获或声明 throws | `IOException`, `SQLException` |
| **Unchecked（运行时异常）** | `RuntimeException` 及其子类 | 可选处理 | `NullPointerException`, `ArrayIndexOutOfBoundsException` |

```java
// Checked 异常：必须处理（catch 或 throws）
public void readFile() throws IOException {
    FileReader reader = new FileReader("file.txt");
}

// Unchecked 异常：可处理也可不处理
public int divide(int a, int b) {
    if (b == 0) {
        throw new IllegalArgumentException("除数不能为零");
    }
    return a / b;
}
```

**异常处理原则**：
- 能用 if 检查避免的异常，就不要用 try-catch
- 不要捕获 `Exception` 大而化之，要针对性捕获具体异常
- 资源类（文件、连接）用 try-with-resources 自动关闭

## 文件操作入门

### 读取文件

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

// try-with-resources：自动关闭资源（JDK 7+）
try (BufferedReader reader = new BufferedReader(new FileReader("input.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

### 写入文件

```java
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
try (BufferedWriter writer = new BufferedWriter(new FileWriter("output.txt"))) {
    writer.write("Hello, Java IO!");
    writer.newLine();
    writer.write("第二行");
} catch (IOException e) {
    e.printStackTrace();
}
```

**易错点**：

- 必须处理 `IOException`（checked exception，编译期强制）
- 用 try-with-resources 替代手动 close，考试喜欢考资源泄露
- `FileWriter` 默认覆盖，追加模式用 `new FileWriter("file", true)`

## 易考点整理

按考试出现频率排列：

| 优先级 | 考点                     | 一句话提醒                             |
| --- | ---------------------- | --------------------------------- |
| ★★★ | `==` vs `equals()`     | 基本类型比值，引用类型比地址。String 比较用 equals  |
| ★★★ | 方法重载 vs 重写             | 重载看参数，重写看父子类                      |
| ★★★ | 访问修饰符范围                | private < 默认 < protected < public |
| ★★★ | String 不可变             | 所有修改操作返回新字符串                      |
| ★★☆ | 向上转型与多态                | 父类引用指向子类对象，方法看右边                  |
| ★★☆ | 异常 catch 顺序            | 子类在前，父类在后                         |
| ★★☆ | finally 执行时机           | return 前执行，除非 System.exit         |
| ★★☆ | 构造方法                   | 与类同名，无返回值，有参构造覆盖无参                |
| ★★☆ | this 与 super           | this 指当前对象，super 指父类              |
| ★☆☆ | 自动装箱拆箱                 | Integer 和 int 自动互转，但 null 拆箱会 NPE |
| ★☆☆ | 数组 length vs 集合 size() | 属性 vs 方法，混淆必丢分                    |
| ★☆☆ | abstract vs interface  | 单继承 vs 多实现，构造方法有无                 |
| ★☆☆ | `ArrayList<int>` 不合法   | 泛型不支持基本类型                         |

## 学习路线建议

```mermaid
flowchart TD
    A[环境搭建 + Hello World] --> B[基础语法\n变量/运算符]
    B --> C[流程控制\n条件/循环]
    C --> D[数组与字符串]
    D --> E[方法\n定义/重载]
    E --> F[面向对象\n封装/继承/多态]
    F --> G[常用类\n集合/泛型]
    G --> H[异常处理]
    H --> I[文件 IO 入门]
    I --> J[刷期末真题\n查漏补缺]
    J --> K[JavaWeb → Spring Boot]
```

**建议节奏**：

- 第 1-3 天：环境 → 流程控制，跟着敲每个代码示例
- 第 4-6 天：方法 → 面向对象，手写类继承练习
- 第 7-8 天：集合 → 文件 IO，做一个小项目练手
- 考前：对着易考点表逐条过

## 下一步

学完本文后，你可以：

- 用 Java 写一个命令行通讯录或学生成绩管理程序（练手 OOP + 集合 + IO）
- 进入 JavaWeb 学习（Servlet / JSP → Spring Boot）
- 给本站贡献一篇 Java 学习踩坑记录或课程笔记
- 阅读本站的 [编程基础](./programming-basics) 和 [计算机基础](./cs-basics)，补齐底层认知