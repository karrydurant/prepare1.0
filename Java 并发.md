# Java 并发

## ✔️线程

### ✔️什么是线程和进程

##### 进程

进程是程序的一次执行过程，是系统运行程序的基本单位，因此进程是动态的。系统运行一个程序即是一个进程从创建、运行到消亡的过程。

在 Java 中，当我们启动 main 函数时其实就是启动了一个 JVM 的进程，而 main 函数所在的线程就是这个进程中的一个线程，也称主线程。

##### 线程

线程与进程相似，但线程是一个比进程更小的执行单位。一个进程在其执行的过程中可以产生多个线程。与进程不同的是同类的多个线程共享进程的堆和方法区资源，但每个线程有自己的程序计数器、虚拟机栈和本地方法栈，所以系统在产生一个线程，或是在各个线程之间做切换工作时，负担要比进程小得多，线程也被成为轻量级进程。

一个 Java 程序的运行是 main 线程和多个其他线程同时运行

### 线程与进程的关系，区别以及优缺点

一个进程中可以有多个线程，多个线程共享进程的堆和方法区（JDK1.8 之后的元空间）资源，但是每个线程有自己的程序计数器、虚拟机栈和本地方法栈

线程是进程划分成的更小的运行单位。线程和进程最大的不同在于基本上各进程是独立的，而同一进程中的线程极有可能会相互影响。线程执行开销小，但不利于资源的管理与保护，进程相反

##### 程序计数器为什么是私有的

程序计数器主要有以下 2 个作用：

1.字节码解释器通过改变程序计数器来依次读取指令，从而实现代码的流程控制

2.在多线程的情况下，程序计数器用于记录当前线程执行的位置，从而当线程被切换回来的时候能知道线程上次运行到哪了

如果执行的是 native 方法，那么程序计数器记录的是 undefined 地址，只有执行的是 Java 代码时程序计数器记录的才是下一条指令的地址

所以，程序计数器私有主要是为了线程切换后能恢复到正确的执行位置

##### 虚拟机栈和本地方法栈为什么是私有的

虚拟机栈：每个 Java 方法在执行之前会创建一个栈帧用于存储局部变量表、操作数栈、常量池引用等信息。从方法调用直至执行完成的过程，就对应着一个栈帧在 Java 虚拟机栈中入栈和出栈的过程

本地方法栈：和虚拟机栈所发挥的作用非常相似，区别是虚拟机栈为虚拟机执行 Java 方法（也就是字节码）服务，而本地方法栈则为虚拟机使用到的 Native 方法服务。在 HotSpot 虚拟机中和 Java 虚拟机栈合二为一

所以为了保证线程中的局部变量不被别的线程访问，虚拟机栈和本地方法栈是线程私有的。

##### 堆和方法区

堆和方法区是所有线程共享的资源，其中堆是进程中最大的一块内存，主要用于存放新创建的对象（几乎所有对象都在这里分配内存），方法区主要用于存放已加载的类信息、常量、静态变量、即时编译器编译后的代码等数据

### ✔️说说线程的生命周期和状态

Java 线程在运行的生命周期中的指定时刻只可能处于下面 6 种不同状态的其中一个状态：

NEW：初始状态，线程被创建出来但没有被调用 start()

RUNNABLE：运行状态，线程被调用了 start() 等待运行的状态

BLOCKED：阻塞状态，需要等待锁释放

WAITING：等待状态，表示该线程需要等待其他线程做出一些特定动作（通知或中断）

TIMED_WAITING：超时等待状态，可以在指定的时间后自动返回而不是像 WAITING 那样一直等待

TERMINATED：终止状态，表示该线程已经运行完毕

线程创建之后它将处于 NEW（新建） 状态，调用 start() 方法后开始运行，线程这时候处于 READY（可运行） 状态。可运行状态的线程获得了 CPU 时间片（timeslice）后就处于 RUNNING（运行）状态。

在操作系统层面，线程有 READY 和 RUNNING 状态；而在 JVM 层面，只能看到 RUNNABLE 状态，所以 Java 系统一般将这两个状态统称为 RUNNABLE

当线程执行 wait() 方法之后，线程进入 WAITING 状态，进入等待状态的线程需要依靠其他线程的通知才能够返回到运行状态

### ✔️什么是线程上下文切换

线程在执行过程中会有自己的运行条件和状态（上下文），比如程序计数器、栈信息等。当出现如下情况的时候，线程会从占用 CPU 状态中退出。

主动让出 CPU，比如调用了 sleep()，wait() 等

时间片用完，因为操作系统要防止一个线程或者进程长时间占用 CPU 导致其他线程或进程饿死

调用了阻塞类型的系统中断，比如请求 IO，线程被阻塞

被终止或结束运行

这其中前三种都会发生线程切换，线程切换意味着需要保存当前线程的上下文，留待线程下次占用 CPU 时恢复现场。并加载下一个将要占用 CPU 的线程上下文。这就是所谓的上下文切换

上下文切换是现代操作系统的基本功能，因其每次需要保存信息恢复信息，这将会占用 CPU、内存等系统资源进行处理，也就意味着效率会有一定损耗，如果频繁上下文切换就会造成整体效率低下。

### ✔️Thread#sleep() 方法和 Object#wait() 方法对比

共同点：两者都可以暂停线程的执行

区别：

sleep() 方法没有释放锁，而 wait() 方法释放了锁

wait() 通常被用于线程间交互/通信，sleep() 通常被用于暂停执行

wait() 方法被调用后，线程不会自动苏醒，需要别的线程调用同一个对象（作为锁的对象）上的 notify() 或者 notifyAll() 方法。sleep() 方法执行完成后，线程会自动苏醒，或者也可以使用 wait(long timeout) ，超时后线程会自动苏醒。

sleep() 是 Thread 类的静态本地方法，wait() 则是 Object 类的本地方法

### ✔️为什么 wait() 方法不定义在 Thread 中

wait() 是让获得对象锁的线程实现等待，会自动释放当前线程占有的对象锁（每个对象都拥有对象锁），既然要释放当前线程占有的对象锁并让其进入 WAITING 状态，就要操作对应的对象（Object）而不是当前线程（Thread）

为什么 sleep() 方法定义在 Thread 中

因为 sleep() 是让当前线程暂停执行，不涉及到对象类，也不需要获得对象锁

### ✔️可以直接调用 Thread 类的 run 方法吗

new 一个 Thread，线程进入了新建状态。调用 start() 方法，会启动一个线程并使线程进入就绪状态，当分配到时间片后就可以开始运行了。start() 会执行线程的相应准备工作，然后自动执行 run() 方法的内容，这是真正的多线程工作。但是，直接执行 run() 方法，会把 run() 方法当成一个普通方法在调用该方法的线程去执行，并不是多线程

## 多线程

### ✔️并发与并行的区别

并发：两个及两个以上的作业在同一时间段内执行

并行：两个及两个以上的作业在同一时刻执行

### ✔️同步和异步的区别

同步：发出一个调用之后，在没有得到结果之前，该调用就不可以返回，一直等待

异步：调用在发出之后，不用等待返回结果，该调用直接返回

### ✔️单核 CPU 支持 Java 多线程吗

单核 CPU 是支持 Java 多线程的。操作系统通过时间片轮转的方式，将 CPU 时间分配给不同的线程。尽管单核 CPU 一次只能执行一个任务，但通过快速在多个线程之间切换，可以让用户感觉任务是同时进行的

操作系统主要通过两种线程调度方式来管理多线程的执行：

抢占式调度：操作系统决定何时暂停当前正在运行的线程，并切换到另一个线程执行。这种切换通常是由系统时钟中断（时间片轮转）或其他高优先级事件（如 I/O 操作完成）触发的。这种方式存在上下文切换开销，但公平性和 CPU 资源利用率较好，不易阻塞。

协同式调度：线程执行完毕后，主动通知系统切换到另一个线程。这种方式可以减少上下文切换带来的性能开销，但公平性差，易阻塞。

Java 使用的线程调度是抢占式的。JVM 本身不负责线程的调度，而是将线程的调度委托给操作系统。操作系统通常会基于线程优先级和时间片来调度线程的执行，高优先级的线程通常获得 CPU 时间片的机会更多。

### ✔️单核 CPU 上运行多个线程效率一定会高吗

效率是否会高，取决于线程的类型和任务的性质。一般有两种类型的线程：

CPU 密集型：CPU 密集型的线程主要进行计算和逻辑处理，需要占用大量的 CPU 资源

IO 密集型：IO 密集型的线程主要进行输入输出操作，如读写文件、网络通信等，需要等待 IO 设备的响应，而不占用太多的 CPU 资源

在单核 CPU 上，同一时刻只能有一个线程在运行，其他线程需要等待 CPU 的时间片分配。如果线程是 CPU 密集型的，那么多个线程同时运行会导致频繁的线程切换，增加了系统的开销，降低了效率。如果线程是 IO 密集型的，那么多个线程同时运行可以利用 CPU 在等待 IO 时的空闲时间，提高了效率

因此，对于单核 CPU 来说，如果任务是 CPU 密集型的，那么开很多线程会影响效率；如果任务是 IO 密集型的，那么开很多线程会提高效率。

## 死锁

### ✔️什么是线程死锁

多个线程同时被阻塞，它们中的一个或是全部都在等待某个资源被释放，由于线程被无限期地阻塞，因此程序不能正常终止

```java
public class DeadLockDemo {
    // 两个锁对象
    private static Object resource1 = new Object();
    private sttaic Object resource2 = new Object();

    public static void main(String[] args) {
        // 线程1：先拿 A，再拿 B
        new Thread(() -> {
            synchronized (lockA) {
                System.out.println("线程1 获取到 lockA");
                try {
                    Thread.sleep(100); // 给线程 2 时间拿到 lockB
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                System.out.println("线程1 尝试获取 lockB");
                synchronized (lockB) {
                    System.out.println("线程1 获取到 lockB");
                }
            }
        }, "Thread-1").start();

        // 线程2：先拿B，再拿A
        new Thread(() -> {
            synchronized (lockB) {
                System.out.println("线程2 获取到 lockB");
                try {
                    // 给线程1 足够时间拿到 A 
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                System.out.println("线程2 尝试获取 lockA");
                synchronized (lockA) {
                    System.out.println("线程2 获取到 lockA");
                }
            }
        }, "Thread-2").start();
    }
}
```

产生死锁的四个必要条件：

互斥条件：该资源任意一个时刻只由一个线程占用

请求与保持条件：一个线程因请求资源而阻塞时，对已获得的资源保持不放

不剥夺条件：线程已获得的资源在未使用完之前不能被其他线程强行剥夺，只有自己使用完毕后才释放资源。

循环等待条件：若干线程之间形成一种头尾相接的循环等待资源关系

### ✔️如何预防和避免线程死锁

预防死锁：

一次性申请所有的资源；占用部分资源的线程进一步申请其他资源时，如果申请不到，可以主动释放它占有的资源；靠按序申请资源来预防。按某一顺序申请资源，释放资源则反序释放。破坏循环等待条件。

避免死锁：

避免死锁就是在资源分配时，借助于算法对资源分配进行计算评估，使其进入安全状态

安全状态指的是系统能按照某种线程推进顺序来为每个线程分配所需资源，直到满足每个线程对资源的最大需求，使每个线程都可顺利完成。称 <P1、P2、P3.....Pn> 序列为安全序列

## JMM（Java 内存模型）

### ✔️CPU 缓存模型

##### 为什么要有 CPU 高速缓存

类比开发网站后台系统使用的缓存（比如 Redis）是为了解决程序处理速度和访问常规关系型数据库速度不对等的问题。CPU 缓存
则是为了解决 CPU 处理速度和内存处理速度不对等的问题。

程序运行的时候把外存的数据复制到内存，由于内存处理速度远远高于外存，这样就提高了处理速度

CPU Cache 缓存的是内存数据用于解决 CPU 处理速度和内存不匹配的问题，内存缓存的是硬盘数据用于解决硬盘访问速度过慢
的问题

现代的 CPU Cache 通常分为三层：分别叫 L1、L2、L3 Cache。有些 CPU 可能还有 L4 Cache

##### CPU Cache 的工作方式

先复制一份数据到 CPU Cache 中，当 CPU 需要用到的时候就可以直接从 CPU Cache 中读取数据，当运算完成后，再将运算得
到的数据写回 Main Memory 中。

但是，这样存在内存缓存不一致的问题。比如我执行一个 i++ 操作的话，如果两个线程同时执行的话，假设两个线程从 CPU Cache 
中读取的 i=1，两个线程做了 i++ 运算完之后再写回 Main Memory 之后 i=2，而正确结果应该是 i=3。

##### CPU 为解决内存缓存不一致问题通过制定缓存一致协议或其它手段来解决

这个缓存一致性协议指的是在 CPU 高速缓存与主内存交互的时候要遵守的规则和规范。不同的 CPU 中，使用的缓存一致性协议通常也
会有所不同。

CPU 缓存一致性由处理器及其内存子系统协同实现。不同处理器架构还会规定各类内存访问在其他处理器看来可以按什么顺序出现，这通常
称为硬件内存模型。JMM 位于更高的语言层，JVM 需要把它的要求映射到具体处理器提供的指令和屏障上。

### 指令重排序

为了提升执行速度/性能，计算机在执行程序代码的时候，会对指令进行重排序。

##### 什么是指令重排序

简单来说就是系统在执行代码的时候并不一定是按照你写的代码的顺序依次执行。

常见的指令重排序有下面 2 种情况：

编译器优化重排：编译器（包括 JVM、JIT 编译器等）在不改变单线程程序语义的前提下，重新安排语句的执行顺序。

指令并行重排：现代处理器采用了指令级并行技术来将多条指令重叠执行。如果不存在数据依赖性，处理器可以改变语句对应机器指令的执行顺序。

### happens-before 原则



## ✔️volatile 关键字

### ✔️如何保证变量的可见性

在 Java 中，volatile 关键字可以保证变量的可见性。对某个 volatile 变量的写入 happens-before 于后续对同一变量的读取，因此读线程能够看到该写入以及写入前按 happens-before 传递过来的结果。这是 JMM 规定的语义，不等同于要求每次访问都绕过 CPU 缓存、直接读写物理主存。

Java 的 volatile 由 JMM 定义可见性和有序性保证，不能解释为"禁用 CPU 缓存"

### ✔️如何禁止指令重排序

在 Java 中，volatile 关键字除了可以保证变量的可见性，还有一个重要的作用就是防止 JVM 的指令重排序。如果将变量声明为 volatile，在对这个变量进行读写操作的时候，会通过插入特定的内存屏障来禁止指令重排序（不是禁止所有重排，只限制和 volatile 读写相关的重排）

### ✔️volatile 与 happens-before 的关系

happens-before 原则中与 volatile 直接相关的是 volatile 变量规则：

对一个 volatile 变量的写操作 happens-before 于后续对该 volatile 变量的读操作

也就是说，如果线程 A 写入了一个 volatile 变量，线程 B 随后读取了同一个 volatile 变量，那么线程 A 在写入 volatile 变量之前所做的所有修改（包括对非 volatile 变量的修改），对线程 B 都是可见的

这个规则配合 happens-before 的传递性规则，可以实现一种轻量级的线程间通信

```java
public class VolatileHappensBeforeDemo {
    private int a = 0;
    private int b = 0;
    private volatile boolean flag = false;
    // 线程 A 执行
    public void writer() {
        a = 1;           // 操作1：普通写
        b = 2;           // 操作2：普通写
        flag = true;     // 操作3：volatile 写
    }
    // 线程 B 执行
    public void reader() {
        if (flag) {
            int x=a;     // x 一定等于 1
            int y=b;     // y 一定等于 2
            System.out.println("x=" + x + ", y=" + y);
        }
    }
}
```

volatile 变量的写-读操作，不仅保证了 volatile 变量本身的可见性，还通过 happens-before 的传递性"顺带"保证了相关数据的可见性

### ✔️volatile 可以保证原子性吗

volatile 关键字能保证变量的可见性，但不能保证对变量的操作是原子性的。

比如 "a++" 操作不是原子性的，它是一个复合操作：

1.读取 a 的值

2.对 a 加 1

3.将 a 的值写回内存

volatile 是无法保证这三个操作具有原子性的，有可能出现：

线程 1 对 a 进行读取操作之后，还未对其进行修改。线程 2 又读取了 a 的值并对其进行修改（+1），再将 a 的值写回内存

线程 2 操作完毕后，线程 1 对 a 的值进行修改（+1），再将 a 的值写回内存

这也就导致两个线程分别对 a 进行了一次自增操作后，a 实际上只增加了 1

使用 synchronized 改进：

```java
public synchronized void increase() {
    a++;
}
```

使用 AtomicInteger 改进：

```java
public AtomicInteger a = new AtomicInteger();

public void increase() {
    a.getAndIncrement();
}
```

使用 ReentrantLock 改进：

```java
Lock lock = new ReentrantLock();
public void increase() {
    lock.lock();
    try {
        a++;
    } finally {
        lock.unlock();
    }
}
```

## 乐观锁和悲观锁

### ✔️什么是悲观锁

悲观锁总是假设最坏的情况，认为共享资源每次被访问的时候就会出现问题（比如共享数据被修改），所以每次在获取资源操作的时候都会上锁，这样其他线程想拿到这个资源就会阻塞直到锁被上一个持有者释放。也就是说，共享资源每次只给一个线程使用，其它线程阻塞，用完后再把资源转让给其它线程。

像 Java 中 synchronized 和 ReentrantLock 等独占锁就是悲观锁思想的实现。

高并发的场景下，激烈的锁竞争会造成线程阻塞，大量阻塞线程会导致系统的上下文切换，增加系统的性能开销。并且，悲观锁还可能会存在死锁问题，影响代码的正常运行。

### ✔️什么是乐观锁

乐观锁总是假设最好的情况，认为共享资源每次被访问的时候不会出现问题，线程无需提前获取锁、不会被阻塞，正常走完业务计算，只是在提交修改时去验证对应的资源是否被其他线程修改了（版本号机制或 CAS 算法）

在 Java 中 java.util.concurrent.atomic 包下的原子变量类（如 AtomicInteger、LongAdder）就是使用了乐观锁的一种实现方式—— CAS

高并发的场景下，乐观锁相比悲观锁来说，不存在锁竞争造成线程阻塞，也不会有死锁的问题，在性能上往往会更胜一筹。但是，如果冲突频繁发生（写占比非常多的情况），会频繁失败和重试，这样同样很影响性能，导致 CPU 飙升

不过，大量失败重试的问题也是可以解决的，像我们前面提到的 LongAdder 以空间换时间的方式就解决了这个问题

### ✔️乐观锁和悲观锁各适合什么场景

悲观锁多用于写比较多的情况（多写场景，竞争激烈），这样可以避免频繁失败和重试影响性能，悲观锁的开销是固定的。不过，如果乐观锁解决了频繁失败和重试这个问题的话（比如 LongAdder），也是可以考虑使用乐观锁的，要视实际情况而定。

乐观锁通常多用于写较少的情况（多读场景，竞争少），这样可以避免频繁加锁影响性能。不过乐观锁主要针对的对象是单个共享变量

### ✔️如何实现乐观锁

##### 版本号机制

一般是在数据表中加上一个数据版本号 version 字段，表示数据被修改的次数。当数据被修改时，version 值会加一。当线程 A 要更新数据值时，在读取数据的同时也会读取 version 值，在提交更新时，只有刚才读取到的 version 值和当前数据库中的 version 值相等时才更新，否则重试更新操作，直到更新成功。

##### CAS 算法

CAS 的全称是 Compare And Swap（比较与交换），用于实现乐观锁，被广泛应用于各大框架中。CAS 的思想很简单，就是用一个预期值和要更新的变量值进行比较，两值相等才会进行更新。

CAS 是一个原子操作，底层依赖于一条 CPU 的原子指令

CAS 涉及到三个操作数：

V：要更新的变量值

E：预期值

N：拟写入的新值

当且仅当 V 的值等于 E 时，CAS 通过原子方式用新值 N 来更新 V 的值。如果不等，说明已经有其它线程更新了 V，则当前线程放弃更新。

当多个线程同时使用 CAS 操作一个变量时，只有一个会胜出，并成功更新，其余均会失败，但失败的线程并不会被挂起，仅是被告知失败，并且允许再次尝试，当然也允许失败的线程放弃操作。

sun.misc 包下的 Unsafe 类提供了 compareAndSwapObject、compareAndSwapInt、compareAndSwapLong 方法来实现的对 Object、int、long 类型的 CAS 操作

### ✔️CAS 算法有哪些问题

##### ABA 问题

如果一个变量 V 初次读取的时候是 A 值，并且在准备赋值的时候检查到它仍然是 A 值，也不能说明它的值没有被其他线程修改过，因为在这段时间它的值可能被改为其他值，然后又改回 A

解决思路是在变量前面追加版本号或时间戳。JDK 1.5 以后的 AtomicStampedReference 类就是用来解决 ABA 问题的，其中的 compareAndSet() 方法就是首先检查当前引用是否等于预期引用，并且当前标志是否等于预期标志，如果全部相等，则以原子方式将该引用和该标志的值设置为给定的更新值。

##### 循环时间长开销大

CAS 提供单次原子比较交换，调用方通常以自旋方式围绕 CAS 重试，也就是不成功就一直循环执行直到成功。如果长时间不成功，会给 CPU 带来非常大的执行开销。

如果 JVM 能够支持处理器提供的 pause 指令，那么自旋操作的效率将有所提升。pause 指令有两个作用：

1.延迟流水线执行指令：pause 指令可以延迟指令的执行，从而减少 CPU 的资源消耗。具体的延迟时间取决于处理器的实现版本，在某些处理器上，延迟时间可能为零。

2.避免内存顺序冲突：在退出循环时，pause 指令可以避免由于内存顺序冲突而导致的 CPU 流水线被清空，从而提高 CPU 的执行效率。

##### 只能保证一个共享变量的原子操作

CAS 操作仅能对单个共享变量有效。当需要操作多个共享变量时，CAS 就显得无能为力。不过，从 JDK 1.5 开始，Java 提供了 AtomicReference 类，这使得我们能够保证引用对象之间的原子性。通过将多个变量封装在一个对象中，我们可以使用 AtomicReference 来执行 CAS 操作。

除了 AtomicReference 这种方式之外，还可以利用加锁来保证。

### ✔️乐观锁和悲观锁的总结

| 对比维度 | 乐观锁 | 悲观锁 |
| 核心假设 | 假设冲突很少发生，提交更新时才验证 | 假设冲突必然发生，读取时就加锁 |
| 常见实现 | CAS 或版本号机制 | Java 监视器、Lock 或数据库锁等，具体实现可能包含自旋、排队和被挂起 |
| 竞争时行为 | 更新失败后由业务逻辑决定重试、放弃或回退。 | 获取失败的线程可能自旋、排队或被挂起，取决于具体锁实现 |
| 并发开销 | CPU 消耗（高并发写时频繁自旋重试） | 上下文切换开销（线程挂起与唤醒） |
| 死锁风险 | 无死锁 | 有死锁风险 |
| 数据库实现 | UPDATE ... SET version = version + 1 | SELECT ... FOR UPDATE |
| Java 代表类 | AtomicInteger、LongAdder、StampedLock | synchronized、ReentrantLock |
| 适用场景 | 读多写少、并发冲突概率低的业务 | 多写少读，数据一致性要求高的业务 |

## synchronized 关键字

### ✔️synchronized 是什么？有什么用？

synchronized 是 Java 中的一个关键字，翻译成中文是同步的意思，主要解决的是多个线程之间访问资源的同步性，可以保证被它修饰的方法或者代码块在任意时刻只能有一个线程执行。

在 Java 早期版本中，synchronized 属于重量级锁，效率低下。这是因为监视器锁（monitor）是依赖于底层操作系统的 Mutex Lock 来实现的，Java 的线程是映射到操作系统的原生线程之上的。如果要挂起或者唤醒一个线程，都需要操作系统帮忙完成，而操作系统实现线程之间的切换需要从用户态转换到内核态，这个状态之间的转换需要相对比较长的时间，时间成本相对较高。

不过，在 Java 6 之后， synchronized 引入了大量的优化如自旋锁、适应性自旋锁、锁消除、锁粗化、偏向锁、轻量级锁等技术来减少锁操作的开销，这些优化让 synchronized 锁的效率提升了很多

### ✔️如何使用 synchronized

1.修饰实例方法

给当前对象实例加锁，进入同步代码前要获得当前对象实例的锁

```java
synchronized void method() {

}
```

2.修饰静态方法（锁当前类）

给当前类加锁，会作用于类的所有对象实例，进入同步代码前要获得当前 class 的锁

这是因为静态成员不属于任何一个实例对象，归整个类所有，不依赖于类的特定实例，被类的所有实例共享

```java
synchronized sttaic void method() {

}
```

静态 synchronized 方法和非静态 synchronized 方法之间的调用互斥吗？

不互斥，如果一个线程 A 调用一个实例对象的非静态 synchronized 方法，而线程 B 需要调用这个实例对象所属类的静态 synchronized 方法，是允许的，不会发生互斥现象，因为访问静态 synchronized 方法占用的锁是当前类的锁，而访问非静态 synchronized 方法占用的锁是当前实例对象锁。

3.修饰代码块（锁指定对象/类）

对括号里指定的对象/类加锁：

synchronized(object) 表示进入同步代码块前要获得给定对象的锁

synchronized(类.class) 表示进入同步代码块钱要获得给定 Class 的锁

```java
synchronized(this) {

}
```

### ✔️构造方法可以用 synchronized 修饰吗

构造方法不能使用 synchronized 关键字修饰。不过，可以在构造方法内部使用 synchronized 代码块

构造方法本身是线程安全的，但如果在构造方法中涉及到共享资源的操作，就需要采取适当的同步措施来保证整个构造过程的线程安全

### ✔️synchronized 底层原理了解吗

##### synchronized 修饰同步语句块的情况

```java
public class SynchronizedDemo {
    public void method() {
        synchronized (this) {
            System.out.println("synchronized 代码块");
        }
    }
}
```

通过查看字节码可以发现：synchronized 同步语句块的实现使用的是 monitorenter 和 monitorexit 指令，其中 monitorenter 指令指向同步代码块的开始位置，monitorexit 指令则指明同步代码块的结束位置。

上述代码对应的字节码出现了两处 monitorexit 指令，这是为了保证锁在同步代码块正常执行以及出现异常的这两种情况下都能被正确释放。

当执行 monitorenter 指令时，线程试图获取锁也就是获取对象监视器 monitor 的持有权，如果锁的计数器为 0 则表示锁可以被获取，获取后将锁计数器设为 1 也就是加 1

HotSpot 里 Java 的 synchronized 底层依赖 ObjectMonitor（监视器）；每个 Java 对象在底层都绑定一个 Monitor；wait() / notify() / notifyAll() 是操作这个 Monitor 的，调用前你必须先拿到这个对象的 Monitor 锁，没拿到就会直接抛 IllegalMonitorStateException。这也就是为什么 wait() / notify() / notifyAll() 需要在 synchronized 内部执行，因为在外部就代表当前不持有对象的监视器锁

对象锁的拥有者线程才可以执行 monitorexit 指令来释放锁。在执行 monitorexit 指令后，将锁计数器设为 0，表明锁被释放，其他线程可以尝试获取锁。

##### synchronized 修饰方法的情况

```java
public class SynchronizedDemo2 {
    public synchronized void method() {
        System.out.println("synchronized 方法");
    }
}
```

这种情况并没有用 monitorenter 指令和 monitorexit 指令，取而代之的是 ACC_SYNCHRONIZED 标识，该标识指明了该方法是一个同步方法。JVM 通过该 ACC_SYNCHRONIZED 访问标志来辨别一个方法是否声明为同步方法，从而执行相应的同步调用。

如果是实例方法，JVM 会尝试获取实例对象的锁。如果是静态方法，JVM 会尝试获取当前 class 的锁。

### ✔️synchronized 和 volatile 有什么区别

volatile 关键字是线程同步的轻量级实现，所以 volatile 性能肯定比 synchronized 关键字要好。但是 volatile 关键字只能用于变量而 synchronized 关键字可以修饰方法以及代码块。

volatile 关键字能保证数据的可见性，但不能保证数据的原子性。synchronized 关键字两者都能保证。

volatile 主要用于解决变量在多个线程之间的可见性，而 synchronized 关键字解决的是多个线程之间访问资源的同步性

### synchronized 和 volatile 有什么区别

volatile 关键字是线程同步的轻量级实现，所以 volatile 性能肯定比 synchronized 关键字要好。但是 volatile 关键字只能用于变量而 synchronized 关键字可以修饰方法以及代码块

volatile 关键字能保证数据的可见性，但不能保证原子性。synchronized 关键字两者都能保证

volatile 关键字主要用于解决变量在多个线程之间的可见性，而 synchronized 关键字主要解决的是多个线程之间访问资源的同步性

性能对比：



## ReentrantLock

### ✔️ReentrantLock 是什么

ReentrantLock 实现了 Lock 接口，是一个可重入且独占式的锁，和 synchronized 关键字类似。不过 ReentrantLock 更灵活、更强大，增加了轮询、超时、中断、公平锁和非公平锁等高级功能。

ReentrantLock 里面有一个内部类 Sync，Sync 继承 AQS，添加锁和释放锁的大部分操作实际上都是在 Sync 中实现的。Sync 有公平锁 FairSync 和非公平锁 NonfairSync 两个子类

ReentrantLock 默认使用非公平锁，也可通过构造器来显示指定使用公平锁

```java
// 传入一个 boolean 值，true 时为公平锁，false 时为非公平锁
public ReentrantLock(boolean fair) {
    sync = fair ? new FairSync() : new NonfairSync();
}
```

### ✔️公平锁和非公平锁有什么区别

公平锁：在存在竞争时，通常优先让等待时间最长的线程获取锁，但不保证操作系统的线程调度严格按时间顺序执行。ReentrantLock 的无参 tryLock() 也不会遵守公平设置

非公平锁：锁被释放后，后申请的线程可能会先获取到锁，是随机或者按照其他优先级排序的。性能更好，但可能会导致某些线程永远无法获取到锁

### ✔️synchronized 和 ReentrantLock 有什么异同

##### 两者都是可重入锁

可重入锁 也叫递归锁，指的是线程可以再次获取自己的内部锁。比如一个线程获取了某个对象的锁，此时这个对象锁还没有释放，当其再次想要获取这个对象的锁的时候还是可以获取的，如果是不可重入锁的话，就会造成死锁。

JDK 中常用的锁（如 synchronized、ReentrantLock、ReentrantReadWriteLock）是可重入的，但并不是所有 Lock 实现都支持可重入，例如 StampedLock 就是不可重入的。

在下面的代码中，method1() 和 method2() 都被 synchronized 关键字修饰，method1() 调用了 method2()。

```java
public class SynchronizedDemo {
    public synchronized void method1() {
        System.out.println("方法1");
        method2();
    }

    public synchronized void method2() {
        System.out.println("方法2");
    }
}
```

由于 synchronized 锁是可重入的，同一个线程在调用 method1() 时可以直接获得当前对象的锁，执行 method2() 的时候可以再次获取这个对象的锁，不会产生死锁问题。假如 synchronized 是不可重入锁的话，由于该对象的锁已被当前线程所持有且无法释放，这就导致线程在执行 method2() 时获取锁失败，会出现死锁问题。

##### synchronized 依赖于 JVM 而 ReentrantLock 依赖于 API

ReentrantLock 是 JDK 层面实现的（也就是 API 层面，需要 lock() 和 unlock() 方法配合 try/finally 语句块来完成），所以我们可以通过查看它的源代码，来看它是如何实现的

##### ReentrantLock 比 synchronized 增加了一些高级功能

1.等待可中断：ReentrantLock 提供了一种能够中断等待锁的线程的机制，痛过 lock.lockInterruptibly() 来实现这个机制。也就是说当前线程在等待获取锁的过程中，如果其他线程中断当前线程，当前线程就会抛出 InterruptedException 异常，可以捕捉该异常进行相应处理。

2.可配置公平策略：ReentrantLock 可以指定公平或非公平策略，默认是非公平的，可通过 ReentrantLock(boolean fair) 构造方法配置。synchronized 不提供公平性配置，也不承诺等待线程按先后顺序获得监视器。

3.通知机制更强大：ReentrantLock 通过绑定多个 Condition 对象，可以实现分组唤醒和选择性通知。这解决了 synchronized 只能随机唤醒或全部唤醒的问题，为复杂的线程协作场景提供了支持

4.支持超时：ReentrantLock 提供了 tryLock(timeout) 的方法，可以指定等待获取锁的最长等待时间，如果超过了等待时间，就会获取锁失败，不会一直等待。

### ✔️关于 Condition 接口的补充

Condition 是 JDK1.5 之后才有的，它具有很好的灵活性，比如可以实现多路通知功能，也就是同一个 Lock 实例可以创建多个绑定于该锁的 Condition 对象，每个 Condition 维护独立的等待队列，线程调用某个 Condition 的 await ()，就会在该条件队列上等待，signal 只唤醒该队列上的等待节点

##### 通过 ReentrantLock + Condition 实现生产者消费者

```java
import java.util.LinkedList;
import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class ConditionDemo {
    // 共享队列，最大容量
    private static final int MAX_SIZE = 5;
    private final LinkedList<Integer> queue = new LinkedList<>();

    // 显示锁
    private final ReentrantLock lock = new ReentrantLock();
    // 两个条件变量，两个独立等待队列
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    // 生产数据
    public void put(int val) throws InterruptedException {
        lock.lock();
        try {
            // 队列满了，在 notFull 上等待，等待非空
            while (queue.size() == MAX_SIZE) {
                System.out.println("队列已满，生产者等待 notFull");
                notFull.await();
            }
            queue.add(val);
            System.out.println(Thread.currentThread().getName() + " 生产：" + val + "，队列：" + queue);
            // 生产成功，唤醒消费者
            notEmpty().signal();
        } finally {
            lock.unlock();
        }
    }

    // 消费数据
    public int take() throws InterruptedException {
        lock.lock();
        try {
            // 队列为空，在 notEmpty 上等待
            while (queue.isEmpty()) {
                System.out.println("队列为空，消费者等待 notEmpty");
                notEmpty.await();
            }
            Integer val = queue.removeFirst();
            System.out.println(Thread.currentThread().getName() + " 消费：" + val + "，队列：" + queue);
            // 消费成功，唤醒生产者
            notFull.signal();
            return val;
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) {
        Condition demo = new ConditionDemo();

        // 生产者线程
        Thread producer = new Thread(() -> {
            for (int i = 1; i <= 10; i++) {
                try {
                    demo.put(i);
                    Thread.sleep(300);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        }, "生产者");

        // 消费者线程
        Thread consumer = new Thread(() -> {
            for (int i = 1; i <= 10; i++) {
                try {
                    demo.take();
                    Thread.sleep(500);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        }, "消费者");

        producer.start();
        consumer.start();
    }
}
```

### ✔️关于等待可中断的补充

lockInterruptibly() 会让获取锁的线程在阻塞等待的过程中可以响应中断，即当前线程在获取锁时发现锁被其他线程持有进行阻塞等待，在阻塞等待的过程中，如果其他线程中断当前线程 interrupt()，就会抛出 InterruptedException 异常，可以捕获该异常，做一些处理操作

### ✔️关于支持超时的补充

tryLock(timeout) 方法尝试在指定的超时时间内获取锁。如果成功获取锁，则返回 true；如果在得到锁之前超时，则返回 false。此功能在以下几种场景中非常有用：

防止死锁：在复杂的锁场景中，tryLock(timeout) 通过允许线程在合理的时间内放弃并重试来帮助预防死锁

提高响应速度：防止线程无限期阻塞

处理时间敏感的操作：对于具有严格时间限制的操作，tryLock(timeout) 允许线程在无法及时获取锁时继续执行替代操作

### ✔️可中断锁和不可中断锁有什么区别

线程在获取锁的过程中被阻塞，是否能因为中断而提前放弃等待

不可中断锁：线程在等待锁期间即使收到中断信号，也不会退出阻塞状态，而是一直等待直到获取锁，中断状态会被保留，但不影响锁的获取过程

synchronized 属于典型的不可中断锁。

ReentrantLock#lock() 也是不可中断的

可中断锁：线程在等待锁的过程中如果收到中断信号，会立即停止等待并抛出 InterruptedException，从而有机会进行取消或错误处理

ReentrantLock#lockInterruptibly() 实现了可中断锁。

ReentrantLock#tryLock(long time, TimeUnit unit)（带超时的尝试获取）也是可中断的

## ThreadLocal

### ✔️ThreadLocal 有什么用

通常情况下，我们创建的变量可以被任何一个线程访问和修改。这在多线程环境中可能导致数据竞争和线程安全问题。那么，如果想让每个线程都有自己的专属本地变量，该如何实现

JDK 中提供的 ThreadLocal 类正是为了解决这个问题。ThreadLocal 类允许每个线程绑定自己的值。每个线程都有自己独立的"盒子"，用于存储私有数据，确保不同线程之间的数据互不干扰。

当你创建一个 ThreadLocal 变量时，每个访问该变量的线程都会拥有一个独立的副本。线程可以通过 get() 方法获取自己线程的本地副本，或通过 set() 方法修改该副本的值，从而避免了线程安全问题

### ✔️ThreadLocal 原理了解吗

Thread 类里有 threadLocals 和 inheritableThreadlocals 两个变量，当线程调用 ThreadLocal 的 set/get 方法时，会创建这两个变量（实际用的是 ThreadLocalMap 的 set/get 方法）。这两个变量都是 ThreadLocalMap 类型的，可以存储以 ThreadLocal实例 为 key，Object 对象为 value 的键值对

### ✔️ThreadLocal 内存泄漏问题是怎么导致的

ThreadLocalMap 持有 Entry[] 数组；Entry 继承了 WeakReference，并通过父类弱引用 ThreadLocal 实例，当 ThreadLocal 实例不在被强引用（`ThreadLocal<Object> tl = new ThreadLocal<>()`），但线程持续存活、ThreadLocalMap 长期存在时，key 为 null 的 entry 无法被回收

```java
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;
    Entry (ThreadLocal<?> k, Object v) {
        super(k);
        value=v;    
    }
}
```

## 线程池

### ✔️什么是线程池

顾名思义，线程池就是管理一系列线程的资源池。当有任务要处理时，直接从线程池中获取线程来处理，处理完之后线程并不会立即被销毁，而是等待下一个任务。

### ✔️为什么要使用线程池

 使用线程池主要带来以下几个好处：

降低资源消耗：线程池里的线程是可以重复利用的。一旦线程完成了某个任务，它不会立即销毁，而是回到池子里等待下一个任务。这就避免了频繁创建和销毁线程带来的开销。

提高响应速度：因为线程池里通常会维护一定数量的核心线程，任务来了之后，可以直接交给这些已经存在的、空闲的线程去执行，省去了创建线程的时间，任务能够更快地得到处理。

提高线程的可管理性：线程池允许我们统一管理池中的线程。我们可以配置线程池的大小（核心线程数、最大线程数）、任务队列的类型和大小、拒绝策略等。这样就能控制并发线程的总量，防止资源耗尽，保证系统的稳定性。同时，线程池通常也提供了监控接口，方便我们了解线程池的运行状态（比如有多少活跃线程、多少任务在排队等），便于调优。

### 如何创建线程池

方式一：通过 ThreadPoolExecutor 构造函数直接创建

方式二：通过 Executors 工具类创建

### 为什么不推荐使用内置线程池

### ✔️线程池的拒绝策略有哪些

如果当前运行的线程数量达到最大线程数并且队列已经被放满了任务时，ThreadPoolExecutor 定义了一些策略：

ThreadPoolExecutor.AbortPolicy：抛出 RejectedExecutionException 来拒绝新任务的处理

ThreadPoolExecutor.CallerRunsPolicy：调用执行者自己的线程运行任务，也就是直接在调用 execute 方法的线程中运行被拒绝的任务，如果执行线程已关闭则会丢弃该任务。这种策略会降低对于新任务提交速度，影响程序的整体性能。如果应用程序可以承受此延迟并且要求任何一个任务请求都要被执行的话，可以选择这个策略。

ThreadPoolExecutor.DiscardPolicy：不处理新任务，直接丢弃掉

ThreadPoolExecutor.DiscardOldestPolicy：此策略将丢弃最早的未处理的任务请求

### 线程池常用的阻塞队列有哪些



### ✔️线程池处理任务的流程了解吗

如果当前运行的线程数小于核心线程数，那么就会新建一个线程来执行任务

如果当前运行的线程数等于或大于核心线程数，就尝试把该任务放入到任务队列中等待执行

如果向任务队列投放任务失败了（队列已满），但是当前运行的线程数是小于最大线程数的，就新建一个线程来执行任务

如果当前运行的线程数已经等同于最大线程数了，新建线程将会使当前运行的线程超出最大线程数，那么当前任务会被拒绝，拒绝策略会调用 RejectedExecutionHandler.rejectedExecution() 方法。

线程池在提交任务前，可以提前创建线程吗？

ThreadPoolExecutor 提供了两个方法帮助我们在提交任务之前，完成核心线程的创建，从而实现线程池预热的效果：

prestartCoreThread()：尝试启动一个核心线程，线程启动后阻塞等待任务，如果当前线程池的工作线程数量已经达到核心线程数，无法新增，返回 false，否则尝试新增一个核心线程，成功则返回 true。

### ✔️线程池中线程异常后，销毁还是复用

分两种提交方式：

使用 execute() 提交任务：如果任务执行抛出未捕获的异常，异常会向外抛出，导致当前工作线程终止，异常会打印输出。线程池会感知到线程退出，并新建一个线程来替换它，保证线程池的线程数量维持在配置的核心线程数。

使用 submit() 提交任务：submit 会把任务包装成 FutureTask，任务抛出的异常会被内部捕获，封装到返回的 Future 对象中，不会向外抛出。只有调用 Future.get() 的时候，才会抛出 ExecutionException 拿到原始异常。这种情况下线程不会终止，执行完任务后正常放回线程池复用。

简单来说：execute() 提交，未捕获异常会造成线程终止，线程池新建线程补上；submit() 提交，异常被封装在 Future中，线程可以继续复用。

如果任务内部手动 try-catch 捕获了异常，无论哪种提交方式，线程都不会终止，正常复用。

这种设计允许 submit() 提供更灵活的错误处理机制，因为它允许调用者决定如何处理异常，而 execute() 则适用于那些不需要关注执行结果的场景。

### ✔️如何设定线程池的大小

如果线程池线程数量设置得太小，当大量任务同时到来时，很多任务会排队等待执行。如果使用无界队列，任务持续堆积有可能引发 OOM；如果是有界队列，队列满之后新任务会被拒绝，CPU 也无法得到充分利用。

如果线程数量设置得太大，大量线程会争抢 CPU 资源，引发频繁的上下文切换，带来额外开销，反而降低整体执行效率。

CPU 密集型任务：经验参考值为 N+1，N 代表 CPU 逻辑核心数。这类任务主要消耗 CPU 算力，多出来的一个线程用作兜底，防止某个线程因为缺页中断等原因短暂阻塞，造成 CPU 空闲。

I/O 密集型任务：2N 只是简化经验值，并不通用。通用计算公式是：线程数 = N × (1 + 等待时间 / 计算时间)。I/O 密集型任务的线程大部分时间都在等待磁盘、网络、数据库等 IO 操作，这段时间并不占用 CPU，因此可以配置更多线程；IO 等待占比越高，可配置的线程数就越大。

（N 是 CPU 逻辑核心数，不是物理核心数）

##### 如何判断是 CPU 密集任务还是 IO 密集任务？

CPU 密集型任务主要消耗 CPU 计算能力，比如内存里大规模数据排序、复杂运算、加密解密等。

IO 密集型任务大部分时间都在等待 IO 完成，CPU 实际计算耗时占比很低，典型场景包括文件读写、网络调用、数据库查询等。

补充：线程池大小不能只参考 CPU，还要受外部资源约束，比如数据库连接数、文件句柄、带宽等，这些都可能成为瓶颈。

### ✔️如何设计一个能够根据任务的优先级来执行的线程池

可以考虑使用 PriorityBlockingQueue（优先级阻塞队列）作为任务队列（ThreadPoolExecutor 的构造函数有一个 workQueue 参数可以传入任务队列）

PriorityBlockingQueue 是一个支持优先级的无界阻塞队列，可以看作是线程安全的 PriorityQueue，两者底层都是使用小顶堆形式的二叉堆，即最小的元素优先出队。

要想让 PriorityBlockingQueue 实现对任务的排序，传入其中的任务必须是具备排序能力的，方式有两种：

1.提交到线程池的任务实现 Comparable 接口，并重写 compareTo 方法来指定任务之间的优先级比较规则

2.创建 PriorityBlockingQueue 时传入一个 Comparator 对象来指定任务之间的排序规则

不过，存在一定风险：

PriorityBlockingQueue 是无界的，可能堆积大量的请求，从而导致 OOM

可能会导致饥饿问题，即低优先级的任务长时间得不到执行

由于需要对队列中的元素进行排序操作以及保证线程安全，因此会降低性能。

针对 OOM 这个问题，可以继承 PriorityBlockingQueue 并重写 offer（入队）的逻辑，当插入的元素数量超过指定值就返回 false

针对饥饿问题可以把等待时间过长的任务移除并重新添加到队列中（提升优先级）

## AQS 

AQS 的全称为 AbstractQueuedSynchronizer，翻译过来的意思就是抽象队列同步器。这个类在 java.util.concurrent.locks 包下面。

AQS 就是一个抽象类，主要用来构建锁和同步器。

AQS 为构建锁和同步器提供了一些通用功能的实现。因此，使用 AQS 能简单且高效地构造出应用广泛的大量同步器，比如 ReentrantLock、Semaphore、ReentrantReadWriteLock 等。SynchronousQueue 虽然也使用等待队列和 CAS 实现线程配对，但并不基于 AQS。

### ✔️AQS 的作用是什么

AQS 解决了开发者在实现同步器时的复杂性问题。它提供了一个通用框架，用于实现各种同步器。通过封装底层的线程同步机制，AQS 将复杂的线程管理逻辑隐藏起来，使开发者只需专注于具体的同步逻辑。

### ✔️AQS 为什么使用 CLH 锁队列的变体

CLH 锁是一种基于自旋锁的优化实现。

自旋锁存在的问题：自旋锁通过线程不断对一个原子变量执行 compareAndSet 操作来尝试获取锁。在高并发场景下，多个线程会同时竞争同一个原子变量，容易造成某个线程的 CAS 操作长时间失败，从而导致饥饿问题（某些线程可能永远无法获取锁）

CLH 锁通过引入一个队列来组织并发竞争的线程，对自旋锁进行了改进：

每个线程会作为一个节点加入到队列中，并通过自旋监控前一个线程节点的状态，而不是直接竞争共享变量

线程按顺序排队，确保公平性，从而避免了"饥饿"问题

AQS 在 CLH 锁的基础上进一步优化，形成了其内部的 CLH 队列变体。主要改进点有以下两方面：

1.自旋+阻塞：CLH 锁使用纯自旋方式等待锁的释放，但大量自旋操作会占用过多的 CPU 资源。AQS 引入了自旋+阻塞的混合机制：

如果线程获取锁失败，会先短暂自旋尝试获取锁

如果仍然失败，则线程会进入阻塞状态，等待被唤醒，从而减少 CPU 的浪费

2.单向队列改为双向队列：CLH 锁使用单向队列，节点只知道前驱节点的状态，而当某个节点释放锁时，需要通过队列唤醒后续节点。AQS 将队列改为双向队列，新增了 next 指针，使得节点不仅知道前驱节点，也可以直接唤醒后继节点，从而简化了队列操作，提高了唤醒效率

### ✔️AQS 的性能比较好，原因是什么

因为 AQS 内部大量使用了 CAS 操作

AQS 内部通过队列来存储等待的线程节点。由于队列是共享资源，在多线程场景下，需要保证队列的同步访问。

AQS 内部通过 CAS 操作来控制队列的同步访问，CAS 操作主要用于控制队列初始化、线程节点入队这两个操作的并发安全

