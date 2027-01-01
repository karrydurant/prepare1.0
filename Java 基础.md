# Java 基础

## 基础概念与常识

### ✔️Java 语言有哪些特点

面向对象（继承、封装、多态）；平台无关性（Java 虚拟机实现平台无关性）；支持多线程；可靠性（具备异常处理和自动内存管理机制）；安全性（Java 语言本身的设计就提供了多重安全防护机制如访问权限修饰符、限制程序直接访问操作系统资源）；高效性（通过 Just In Time 编译器等技术的优化，Java 语言的运行效率还是非常不错的）；支持网络编程；编译与解释并存

### ✔️Java SE vs Java EE

Java SE：Java 的基础核心，包含：JVM、基础语法、基础核心类库（集合、IO、多线程、网络、基础工具类等）

Java EE：基于 Java SE 之上的一套企业开发规范，它不是一套新语言，只是一堆接口/标准：Servlet、JSP、JPA、JMS 等

### ✔️JVM vs JDK vs JRE

JVM：Java 虚拟机，是运行 Java 字节码的虚拟机。JVM 有针对不同系统的特定实现（Windows，Linux，macOS），目的是使用相同的字节码，它们都会给出相同的结果。字节码和不同系统的 JVM 实现是 Java 语言 "一次编译，随处运行" 的关键所在

JDK：JDK 是一个功能齐全的 Java 开发工具包，供开发者使用，用于创建和编译 Java 程序。它包含了 JRE，以及编译器 javac 和其他工具，如 javadoc（文档生成器）、jdb（调试器）、jconsole（监控工具）、javap（反编译工具）等。

JRE：是运行已编译 Java 程序所需的环境，主要包含 JVM、Java 基础类库

### ✔️什么是字节码？采用字节码的好处是什么

在 Java 中，JVM 可以理解的代码就叫做字节码（即扩展名为 .class 的文件），它不面向任何特定的处理器，只面向虚拟机。Java 语言通过字节码的方式，在一定程度上解决了传统解释型语言执行效率低的问题，同时又保留了解释型语言可移植的特点。所以， Java 程序运行时相对来说还是高效的，而且，由于字节码并不针对一种特定的机器，因此，Java 程序无须重新编译便可在多种不同操作系统的计算机上运行。

<img width="756" height="294" alt="java-code-to-machine-code" src="https://github.com/user-attachments/assets/282b8822-f055-4a62-ad44-87100d799202" />

.class->机器码 这一步，以 HotSpot 为例，JVM 加载字节码后可以先解释执行，并识别经常调用的方法和代码块（热点代码），再由 JIT 编译器将热点字节码编译为机器码。在当前 JVM 进程后续执行这些代码时，可以直接使用已编译的机器码。这也是为什么说 Java 是编译与解释共存的语言。

### ✔️为什么说 Java 语言 "编译与解释并存"

编译型：编译型语言 会通过编译器将源代码一次性翻译成可被该平台执行的机器码。一般情况下，编译语言的执行速度比较快，开发效率比较低。常见的编译性语言有 C、C++、Go、Rust 等等

解释型：解释型语言会通过解释器一句一句的将代码解释（interpret）为机器代码后再执行。解释型语言开发效率比较快，执行速度比较慢。常见的解释性语言有 Python、JavaScript、PHP 等等

Java 源码先由编译器生成字节码 (.class 文件)，字节码可由 JVM 解释执行，也可在运行时由 JIT 编译为机器码。

## 基本数据类型

### ✔️Java 中的几种基本数据类型了解吗

整数型：byte、short、int、long

浮点型：float、double

字符类型：char

布尔型：boolean

### 超过 long 整型的数据如何表示

基本数据类型都有一个表达范围，如果超过这个范围就会有数值溢出的风险。在 Java 中，64 位 long 整型是最大的整数类型。

BigInteger 内部使用 int[] 数组来存储任意大小的整形数据

## 变量

### 成员变量和局部变量的区别

| 对比维度 | 成员变量 | 局部变量 |
| 定义位置 | 定义在类中，方法之外；分为实例变量和静态变量 | 定义在方法、构造方法或代码块中 |
| 修饰符 | 可以使用访问控制修饰符、static、final 等 | 不能使用访问控制修饰符和 static，可以使用 final |
| 存储方式 | 实例字段属于对象状态；静态字段属于类，具体存储由 JVM 实现决定 | 在 JVM 的执行模型中保存在栈帧的局部变量表中 |
| 生存时间 | 实例变量随对象存在；静态变量随类存在，直到类卸载 | 与所在代码块的执行及作用域有关，方法结束后对应栈帧被销毁 |
| 默认值 | 有类型对应的默认值，如 0、false、null；final 字段还必须满足明确赋值规则 | 没有默认值；可以先声明不赋值，但读取前必须明确赋值 |

### ✔️静态变量有什么用

静态变量也就是被 static 关键字修饰的变量。它可以被类的所有实例共享，无论一个类创建了多少个对象，它们都共享同一份静态变量。也就是说，静态变量只会被分配一次内存，即使创建多个对象，这样可以节省内存。

静态变量是通过类名来访问的，例如 StaticVariableExample.staticVar（如果被 private 关键字修饰就无法这样访问了）

通常情况下，静态变量会被 final 关键字修饰成为常量

### ✔️字符型常量和字符串常量的区别

形式: 字符常量是单引号引起的一个字符，字符串常量是双引号引起的 0 个或若干个字符

含义: 字符常量是一个 char 值，表示 UTF-16 代码单元，可以参与数值运算；字符串常量是对 String 对象的引用，不是语言层面暴露的内存地址

占用空间: char 值是 16 位无符号整数。String 对象的内存占用属于 JVM 实现细节，不能通过字符串编码后的字节数直接得出

## 方法

### 静态方法为什么不能调用非静态成员



### ✔️静态方法和实例方法有何不同

1.调用方式

在外部调用静态方法时，可以使用`类名.方法名`的方式，也可以使用`对象.方法名`的方式，而实例方法只有后面这种方式，也就是说调用静态方法可以无需创建对象

不过，需要注意的是一般不建议使用`对象.方法名`的方式来调用静态方法。这种方式非常容易造成混淆，静态方法不属于某个对象而是属于这个类。因此，一般建议使用`类名.方法名`的方式来调用静态方法。

2.访问类成员是否存在限制

静态方法在访问本类的成员时，只允许访问静态成员（即静态成员变量和静态方法），不允许访问实例成员（即实例成员变量和实例方法），而实例方法不存在这个限制。

### ✔️重载和重写有什么区别

重载：在同一个类（或父子类）中，多个方法方法名相同、参数列表不同。调用时根据传入实参的类型 / 个数，自动匹配对应的方法，实现同名方法多种处理逻辑。

重写：子类继承父类后，定义一个和父类可访问实例方法签名完全一致的方法。在子类对象调用该方法时，优先执行子类自己的逻辑，覆盖父类原有实现。

Java 允许重载任何方法，而不只是构造器方法

重写的方法名、参数列表必须相同，子类方法返回值类型应比父类方法返回值类型更小或相等（如果方法的返回类型是 void 和基本数据类型，则返回值重写时不可修改，如果方法的返回值是引用类型，重写时是可以返回该引用类型的子类的），抛出的异常范围小于等于父类，访问修饰符范围大于等于父类

如果父类方法访问修饰符为 private/final/static 则子类就不能重写该方法，但是被 static 修饰的方法能够被再次声明

构造方法无法重写

##### 总结

| 区别点 | 重载 (Overloading) | 重写 (Overriding) |
| ---- | ---- | ---- |
| 发生范围 | 同一个类中 | 父类与子类之间（存在继承关系）|
| 方法签名 |	方法名必须相同，但参数列表必须不同（参数的类型、个数或顺序至少有一项不同）| 方法名、参数列表必须完全相同 |
| 返回类型 | 与返回值类型无关，可以任意修改 | 子类方法的返回类型必须与父类方法的返回类型相同，或者是其子类 |
| 访问修饰符 | 与访问修饰符无关，可以任意修改 |	子类方法的访问权限不能低于父类方法的访问权限。（public > protected > default > private）|
| 绑定时期 | 编译时绑定或称静态绑定 | 运行时绑定 (Run-time Binding) 或称动态绑定 |

## 面向对象基础

### ✔️面向对象和面向过程的区别

面向过程编程（POP）和面向对象编程（OOP）是两种常见的编程范式，两者的主要区别在于解决问题的方式不同。

POP：把解决问题的过程拆成一个个方法，通过一个个方法的执行解决问题

OOP：先抽象出对象，然后用对象执行方法的方式解决问题

相较于 POP，OOP 开发的程序一般具有以下优点：

易维护：由于良好的结构和封装性，OOP 程序通常更容易维护。

易复用：通过继承和多态，OOP 设计使得代码更具复用性，方便扩展功能。

易扩展：模块化设计使得系统扩展变得更加容易和灵活。

POP 和 OOP 的性能差异主要取决于它们的运行机制，而不仅仅是编程范式本身。
因此，简单地比较两者的性能是一个常见的误区

### ✔️创建一个对象用什么运算符？对象实例与对象引用有何不同？

对象实例：是 new 出来的实体，保存在堆中，里面包含对象头、成员变量等数据

引用：是一个值，作用是记录堆中对象的地址，用来找到这个对象

引用变量：一块存储位置，可以存放这个引用值（也可以存 null，表示不指向任何对象）

new 只负责创建堆上的对象实例，不会创建引用，也不会创建引用变量。

`User u = new User()` 这条语句可以拆成三步理解

1.new User()，JVM 在堆内存分配内存，创建 User 实例，执行构造方法初始化对象，返回这个对象的引用（地址值）

2.User u：声明一个引用变量 u，这个变量具备保存 User 类型引用的能力

3.= 赋值：把第一步拿到的引用值，交给变量 u 保存。

##### 引用值可以放在哪

取决于承载它的容器

1.局部变量（方法内部）

```java
void func() {
    User u = new User();
}
```

引用变量 u 在虚拟机栈帧的局部变量表，引用值存在栈上，对象在堆上，方法执行结束，栈帧弹出，这个引用变量就消失了

2.实例成员变量（对象字段）

```java
class A {
    User user;
}
```

如果 A 的实例在堆上，那么 user 这个引用变量属于 A 对象的一部分，引用值跟着存在堆里

3.static 静态字段

`static User user;`

静态变量属于类，引用值存放在元空间（方法区）的静态存储区域

4.引用类型数组的元素

`User[] users = new User[3];`

数组本身就是一个堆里的对象；数组里面每一个元素都是引用变量，这些引用值保存在堆的数组对象内部。

### ✔️对象的相等和引用相等的区别

对象相等通常由 equals() 定义，用于判断两个对象在业务逻辑上是不是 "相等"，比较的是对象里面的数据/内容，而不是比较是不是同一个堆对象

引用相等用 == 判断，表示两个引用是否指向同一个对象（或都为 null），Java 语言并不暴露或比较物理内存地址。

### ✔️如果一个类没有声明构造方法，该程序能正确执行吗

构造方法是一种特殊方法，主要作用是完成对象的初始化工作

一个类即使没有声明构造方法也会有默认的不带参数的构造方法。如果我们自己添加了类的构造方法（无论是否有参），Java 就不会添加默认的无参数的构造方法了。

如果重载了有参的构造方法，记得都要把无参的构造方法也写出来（无论是否用到）

### ✔️构造方法有哪些特点，是否可被 override

构造方法具有以下特点：

名称与类名相同：构造方法的名称必须与类名完全一致。

没有返回值：构造方法没有返回类型，且不能使用 void 声明。

自动执行：在生成类的对象时，构造方法会自动执行，无需显式调用。

构造方法不能被重写(override)，但可以被重载(overload)。因此一个类中可以有多个构造方法，这些构造方法可以具有不
同的参数列表，以提供不同的对象初始化方式。

### ✔️面向对象三大特征

##### 封装

是指把一个对象的状态信息（属性）隐藏在对象内部，不允许外部对象直接访问对象的内部信息。但是可以提供一些可以
被外界访问的方法来操作属性。

##### 继承

不同类型的对象，相互之间经常有一定数量的共同点。同时，每一个对象还定义了额外的特性使得它们与众不同。继承是使
用已存在的类的定义作为基础建立新类的技术，新类的定义可以增加新的数据或新的功能，也可以用父类的功能，但不能选
择性地继承父类。通过使用继承，可以快速地创建新的类，可以提高代码的重用，程序的可维护性，节省大量创建新类的时
间，提高我们的开发效率。

1.子类对象包含由父类声明的实例状态，但父类的 private 成员不会被子类继承，子类也不能直接访问这些成员

2.子类可以拥有自己的属性和方法，即子类可以对父类进行扩展

3.子类可以用自己的方式实现父类的方法

##### 多态

表示一个对象有多种状态，具体表现为父类的引用指向子类的实例

多态的特点：

对象类型和引用类型（`Animal animal = new Dog()`，这里的 Animal 就是引用类型，Dog 就是对象类型）之间具有
继承（类）/实现（接口）的关系。

引用类型变量发出的方法调用的到底是哪个类中的方法，必须在程序运行期间才能确定（比如 animal.shout()，不确定
是执行 Cat.shout() 还是 Dog.shout()）。

多态不能调用"只在子类存在但父类不存在"的方法

如果子类重写了父类的方法，真正执行的是子类重写的方法，如果子类没有重写父类的方法，执行的是父类的方法

### 接口和抽象类有什么共同点和区别

接口和抽象类的共同点：

实例化：接口和抽象类都不能直接实例化，只能被实现（接口）或继承（抽象类）后才能创建具体的对象。

抽象方法：接口和抽象类都可以包含抽象方法。抽象方法没有方法体，必须在子类或实现类中实现。

接口和抽象类的区别：

设计目的：接口主要用于对类的行为进行约束，实现了某个接口就有了对应的行为。抽象类主要用于代码复用，强调的是所属
关系

继承和实现：一个类只能继承一个类（包括抽象类），因为 Java 不支持多继承。但一个类可以实现多个接口，一个接口也可
以继承多个其它接口

成员变量：接口中的成员变量只能是 public static final 类型的，不能被修改且必须有初始值。抽象类的成员变量可以有
任何修饰符（private, protected, public），可以在子类中被重新定义或赋值。

方法：Java 8 之前，接口中的方法默认是 public abstract，也就是只能有方法声明。自 Java 8 起，可以在接口中定义 
default（默认） 方法和 static（静态）方法。 自 Java 9 起，接口可以包含 private 方法。抽象类可以包含抽象方法
和非抽象方法。抽象方法没有方法体，必须在子类中实现。非抽象方法有具体实现，可以直接在抽象类中使用或在子类中重写。

Java 8 为接口引入了 default 方法和 static 方法，Java 9 又允许接口声明 private 方法。这些方法让接口的使用更加灵活。

Java 8 引入的 default 方法用于提供接口方法的默认实现，可以在实现类中被覆盖。这样就可以在不修改实现类的情况下向现有接口添加新功能，从而增强接口的扩展性和向后兼容性。

```java
public interface MyInterface {
    default void defaultMethod() {
        System.out.println("This is a default method.");
    }
}
```



### ✔️深拷贝和浅拷贝区别了解吗？什么是引用拷贝？

引用拷贝：两个引用指向同一对象

浅拷贝：复制基本类型，共享引用类型

深拷贝：递归复制所有属性

深拷贝和浅拷贝的区别：浅拷贝会在堆上创建一个新的对象（区别于引用拷贝），不过，如果原对象内部的属性是引用类型
的话，浅拷贝会直接复制内部对象的引用地址，也就是拷贝对象和原对象共用同一个内部对象；深拷贝完全复制整个对象，包
括这个对象所包含的内部对象

### ✖️面向对象思想代码示例

```java
// 接口
interface Runnable {
    void run();
    default void breath() {
        System.out.println("生物呼吸");
    }
}

// 抽象父类
abstract class Animal implements Runnable {
    protected String name;
    public int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // 抽象方法
    public abstract void speak();

    public void sleep() {
        System.out.println(name + " 正在睡觉");
    }

    // 静态方法
    public 
}
```

## Object

### ✔️Object 类的常见方法有哪些

Object 类是一个特殊的类，是所有类的父类，主要提供以下方法：

```java
/**
 * native 方法，用于返回当前运行时对象的 Class 对象，使用了 final 关键字修饰，故不允许子类重写。
 */
public final native Class<?> getClass()
/**
 * native 方法，用于返回对象的哈希码，主要使用在哈希表中，比如 JDK 中的HashMap。
 */
public native int hashCode()
/**
 * 用于比较 2 个引用是否指向同一个对象，String 类对该方法进行了重写以用于比较字符串的值是否相等。
 */
public boolean equals(Object obj)
/**
 * native 方法，用于创建并返回当前对象的一份拷贝。
 */
protected native Object clone() throws CloneNotSupportedException
/**
 * 返回类的名字实例的哈希码的 16 进制的字符串。建议 Object 所有的子类都重写这个方法。
 */
public String toString()
/**
 * native 方法，并且不能重写。唤醒一个在此对象监视器上等待的线程(监视器相当于就是锁的概念)。如果有多个线程在等待只会任意唤醒一个。
 */
public final native void notify()
/**
 * native 方法，并且不能重写。跟 notify 一样，唯一的区别就是会唤醒在此对象监视器上等待的所有线程，而不是一个线程。
 */
public final native void notifyAll()
/**
 * native方法，并且不能重写。暂停线程的执行。注意：sleep 方法没有释放锁，而 wait 方法释放了锁 ，timeout 是等待时间。
 */
public final native void wait(long timeout) throws InterruptedException
/**
 * 多了 nanos 参数，这个参数表示额外时间（以纳秒为单位，范围是 0-999999）。 所以超时的时间还需要加上 nanos 纳秒。。
 */
public final void wait(long timeout, int nanos) throws InterruptedException
/**
 * 跟之前的2个wait方法一样，只不过该方法一直等待，没有超时时间这个概念
 */
public final void wait() throws InterruptedException
/**
 * 实例被垃圾回收器回收的时候触发的操作
 */
protected void finalize() throws Throwable { }
```

finalize() 自 JDK 9 起已被弃用，并在 JDK 18 中被标记为待移除，不应在新代码中使用

### ✔️== 和 equals() 的区别

== 对于基本类型和引用类型的作用效果是不同的：

对于基本数据类型，== 比较的是值

对于引用数据类型来说，== 比较引用是否是指向同一个对象（或都为 null），不是比较物理内存地址

equals() 不能用于判断基本数据类型的变量，只能用来判断两个对象是否相等。equals() 方法存在于 Object 类中，而 
Object 类是所有类的直接或间接父类，因此所有的类都有 equals() 方法。

equals 方法存在两种使用情况：

类没有重写 equals() 方法：通过 equals() 比较该类的两个对象时，等价于通过 "==" 比较这两个对象，使用的默认是 Object 
类 equals() 方法

类重写了 equals() 方法：一般都重写 equals() 方法来比较两个对象中的属性是否相等；若它们的属性相等，则返回 true

String 中的  equals 方法就是被重写过的，Object 的 equals 方法判断两个引用是否指向同一个对象，而 String 的 
equals 方法比较的是字符串的值。

### ✔️hashCode() 有什么用

hashCode() 的作用是获取哈希码（int 整数），也称为散列码。这个哈希码的作用是确定该对象在哈希表中的索引位置。

hashCode() 定义在 JDK 的 Object 类中，这就意味着 Java 中的任何类都包含有 hashCode() 函数。另外需要注意的是：Object 的 hashCode() 方法是本地方法，也就是用 C 语言或 C++ 实现的。

### 

### ✔️为什么重写 equals() 时必须重写 hashCode() 方法

因为两个相等的对象的 hashCode 值必须是相等的。也就是说如果 equals 方法判断两个对象是相等的，那这两个对象的 hashCode 
值也要相等。

## ✔️String

### ✔️String、StringBuffer、StringBuilder 的区别

##### 可变性

String 是不可变的，每次修改都会生成新的对象，并将引用指向新的实例，而 StringBuffer 和 StringBuilder 都是可变
的，它们在修改字符串时不会创建新对象，而是直接在原有字符数组上进行操作

StringBuilder 与 StringBuffer 都继承自 AbstractStringBuilder 类，在 AbstractStringBuilder 中也是使用字符
数组保存字符串，不过没有使用 final 和 private 关键字修饰，这个 AbstractStringBuilder 类还提供了很多修改字符
串的方法，比如 append 方法。

##### 线程安全性

String 中的对象是不可变的，可以理解为常量，线程安全。AbstractStringBuilder 是 StringBuilder 和 StringBuffer 
的公共父类，定义了一些字符串的基本操作，如 expandCapacity、append、insert、indexOf 等公共方法。StringBuffer 对
方法加了同步锁或者对调用的方法加了同步锁，所以是线程安全的。StringBuilder 并没有对方法加同步锁，所以是非线程安全的

##### 性能

两者性能差异主要来源于线程安全机制：

StringBuffer 的方法通常是同步的（线程安全），因此会带来一定的性能开销

StringBuilder 没有同步开销（非线程安全），在单线程场景下通常具有更好的性能表现。

相同情况下使用 StringBuilder 相比使用 StringBuffer 仅能获得 10%~15% 左右的性能提升，但却要冒多线程不安全的风险。
另外，具体的性能差异并不是固定的，在现代 JVM 中由于锁优化（如锁消除），两者在某些场景下性能差距可能较小。

##### 对于三者的总结

操作少量的数据：适用 String

单线程下，使用字符串缓冲区处理大量数据：适用 StringBuilder

多线程下，使用字符串缓冲区处理大量数据：适用 StringBuffer

### ✔️String 为什么是不可变的

String 不可变并不是因为 final 直接锁住了数组里面的元素。final 修饰 value 数组，仅仅代表这个数组引用不能指向别的数组，数组内部的元素本身是可以修改的。

真正保证不可变有 3 点：

存储字符的 value 数组是 private 的，外部无法拿到这个数组引用

String 没有对外提供任何可以修改内部字符序列的方法，像 replace、substring、concat 等方法，都不会修改原对象，而是返回新的 String

String 类本身被 final 修饰，不能被继承，避免子类重写方法、破坏封装，打破不可变的特性

### ✔️字符串拼接用 "+" 还是 StringBuilder

Java 不支持用户自定义运算符重载，但语言规范为字符串连接专门定义了 + 和 += 运算符。

```java
String str1 = "he";
String str2 = "llo";
String str3 = "world";
String str4 = str1 + str2 + str3;
```

上面的代码对应的字节码如下：

<img width="1143" height="461" alt="image-20220422161637929" src="https://github.com/user-attachments/assets/4613f29c-424c-4298-b307-c4e33a6a571b" />

对于这里展示的 JDK 8 字节码，字符串"+"拼接被 javac 转换为 StringBuilder.append() 调用。JDK 9 起，javac 
默认改用 invokedynamic 和 StringConcatFactory，因此不能把 StringBuilder 视为所有版本都必须采用的实现方式。

在循环内使用 "+" 进行字符串拼接的话，存在比较明显的缺陷：编译器不会创建单个 StringBuilder 复用，会导致创建过多
的 StringBuilder 对象。StringBuilder 对象是在循环内部被创建的，这意味着每循环一次就会创建一个 StringBuilder 
对象。

如果直接使用 StringBuilder 对象进行字符串拼接的话就不会存在这个问题了：

```java
String[] arr = {"he", "llo", "world"};
StringBuilder s = new StringBuilder();
for (String value : arr) {
    s.append(value);
}
System.out.println(s);
```

在 JDK 9 中，字符串相加 "+" 改为用动态方法 makeConcatWithConstants() 来实现，通过提前分配空间从而减少了部分临时
对象的创建。然而这种优化主要针对简单的字符串拼接，如 `a+b+c`。对于循环中的大量拼接操作，仍然会逐个动态分配内存（类
似于两个两个 append 的概念），并不如手动使用 StringBuilder 来进行拼接效率高

### ✔️String#equals() 和 Object#equals() 有何区别

String 中的 equals 方法是被重写过的，比较的是 String 字符串的值是否相等。Object 的 equals 方法判断两个引用是否指向同一个对象。

### ✔️字符串常量池的作用了解吗

字符串常量池是 JVM 为了提升性能和减少内存消耗针对字符串（String类）专门开辟的一块区域，主要目的是为了避免字符串的重复创建

### ✔️String s1 = new String("abc") 这行代码创建了几个字符串对象

会创建 1 或 2 个字符串对象：

字符串常量池中不存在 "abc"：会创建 2 个字符串对象。一个在字符串常量池中，由 ldc 指令触发创建。一个在堆中，由 new String() 
创建，并使用常量池中的 "abc" 进行初始化

字符串常量池中已存在 "abc"：会创建 1 个 字符串对象。该对象在堆中，由 new String() 创建，并使用常量池中的 "abc" 
进行初始化。

ldc (load constant) 指令是从常量池中加载各种类型的常量，包括字符串常量、整数常量、浮点数常量，甚至类引用等。
对于字符串常量，ldc 指令的行为如下：

1.从常量池加载字符串：ldc 首先检查字符串常量池中是否已经有内容相同的字符串对象。

2.复用已有字符串对象：如果字符串常量池中已经存在内容相同的字符串对象，ldc 会将该对象的引用加载到操作数栈上。

3.没有则创建新对象并加入常量池：如果字符串常量池中没有相同内容的字符串对象，JVM 会在常量池中创建一个新的字符串
对象，并将其引用加载到操作数栈中。

### ✔️String#intern 方法有什么用

是一个 native 方法，用来处理字符串常量池中的字符串对象引用。它的工作流程可以概括为以下两种情况：

1.常量池中已有相同内容的字符串对象：如果字符串常量池中已经有一个与调用 intern() 方法的字符串内容相同的 String 对象，intern() 方法会直接返回常量池中该对象的引用

2.常量池中没有相同内容的字符串对象：如果字符串常量池中还没有一个与调用 intern() 方法的字符串内容相同的对象，intern() 方法会将当前字符串对象的引用添加到字符串常量池中，并返回该引用。

intern() 方法的主要作用是确保字符串引用在常量池中的唯一性

### ✔️String 类型的变量和常量做 "+" 运算时发生了什么

+ 的任意一边是 String，+ 变成字符串拼接，另一边先变成字符串再拼在一起

多个 + 从左向右算，顺序很关键：

```java
System.out.println(1 + 2 + "3"); // 先算 1+2=3，再拼 "3" → "33"
System.out.println("1" + 2 + 3); // 先拼 "1"+2 → "12"，再拼 3 → "123"
```

常量字符串会做编译期优化：

```java
// 字面量常量拼接，编译器直接合并成一个字符串
final String c1 = "a" + "b";
```

不会在运行时新建多个中间对象；但如果含变量，一般是运行时拼接

## 异常

### ✔️Exception 和 Error 有什么区别

在 Java 中，所有的异常都有一个共同的祖先 java.lang 包中的 Throwable 类。Throwable 类有两个重要子类：

Exception：程序本身可以处理的异常，可以通过 catch 来进行捕获。Exception 又分为 Checked Exception(受检查异常，必须处理) 和 Unchecked Exception（不受检查异常，可以不处理）

Error：Error 属于程序无法处理的错误，建议通过 catch 捕获。例如 Java 虚拟机运行错误、虚拟机内存不够错误、类定义错误等。这些异常发生时，Java 虚拟机（JVM）一般会选择线程终止。

### ✔️ClassNotFoundException 和 NoClassDefFoundError 的区别

ClassNotFoundException 是 Exception，使用反射等动态加载时找不到类，是可预期的，可以捕获处理。

NoClassDefFoundError 是 Error，表示 JVM 或类加载器尝试加载类定义时找不到该定义。除了运行时缺少 JAR，还可能由类初始化失败后再次使用该类等情况触发。它通常会终止当前线程，但不等于整个 JVM 必然无法继续运行。

### ✔️Checked Exception 和 Unchecked Exception 有什么区别

Checked Exception 即受检查异常，Java 代码在编译过程中，如果受检查异常没有被 catch 或 throws 关键字处理的话，就没法通过编译。

除了 RuntimeException 及其子类以外，其它的 Exception 类及其子类都属于受检查异常。常见的受检查异常有：IO 相关的异常、ClassNotFoundException、SQLException

Unchecked Exception 即不受检查异常，Java 代码在编译过程中，即使不处理不受检查异常也可以正常通过编译

RuntimeException 及其子类属于非受检查异常；从 JLS 的分类来看，Error 及其子类也属于非受检查异常。常见的 RuntimeException 有：

NullPointerException(空指针错误)

IllegalArgumentException(参数错误比如方法入参错误)

NumberFormatException(字符串转换为数字格式错误，IllegalArgumentException 的子类)

ArrayIndexOutOfBoundsException(数组越界错误)

ClassCastException(类型转换错误)

### ✔️更倾向于使用 Checked Exception 还是 Unchecked Exception

默认使用 Unchecked Exception，只有在必要时才用 Checked Exception。

我们可以把 Unchecked Exception（比如 NullPointerException）看作是代码 Bug。对待 Bug，最好的方式是让它暴露出来然后去修复代码，而不是用 try-catch 去掩盖它。

当这个异常是业务逻辑的一部分，并且调用方必须处理它时使用 Checked Exception，比如余额不足异常。这不是 bug，而是一个正常的业务分支，我需要用 Checked Exception 来强制调用者去处理这种情况，比如提示用户去充值。

### ✔️Throwable 类常用方法有哪些

String getMessage()：返回异常发生时的详细信息

String toString()：返回异常发生时的简要描述

String getLocalizedMessage()：返回异常对象的本地化信息。使用 Throwable 的子类覆盖这个方法，可以生成本地化信息。如果子类没有覆盖该方法，则该方法返回的信息与 getMessage() 返回的结果相同

void printStackTrace()：在控制台上打印 Throwable 对象封装的异常信息

### ✔️try-catch-finally 的使用

try 块：用于捕获异常。其后可接零个或多个 catch 块，如果没有 catch 块，则必须跟一个 finally 块

catch 块：用于处理 try 捕获到的异常。

finally 块：无论是否捕获或处理异常，finally 块里的语句都会被执行。当在 try 块或 catch 块中遇到 return 语句时，finally 语句块将在方法返回之前被执行。

注意不要在 finally 语句块中使用 return。当 try 语句和 finally 语句中都有 return 语句时，try 语句块中的 return 语句会被忽略。这是因为 try 语句中的 return 返回值会先被暂存在一个本地变量中，当执行到 finally 语句中的 return 之后，这个本地变量的值就变为了 finally 语句中的 return 返回值

### ✔️finally 中的代码一定执行吗

不一定，在某些情况下，finally 中的代码不会被执行。

就比如说 finally 之前虚拟机被终止运行的话，finally 中的代码就不会被执行。

另外，如果 JVM 进程被强制终止，例如调用 Runtime.halt()、操作系统直接结束进程或机器掉电，finally 块也可能来不及执行。普通的未捕获异常即使最终导致当前线程结束，在线程结束前仍会按语言规则执行 finally

### 异常使用有哪些要注意的地方

## 反射

### ✔️什么是反射

反射赋予了在运行时分析类以及执行类中方法的能力

通过反射可以获取类的字段、方法、构造器等信息，还可以在访问控制和模块边界允许的情况下进行调用或读写

### 反射的应用场景了解吗

### 反射有什么优缺点

##### 优点

灵活性和动态性：反射允许程序在运行时动态地加载类、创建对象、调用方法和访问字段，根据实际需求（如配置文件、用户输入、注解等）动态地适应和扩展程序
