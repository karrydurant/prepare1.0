# Spring

## Spring IoC

### ✔️什么是 IoC

IoC 即控制反转。它是一种思想不是一个技术实现。描述的是：Java 开发领域对象的创建以及管理相关的问题

例如：现有类 A 依赖于类 B

传统的开发方式：往往是在类 A 中手动通过 new 关键字来 new 一个 B 的对象出来

使用 IoC 思想的开发方式：不通过 new 关键字来创建对象，而是通过 IoC 容器（Spring 框架）来帮助我们实例化对象。我
们需要哪个对象，直接从 IoC 容器里取即可

控制：指的是对象创建（实例化、管理）的权力

反转：控制权交给外部环境（IoC 容器）

### ✔️IoC 解决了什么问题

IoC 的思想就是两方之间不互相依赖，由第三方容器来管理相关资源。

这样的好处：

1.对象之间的耦合度或者说依赖程度降低

2.资源变得容易管理，比如你用 Spring 容器提供的话很容易实现一个单例

例如：现有一个针对 User 的操作，利用 Service 和 Dao 两层结构进行开发

在没有使用 IoC 思想的情况下，Service 层想要使用 Dao 层的具体实现的话，需要通过 new 关键字在 UserServiceImpl 中手动 new 出 IUserDao 的具体实现类 UserDaoImpl。

想象一个场景：开发过程中突然接到一个新的需求，针对IUserDao 接口开发出另一个具体实现类。因为 Server 层依赖了IUserDao 的具体实现，所以我们需要修改 UserServiceImpl 中 new 的对象。如果只有一个类引用了 IUserDao 的具体实现，可能觉得还好，修改起来也不是很费力气，但是如果有许许多多的地方都引用了 IUserDao 的具体实现的话，一旦需要更换 IUserDao 的实现方式，那修改起来将会非常的头疼

使用 IoC 的思想，我们将对象的控制权（创建、管理）交由 IoC 容器去管理，我们在使用的时候直接向 IoC 容器 "要" 
就可以

### ✔️什么是 Spring Bean

简单来说，Bean 代指的就是那些被 IoC 容器所管理的对象

我们需要告诉 IoC 容器帮助我们管理哪些对象，这个是通过配置元数据定义的。配置元数据可以是 XML 文件、注解或者 Java 
配置类

```xml
<bean id="..." class="...">
   <constructor-arg value="..."/>
</bean> 
```

### ✔️将一个类声明为 Bean 的注解有哪些

@Component：通用注解，可标注任意类为 Spring 组件。如果一个 Bean 不知道属于哪个层，可以使用@Component 注解标注。

@Repository：对应持久层即 Dao 层，主要用于数据库相关操作

@Service：对应服务层，主要涉及一些复杂的逻辑，需要用到 Dao 层

@Controller：对应 Spring MVC 控制层，主要用于接受用户请求并调用 Service 层返回数据给前端页面

### @Component 和 @Bean 的区别是什么

@Component 注解作用于类，通常是通过类路径扫描来自动侦测以及自动装配到 Spring 容器中的（可以使用 @ComponentScan 注解定义要扫描的路径，从中找出标识了需要装配的类再自动装配到 Spring 的 bean 容器中）。

@Bean 注解标在方法上，方法里定义如何创建并返回这个 Bean 的实例。它告诉 Spring："调用这个方法，把返回的对象注册进容器，需要它的时候直接注入。"

```java
@Configuration   // 表示这是一个配置类（Bean 工厂）
public class AppConfig {

    @Bean   // 告诉 Spring：调用本方法，把返回值注册为容器中的 Bean
    public RestTemplate restTemplate() {
        // 在方法里自己定义如何创建、配置这个实例
        RestTemplate template = new RestTemplate();
        template.getMessageConverters().add(new GsonHttpMessageConverter());
        return template;
    }
}
```

相当于

```xml
<!-- 相当于 @Configuration 类本身：先把它注册为一个 Bean -->
<bean id="appConfig" class="com.example.AppConfig"/>

<!-- 相当于 @Bean 方法：指定工厂 Bean 和工厂方法 -->
<bean id="restTemplate" 
      factory-bean="appConfig" 
      factory-method="restTemplate"/>
```

使用时

```java
@Service
public class UserService {
    @Autowired
    private RestTemplate restTemplate;  // Spring 把上面那个方法返回的实例注入进来
}
```

下面这个例子是通过 @Component 无法实现的:

```java
@Bean
public OneService getService(status) {
    case (status)  {
        when 1:
                return new serviceImpl1();
        when 2:
                return new serviceImpl2();
        when 3:
                return new serviceImpl3();
    }
}
```

## Spring AOP

### 谈谈对于 AOP 的了解

AOP（面向切面编程）能够将那些与业务无关，却为业务模块所共同调用的逻辑或责任（例如事务处理、日志管理、权限控制）封装
起来，便于减少系统的重复代码，降低模块的耦合度，并有利于未来的可扩展性和可维护性

Spring AOP 就是基于动态代理的，如果要代理的对象实现了某个接口，那么 Spring AOP 会使用 JDK Proxy，去创建代理对象，
而对于没有实现接口的对象，就无法使用 JDK Proxy 去进行代理了，这时候 Spring AOP 会使用 Cglib 生成一个被代理对象的子类
来作为代理

### AOP 常见的通知类型有哪些

<img width="1351" height="941" alt="aspectj-advice-types" src="https://github.com/user-attachments/assets/92d8f5ce-1bd7-48d2-9f6f-9cf3d64bedd5" />

Before（前置通知）：目标对象的方法调用之前触发

After（后置通知）：目标对象的方法调用之后触发

AfterReturning（返回通知）：目标对象的方法调用完成，在返回结果值之后触发

AfterThrowing（异常通知）：目标对象的方法运行中抛出/触发异常后触发。AfterReturning 和 AfterThrowing 两者互斥。
如果方法调用成功无异常，则会有返回值；如果方法抛出了异常，则不会有返回值。

Around（环绕通知）：编程式控制目标对象的方法调用。环绕通知是所有通知类型中可操作范围最大的一种，因为它可以直接拿到目标对象，以及要执行的方法

## Spring 的循环依赖

### Spring 循环依赖了解吗，怎么解决

循环依赖是指 Bean 对象循环引用，是两个或多个 Bean 之间相互持有对方的引用，例如 CircularDependencyA → CircularDependencyB → CircularDependencyA

```java
@Component
public class CircularDependencyA {
    @Autowired
    private CircularDependencyB circB;
}

@Component
public class CircularDependencyB {
    @Autowired
    private CircularDependencyA circA;
}
```

单个对象的自我依赖也会出现循环依赖，但这种概率极低，属于是代码编写错误。

```java
@Component
public class CircularDependencyA {
    @Autowired
    private CircularDependencyA circA;
}
```

Spring 框架可以通过三级缓存解决部分单例 Bean 的 Setter/字段注入循环依赖。构造器循环依赖、原型 Bean 循环依赖等场景不能依靠该机制解决。

Spring 中的三级缓存其实就是三个 Map

```java
// 一级缓存
/** Cache of singleton objects: bean name to bean instance. */
private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);

// 二级缓存
/** Cache of early singleton objects: bean name to bean instance. */
private final Map<String, Object> earlySingletonObjects = new HashMap<>(16);

// 三级缓存
/** Cache of singleton factories: bean name to ObjectFactory. */
private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>(16);
```

一级缓存：存放最终形态的 Bean（已经实例化、属性填充、初始化），单例池，为"Spring 的单例属性" 而生。一般情况获取 Bean 都是从这里获取，但是并不是所有的 Bean 都在单例池里面，例如原型 Bean 就不在里面。

二级缓存：存放过渡 Bean（半成品，尚未属性填充），也就是三级缓存中 ObjectFactory 产生的对象，与三级缓存配合使用，避免在 AOP 场景下多次调用 ObjectFactory#getObject() 而重复生成新的代理对象

三级缓存：存放ObjectFactory，ObjectFactory 的 getObject() 方法可以生成原始 Bean 对象或者代理对象（如果 Bean 被 AOP 切面代理），三级缓存只会对单例 Bean 生效

Spring 创建 Bean 的流程：

先去一级缓存 singletonObjects 中获取，存在就返回

如果不存在或者对象正在创建中，于是去二级缓存 earlySingletonObjects 中获取

如果还没有获取到，就去三级缓存 singletonFactories 中获取，通过执行 ObjectFacotry 的 getObject() 就可以获取该对象，获取成功之后，从三级缓存移除，并将该对象加入到二级缓存中。

Spring在创建 Bean 的时候，如果允许循环依赖的话，Spring 就会将刚刚实例化完成，但是属性还没有初始化完的 Bean 对象给提前暴露出去
