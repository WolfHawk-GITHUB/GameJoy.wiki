* [x] 自建数据库要求比较可靠配置

  4核CPU/12G内存/IOPS:3000

  新游戏库配置： 4CPU, 16GB RAm, 7500 IOPS READ, 7500 IOPS WRITE 

  凌晨3点备份

  打开慢查询

* [x] 腾讯云数据库参数标准(参考依据.避免麻烦)

  max_connect_errors	999999999

  max_connections		2400(可以调大统一为5000。有些甚至支持10W)

  max_allowed_packet	1073741824

  connect_timeout		10

  wait_timeout		3600

  lower_case_table_names = 1  表名存储在磁盘是小写的，但是比较的时候是不区分大小写

  自建库也按照上述标准进行.参数设置依据.数据库不区分大小写。

* [x] 金山云使用非常不稳定和DB操作明显慢。执行数据库脚本体现慢。

  行为日志插入都缓慢。选择云一定要以稳定为主。腾讯云,亚马逊云都非常稳定

  各种云DB备份机制要设置好。凌晨3点进行备份。

  阿里云使用这有这有的情况。优先选择稳定的云服务器

* [x] 小渠道单独运营机器分配情况.节省成本最佳方案

  GM后台,测试服,提审服,自安装数据库.1台机器2核8G

  中心服1台机器.配置可以减半2核8G

  中心服DB和游戏DB共用

  陆续合服尽量合并到DB1和LOGDB1。理论DB1支撑至少100服(200服没问题),LOGDB1支撑M服。

  为了节省成本DB和LOGDB可以合并.因数据库碎片可申请容量500G.日志服可以只有1个。其它直接用外网IP使用即可。减少合服等带来的影响

  机器调优。合理规划数据库和日志库。合理部署游戏服等。节省出机器成本。精益求精。

  后期可以调整开8服和CPU减半方式。节省成本。

  内存降低到3G。节省成本。

  游戏服标准4核16G内存200G硬盘

  数据库负载太多也会有问题.所以尽量做到均衡性

  尽量选择腾讯云,亚马逊云。ucloud云,自己机器等容易中毒被攻击等情况。

* [x] 腾讯云后台直接支持选择时间点的数据回档机制。有必要时可执行。

  但是删除的库,必需先创建空库(选择列表),保证选择删除前的时间点。方可恢复。

  游戏服和DB必须使用同一区.广州二区和广州四区有延时。

  有些云是同一个可用区间等区别。数据库和机器必需在同一个可用区间。

* [x] 内存分配规范

  选项 -Xms300M -Xmx300M -XX:NewRatio=2 -XX:SurvivorRatio=8 -XX:PermSize=100M -XX:MaxPermSize=100M 含义为： 

  * 永久代固定尺寸为 100M； 
  * 整个堆固定尺寸为 300M，其中“老年代 / 新生代”为-XX:NewRatio=2，所以老年代为 200M，新生代为 100M； 
  * 新生代总共 100M，其中“Eden / Survivor0”为-XX:SurvivorRatio=8，所以 Eden 为 80M，Survivor0=Survivor1=10M。

  日志服:-Xms512m -Xmx1024m -Xmn512m -Xss1M

  游戏服4服:-Xms2048m -Xmx3072m -Xmn1024m -Xss1M

  游戏服8服:-Xms1024m -Xmx1536m -Xmn512m -Xss1M

  游戏合服2服:-Xms4608m -Xmx6144m -Xmn1024m -Xss1M

  游戏合服N次:-Xms9g -Xmx12g -Xmn2g -Xss1M

* [x] 快速回收time_wait。有个参数限制个数。

  net.ipv4.tcp_max_tw_buckets = 180000

  腾讯云的设置。防止DDOS攻击。

  规则就是只设置这1个参数。其它不用设置。

  有些云是默认设置的。可以先了解下。

  net.ipv4.tcp_syncookies = 1

  net.ipv4.tcp_tw_reuse = 1

  net.ipv4.tcp_tw_recycle = 1

  文件中/etc/sysctl.conf增加

  加完需要刷新

  sysctl -p

* [x] 日志发送到第一台收集的可行性方案。按统一标准执行。

  日志服务器全部改成12G内存.集成就开1个日志服。提升了日志收集器性能。多线程突破存储瓶颈。

  日志配置采用内网IP。游戏服配置对应日志IP也是内网。如果不同请检查对应端口UDP是否开启。

  减少合服等导致日志数据库迁移等情况。

* [x] 云redis的标准及配置

  采用主从结构。最低24G内存。方便后续跨服功能增加。数据增加的可能性。

  遇到redis使用中。使用的是Redisson。导致应用被杀死。原因是数据错误。导致java直接被abrtd。跟redisson开源作者沟通。

  redis框架直接下源码自己编译进行升级或者直接下载JAR包升级都可以。

  redis 5.0使用腾讯云主从。

  redis 5.0使用首都在线主从。

  redis 5.0使用华为云主从。

  redis 5.0使用阿里云单节点。

  redis 5.0使用亚马逊云主从。

  开始使用redisson-all-3.12.1.jar。

  云数据库 Redis 支持开启和关闭 读写分离 功能，针对读多写少的业务场景，解决热点数据集中的读需求，最大支持1主5从模式，提供最大5倍的读性能扩展能力。

  开启读写分离，可能会导致数据读取不一致（副本节点数据延后于主节点），请先确认业务是否允许数据不一致的问题。

  关闭读写分离，可能会导致存量链接闪断，建议在业务低峰期进行操作。

  redisson  锁走的是lua脚本   腾讯云读写分离时 走的都是主节点 锁不会存在问题

  备份过程对实例的影响：备份操作是在备节点执行，备份期间不影响实例正常对外提供服务。

  redisson-3.12.1 版本降低 fst版本 2.57到2.47。运行中出现问题 redisson代码中的FstCodec类是通过映射的方式生成的，

  其中有一个private static FSTConfiguration copy(ClassLoader classLoader, FstCodec codec)方法里面需要调用FSTConfiguration

  setJsonFieldNames，而2.47版本的FSTConfiguration里没有setJsonFieldNames

  项目采用升级版本到redisson-3.14.0,但是redis必须升级到5.x以上，不然事务执行会失败。

  开发redis数据导出的编码变化然后导入数据库的另一个节点中。

  fast-serialization

  https://github.com/RuedigerMoeller/fast-serialization/issues

  改MarshallingCodec编码结果同步

  redisson-all-3.12.1,jar 未包含MarshallingCodec编码的相关jar包    改成 MarshallingCodec编码格式 需要额外引用  

  jboss-marshalling-river-2.0.9.Final.jar  jboss-marshalling-2.0.9.Final.jar   这两个jar包    改成 MarshallingCodec编码 测试一切正常

  转化编码后MarshallingCodec编码。比原来的大3-4倍。

  vesion只支持fst编码。编码配置不可支持。

  redisson-all 3.12版本  并未引入 org.jboss.marshalling 相关的jar包  在 其pom.xml 也未发现 、相关标识。

  MarshallingCodec 编码格式下。

  新加和删除字段  可以正常解析, 无需人为的标识version  其解析和编码应该加入了 字段名做标识。

  新加基础变量解析后默认值是。基础变量的默认值。 新加对象解析后默认值是 null。

* [x] redis数据错误解决方式尝试

  全球服去掉从节点。没解决数据错乱问题。

  redisson升级。没解决数据错乱问题。

  redisson升级同时编码改成MarshallingCodec。没解决数据错乱问题。目前反馈没有异常。

  redisson升级同时把全明星赛所有异步修改成同步。没解决数据错乱问题。

* [x] 数据库线程数标准是4-6个。经过测试得出的结论。线上设置6个也验证过。可以减少数据库连接池的连接数。

  数据库连接数可以设置成1万个.这样可以支持更多的服务器和业务集中连接数波动问题。

  连接数增加过0点业务临时增加连接数也完全能支持。

