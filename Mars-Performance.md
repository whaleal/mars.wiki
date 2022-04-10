
### 项目的整体架构



![整体架构图](./images/img.png)

## 性能对比

> 由于本框架底层采用Bson数据流进行传输，所以对于数据的批量插入和删除在性能上较Spring 相比会有一定的提升，数据单位为毫秒，具体的数据如下  
![性能对比](./images/performance.png)

> 性能对比折线图
>
> 注： 柱状图横坐标 (蓝色)为Mars性能测试，(橙色)为spring-data-mongo性能测试
>
> 纵坐标单位时间为毫秒

![性能对比图1](./images/img_1.png)

![性能对比图2](./images/img_2.png)

![性能对比图3](./images/img_3.png)

![性能对比图4](./images/img_4.png)



