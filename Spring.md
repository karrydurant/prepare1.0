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

### IoC 解决了什么问题

IoC 的思想就是两方之间不互相依赖，由第三方容器来管理相关资源。

这样的好处：

1.对象之间的耦合度或者说依赖程度降低

2.资源变得容易管理，比如你用 Spring 容器提供的话很容易实现一个单例

例如：现有一个针对 User 的操作，利用 Service 和 Dao 两层结构进行开发

在没有使用 IoC 思想的情况下，Service 层想要使用 Dao 层的具体实现的话，需要通过 new 关键字在UserServiceImpl 
中手动 new 出 IUserDao 的具体实现类 UserDaoImpl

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

@Component 注解作用于类，而 @Bean 注解作用于方法

@Component 通常是通过类路径扫描来自动侦测以及自动装配到 Spring 容器中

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
