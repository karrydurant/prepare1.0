# Maven

每一个 Maven 工程都有一个 pom.xml 文件，位于根目录中，包含项目构建生命周期的详细信息。通过 pom.xml 文件，可以定义
项目的坐标、项目依赖、项目信息、插件信息等等配置。

Maven 的主要作用有 3 个：

1.项目构建：提供标准的、跨平台的自动化项目构建方式

2.依赖管理：方便快捷的管理项目依赖的资源（jar 包），避免资源间的版本冲突问题

3.统一开发结构：提供标准的、统一的项目结构

### Maven 坐标

项目中依赖的第三方库以及插件可统称为构件，每个构件都可以使用 Maven 坐标唯一标识，坐标元素包括

groupId：定义了当前 Maven 项目隶属的组织或公司。groupId 一般分为多段，通常情况下，第一段为域，第二段为公司名称。
域又分为 org、com、cn 等，其中 org 为非营利组织，com 为商业组织，cn 表示中国。以 apache 开源社区的 tomcat 项目
为例，这个项目的 groupId 是 org.apache，它的域是 org（因为 tomcat 是非营利项目），公司名称是 apache，artifactId 
是 tomcat。

artifactId：定义了当前 Maven 项目的名称，项目的唯一的标识符，对应项目根目录的名称。

version：定义了 Maven 项目当前所处版本

packaging：定义了 Maven 项目的打包方式（比如 jar，war...），默认使用 jar

classifier：常用于区分从同一 POM 构建的具有不同内容的构件，可以是任意的字符串，附加在版本号之后。

只要你提供正确的坐标，就能从 Maven 仓库中找到相应的构件供我们使用

你可以在 https://mvnrepository.com/ 这个网站上找到几乎所有可用的构件，如果你的项目使用的是 Maven 作为构建工具
，那这个网站你一定会经常接触。

### Maven 依赖

如果使用 Maven 构建产生的构件（例如 Jar 文件）被其他的项目引用，该构件就是其他项目的依赖

依赖配置

```xml
<project>
    <dependencies>
        <dependency>
            <groupId></groupId>
            <artifactId></artifactId>
            <version></version>
            <type>...</type>
            <scope>...</scope>
            <optional>...</optional>
            <exclusions>
                <exclusion>
                  <groupId>...</groupId>
                  <artifactId>...</artifactId>
                </exclusion>
          </exclusions>
        </dependency>
      </dependencies>
</project>
```

dependencies：一个 pom.xml 文件中只能存在一个这样的标签，是用来管理依赖的总标签

dependency：包含在 dependencies 标签中，可以有多个，每一个表示项目的一个依赖。

groupId、artifactId，version：依赖的基本坐标，对于任何一个依赖来说，基本坐标是最重要的，Maven 根据坐标才能找
到需要的依赖

type：依赖的类型，对应于项目坐标定义的 packaging

scope：依赖的范围，默认值是 compile。

optional：标记依赖是否可选

exclusions：用来排除传递性依赖,例如 jar 包冲突
