# Java 集合

## List

### ✔️ArrayList 和 Array 的区别

ArrayList 内部基于动态数组实现，比 Array 使用起来更加灵活：

ArrayList 会根据实际存储的元素动态扩容，也可以通过 trimToSize() 主动缩小底层数组，而 Array 被创建之后就不能改变它的长度了。

ArrayList 允许使用泛型来确保类型安全

ArrayList 中只能存储对象。对于基本类型数据要使用其对应的包装类。Array 可以直接存储基本类型数据，也可以存储对象

ArrayList 支持插入、删除、遍历等常见操作，并且提供了丰富的 API 操作方法，比如 add()、remove() 等。Array 只是一个固定长度的数组，只能按照下标访问其中的元素，不具备动态添加、删除元素的能力

ArrayList 创建时不需要指定大小，而 Array 创建时必须指定大小。

### ✔️ArrayList 插入和删除元素的时间复杂度

对于插入：

头部插入，由于需要将所有元素都依次向后移动一个位置，因此时间复杂度是 O(n)

尾部插入，当 ArrayList 的容量未达到极限时，往列表末尾插入元素的时间复杂度是 O(1)，因为它只需要在数组末尾添加一个元素即可；当容量已达到极限并且需要扩容时，则需要执行一次 O(n) 的操作将原数组复制到新的更大的数组中，然后再 O(1) 添加元素

指定位置插入：需要将目标位置之后的所有元素都向后移动一个位置，然后再把新元素放入指定位置。这个过程需要移动平均 n/2 个元素，因此时间复杂度为 O(n)

对于删除：

头部删除：由于需要将所有元素依次向前移动一个位置，因此时间复杂度是 O(n)

尾部删除：当删除的元素位于列表末尾时，时间复杂度为 O(1)

指定位置删除：需要将目标元素之后的所有元素向前移动一个位置以填补被删除的空白位置，因此需要移动平均 n/2 个元素，时间复杂度为 O(n)

### LinkedList 插入和删除元素的时间复杂度

### ArrayList 和 LinkedList 的区别

是否保证线程安全：ArrayList 和 LinkedList 都是不同步的，不保证线程安全

底层数据结构：ArrayList 底层使用的是 Object 数组，LinkedList 底层使用的是双向链表结构（JDK1.6 之前为循环链表，JDK1.7 取消了循环）

插入和删除是否受元素位置的影响：

ArrayList 采用数组存储，所以插入和删除元素的时间复杂度受元素位置的影响。 比如：执行 add(E e) 方法的时候， ArrayList 会默认在将指定的元素追加到此列表的末尾，这种情况时间复杂度就是 O(1)。但是如果要在指定位置 i 插入和删除元素的话（add(int index, E element)），时间复杂度就为 O(n)。因为在进行上述操作的时候集合中第 i 和第 i 个元素之后的(n-i)个元素都要执行向后位/向前移一位的操作

LinkedList 采用链表存储，所以在头尾插入或者删除元素不受元素位置的影响（add(E e)、addFirst(E e)、addLast(E e)、removeFirst()、 removeLast()），时间复杂度为 O(1)，如果要在指定位置 i 插入和删除元素的话
（add(int index, E element)，remove(Object o),remove(int index)），时间复杂度为 O(n)，因为要先移动到指定位置再插入和删除

是否支持快速随机访问：LinkedList 不支持高效的随机元素访问，而 ArrayList 支持。快速随机访问就是通过元素的序号快速获取元素对象(对应于 get(int index) 方法)

内存空间占用：ArrayList 的空间浪费主要体现在在 list 列表的结尾会预留一定的容量空间，而 LinkedList 的空间花费则体现在它的每一个元素都需要消耗比 ArrayList 更多的空间（因为要存放直接后继和直接前驱以及数据）

### 介绍一下 ArrayList 的扩容机制

默认初始容量大小：`DEFAULT_CAPACITY = 10`

以无参数构造方法创建 ArrayList 时，实际上初始化赋值的是一个空数组。当真正对数组进行添加元素操作时，才真正分配容量。即向数组中添加第一个元素时，数组容量扩为 10

add 方法（将指定的元素追加到此列表的末尾）：

 加元素之前，先调用 ensureCapacityInternal 方法

add 添加元素流程：

add(E e) ——> 先调用 ensureCapacityInternal(size+1)，判断是否需要扩容

grow() 扩容方法：

正常扩容，变为原来的 1.5 倍，如果1.5 倍依然不够放下本次需要的元素，新容量直接取 minCapacity，数组不能无限大：MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8，避免 OOM 和虚拟机限制

## Map

### ✔️HashMap 和 Hashtable 的区别

线程是否安全：HashMap 是非线程安全的，Hashtable 是线程安全的，因为 Hashtable 内部的方法基本都经过 synchronized 修饰
（如果要保证线程安全，建议使用 ConcurrentHashMap）

效率：因为线程安全的问题，HashMap 要比 Hashtable 效率高一点。Hashtable 基本被淘汰

对 Null key 和 Null value 的支持：HashMap 可以存储 null 的 key 和 value，但 null 作为键只能有一个，作为值可以有多个
；Hashtable 不允许有 null 键和 null 值，否则会抛出 NullPointerException

初始容量大小和每次扩充容量大小的不同：创建时如果不指定容量初始值，Hashtable 默认的初始大小为 11，之后每次扩充，容量
变为原来的 2n+1。HashMap 默认的初始化大小为 16。之后每次扩充，容量变为原来的 2 倍。创建时如果给定了容量初始值，那么 
Hashtable 会直接使用你给定的大小，而 HashMap 会将其扩充为 2 的幂次方大小。也就是说 HashMap 总是使用 2 的幂作为哈希
表的大小

底层数据结构：JDK1.8 以后的 HashMap 在解决哈希冲突时有了较大的变化，当链表长度大于阈值（默认为 8）时，将链表转化为红
黑树（将链表转换为红黑树前会判断如果当前数组长度小于 64，那么就会选择先进行数组扩容，而不是转换为红黑树），以减少搜索时
间

哈希函数的实现：HashMap 对哈希值进行了高位和低位的混合扰动处理以减少冲突，而 Hashtable 直接使用键的 hashCode() 值

### HashMap 和 HashSet 区别

### HashMap 和 TreeMap 区别

TreeMap 和 HashMap 都继承自 AbstractMap，但要注意 TreeMap 它还实现了 NavigableMap 接口和 SortedMap 接口。

### HashMap 多线程操作导致死循环

JDK1.7 及之前版本的 HashMap 在多线程环境下扩容操作可能存在死循环问题，这是由于扩容时，某个桶位上可能有多个链表
节点需要迁移到新数组

### HashMap 为什么线程不安全

HashMap 非线程安全，在多线程环境下对 HashMap 进行并发写操作，可能会导致两种主要问题：

1.数据丢失：并发 put 操作可能会导致一个线程的写入被另一个线程覆盖

2.无限循环：在 JDK 7 及以前的版本中，并发扩容时，由于头插法可能导致链表形成环，从而在 get 操作时引发无限循环，CPU 飙升
至 100%

### ConcurrentHashMap 和 Hashtable 的区别

区别主要体现在实现线程安全的方式不同



### ✔️ConcurrentHashMap 线程安全的具体实现方式

JDK1.8 之前

<img width="736" height="351" alt="java7_concurrenthashmap" src="https://github.com/user-attachments/assets/d3514b4d-c45a-417c-a5ac-c15a81786b8d" />

首先将数据分为一段一段（Segment）的存储，然后给每一段数据配一把锁，当一个线程占用锁访问其中一个段数据时，其他段的数据也
能被其他线程访问

ConcurrentHashMap 由 Segment 数组结构和 HashEntry 数组结构组成

Segment 继承了 ReentrantLock，所以 Segment 是一种可重入锁，扮演锁的角色。HashEntry 用于存储键值对数据。

一个 ConcurrentHashMap 里包含一个 Segment 数组，Segment 的个数一旦初始化就不能改变。 Segment 数组的大小默认
是 16，也就是说默认可以同时支持 16 个线程并发写。

Segment 的结构和 HashMap 类似，是一种数组 + 链表结构，一个 Segment 包含一个 HashEntry 数组，每个 HashEntry 
是一个链表结构的元素，每个 Segment 守护着一个 HashEntry 数组里的元素，当对 HashEntry 数组的数据进行修改时，必
须首先获得对应的 Segment 的锁。也就是说，对同一 Segment 的并发写入会被阻塞，不同 Segment 的写入是可以并发执行
的。

JDK1.8 以后

<img width="663" height="371" alt="java8_concurrenthashmap" src="https://github.com/user-attachments/assets/72313322-066e-4ecb-8179-b3f93a5db9fb" />


ConcurrentHashMap 取消了 Segment 分段锁，采用 Node + CAS + synchronized 来保证并发安全。数据结构跟 HashMap 
1.8 的结构类似，数组+链表/红黑二叉树。Java 8 在链表长度超过一定阈值（8）时将链表（寻址时间复杂度为 O(N)）转换为
红黑树（寻址时间复杂度为 O(log(N))）。

Java 8 中锁粒度更细，更新非空桶时通常使用 synchronized 锁定桶的首节点，不同桶上的更新通常可以并行执行，读取操作
也不会使用这些桶锁

### ✔️JDK 1.7 和 JDK 1.8 的 ConcurrentHashMap 实现有什么不同

线程安全：JDK1.7 采用 Segment 分段锁来保证安全，Segment 是继承自 ReentrantLock。JDK 1.8 放弃了 Segment 分段锁的设计，采用 Node + CAS + synchronized 保证线程安全，锁粒度更细，synchronized 只锁定当前链表或红黑二叉树的首节点

Hash 碰撞解决办法：JDK 1.7 采用拉链法，JDK 1.8 采用拉链法结合红黑树（链表长度超过一定阈值时，将链表转换为红黑树）

并发度：JDK 1.7 并发更新主要受 Segment 数量限制，默认是 16。JDK 1.8 不再使用固定数量的 Segment，不同桶上的更新通常可以并行执行

### ✔️ConcurrentHashMap 能保证复合操作的原子性吗

ConcurrentHashMap 是线程安全的，意味着它可以保证多个线程同时对它进行读写操作时，不会出现数据不一致的情况，也不会出现 JDK1.7 之前 HashMap 多线程操作导致死循环的问题。但是着并不意味着它可以保证所有的复合操作都是原子性的

复合操作是指由多个基本操作(如 put、get、remove、containsKey 等)组成的操作，例如先判断某个键是否存在 containsKey(key)，然后根据结果进行插入或更新 put(key, value)。这种操作在执行过程中可能会被其他线程打断，导致结果不符合预期。

例如，有两个线程 A 和 B 同时对 ConcurrentHashMap 进行复合操作，如下：

```java
// 线程 A
if (!map.containsKey(key)) {
map.put(key, value);
}
// 线程 B
if (!map.containsKey(key)) {
map.put(key, anotherValue);
}
```

如果线程 A 和 B 的执行顺序是这样：

线程 A 判断 map 中不存在 key

线程 B 判断 map 中不存在 key

线程 B 将 (key, anotherValue) 插入 map

线程 A 将 (key, value) 插入 map

那么最终的结果是 (key, value)，而不是预期的 (key, anotherValue)。这就是复合操作的非原子性导致的问题。

### ✔️如何保证 ConcurrentHashMap 复合操作的原子性

ConcurrentHashMap 提供了一些原子性的复合操作，如 putIfAbsent、compute、computeIfAbsent、computeIfPresent、merge 等。这些函数都可以接受一个函数作为参数，根据给定的 key 和 value 来计算一个新的 value，并将其更新到 map 中

比如 

```java
map.computeIfAbsent(key, k -> value);
map.computeIfAbsent(key, k -> anotherValue);
```

不建议为保持复合操作的原子性加锁，违背了使用 ConcurrentHashMap 的初衷
