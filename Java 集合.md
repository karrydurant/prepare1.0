# Java 集合

## 集合概述

### ✔️Java 集合概览

Java 集合，也叫作容器，主要由两大接口派生而来：一个是 Collection 接口，主要用于存放单一元素；另一个是 Map 接口，主要用于存放键值对。对于 Collection 接口，下面又有三个主要的子接口：List、Set、Queue

### ✔️说说 List、Set、Queue、Map 四者区别

List：存储的元素是有序的、可重复的

Set：存储的元素是不可重复的

Queue：按特定的排队规则来确定先后顺序，存储的元素是有序的、可重复的

Map：使用键值对存储，key 无序、不可重复，value 无序、可重复，每个键最多映射到一个值。这里的 "无序" 指的是 HashMap 这类实现——键值对之间没有显示的关联顺序。LinkedHashMap 和 TreeMap 等实现则是有序的，它们通过额外的数据结构（双向链表或红黑树）来维护键值对的顺序

### ✔️集合框架底层数据结构总结

##### List

ArrayList：Object[] 数组

Vector：Object[] 数组

LinkedList：双向链表

##### Set

HashSet（无序，唯一）：基于 HashMap 实现的，底层采用 HashMap 保存元素

LinkedHashSet：LinkedHashSet 是 HashSet 的子类，并且其内部是通过 LinkedHashMap 来实现的

TreeSet（有序，唯一）：红黑树

##### Queue

PriorityQueue：Object[] 数组来实现小顶堆

DelayQueue：PriorityQueue

ArrayDeque：可扩容动态双向数组

##### Map

HashMap：JDK1.8 之前 HashMap 由数组+链表组成的，数组是 HashMap 的主体，链表则是主要为了解决哈希冲突而存在的（“拉链法”解决冲突）。JDK1.8 以后在解决哈希冲突时有了较大的变化，当链表长度大于阈值（默认为 8）（将链表转换成红黑树前会判断，如果当前数组的长度小于 64，那么会选择先进行数组扩容，而不是转换为红黑树）时，将链表转化为红黑树，以减少搜索时间。

LinkedHashMap：LinkedHashMap 继承自 HashMap，所以它的底层仍然是基于拉链式散列结构即由数组和链表或红黑树组成。另外，LinkedHashMap 在上面结构的基础上，增加了一条双向链表，使得上面的结构可以保持键值对的插入顺序。同时通过对链表进行相应的操作，实现了访问顺序相关逻辑。

Hashtable：数组+链表组成的，数组是 Hashtable 的主体，链表则是主要为了解决哈希冲突而存在的。

TreeMap：红黑树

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

### ✔️ArrayList 可以添加 null 值吗

ArrayList 中可以存储任何类型的对象，包括 null 值。不过，不建议向 ArrayList 中添加 null 值， null 值无意义，会让代码难以维护比如忘记做判空处理就会导致空指针异常。

### ✔️LinkedList 插入和删除元素的时间复杂度

头部插入/删除：只需要修改头结点的指针即可完成插入/删除操作，因此时间复杂度为 O(1)。

尾部插入/删除：只需要修改尾结点的指针即可完成插入/删除操作，因此时间复杂度为 O(1)。

指定位置插入/删除：需要先移动到指定位置，再修改指定节点的指针完成插入/删除，不过由于有头尾指针，可以从较近的指针出发，因此需要遍历平均 n/4 个元素，时间复杂度为 O(n)

### ✔️LinkedList 为什么不能实现 RandomAccess 接口

RandomAccess 是一个标记接口，用来表明实现该接口的类支持随机访问（即可以通过索引快速访问元素）。由于 LinkedList 底层数据结构是链表，内存地址不连续，只能通过指针来定位，不支持随机快速访问，所以不能实现 RandomAccess 接口。

### ✔️ArrayList 和 LinkedList 的区别

是否保证线程安全：ArrayList 和 LinkedList 都是不同步的，不保证线程安全

底层数据结构：ArrayList 底层使用的是 Object 数组，LinkedList 底层使用的是双向链表结构（JDK1.6 之前为循环链表，JDK1.7 取消了循环）

插入和删除是否受元素位置的影响：

ArrayList 采用数组存储，所以插入和删除元素的时间复杂度受元素位置的影响。 比如：执行 add(E e) 方法的时候， ArrayList 会默认在将指定的元素追加到此列表的末尾，这种情况时间复杂度就是 O(1)。但是如果要在指定位置 i 插入和删除元素的话（add(int index, E element)），时间复杂度就为 O(n)。因为在进行上述操作的时候集合中第 i 和第 i 个元素之后的(n-i)个元素都要执行向后位/向前移一位的操作

LinkedList 采用链表存储，所以在头尾插入或者删除元素不受元素位置的影响（add(E e)、addFirst(E e)、addLast(E e)、removeFirst()、 removeLast()），时间复杂度为 O(1)，如果要在指定位置 i 插入和删除元素的话
（add(int index, E element)，remove(Object o),remove(int index)），时间复杂度为 O(n)，因为要先移动到指定位置再插入和删除

是否支持快速随机访问：LinkedList 不支持高效的随机元素访问，而 ArrayList 支持。快速随机访问就是通过元素的序号快速获取元素对象(对应于 get(int index) 方法)

内存空间占用：ArrayList 的空间浪费主要体现在在 list 列表的结尾会预留一定的容量空间，而 LinkedList 的空间花费则体现在它的每一个元素都需要消耗比 ArrayList 更多的空间（因为要存放直接后继和直接前驱以及数据）

### ✔️介绍一下 ArrayList 的扩容机制

ArrayList 底层是一个 Object[] elementData 数组，数组本身长度固定，所以当元素数量超过当前数组长度时，就必须新建一个更大的数组，再把旧数据整体拷贝过去

容量不足时，按旧容量的 1.5 倍（右移运算）创建新数组，通过 Arrays.copyOf 迁移全部数据，底层数组引用指向新数组，旧数组交给 GC

触发时机：调用 add 等方法时，会先执行 ensureCapacity 检查。如果当前元素个数 size+1 超过了底层数组 elementData 的长度，就触发扩容，核心逻辑在 grow() 方法中

计算新容量：默认策略是 newCapacity = oldCapacity + (oldCapacity >> 1)，也就是旧容量的 1.5 倍。如果 1.5 倍还不够用，就直接取实际需要的最小容量 minCapacity；如果新容量超过了 Integer.MAX_VALUE - 8 这个上限，会走 hugeCapacity 逻辑，最大可以扩到 Integer.MAX_VALUE

数据迁移：通过 Arrays.copyOf() 把旧数组的元素整体拷贝到新数组中，然后让 elementData 指向新数组，旧数组交给 GC 回收

默认初始容量是 10：不是一 new 就分配——ArrayList 采用懒加载，第一次 add 时才真正初始化为 10

扩容是一次性数组拷贝，时间复杂度是 O(N)

##### 为什么是 1.5 倍而不是 2 倍

1.5 倍在 "扩容次数" 和 "内存浪费" 之间取得平衡。2 倍增长太快容易浪费内存；太小则扩容频繁，拷贝成本高。另外 1.5 倍用位移运算实现，效率高。

##### 扩容的开销大吗

大。扩容一次要整体拷贝数组，是 O (n) 操作。所以如果数据量可预估，建议在构造时通过 ArrayList(int initialCapacity) 指定容量，避免多次扩容拷贝，这是性能优化的常见手段

##### 线程安全吗

不安全。扩容和 elementData[size++] 都不是原子的，并发场景用 CopyOnWriteArrayList 或 Collections.synchronizedList。

### ✔️集合中的 fail-fast 和 fail-safe 是什么

fail-fast（快速失败）和 fail-safe（安全失败）是 Java 集合框架在处理并发修改问题时两种截然不同的设计哲学和容错策略。

快速失败思想即针对可能发生的异常提前表明故障并停止运行，通过尽早发现和停止错误，降低故障系统级联的风险

在 java.util 包下的大部分集合（如 ArrayList、HashMap）是不支持线程安全的，为了能提前发现并发操作避免线程安全风险，提出通过维护一个 modCount 记录修改的次数，迭代期间通过比对预期修改次数 exceptedModCount 和 modCount 来判断是否存在并发操作，从而实现快速失败，由此避免在异常时执行非必要复杂代码

ArrayList(fail-fast)示例：

```java
// 使用线程不安全的 ArrayList，它是一种 fail-fast 集合
List<Integer> list = new ArrayList<>();
CountDownLatch latch = new CountDownLatch(2);

for (int i=0; i<5; i++) {
    list.add(i);
}
System.out.println("Initial list: " + list);
Thread t1 = new Thread(() -> {
    try {
        for (Integer i : list) {
            System.out.println("Iterator Thread (t1) sees: " + i);
            Thread.sleep(100);
        }
    } catch (ConcurrentModificationException e) {
        System.err.println("!!! Iterator Thread (t1) caught ConcurrentModificationException as expected.");
    } catch (InterruptedException e) {
        e.printStackTrace();
    } finally {
        latch.countDown();
    }
});

Thread t2 = new Thread(() -> {
    try {
        Thread.sleep(50);
        System.out.println("-> Modifier Thread (t2) is removing element 1...");
        list.remove(Integer.valueOf(1));
        System.out.println("-> Modifier Thread (t2) finished removal.");
    } catch (InterruptedException e) {
        e.printStackTrace();
    } finally {
        latch.countDown();
    }
});

t1.start();
t2.start();
latch.await();
System.out.println("Final list state: " + list);
```

程序在线程 t2 修改列表后，线程 t1 的下一次迭代操作立刻就抛出了 ConcurrentModificationException。这是因为 ArrayList 的迭代器在每次调用 next() 时，都会检查 modCount 是否被改变。一旦发现集合在迭代器不知情的情况下被修改，它会立即 "快速失败"，以防止在不一致的数据上继续操作导致不可预期的后果。

fail-safe 也就是安全失败的含义，目的是即使面对意外情况也能恢复并继续运行，这使得它适用于不确定或不稳定的环境

Fail-safe 思想的经典实现是并发容器 CopyOnWriteArrayList，其核心是写时复制（Copy-On-Write）：修改操作时先复制一份底层数组，在副本上完成增删后，再把数组引用切换到新数组上。迭代器因此始终基于修改前的快照遍历，不会受到并发修改的干扰，从而保证遍历过程的安全。代价是写操作需整体复制数组、开销较大，且遍历无法获取实时数据

## Queue

### ✔️ArrayBlockingQueue 和 LinkedBlockingQueue 有什么区别

ArrayBlockingQueue 和 LinkedBlockingQueue 是 Java 并发包中常用的两种阻塞队列实现，都是线程安全的。它们之间的区别如下：

1.底层实现：ArrayBlockingQueue 基于数组实现，而 LinkedBlockingQueue 基于链表实现

2.是否有界：ArrayBlockingQueue 是有界队列，必须在创建时指定容量大小。LinkedBlockingQueue 创建时可以不指定容量大小，默认是 Integer.MAX_VALUE，也就是无界的。但也可以指定队列大小，从而成为有界的。

3.锁是否分离：ArrayBlockingQueue 中的锁是没有分离的，即生产和消费用的是同一个锁；LinkedBlockingQueue 中的锁是分离的，即生产用的是 putLock，消费是 takeLock，这样可以防止生产者和消费者线程之间的锁争夺

4.内存占用：ArrayBlockingQueue 需要提前分配数组内存，而 LinkedBlockingQueue 则是动态分配链表节点内存。这意味着，ArrayBlockingQueue 在创建时就会占用一定的内存空间，且往往申请的内存比实际所用的内存更大，而 LinkedBlockingQueue 则是根据元素的增加而逐渐占用内存空间

## ✔️Map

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

### ✔️HashMap 和 HashSet 区别

HashSet 底层就是基于 HashMap 实现的

| HashMap | HashSet |
| 存储键值对 | 仅存储对象 |
| 调用 put() 向 map 中添加元素 | 调用 add() 向 Set 中添加元素 |
| HashMap 使用键计算 hashcode | HashSet 使用成员对象来计算 hashcode 值，对于两个对象来说 hashcode 可能相同，所以equals()方法用来判断对象的相等性 |

### ✔️HashMap 和 TreeMap 区别

TreeMap 和 HashMap 都继承自 AbstractMap，但要注意 TreeMap 还实现了 NavigableMap 和 SortedMap 接口

实现 NavigableMap 接口让 TreeMap 有了对集合内元素的搜索能力

Navigable 接口提供了丰富的方法来探索和操作键值对：

定向搜索：ceilingEntry()、floorEntry()、higherEntry() 和 lowerEntry() 等方法可以用于定位大于等于、小于等于、严格大于、严格小于给定键的最接近的键值对

子集操作：subMap()、headMap() 和 tailMap() 方法可以高效地创建原集合的子集视图，而无需复制整个集合

逆序视图：descendingMap() 方法返回一个逆序的 NavigableMap 视图，使得可以反向迭代整个 TreeMap

边界操作：firstEntry()、lastEntry()、pollFirstEntry() 和 pollLastEntry() 等方法可以方便地访问和移除元素

这些方法都是基于红黑树数据结构的属性实现的，红黑树保持平衡状态，从而保证了搜索操作的时间复杂度为 O(log n)，这让 TreeMap 成为了处理有序集合搜索问题的强大工具

实现 SortedMap 接口让 TreeMap 有了对集合中的元素根据键排序的能力。默认是按 key 的升序排序，不过也可以指定排序的比较器

通过传入匿名内部类的方式实现

```java
TreeMap<Person, String> treeMap = new TreeMap<>(new Comparator<Person>() {
    @Override
    public int compare(Person person1, Person person2) {
        int num=person1.getAge() - person2.getAge();
        retrun Integer.compare(num, 0);
    }
})
```

通过 Lambda 表达式实现

```java
TreeMap<Person, String> treeMap = new TreeMap<>((person1, person2) -> {
    int num = person1.getAge() - person2.getAge();
    return Integer.compare(num, 0);
})
```

相比于 HashMap，TreeMap 主要多了对集合中的元素根据键排序的能力以及对集合内元素的搜索能力

### ✔️HashSet 如何检查重复

在 JDK1.8 中，HashSet 的 add() 方法只是简单的调用了 HashMap 的 put() 方法，并且判断了一下返回值以确保是否有重复元素。

在 JDK1.8 中，如果 HashSet 中已经存在相同元素，底层 HashMap 会保留原有键，HashSet#add() 返回 false；不存在时才会新增元素并返回 true

### ✔️HashMap 的底层实现

##### JDK 1.8 之前

JDK1.8 之前 HashMap 底层是数组和链表结合在一起使用也就是链表散列

HashMap 将 key 的 hashcode 经过扰动函数处理后得到 hash 值，然后通过 (n-1)&hash 判断当前元素存放的位置，如果当前位置存在元素的话，就判断该元素与要存入的元素 hash 值以及 key 是否相同，相同直接覆盖，不同就用拉链法解决冲突

HashMap 中的扰动函数（hash 方法）是用来优化哈希值分布的，通过对原始的 hashCode() 进行额外处理，可以减少哈希碰撞，从而提高数据分布的均匀性

##### JDK 1.8 之后

相比于之前的版本， JDK1.8 之后在解决哈希冲突时有了较大的变化，当链表长度大于阈值（8）时，将链表转化为红黑树（如果当前数组的长度小于 64，那么会选择先进行数组扩容，而不是转换为红黑树）

这样做的目的是减少搜索时间：链表的查询效率为 O(n)，红黑树作为一种自平衡二叉树，查询效率为 O(logN)，当链表较短时，O(n) 和 O(log n) 的性能差异不明显。但当链表变长时，查询性能会显著下降。

为什么优先扩容而非直接转为红黑树？

数组扩容能减少哈希冲突的发生概率（将元素重新分散到新的、更大的数组中），这在多数情况下比直接转换为红黑树更高效。红黑树还要维护自平衡，维护成本较高，并且过早引入红黑树反而会增加复杂度

为什么选择阈值 8 和 64

泊松分布表明，链表长度达到 8 的概率极低，在绝大多数情况下，链表长度都不会超过 8。阈值设置为 8，可以保证性能和空间效率的平衡。

数组长度阈值 64 同样是经过实践验证的经验值。在小数组中扩容成本低，优先扩容可以避免过早引入红黑树。数组大小达到 64 时，冲突概率较高，此时红黑树的性能优势开始显现。

### ✔️HashMap 的长度为什么是 2 的幂次方

为了让 HashMap 存取高效并减少碰撞，要确保数据尽量均匀分布。哈希值在 Java 中通常用 int 表示，其范围是 -2147483648 ~ 2147483647 前后加起来大概 40 亿的映射空间，只要哈希函数映射得比较均匀松散，一般应用是很难出现碰撞的。但是，问题是一个 40 亿长度的数组，内存是放不下的。所以，这个散列值是不能直接拿来用的。用之前还要先做对数组的长度取模运算，得到的余数才是要存放的位置也就是对应的数组下标。

在计算余数的时候，没有使用 % 而是用 hash&(length-1)，后者只有在 length 是 2 的幂次方时才成立，后者效率更高。

另外还有一个原因：长度是 2 的幂次方可以让 HashMap 在扩容时更均匀，比如：

length = 8 时，length - 1 = 7 的二进制位是 0111

length = 16 时，length - 1 = 15 的二进制位是 1111

原本存在 HashMap 中的元素计算新的数组位置：hash&(length-1)，新的位置取决于 hash 的最高二进制位（从右数），会出现两种情况：

第四个二进制位为 0，数组位置不变，也就是说当前元素在新数组和旧数组的位置相同。

第四个二进制位为 1，数组位置在新数组扩容之后的那一部分

扩容之后，在旧数组元素 hash 值比较均匀的情况下，新数组元素也会被分配的比较均匀，最好的情况是会有一半在新数组的前半部分，一半在新数组后半部分。

这样也使得扩容机制变得简单和高效，扩容后只需检查哈希值高位的变化来决定元素的新位置，要么位置不变，要么就是移动到新位置（高位为 1，原索引位置+原容量）

### ✔️HashMap 多线程操作导致死循环

在 JDK 1.7 中，HashMap 采用 "头插法" 扩容，多线程并发扩容可能形成环形链表，后续执行 get 遍历这条环形链表就会死循环、CPU 飙升至 100%

##### 死循环是怎么产生的

JDK 1.7 扩容时调用 `transfer()` 将旧哈希表的元素迁移到新数组；头插法会把元素插到链表头部，扩容后链表元素顺序反转。

transfer 核心代码：

```java
Entry<K, V> next = e.next;
e.next = newTable[i];   // 当前元素 e 的 next 指向新桶原来的头
newTable[i] = e; // 更新新桶头为 e
e = next; // 下一轮要处理的元素
```

举例：现有链表 A->B

线程 1 进入 transfer，正要迁移 A：e = A，next = B，时间片用完被挂起；此时它保存的还是旧链表引用

线程 2 抢先完成全部扩容迁移。因为头插反转，在新数组上这条链表变成 B -> A -> null

线程 1 恢复运行，继续拿着之前保存的 e=A、next=B 执行头插逻辑：

e=A、next=B，执行头插后，A->B->A，已经成环

e=B、next=e.next=A，将 B 插入链表头部，B->A->B

e=A、next=B，将 A 插入链表头部，A->B->A

### ✔️HashMap 为什么线程不安全

HashMap 非线程安全，在多线程环境下对 HashMap 进行并发写操作，可能会导致两种主要问题：

1.数据丢失：并发 put 操作可能会导致一个线程的写入被另一个线程覆盖

2.无限循环：在 JDK 7 及以前的版本中，并发扩容时，由于头插法可能导致链表成环，从而在 get 操作时引发无限循环，CPU 飙升至 100%

数据丢失即使在 JDK 8 之后依然存在，举个例子：

两个线程 1,2 同时进行 put 操作，并且发生了哈希冲突（hash 函数计算出的插入下标是相同的）

不同的线程可能在不同的时间片获得 CPU 执行的机会，当前线程 1 执行完哈希冲突判断后，由于时间片耗尽挂起。线程 2 先完成了插入操作

随后，线程 1 获得时间片，由于之前已经进行过 hash 碰撞的判断，所以此时会直接进行插入，这就导致线程 2 插入的数据被线程 1 覆盖了

还有一种情况是这两个线程同时 put 操作导致 size 的值不准确

线程 1 执行 if(++size > threshold) 判断时，假设获得 size 的值为 10，由于时间片耗尽挂起

线程 2 也执行 if(++size > threshold) 判断，获得 size 的值也为 10（因为 ++size 操作不是原子的，上一个线程还没完成写回操作），并将元素插入到该桶位中，将 size 的值更新为 11

随后，线程 1 获得时间片，它也将元素放入桶位中，并将 size 的值更新为 11

线程 1、2 都执行了一次 put 操作，但是 size 的值只增加了 1

### ✔️HashMap 常见的遍历方式

##### entrySet() 遍历（同时拿 key + value）

```java
for (Map.Entry<K, V> entry : map.entrySet()) {
    K key = entry.getKey();
    V val = enrty.getValue();
}
```

底层：迭代 Entry 实体，一次拿到键值对，性能最好，需要同时用到 key、value 优先选这个

##### keySet() 遍历，再 get 获取值

```java
for (K key : map.keySet()) {
    V val=map.get(key);
}
```

适合只需要 key，或者少量取值；缺点：多一次 get 查询，数据量大的时候比 entrySet 慢

##### values() 只遍历值

```java
for (V val : map.values()) {
    
}
```

拿不到 key

##### 迭代器 Iterator（可以遍历中安全 remove）

```java
Iterator<Map.Entry<K, V>> it = map.entrySet().iterator();
While (it.hasNext()) {
    Map.Entry<K, V> entry = it.next();
    // it.remove() 安全删除，不要用 map.remove
}
```

增强 for 循环底层也是迭代器，但增强 for 里直接 map.remove 会抛 ConcurrentModificationException；想遍历过程删除，用 Iterator 的 remove()

##### Java 8 + forEach Lambda

```java
map.forEach((k, v) -> {

});
```

简洁，适合单纯遍历消费；不能在里面直接 remove

##### 流式 Stream

```java
map.entrySet().stream().forEach(entry -> {});
// 并行流（谨慎，HashMap 非线程安全）
map.entrySet().parallelStream().forEach(...)
```

适合配合过滤、映射等流式操作

遍历期间修改 HashMap（增删）大概率触发快速失败 ConcurrentModificationException

### ✔️ConcurrentHashMap 和 Hashtable 的区别

区别主要体现在实现线程安全的方式不同。

底层数据结构：JDK 1.7 的 ConcurrentHashMap 底层采用分段数组+链表实现，在 JDK 1.8 中采用的数据结构跟 HashMap 的结构一样，数组+链表/红黑二叉树。Hashtable 和 JDK 1.8 之前的 HashMap 的底层数据结构类似都是采用数组 + 链表的形式。

实现线程安全的方式：

JDK 1.7 时，ConcurrentHashMap 对整个桶数组进行了分割分段（Segment，分段锁），每一把锁只锁容器中的一部分数据，多线程访问容器里不同数据段的数据时就不会存在锁竞争，提高了并发访问效率

到 JDK1.8 时，ConcurrentHashMap 放弃了 Segment 概念，直接用 Node 数组 + 链表 + 红黑树的数据结构来实现，并发控制使用 synchronized 和 CAS 来操作

Hashtable：使用 synchronized 来保证线程安全，效率非常低。当一个线程访问同步方法时，其他线程也访问同步方法，可能会进入阻塞或轮询状态，如使用 put 添加元素，另一个线程不能使用 put 添加元素，也不能使用 get，竞争会越来越激烈效率越低。

##### 底层数据结构对比图

Hashtable

<img width="421" height="241" alt="jdk1 7_hashmap" src="https://github.com/user-attachments/assets/2f4f0a91-512a-4be6-b627-5e1785c5c8d2" />

JDK 1.7 的 ConcurrentHashMap

<img width="736" height="351" alt="java7_concurrenthashmap" src="https://github.com/user-attachments/assets/f6f74495-1942-4745-9cd6-420474a79931" />

ConcurrentHashMap 是由 Segment 数组和 HashEntry 数组构成的

JDK 1.8 的 ConcurrentHashMap：

<img width="663" height="371" alt="java8_concurrenthashmap" src="https://github.com/user-attachments/assets/72de6ed7-2202-4171-9dfc-d9ef9fd6bd81" />

JDK1.8 的 ConcurrentHashMap 不再是 Segment 数组 + HashEntry 数组 + 链表，而是 Node 数组 + 链表 / 红黑树（红黑树用 TreeNode）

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

### ✔️ConcurrentHashMap 为什么 key 和 value 不能为 null

主要是为了消除并发场景下的二义性

map.get(key) 返回 null 有两种可能：

1.这个 key 根本不存在

2.key 存在，它对应的 value 就是 null。

在 HashMap 里，可以紧接着调用 containsKey(key) 区分这两种情况，两次调用之间集合不会被修改，结果可信。

但 ConcurrentHashMap 是多线程共享的：

get 和 containsKey 是两次独立操作，两次调用间隙，其他线程可以新增 / 删除这个 key，导致判断结果失效。没法可靠区分 "key 不存在" 和 "value 本身是 null"

如果业务需要表达空值，可以自定义一个占位对象代替 null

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
