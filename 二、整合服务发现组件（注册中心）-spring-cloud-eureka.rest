
### 第一步：创建工程：springcloud-eureka，并引入依赖包
```
<!--eureka 客户端-->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>

<!--注册中心-->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

### 第二步：在resource目录创建bootstrap.yml文件（bootstrap.yml比application.yml文件优先级更高），配置如下：
```
server:
  port: 8761 #暴露服务端口
spring:
  application:
    name: springcloud-eureka #服务id
eureka:
  client:
    # 是否要注册到其他Eureka Server实例
    register-with-eureka: false
    # 是否要从其他Eureka Server实例获取数据
    fetch-registry: false
    service-url:
      defaultZone: http://localhost:8761/eureka/ #注册路径
  server:
    eviction-interval-timer-in-ms: 4000 #eureka server清理无效节点的时间间隔，默认60000毫秒，即60秒
    enable-self-preservation: false # 自我保护模式，当出现出现网络分区、eureka在短时间内丢失过多客户端时，会进入自我保护模式，即一个服务长时间没有发送心跳，eureka也不会将其删除，默认为true
    renewal-percent-threshold: 0.9 #Eureka Server 自我保护系数，当enable-self-preservation=true时，起作用
```

### 第三步：创建spring boot启动类，添加服务发现注解@EnableEurekaServer，表明当前工程是eureka服务端
```
@EnableEurekaServer
@SpringBootApplication
public class SpringCloudEurekaApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringCloudEurekaApplication.class, args);
    }
}
```

### 第四步：访问ip端口查看服务注册监控页面,可访问即成功
http://localhost:8761
