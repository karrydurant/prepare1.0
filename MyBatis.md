# MyBatis

## MyBatis 基础

### MyBatis 是什么？为什么说它是半自动 ORM？

MyBatis 是一款持久层框架。它封装了 JDBC 中创建连接、设置参数、执行 SQL、遍历结果集和关闭资源等重复工作，同时允许
开发者自己编写 SQL，并把参数和查询结果映射为 Java 对象

### Mapper 接口的工作原理是什么

MyBatis 会通过 JDK 动态代理为 Mapper 接口创建代理对象。调用 Mapper 方法时，大致会经过下面这条链路：

1.MapperProxy 拦截接口方法

2.MyBatis 根据 Mapper 接口全限定名和方法名得到 Statement ID

### MyBatis 执行一条查询的完整流程是什么

启动期：

读取 MyBatis 全局配置，创建 Configuration

解析 Mapper XML 或注解，把 SQL、参数映射、结果映射等注册为 MappedStatement、ResultMap 和 SqlSource

创建 SqlSessionFactory，Spring 项目再注册 Mapper 代理

运行期：

调用 Mapper 代理，根据接口名和方法名找到 MappedStatement

SqlSource 根据实参生成 BoundSql

Executor

