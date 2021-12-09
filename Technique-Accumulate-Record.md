

技术杂记

```shell
1.打造守护者代码为标杆。守护者为主。塔三为辅的模式。优化整理和清理代码。
Python利于快速实现。兼职必备。
简·爱
```

数据库线程池标准配置

```shell
properties.put("eclipselink.connection-pool.default.url", jdbcUrl);
properties.put("eclipselink.connection-pool.default.user", appConfigBean.getDbUser());
properties.put("eclipselink.connection-pool.default.password", appConfigBean.getDbPassword());
//游戏启动初始化连接数。不管是否需要使用那么多。最后都不用了都会销毁了。
properties.put("eclipselink.connection-pool.default.initial","19");
//最小连接数，不需要那么多可以少。多了不需要会变成最小数。
properties.put("eclipselink.connection-pool.default.min","32");
//最大连接。即使需要更多。最终也会维持在最大数。所以一般设置最小最大一样。
properties.put("eclipselink.connection-pool.default.max","32");
properties.put("eclipselink.connection-pool.default.wait", "10000");

就是说ibatis的最大闲置链接数应该大于等于 多线程并发应用中的线程数。
```

Arthas(阿尔萨斯)工具研究

```java
http://arthas.gitee.io/
Arthas 是Alibaba开源的Java诊断工具。全新的视角反馈代码质量和运行情况。
dashboard——当前系统的实时数据面板
thread——查看当前 JVM 的线程堆栈信息
jvm——查看当前 JVM 的信息
sysprop——查看和修改JVM的系统属性
sysenv——查看JVM的环境变量
vmoption——查看和修改JVM里诊断相关的option
perfcounter——查看当前 JVM 的Perf Counter信息
logger——查看和修改logger
getstatic——查看类的静态属性
ognl——执行ognl表达式
mbean——查看 Mbean 的信息
heapdump——dump java heap, 类似jmap命令的heap dump功能
monitor——方法执行监控
watch——方法执行数据观测
trace——方法内部调用路径，并输出方法路径上的每个节点上耗时
stack——输出当前方法被调用的调用路径
tt——方法执行数据的时空隧道，记录下指定方法每次调用的入参和返回信息，并能对这些不同的时间下调用进行观测
```

网络数据传输率的单位知识

```java
数据传输率的单位一般采用MB/s或Mbit/s，尤其在内部数据传输率上官方数据中更多的采用Mbit/s为单位。
此处有必要讲解一下两个单位二者之间的差异： MB/s的含义是兆字节每秒，Mbit/s的含义是兆比特每秒，
前者是指每秒传输的字节数量，后者是指每秒传输的比特位数。MB/s中的B字母是Byte的含义，
虽然与Mbit/s中的bit翻译一样，都是比特，也都是数据量度单位，但二者是完全不同的。
Byte是字节数，bit是位数，在计算机中每八位为一字节，也就是1Byte＝8bit，是1：8的对应关系。因此1MB/s等于8Mbit/s
```

技术官方文档

```java
Redisson 使用手册   	https://www.bookstack.cn/read/redisson-wiki-zh/Redisson%E9%A1%B9%E7%9B%AE%E4%BB%8B%E7%BB%8D.md
Redis 中文文档		    https://www.bookstack.cn/read/Redis-zh/0.md
Unity 5.5 手册		  https://www.bookstack.cn/read/Unity55/README.md
JAVA技术栈				http://www.mstacks.com/19/index.html
ShardingSphere分库分表	https://shardingsphere.apache.org/
```

五大代码分析领域

```java
编码标准
代码重复
代码覆盖率
依赖项分析
复杂度监控
可以用接下来的几个灵活的 Eclipse 插件来揭示这些分析领域：
CheckStyle：用于编码标准
PMD 的 CPD：帮助发现代码重复
Coverlipse：测量代码覆盖率
JDepend：提供依赖项分析
Eclipse Metric 插件：有效地查出复杂度
工具目的Eclipse 插件的 URL
CheckStyle	编码标准分析	http://eclipse-cs.sourceforge.net/update/
Coverlipse	测试代码覆盖率	http://coverlipse.sf.net/update
CPD	复制/粘贴检验	http://pmd.sourceforge.net/eclipse/
JDepend	包依赖项分析	http://andrei.gmxhome.de/eclipse/
Metrics	复杂度监控	http://metrics.sourceforge.net/update
```

mysqlbinlog 工具分析binlog日志

```java
MySQL的binlog 日志对于生产环境非常有用，任何时间对数据库的修改都会记录在binglog中；当数据发生增删改，创建数据库对象都会记录到binlog中，数据库的复制也是基于binlog进行同步数据。我们根据binlog信息反查数据改变的过程。定位问题或者恢复数据的作用。云数据库都支持binlog的导出。
mysqlbinlog -v --base64-output=decode-rows 二进制文件>txt
```

