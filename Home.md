主要参考： [https://leehao.me/Spring-Boot-Druid-使用教程/](https://leehao.me/Spring-Boot-Druid-使用教程/)
Durid是 阿里巴巴开源的一个 数据库连接池的管理组件，可以很好地集成到Srping Boot里。

使用步骤如下：
1） 配置 pom.xml文件，添加 Durid的依赖
2）配置 applicatioin.yaml中：  包括 durid的username, password, jdbc的链接url,
    线程池的相关参数(核心连接数，最小连接数，获取链接的超时时间)

还可以使用其内置的 StatViewServlet来展示其统计信息：
使用的 WebStatFilter采集 web-jdbc关联监控的数据

【pom.xml】
`
<dependency>
	<groupId>com.alibaba</groupId>
	<artifactId>druid-spring-boot-starter</artifactId>
	<version>1.2.4</version>
</dependency>
`

【application.yml】
`
server:
  port: 6080

spring:
  datasource:
    druid:
      username: root
      password: 12345678
      url: jdbc:mysql://localhost:3306/mybatis?useUnicode=true&characterEncoding=utf-8&useSSL=true&serverTimezone=UTC
      driver-class-name: com.mysql.cj.jdbc.Driver
      initial-size: 8
      max-active: 16
      min-idle: 1
      max-wait: 60000

      web-stat-filter:
        enabled: true
        url-pattern: /*
        exclusions: "*.js,*.gif,*.jpg,*.png,*.css,*.ico,/druid/*,"

      stat-view-servlet:
        enabled: true
        login-username: admin
        login-password: admin
        reset-enable: false
        url-pattern: /druid/*

mybatis:
  mapper-locations: classpath:mapping/*Mapper.xml
  type-aliases-package: me.leehao.mybatisdemo.entity

logging:
  level:
    me:
      leehao:
        mybatisdemo:
          mapper : debug
`

