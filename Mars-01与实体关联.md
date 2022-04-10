Mars 实体关联 

##  实体的定义 
实体类一般指 pojo类 或具备以下特征的开放类 
① 基于对象安全 
② 包含基础的属性 
③ 公开的 getter / setter 方法 

与 MongoDB数据库映射 过程 相关联后 实体应当 具备以下特性 
① 类开放 能够被Mars  内部探测器加载到 
② 构造开放 
③ 字段开放 
④ 当字段不开放时应当提供 开放的 getter/setter
⑤ 主键 id 的存在 
⑥ 字段类型可识别 


##  实体相关的注解 

Mars使用Java注释的特性来描述Java对象如何被持久化到MongoDB数据库中去。以下是Mars比较常用的注释。

### @Entity

@Entity注释是必需的。其声明了在专用MongoDB集合上该类作为文档将持久保存。在默认情况下，Mars 使用类名称来命名集合。


## 注解
### @Id
 


- 描述：文档主键注解
@Id注释指示Mars 哪个字段用作文档ID,@Id注释是必需的。如果试图持久保存对象(其@Id注释的字段为null)，则Mars 会自动生成ID值。

| 属性  | 类型    | 必须指定 | 默认值              | 描述         |
| ----- | ------- | -------- | ------------------- | ------------ |
| value | Class<?> | 否       | Object.class | 用于读取值映射类型 |

### @Property

- 描述：文档字段注解
类属性标记@Property注释， 表明为此属性在MongoDB数据库取一个别名。

| 属性    | 类型    | 必须指定 | 默认值                               | 描述                   |
| ------- | ------- | -------- | ------------------------------------ | ---------------------- |
| value   | String  | 否       | Object.class | 用于读取值映射类型 |

### @Representation(BsonType.OBJECT_ID)
- 描述：文档类型注解 如使用该注解必须指定值
类属性标记@Representation。其申明了再专用MongoDB 集合上该属性将被修改为指定类型。

| 属性    | 类型    | 必须指定 | 默认值                               | 描述                   |
| ------- | ------- | -------- | ------------------------------------ | ---------------------- |
| value   | BsonType  |是      | null  | 用于类型映射 |


 
### @PropIgnore

类属性标记@PropIgnore注释则表明这个字段将不被持久化到数据库。


## Mars编程模型
 
本节上通过定义一个简单的类以及一些操作代码片段来说明Mars功能的编程模型，使得我们可以从总体上了解Mars开发。

### 定义被持久类

```
@Entity
public class MyEntity {
@Id
public ObjectId id;

public String name;

}

```


### 初始化 Mars 
```
Mars mars = new Mars(MongoClientSetting setting);
```



### 持久化 
```
mars.insert(new MyEntity());
```

## 查询
```
mars.findAll(new Query(),MyEntity.class);
```



