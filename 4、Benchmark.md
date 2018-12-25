衡量调度引擎性能的一个关键指标是 misfire（错过调度，或者说调度不准确）次数，通常测试在高频调度下的 misfire（错过调度）次数  

单位时间内misfire次数越少，表明处理能力越强  

单位时间内的调度次数越多，表明处理能力越强  
  
  
以下nock和quartz的性能测试对比结果  

* 测试所用机器配置：4C8G  

* 操作系统：CentOS release 6.7 (Final)  

* 数据库：mysql5.7  

* Quartz version：2.3.0   

* Nock version：1.0.0  
  
  
以下测试结果中横坐标的数字（如：2 ，3 ，4）代表调度机的个数，纵坐标含义图中已标注

 

### 场景1

* 任务数：1000  

* 测试时长：12小时  

* 每个任务触发频率：0/15 * * * * ? （每隔15秒触发一次）

* 测试结果  

![](https://github.com/half-half/Content/blob/master/nock/%E5%9B%BE%E7%89%8711.png)

### 场景2  

* 任务数：1000

* 测试时长：12小时

* 每个任务触发频率：0/10 * * * * ? （每隔10秒触发一次）

* 测试结果  

![](https://github.com/half-half/Content/blob/master/nock/%E5%9B%BE%E7%89%8712.png)

### 场景3

* 任务数：1000

* 测试时长：12小时

* 每个任务触发频率：0/5 * * * * ? （每隔5秒触发一次）

* 测试结果  

![](https://github.com/half-half/Content/blob/master/nock/%E5%9B%BE%E7%89%8713.png)

### 结论： 在集群调度（多台调度机）的模式下， 随着调度机的增加，Quartz基本没有变化，而Nock性能表现有很大的提升。完全优于Quartz。


