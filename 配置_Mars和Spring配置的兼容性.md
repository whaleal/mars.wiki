Mars提供了spring 的自动注入过程 

# 配置spring
mars-springboot 是一个标准的Spring Configuration。可以灵活进行对象注入 。

引入相关依赖 
```
<!-- https://mvnrepository.com/artifact/com.whaleal.mars/mars-springboot -->
    <dependency>
        <groupId>com.whaleal.mars</groupId>
        <artifactId>mars-springboot</artifactId>
        <version>x.x.x</version>
    </dependency>

```

该模块会使用 spring-data 的相关配置进行依赖注入 。
自动生成 Mars  mars 对象

## spring 相关的配置文件 示例

```
spring.data.mongodb.host=127.0.0.1
spring.data.mongodb.port=27017
spring.data.mongodb.authentication-database=admin
spring.data.mongodb.username=<username specified on MONGO_INITDB_ROOT_USERNAME>
spring.data.mongodb.password=<password specified on MONGO_INITDB_ROOT_PASSWORD>
spring.data.mongodb.database=<the db you want to use>
```
以上示例 中 均使用 spring 相关配置即可  

tips: 相关配置未生效的说明  
```
spring.data.mongodb.fieldNamingStrategy;  
spring.data.mongodb.uuidRepresentation;
spring.data.mongodb.autoIndexCreation;
```
以上参数 在本平台暂时不生效

gridfs 模块补充说明  
database与连接通用配置的数据库保持一致  
bucket默认为 fs ,相关接口中 有自选 buket  的接口  

##  自动注入 

可以使用 以下方式之一进行注入 
```
@AutoWired
Mars  mars 

@Resource
Mars  mars
```


##  与 spring 版本的兼容性 
在 `mars-springboot` 中 引入了 `spring-boot-autoconfigure`
其兼容性需要查看 `spring-boot-autoconfigure` 与spring 包的一致性




