
![个人技术号头像](https://user-images.githubusercontent.com/77765799/192423630-222a7084-cf55-496a-8a62-1f1d1b72173f.jpg)
	
	
	SELECT * FROM test.t_PMS_Temp_ParseAttack ORDER BY tableName desc ,logCount desc;
	SELECT tableName,reason,SUM(logCount) AS a FROM test.t_PMS_Temp_ParseAttack GROUP BY tableName,reason ORDER BY a DESC;
	SELECT id,log_type,log_time/1000,activity_type,activity_id,reward_kind,reward_id,reward_count FROM  zombie_log.turntable_lucky_draw_log_2021_08_04 where server_id=6619 and char_id=1000535;

二.数据库命令
show databases;
use final_login_db0;
show tables;
DROP DATABASE IF EXISTS `tafang2_s5500`;
show status;
show OPEN TABLES where In_use > 0;
set names 'utf8';
set character_set_database = 'utf8';
set character_set_server = 'utf8';
CREATE DATABASE `final_swap_db0` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
DROP DATABASE `tafang2_s0001_1.1.0_bak`;

show procedure status; 

show global status like 'Max_used_connections';
show variables like '%max_connections%';

repair table mysql.proc;

CREATE TABLE final_swap_db0.t_logLogin_20180827 SELECT * FROM final_swap_db0.t_logLogin_20180427;

SELECT COUNT(1) FROM final_swap_db0.t_logLogin_20180827;

查询数据库中的存储过程
方法一：
       select `name` from mysql.proc where db = 'your_db_name' and `type` = 'PROCEDURE'
方法二：
         show procedure status;
查看存储过程或函数的创建代码
show create procedure proc_name;
show create function func_name;

-- 显示对应变量信息:支持中英文最好设置UTF8
show variables like 'character_set_database';
mysql> show variables like '%character%';

-- 列出表的列信息
show full columns from T_CONTEST;

-- 目前需要修改的字段信息:支持编码问题
alter table T_CONTEST modify CONTESTAUDITIONINFOPACK MEDIUMTEXT CHARACTER SET utf8;

查整个库的状态：
select concat(truncate(sum(data_length)/1024/1024,2),'MB') as data_size,
concat(truncate(sum(max_data_length)/1024/1024,2),'MB') as max_data_size,
concat(truncate(sum(data_free)/1024/1024,2),'MB') as data_free,
concat(truncate(sum(index_length)/1024/1024,2),'MB') as index_size
from information_schema.tables where TABLE_SCHEMA = 'tafang_sanguozhi2_s8053';
查单表：
select concat(truncate(sum(data_length)/1024/1024,2),'MB') as data_size,
concat(truncate(sum(max_data_length)/1024/1024,2),'MB') as max_data_size,
concat(truncate(sum(data_free)/1024/1024,2),'MB') as data_free,
concat(truncate(sum(index_length)/1024/1024,2),'MB') as index_size
from information_schema.tables where TABLE_NAME = 'tablename';

1、进入information_schema 数据库（存放了其他的数据库的信息）
use information_schema;
2、查询所有数据的大小：
select concat(round(sum(data_length/1024/1024),2),'MB') as data from tables;
3、查看指定数据库的大小：
select concat(round(sum(data_length/1024/1024),2),'MB') as data from tables where table_schema='home';
4、查看指定数据库的某个表的大小
select concat(round(sum(data_length/1024/1024),2),'MB') as data from tables where table_schema='home' and table_name='members';

mysql -uroot -pzjuNTr7^qEf%o  -h10.66.186.105 -e " select table_schema, sum(data_length+index_length)/1024/1024 as total_mb, sum(data_length)/1024/1024 as data_mb, sum(index_length)/1024/1024 as index_mb, count(*) as tables, curdate() as today from information_schema.tables group by table_schema order by 2 desc;"

-- 常用语句规范
SELECT * FROM  tafang2_s8080.T_ROLE WHERE (NAME='' or NAME IS NULL) limit 10;
SELECT UID,BATTLEVALUE FROM tafang2_s8080_bak.T_ROLE ORDER BY BATTLEVALUE DESC LIMIT 10;
SELECT (@rowNO := @rowNo+1) AS rowno,UID,BATTLEVALUE FROM tafang2_s8080_bak.T_ROLE a,(select @rowNO :=0) b  ORDER BY a.BATTLEVALUE DESC LIMIT 10;
SELECT * FROM (SELECT COUNT(*) num,rank FROM T_RANK GROUP BY RANK) info WHERE num>1;

-- 常用系统语句
SET GLOBAL enforce_storage_engine=''; 

SELECT * FROM information_schema.schemata WHERE schema_name = 'zombie_s4093';
SELECT * FROM information_schema.TABLES WHERE table_name='T_ROLE' AND TABLE_SCHEMA = 'tafang2_s8080_bak';
SELECT * FROM information_schema.COLUMNS WHERE table_name='T_ROLE' AND TABLE_SCHEMA = 'tafang2_s8080_bak';
SELECT *  FROM information_schema.processlist WHERE DB = 'tafang2_s8000_bak';
CREATE TABLE T_LOGNEWNEWGUIDE_PMS LIKE T_LOGNEWNEWGUIDE;
SELECT COUNT(1) FROM information_schema.TABLES  where TABLE_SCHEMA='tafang2_log_s3000';

查看数据库连接状况
show processlist;等效于SELECT * FROM information_schema.processlist;
SELECT * FROM information_schema.processlist WHERE db = 'zombie_s4106';
SELECT * FROM information_schema.processlist GROUP BY db; 
SELECT TABLE_SCHEMA,COUNT(1) FROM information_schema.TABLES  GROUP BY TABLE_SCHEMA;

DELETE FROM t_promocode4 WHERE endTime<="2021-03-01 11:19:00";

SELECT COUNT(1) FROM t_promocode4 WHERE endTime<"2021-03-01 11:19:00" LIMIT 10;
SELECT * FROM t_promocode3 order by endTime desc  LIMIT 10;
-- 中心服常用清理语句
SELECT * FROM t_team_server0 LIMIT 10;
SELECT activityId,Max(createTime),serverId,COUNT(1) FROM t_recruit_rank0 GROUP BY activityId;
SELECT* FROM t_recruit_rank0 order by lastUpdateScoreTime desc limit 10;


select * from t_recruit_rank0 where LENGTH(syncGameServerPack)>2;
select COUNT(1) from t_recruit_rank0 where LENGTH(syncGameServerPack)>2;
update t_recruit_rank0 set syncGameServerPack="[]";
select * from t_horse_match0 where  DATE_FORMAT(createTime,'%Y%m%d')=20180917;
1.充值相关的语句
select sdkEnum ,chargeChannel,sum(price) from t_user_charge_order0 where status=3 and gameCode=3 and DATE_FORMAT(chargeTime,'%Y%m%d')=20190408 GROUP BY sdkEnum,chargeChannel;
select sum(price) from t_user_charge_order0 where status=3 and gameCode=3 and DATE_FORMAT(chargeTime,'%Y%m%d')=20170211 and chargeChannel='appstore';
select LENGTH(platformOrderId) from t_user_charge_order0 where orderId=2906501;
select * from t_user_charge_order0 where DATE_FORMAT(chargeTime,'%Y%m%d')=20170920;
select * from t_user_charge_order0 where status=0 and chargeTime<'2016-06-01 0:00:00' order by chargeTime desc limit 10;
select sum(price) from t_user_charge_order0 where status=3 and serverId>=5000 and serverId<=5010 and platformOrderId<>'123456789@0@987654321' and (description='' or description IS NULL);
select serverId,sum(price) from t_user_charge_order0 where gameCode=3 and status=3 and ((serverId>=8000 and serverId<=8200) OR (serverId>=5500 and serverId<=5700)  OR (serverId>=6000 and serverId<=6200) ) and DATE_FORMAT(chargeTime,'%Y%m%d')=20170330 GROUP BY serverId;
select * from t_user_charge_order0 where DATE_FORMAT(chargeTime,'%Y%m%d')=20170101 limit 10;
select * from t_user_charge_order0 where status=0 limit 10;
select sum(price),COUNT(1) from t_user_charge_order0 where gameCode=3 and status=3 and DATE_FORMAT(chargeTime,'%Y%m%d')=20190916;
select sum(price),COUNT(1) from t_user_charge_order0 where gameCode=3 and status=3 and DATE_FORMAT(chargeTime,'%Y%m')=201906;
select * from t_user_charge_order0 where gameCode=3 and status=3 AND serverId>=5100 AND serverId<=5118 and DATE_FORMAT(chargeTime,'%Y%m%d')=20190204;
select sum(price) from t_user_charge_order0 where status=3 and gameCode=3 AND serverId>=5100 AND serverId<=5118 and DATE_FORMAT(chargeTime,'%Y%m%d')>=20190211 and DATE_FORMAT(chargeTime,'%Y%m%d')<=20190212;
select * from t_user_charge_order0 where status=3 and sdkEnum=31 order by orderId desc limit 10;
select * from t_user_charge_order0 where status=3 AND  DATE_FORMAT(chargeTime,'%Y%m%d')=20180918;
select * from t_user_charge_order0 where status=3 AND chargeTime>"2018-09-17 23:57:00" limit 100;
select sdkUin,passportId,humanId,platformOrderId,serverId,productId from t_user_charge_order0 where status=3 and sdkAppId in(1295551205) and serverId>=8000 limit 30;
update t_user_charge_order0 set status=4 where status=1 and orderId<=7870002;
update t_user_charge_order0 set  status=1 where gameCode=3 and status=3 AND serverId>=5100 AND serverId<=5118 and DATE_FORMAT(chargeTime,'%Y%m%d')=20190204;
select * from t_user_charge_order0 where status=3 and DATE_FORMAT(chargeTime,'%Y%m%d')=20190626;
select right(sdkUin,2) from t_user_charge_order0 where status=3 and orderId=884577;

-- 查看数据库版本
mysql -V
mysql --help | grep Distrib

status;
select version();

-- 常用导出导入语句
mysqldump -uroot -p'zjuNTr7^qEf%o' -h 10.66.138.18 -P 3306 tafang_sanguozhi2_s5500 T_EMAIL> tafang_sanguozhi2_s5500_T_EMAIL_bak.sql

mysql -uroot -pEFUNFUN\!\@\# -h 10.111.147.222 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';SELECT b.USERID,b.SDKUIN,a.UID,(a.diamond+a.rechargediamond) AS DIAMOND,b.CREATTIME,b.LATESTLOGINTIME FROM tafang2_s3600.T_ROLE_RES a,tafang2_s3600.T_ROLE b WHERE a.UID=b.UID AND b.UID>0;">diamond_3600.xls;

-- 修改权限和创建用户
create user selectlog identified by '123456';
grant select on tafang2_log.* to 'selectlog'@'%' identified by '123456';

grant select,insert,update,delete on *.* to user1@localhost identified by '123456';

create user selectcenter identified by '123456';
grant select on final_login_db.* to 'selectcenter'@'%' identified by '123456';

show VARIABLES like '%max_allowed_packet%';
set global max_allowed_packet = 16777216


1.简单连接数据库命令:mysql -u root -p123456
2.云数据库连接命令:mysql -uroot -p'ms88888888' -h 10.66.100.20 -P 3306 
3.显示数据库命令:show databases;
4.使用数据库命令:use login_db0;
5.显示数据库所有表命令:show tables;
6.显示表列命令:desc t_user_info0;
7.语法帮助命令:help set;





///////////////////////////////////////////////////////////////////
-- 备份中心数据库
mysqldump -uroot -p\!yunfeia1981 -h 10.66.150.56 -P 3306 final_login_db0>final_login_db0.sql

mysqldump -uroot -p\!yunfeia1981 -h 10.66.150.56 -P 3306 final_login_db0 t_game_charge_order0> t_game_charge_order0_bak.sql

100.多库多表执行语句:linux命令.不能再数据库中执行.只能再外部执行
--导出sql脚本。具备文件操作权限
mysqldump -u 用户名 -p 数据库名 > 存放位置
mysqldump -uroot -p123456 -h 192.168.3.177 -P 3306 tt > /usr/arale.sql;

对正在运行的mysql进行监控，其中一个方式就是查看mysql运行状态。 

(1)QPS(每秒Query量) 
QPS = Questions(or Queries) / seconds 
mysql > show  global  status like 'Question%'; 

(2)TPS(每秒事务量) 
TPS = (Com_commit + Com_rollback) / seconds 
mysql > show global status like 'Com_commit'; 
mysql > show global status like 'Com_rollback'; 

(3)key Buffer 命中率 
mysql>show  global   status  like   'key%'; 
key_buffer_read_hits = (1-key_reads / key_read_requests) * 100% 
key_buffer_write_hits = (1-key_writes / key_write_requests) * 100% 

(4)InnoDB Buffer命中率 
mysql> show status like 'innodb_buffer_pool_read%'; 
innodb_buffer_read_hits = (1 - innodb_buffer_pool_reads / innodb_buffer_pool_read_requests) * 100% 

(5)Query Cache命中率 
mysql> show status like 'Qcache%'; 
Query_cache_hits = (Qcahce_hits / (Qcache_hits + Qcache_inserts )) * 100%; 

(6)Table Cache状态量 
mysql> show global  status like 'open%'; 
比较 open_tables  与 opend_tables 值 

(7)Thread Cache 命中率 
mysql> show global status like 'Thread%'; 
mysql> show global status like 'Connections'; 
Thread_cache_hits = (1 - Threads_created / connections ) * 100% 

(8)锁定状态 
mysql> show global  status like '%lock%'; 
Table_locks_waited/Table_locks_immediate=0.3%  如果这个比值比较大的话，说明表锁造成的阻塞比较严重 
Innodb_row_lock_waits innodb行锁，太大可能是间隙锁造成的 

(9)复制延时量 
mysql > show slave status 
查看延时时间 

(10) Tmp Table 状况(临时表状况) 
mysql > show status like 'Create_tmp%'; 
Created_tmp_disk_tables/Created_tmp_tables比值最好不要超过10%，如果Created_tmp_tables值比较大， 
可能是排序句子过多或者是连接句子不够优化 

(11) Binlog Cache 使用状况 
mysql > show status like 'Binlog_cache%'; 
如果Binlog_cache_disk_use值不为0 ，可能需要调大 binlog_cache_size大小 

(12) Innodb_log_waits 量 
mysql > show status like 'innodb_log_waits'; 
Innodb_log_waits值不等于0的话，表明 innodb log  buffer 因为空间不足而等待 

比如命令： 
>#show global status; 
虽然可以使用： 
>#show global status like %...%; 
来过滤，但是对应长长的list，每一项都代表什么意思，还是有必要弄清楚。

mysql>show variables like '%slow%'; 查看慢查询配置，没有则在my.cnf中添加，如下

log-slow-queries = /data/mysqldata/slowquery.log    #日志目录
long_query_time = 1                          #记录下查询时间查过1秒
log-queries-not-using-indexes     #表示记录下没有使用索引的查询
分析日志 – mysqldumpslow
分析日志，可用mysql提供的mysqldumpslow，使用很简单，参数可–help查看

# -s：排序方式。c , t , l , r 表示记录次数、时间、查询时间的多少、返回的记录数排序；
#                             ac , at , al , ar 表示相应的倒叙；
# -t：返回前面多少条的数据；
# -g：包含什么，大小写不敏感的；
mysqldumpslow -s r -t 10  /slowquery.log     #slow记录最多的10个语句
mysqldumpslow -s t -t 10 -g "left join"  /slowquery.log     #按照时间排序前10中含有"left join"的
推荐用分析日志工具 – mysqlsla


200.MySQL中计算中位数
	SET @rownum := -1;

	SELECT AVG(g.resource_id) FROM (SELECT @rownum:=@rownum + 1 AS rowindex,ke_role_resource.resource_id AS resource_id FROM ke_role_resource
	ORDER BY ke_role_resource.resource_id) AS g WHERE g.rowindex IN (FLOOR(@rownum / 2) , CEIL(@rownum / 2));

201.MySQL 慢查询日志相关的配置和使用
	正常情况下，只需要在配置文件中增加slow_query_log = 1配置，即打开慢查询日志，未指定slow_query_log_file的情况下，会自动生成一个以主机名+‘slow’.log 的文件
	默认情况下记录慢查询的时间阈值为10s。注意在配置文件中指定long_query_time的时候，不需要时间单位，只需要一个值，比如1就代表1s，如果带了时间单位，服务将无法启动
	记录慢查询日志到表:mysql库下面有一个默认的slow_log表，可以直接将slow_query_log_file = slow_log，即可将慢查询日志记录到表中。
	记录到的slow sql如下，可以发现sql_text是一个二进制的信息，并非原始的sql文本.可以通过CONVERT函数转换一下即可。

关于慢查询记录到日志文件和表中的区别：
	慢查询记录到日志文件和表中，记录本身差别不大，如果是记录在表中，慢查询的执行时间信息无法精确到微妙，
	如果将慢查询信息记录在表中，方便查询，但因为是结构化的数据，可能会比记录在慢查询日志文件中要慢一点点，如果是记录到文件，需要mysqldumpslow工具解析。
	慢查询不记录执行失败的查询，比如long_query_time设置为10（10秒钟），一个查询超过了10秒钟，但是因为其他原因执行失败，MySQL的慢查询将无法记录此查询信息。

----------------------------------------------------日常使用语句备份--------------------------------------------------------------------------
-- 循环替换角色ID
SET @tempRunSql100=CONCAT("SELECT a.UID INTO @realHumanId100 FROM tafang2_s",@mainServerId,"_bak.T_ROLE a,tafang2_s",@mainServerId,"_bak.T_RANK b WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC LIMIT [##],1");
WHILE i100 < @srceTableCount100 DO
SET @tempRunSql=REPLACE(@tempRunSql100,'[##]',i100);
prepare stmt from @tempRunSql;
EXECUTE stmt;

-- 开始依次替换
SET @tempRunSql=CONCAT("UPDATE tafang2_s",@mainServerId,"_bak.T_RANK SET RANK=",(i100+1)," WHERE UID=",@realHumanId100);
prepare stmt from @tempRunSql;
EXECUTE stmt;

SELECT @tempRunSql;

SET i100=i100+1;
END WHILE;

SELECT  COUNT(1) FROM tafang2_s8080.T_ROLE a,tafang2_s8080.T_RANK b WHERE a.UID=b.UID AND a.UID>0;

UPDATE tafang2_s8080_bak.T_ROLE a,tafang2_s8080_bak.T_RANK b,(select @rowNO := @rowNo+1) c SET b.RANK=@rowNO WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC;

SELECT a.UID,(@rowNO := @rowNo+1) AS rowno,a.BATTLEVALUE FROM tafang2_s8080_bak.T_ROLE a,tafang2_s8080_bak.T_RANK b,(select @rowNO :=0) c WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC LIMIT 10;

SELECT (@rowNO := @rowNo+1) AS rowno,c.UID,c.BATTLEVALUE FROM (SELECT a.UID,a.BATTLEVALUE FROM tafang2_s8080_bak.T_ROLE a,tafang2_s8080_bak.T_RANK b WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC) c,(select @rowNO :=0) d


UPDATE tafang2_s8080_bak.T_RANK ff,(SELECT (@rowNO := @rowNo+1) AS rowno,c.UID AS humanId FROM (SELECT a.UID,a.BATTLEVALUE FROM tafang2_s8080_bak.T_ROLE a,tafang2_s8080_bak.T_RANK b WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC) c,(select @rowNO :=0) d) gg SET ff.RANK=gg.rowno WHERE ff.UID=gg.humanId;

UPDATE T_RANK ff,(SELECT (@rowNO := @rowNo+1) AS rowno,c.UID AS humanId FROM (SELECT a.UID,a.BATTLEVALUE FROM T_ROLE a,T_RANK b WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC) c,(select @rowNO :=0) d) gg SET ff.RANK=gg.rowno WHERE ff.UID=gg.humanId;

INSERT INTO test.FindAndCopySql SELECT * FROM T_ROLE WHERE ADSPREADCHANNEL=100 AND DATE_FORMAT(FROM_UNIXTIME(CREATTIME/1000),'%Y%m%d')=20160610;

CREATE TABLE test.FindAndCopySql SELECT * FROM tafang2_s7000.T_ROLE WHERE 1=2;

SELECT DATE_FORMAT(FROM_UNIXTIME(CREATTIME/1000),'%Y%m%d') FROM T_ROLE LIMIT 1;

SET @tempRunSql=CONCAT("USE tafang2_s",@mainServerId,"_bak");
SELECT @tempRunSql;
prepare stmt from @tempRunSql;
EXECUTE stmt;

SET @tempRunSql=CONCAT("UPDATE T_RANK ff,(SELECT (@rowNO := @rowNo+1) AS rowno,c.UID AS humanId FROM (SELECT a.UID,a.BATTLEVALUE FROM T_ROLE a,T_RANK b WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC) c,(select @rowNO :=0) d) gg SET ff.RANK=gg.rowno WHERE ff.UID=gg.humanId");
SELECT @tempRunSql;
prepare stmt from @tempRunSql;
EXECUTE stmt;

5.执行真人排行榜
UPDATE T_RANK ff,(SELECT (@rowNO := @rowNo+1) AS rowno,c.UID AS humanId FROM (SELECT a.UID,a.BATTLEVALUE FROM T_ROLE a,T_RANK b WHERE a.UID=b.UID AND a.UID>0 ORDER BY a.BATTLEVALUE DESC) c,(select @rowNO :=0) d) gg SET ff.RANK=gg.rowno WHERE ff.UID=gg.humanId;
检查排行榜
SELECT  UID,BATTLEVALUE FROM tafang2_s4600.T_ROLE ORDER BY BATTLEVALUE DESC LIMIT 10;
SELECT UID,RANK FROM tafang2_s4600.T_RANK ORDER BY RANK LIMIT 10;

SELECT UID,RANK FROM tafang2_s4600.T_RANK WHERE UID=-1;
SELECT COUNT(1) FROM T_RANK;
SELECT MAX(RANK) FROM T_RANK;
select * from (select count(*) as count ,RANK as rank  from T_RANK  group  by RANK) as rank_bak where count > 1;

select sum(price) from t_user_charge_order0 where status in(2,3) and serverId>=8000 and serverId<=8060  and LENGTH(description)>0 and DATE_FORMAT(chargeTime,'%Y%m')=201604;

SELECT DATE_FORMAT(FROM_UNIXTIME(UNIX_TIMESTAMP()-24*3600),'%Y-%m-%d')

select sum(price) from t_user_charge_order0 where status in(2,3) and serverId>=8026 and  DATE_FORMAT(chargeTime,'%Y%m%d')=20160516;

select DATE_FORMAT(chargeTime,'%Y%m%d'),serverId,price from t_user_charge_order0 where status in(2,3) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160602 AND price=648;


select * from t_user_charge_order0 where sdkEnum in(9,19) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160606 and price>0 and status<>3;

update t_user_charge_order0 set price=price/10 where sdkEnum in(9,19) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160606;


-- 执行语句
update t_user_charge_order0 set status=0,nextBalance=0 where sdkEnum in(9,19) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160606;


DELETE FROM t_user_charge_order0 where sdkEnum in(9,19) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160606;


mysql -uroot -p\!yunfeia1981 -h 10.66.150.56 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';SELECT * FROM final_login_db0.t_user_charge_order0 where sdkEnum in(9,19) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160606;"> /root/sql/IOSCharge_YYB0606.xls;


select DATE_FORMAT(chargeTime,'%Y%m%d'),serverId,sum(price) from t_user_charge_order0 where status in(2,3) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160827 and GameCode=1 and (serverId<4500 OR serverId>=5000) group by serverId;

select DATE_FORMAT(FROM_UNIXTIME(UNIX_TIMESTAMP(chargeTime)+1*3600),'%Y%m%d'),serverId,sum(price) from t_user_charge_order0 where status in(2,3) and DATE_FORMAT(FROM_UNIXTIME(UNIX_TIMESTAMP(chargeTime)+1*3600),'%Y%m%d')=20160902 and GameCode=1 and serverId>=4500 and serverId<5000 group by serverId;


select DATE_FORMAT(chargeTime,'%Y%m%d'),serverId,sum(price) from t_user_charge_order0 where status in(2,3) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160827 and GameCode=1 and serverId>=4500 and serverId<5000 group by serverId;


mysql -uroot -p\!yunfeia1981 -h 10.66.150.56 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';SELECT * FROM final_login_db0.t_tafang_charge_refund0;"> /root/sql/t_tafang_charge_refund0_20160919.xls;

select chargeTime from t_user_charge_order0 where DATE_FORMAT(FROM_UNIXTIME(UNIX_TIMESTAMP(chargeTime)+1*3600),'%Y%m%d')=20160712 limit 10

select (UNIX_TIMESTAMP(chargeTime)-1*3600)*1000 from t_user_charge_order0 limit 10;

select DATE_FORMAT(FROM_UNIXTIME(UNIX_TIMESTAMP(chargeTime)-1*3600),'%Y%m%d') from t_user_charge_order0 limit 10;

select DATE_FORMAT(chargeTime,'%Y%m%d'),sum(price) from t_user_charge_order0 where status in(2,3) and DATE_FORMAT(chargeTime,'%Y%m%d')=20160802 and GameCode=1 AND serverId>=8000 AND serverId<8079;

select orderId,serverId,chargeTime,humanId,price,platformOrderId,sdkUin,passportId,productId from t_user_charge_order0 where status in(2,3) and serverId>=7000 and serverId<=7500;


select orderId,platformOrderId,passportId,humanId,serverId,gameCode,sdkEnum,sdkAppId,DATE_FORMAT(chargeTime,'%Y%m%d'),productId,price,description from t_user_charge_order0 where status=3 and serverId>=3000 and serverId<=3010 and platformOrderId<>'123456789@0@987654321' and (description='' or description IS NULL) LIMIT 10;

mysql -uroot -p\!yunfeia1981 -h 10.66.150.56 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';select * from final_login_db0.t_red_packet_log0;"> /root/sql/RED_PACKET_20160922.xls;

select orderId,platformOrderId,passportId,humanId,serverId,gameCode,sdkEnum,sdkAppId,chargeTime,price from final_login_db0.t_user_charge_order0 where status=3 and chargeTime>'2016-09-18 00:00:00' and chargeTime<'2016-09-19 12:00:00' and LENGTH(platformOrderId)=16 and gameCode>=6000 and gameCode<6300 limit 100;

select humanId,serverId,gameCode,SUM(price) from final_login_db0.t_user_charge_order0 where status=3 and UNIX_TIMESTAMP(chargeTime)>UNIX_TIMESTAMP('2016-09-18 00:00:00') and UNIX_TIMESTAMP(chargeTime)<UNIX_TIMESTAMP('2016-09-18 23:59:59') and gameCode>=6000 and gameCode<6300 limit 100;

select humanId,serverId,gameCode,SUM(price) from final_login_db0.t_user_charge_order0 where status=3 and LENGTH(platformOrderId)=16 and gameCode=3 and serverId>=6000 and serverId<6300 group by humanId,serverId limit 100;

select orderId,platformOrderId,passportId,humanId,serverId,gameCode,sdkEnum,sdkAppId,DATE_FORMAT(chargeTime,'%Y%m%d'),productId,price,description from final_login_db0.t_user_charge_order0 where status=3 and DATE_FORMAT(chargeTime,'%Y%m')=201608 and serverId>=3000 and serverId<=3050 and platformOrderId<>'123456789@0@987654321' and (description='' or description IS NULL) limit 100;

update t_user_charge_order0 set status=4 where status=1;

select * from t_user_charge_order0 where passportId=170565 and status=3 LIMIT 2;
select serverId from t_user_charge_order0 where passportId=170565 and status=3;


//删除批次号信息
select serverId,sum(price) from t_user_charge_order0 where status=3 and serverId>=8000 group by serverId;
select sum(price) from t_user_charge_order0 where status=3 and serverId>=8000;

select * from t_user_charge_order0 where CHAR_LENGTH(clientIp)>0 limit 10;

select * from t_user_charge_order0 where  orderId>1390809;

select sdkEnum,chargeChannel from t_user_charge_order0 where orderId>1390809 and status=3;

select chargeChannel,COUNT(1) from t_user_charge_order0 where gameCode=1 and sdkEnum=24 GROUP BY  chargeChannel;

select LENGTH(platformOrderId),COUNT(1) from t_user_charge_order0 where status=3 and gameCode=1 and sdkEnum=24 GROUP BY LENGTH(platformOrderId);

select * from t_user_charge_order0 where status=3 and gameCode=1 and sdkEnum=24 and LENGTH(platformOrderId)=21;

update t_user_charge_order0 set platformOrderId=CONCAT("BATCH_",orderId) where sdkEnum=8 and chargeChannel='-1';
select * from t_user_charge_order0 where status=3 and orderId=platformOrderId and clientIp='120.92.17.125' and serverId>=8000;

update t_user_charge_order0 set sdkEnum=32,chargeChannel=32  where status=3 and orderId=platformOrderId and gameCode=3;

select DISTINCT(UID) from tafang2_s4600_bak.T_ROLE where PLATFORM=27 and CREATTIME>=1468256400000  and CREATTIME<=1468342799000;
select * from t_user_charge_order0 where status=3 and gameCode=3 and sdkEnum=23 and chargeChannel='23' and orderId>1390809 and LENGTH(platformOrderId)=16 limit 0,200;


select * from t_user_charge_order0 where status=3 and gameCode=3 and orderId<=1390809 and LENGTH(platformOrderId)=16 and sdkEnum<>23 and chargeChannel<>'23' limit 0,200;

select count(1) from t_user_charge_order0 where status=3 and gameCode=1 and orderId<=1390809 and LENGTH(platformOrderId)=16 and sdkEnum<>23 and chargeChannel<>'23';

update t_user_charge_order0 set sdkEnum=26,chargeChannel=26 where status=3 and gameCode=1 and sdkEnum=26;

select count(1) from t_user_charge_order0 where status=3 and sdkEnum=23 and chargeChannel='23' and orderId<=1390809 and LENGTH(platformOrderId)=16 and (description='' or description IS NULL);

select * from t_user_charge_order0 where status=3 and orderId>1390809 and LENGTH(description)>0 and LENGTH(description)<100 limit 0,200;

update t_user_charge_order0 set sdkEnum=13,chargeChannel='13'  where status=3 and gameCode=1 and sdkEnum=13;


select count(1) from t_user_charge_order0 where status=3 and LENGTH(description)>0;

select serverId,count(1) from t_user_charge_order0 where status=3 and gameCode=1 and sdkEnum=26 group by serverId;

SELECT sdkEnum,chargeChannel,count(1) FROM t_user_charge_order0 WHERE status=3 and gameCode=1 AND sdkEnum=24 GROUP BY sdkEnum,chargeChannel;


SELECT * FROM t_user_charge_order0 WHERE status=3 and gameCode=1 AND sdkEnum=24 and chargeChannel='0' limit 0,200;
SELECT * FROM final_login_db0.t_sdkUin_passportId8;

SELECT * FROM t_user_charge_order0 WHERE status=3 and gameCode=1 AND sdkEnum=24 AND chargeChannel='24' and LENGTH(platformOrderId)=22 and LENGTH(sdkUin)<>40;

update t_user_charge_order0 set chargeChannel='24'  WHERE status=3 and gameCode=1 AND sdkEnum=24 and chargeChannel='0';

SELECT sdkEnum,LENGTH(platformOrderId) FROM t_user_charge_order0 WHERE status=3 and gameCode=3 AND sdkEnum>=40 and LENGTH(platformOrderId)=26 group by sdkEnum,LENGTH(platformOrderId);

update t_user_charge_order0 set chargeChannel=sdkEnum WHERE status=3 and gameCode=3 AND sdkEnum=4 and LENGTH(platformOrderId)=26;

update t_user_charge_order0 set sdkEnum=31 WHERE status=3 and gameCode=3 AND sdkEnum=4 and LENGTH(platformOrderId)=26;

update t_user_charge_order0 set sdkEnum=35 WHERE status=3 and gameCode=3 AND chargeChannel='41' and LENGTH(platformOrderId)=26;

SELECT COUNT(1) FROM t_user_charge_order0 WHERE status=3 and gameCode=3 AND sdkEnum=32 and LENGTH(platformOrderId)=26;

select * from t_user_charge_order0 where status=3 and sdkEnum=0 ORDER BY orderId desc limit 10;
select platformOrderId from t_user_charge_order0 where humanId=1007049 and serverId=8008 and LENGTH(platformOrderId)>0;

select count(1) from t_user_charge_order0 where humanId=1001071 and status=3 group by description;

select serverId,humanId,chargeTime,updatetime from t_user_charge_order0 where humanId=1001071 and serverId=3000 and status=3 order by chargeTime desc;

select * from t_user_charge_order0 where status=3 order by orderId  desc limit 10;

select count(1) as tt from t_user_charge_order0 where serverId>=8000 and serverId<9000 and status=3 and updatetime>='2016-02-01 00:00:00' and updatetime<='2016-02-29 23:59:59' and productId='com.shanggame.fblx.gift1007' group by description  order by tt;

select count(1) from final_login_db0.t_user_charge_order0 where LENGTH(platformOrderId)=0 and LENGTH(description)>0 and status in(1,3);
select platformOrderId from t_user_charge_order0 where LENGTH(platformOrderId)>18 AND LENGTH(platformOrderId)<25 AND sdkEnum=0; 

select COUNT(1) from t_user_charge_order0 where LENGTH(platformOrderId)=0 and status=3 AND sdkEnum=0;

select count(1) from t_user_charge_order0 where serverId>=8000 and serverId<9000 and status=3 and updatetime>='2016-02-01 00:00:00' and updatetime<='2016-02-29 23:59:59' and productId='com.shanggame.fblx.gift1007';

select count(1),productId from t_user_charge_order0 where serverId>=8000 and serverId<9000 and status=3 and updatetime>='2016-02-01 00:00:00' and updatetime<='2016-02-29 23:59:59' order by productId;

select productId,count(1),sum(price) from t_user_charge_order0 where serverId>=8000 and serverId<9000 and status=3 and updatetime>='2016-03-01 00:00:00' and updatetime<='2016-03-31 23:59:59' group by productId;

select * from t_user_charge_order0 where sdkEnum=0 and status=3 and productId='com.shanggame.fblx.gift1004' limit 10,10;

select POSITION("-" IN platformOrderId) from t_user_charge_order0  where serverId>=8000 and serverId<9000 and status=3 limit 10;

select * from t_user_charge_order0 where sdkEnum=0 and status=3 and productId='com.shanggame.fblx.gift1009' limit 10,10;

select platformOrderId from t_user_charge_order0 order by orderId desc limit 10;

update t_user_charge_order0 set productId='com.shanggame.fblx.gift1008' where orderId=9065;

SELECT COLUMN_NAME,COLUMN_TYPE FROM information_schema.COLUMNS where table_name='t_user_info0' AND TABLE_SCHEMA='final_login_db9';

SELECT * FROM information_schema.COLUMNS where table_name='t_user_info0' AND TABLE_SCHEMA='final_login_db9';

select dbUniqueId,serverId,passportId,humanId,DATE_FORMAT(FROM_UNIXTIME(createTime/1000),'%H%i%S') from t_logLogin_20160727 where serverId>=8000 ORDER BY createTime DESC LIMIT 20;
select * from t_logMsgResponseTime_20160727 where serverId>=8000 ORDER BY createTime DESC LIMIT 20;

SELECT * FROM  t_red_packet_log0 where sendTime>='2016-09-30 00:00:00' AND sendTime<='2016-09-30 14:39:03' ;
update t_red_packet_log0 set directWeChatFee=3 where sendTime>='2016-09-30 00:00:00' AND sendTime<='2016-09-30 14:39:03' ;

SELECT * FROM t_loginFee0 WHERE feeInfoBeanPack LIKE '%39499532%';

SELECT logIDFAChargeUser.feeCode,logIDFAChargeUser.times FROM (SELECT feeCode,COUNT(1) as times FROM t_red_packet_log0 GROUP BY feeCode) AS logIDFAChargeUser WHERE logIDFAChargeUser.times>=2;

//修改语句 2
SELECT a.feeCode,b.feeInfoBeanPack,a.directWeChatFee FROM  t_red_packet_log0 a,t_loginFee0 b WHERE a.directWeChatFee=3 AND a.feeId=b.feeId AND b.feeInfoBeanPack LIKE CONCAT("'%",a.feeCode,"%'");

SELECT a.feeId,b.feeId,a.feeCode,b.feeInfoBeanPack,a.directWeChatFee FROM  t_red_packet_log0 a,t_loginFee0 b WHERE a.directWeChatFee=3 AND a.feeId=b.feeId  limit 10;

UPDATE  t_red_packet_log0 a,t_loginFee0 b SET b.feeInfoBeanPack=REPLACE(b.feeInfoBeanPack,'\"attentionState\":1','\"attentionState\":2') WHERE a.directWeChatFee=10002 AND a.feeId=b.feeId;

SELECT a.feeCode,b.feeInfoBeanPack,a.directWeChatFee,CONCAT("'%",a.feeCode,"%'") FROM  t_red_packet_log0 a,t_loginFee0 b WHERE a.directWeChatFee=3 limit 1;


SELECT * FROM t_loginFee0 WHERE feeInfoBeanPack LIKE '%\"attentionState\":2%';

update t_red_packet_log0 set directWeChatFee=10002 where sendTime>='2016-10-09 00:00:00' AND sendTime<='2016-10-09 11:48:06' ;
UPDATE  t_red_packet_log0 a,t_loginFee0 b SET b.feeInfoBeanPack=REPLACE(b.feeInfoBeanPack,'\"attentionState\":1','\"attentionState\":2') WHERE a.directWeChatFee=10003 AND a.feeId=b.feeId;
UPDATE  t_red_packet_log0 a,t_user_free0 b SET b.attentionState=0 WHERE a.directWeChatFee=10003 AND a.feeCode=b.feeCode;


	CREATE TABLE if not exists t_logCharge_Pms (
	  dbUniqueId bigint(20) NOT NULL,
	  gameCode int(11) default 0,
	  sdkEnum int(11) default 0,
	  spreadChannel int(11) default 0,
	  adSpreadChannel int(11) default 0,
	  serverId int(11) default 0,
	  passportId bigint(20) default 0,
	  insertFlag int(11) default 0,
	  loginDay int(11) default 0,
	  createFlag int(11) default 0,
	  chargeRmb int(11) default 0,
	  PRIMARY KEY  (dbUniqueId)
	) ENGINE=InnoDB DEFAULT CHARSET=utf8;

mysql -uroot -p'zjuNTr7^qEf%o' -h 10.66.126.59 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';SELECT gameCode,sdkEnum,adSpreadChannel,createFlag,sum(chargeRmb) FROM test.t_logCharge_Pms WHERE gameCode=3  AND sdkEnum=31 AND adSpreadChannel=23 AND createFlag>=20170924 GROUP BY createFlag;">Charge_OPPO_0924_1106.xls;


select * from tafang2_log_s4600.gold_log_2018_01_01 where reason=2 limit 100;

	CREATE TABLE if not exists t_logBindPhone_Pms (
		humanId bigint(20) default 0,
		passportId bigint(20) default 0,
		serverId int(11) default 0,
		bindPhone bigint(20) default 0,
		lv int(11) default 0,
		vip int(11) default 0,
		deviceUniqueId varchar(128) DEFAULT NULL,
		LastLoginTime datetime DEFAULT NULL,
		createTime datetime DEFAULT NULL
	) ENGINE=InnoDB DEFAULT CHARSET=utf8;


mysql -hson-log.c12rnvkx4axa.ap-northeast-2.rds.amazonaws.com -P63306 -udevgame -p#gp16son$ -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';select * from tafang2_log_s4600.gold_log_2018_01_01 where reason=2;">20180101.xls;


select gameCode,sdkEnum,chargeChannel,sum(price) from final_login_db0.t_user_charge_order0 where gameCode=3 and serverId>=8000 and serverId<8099 and sdkEnum= 42 and status=3 and DATE_FORMAT(chargeTime,'%Y%m')=201801 AND sdkEnum>0 AND chargeChannel<>'-1'

SELECT * FROM final_swap_db0.t_logLogin_20170726 where humanId=1005314 and serverId=5535 LIMIT 10;


select a.STATUS,a.UID,a.ANNEXPACK,b.NUM from T_EMAIL a,T_ITEM b where a.UID=b.UID and a.MODEL=91 and a.STATUS=3 and b.CODE=29 ORDER by UID;

select STATUS,UID,ANNEXPACK from T_EMAIL where MODEL=91 and STATUS=3 ORDER by UID;

SELECT gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,passportId,MAX(dbUniqueId) FROM final_swap_db0.t_logroleinfo_20180315 GROUP BY gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,passportId HAVING COUNT(*)>1;

SELECT gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,passportId,MAX(dbUniqueId),COUNT(*) FROM final_swap_db0.t_logroleinfo_20180315 GROUP BY gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,passportId;

SELECT gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,level,vipLevel FROM final_swap_db0.t_logroleinfo_20180315 GROUP BY gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,level,vipLevel;

SELECT * FROM  final_swap_db0.t_logrolerescost_20180315 limit 10;

SELECT * FROM pub_world_test.t_user_proper_report where sumPhysical>0;

SELECT gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,timeFlag,newUser,rollUser,sumChargeUser,chargeUserPack,sumChargeCount,chargeRecordPack,chargeLTV1,retentionUser1 FROM pub_world_test.t_user_ltv_report;

SELECT gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel,timeFlag,newUser,rollUser,sumChargeUser,sumChargeCount,chargeLTV1 FROM pub_world_test.t_user_ltv_report;



SELECT SUM(b.physical),SUM(b.commonLevelPhysical),SUM(b.eliteLevelPhysical),SUM(b.minePhysical),SUM(b.energy),SUM(b.arenaEnergy),SUM(b.lootEnergy),SUM(b.horse)  FROM final_swap_db0.t_logroleinfo_20180315 a,
final_swap_db0.t_logrolerescost_20180315 b  WHERE a.gameCode=3 AND a.serverId=6 AND a.sdkEnum=0 AND a.spreadChannel=100000001 AND a.adSpreadChannel=0 AND a.level=80 AND a.vipLevel=12 AND a.passportId=b.passportId;

SELECT  dbUniqueId,humanId,chargeRmb FROM final_swap_db0.t_logCharge_20180322 where gameCode=3 and serverId=8095 and loginDay=0;

SELECT  SUM(chargeRmb) FROM final_swap_db0.t_logCharge_20180322 where gameCode=3 and serverId=8095 and loginDay=0;

SELECT  COUNT(1),SUM(chargeRmb) FROM final_swap_db0.t_logCharge_20180322 where gameCode=3 and serverId=8095 and loginDay=0 and sdkEnum=8 and spreadChannel=0;

SELECT a.gameCode,a.serverId,a.sdkEnum,a.spreadChannel,a.adSpreadChannel,a.level,a.vipLevel FROM final_swap_db0.t_logroleinfo_20180315 a,final_swap_db0.t_logrolerescost_20180315 b  WHERE a.passportId=b.passportId;

-- 补单充值
select * from t_user_charge_order0 where status=3 and platformOrderId like'%BATCH_%' and chargeChannel='-1' limit 10;

SELECT sdkEnum,chargeChannel FROM t_user_charge_order0 WHERE status=3 AND platformOrderId LIKE'%BATCH_%' GROUP BY sdkEnum,chargeChannel;
-- 杰森支付
select * from t_user_charge_order0 where status=3 and orderId=platformOrderId and sdkEnum=32 and chargeChannel='32';

SELECT sdkEnum,chargeChannel FROM t_user_charge_order0 WHERE status=3 AND orderId=platformOrderId GROUP BY sdkEnum,chargeChannel;

//////////////////////////////////////////////////////////////////////////////
-- 易接青柠
SELECT sdkEnum,chargeChannel,COUNT(1) FROM t_user_charge_order0 WHERE status=3 and gameCode=1 AND chargeChannel<>'-1' GROUP BY sdkEnum,chargeChannel;

mysql -uroot -p\!yunfeia1981 -h 10.66.150.56 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';select bindPhone from final_login_db0.t_user_info0 where LENGTH(bindPhone)=11;">Phone_0_0.xls;

mysql -uroot -p\!yunfeia1981 -h 10.66.150.56 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';select * from final_login_db0.t_logbindphone_pms;">BindPhone.xls;

delete from  tafang2_s8000_bak.T_PVPBATTLEREPORT;

DELETE FROM tafang2_s8000_bak.T_EMAIL WHERE CREATETIME<1517760000000;

delete from tafang2_s8006_bak.T_ROLE_LADDER where SERVERID<8006 or SERVERID>=8011;

SELECT gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel FROM final_swap_db0.t_logLogin_20180509 where gameCode=4 and serverId=2102 GROUP BY gameCode,serverId,sdkEnum,spreadChannel,adSpreadChannel;


SELECT COUNT(DISTINCT(humanId)) FROM final_swap_db0.t_logLogin_20180509 where gameCode=4 and serverId=2102 AND sdkEnum=0 AND spreadChannel=100000001 AND adSpreadChannel=0 AND loginDay=0;
SELECT * FROM t_user_report where gameCode=4 and serverId=2102 AND timeFlag=20180510;


SET @checkDbSql=CONCAT("UPDATE final_login_db0.t_user_charge_order0_bak SET selfHuman=1 where gameCode=3 and status=3 and serverId>=8000 and serverId<=8300 and sdkAppId not in(1295551205) and passportId=",@tempPassportId);
		prepare stmt from @checkDbSql;
		EXECUTE stmt;
SELECT  orderId,passportId,sdkAppId,productId,selfHuman,serverId FROM  final_login_db0.t_user_charge_order0 WHERE selfHuman=1 GROUP BY passportId;

CREATE TABLE t_user_charge_order0_bak SELECT orderId,passportId,sdkAppId,productId,selfHuman FROM final_login_db0.t_user_charge_order0 where gameCode=3 and status=3 and serverId>=8000 and serverId<=8300 and sdkAppId not in(1295551205);

update t_user_charge_order0 a,t_user_charge_order0_bak b set a.selfHuman=1 where b.selfHuman=1 and a.orderId=b.orderId;

select server_id,COUNT(1) from tafang2_log_s7608.role_login_log_2018_04_11 GROUP BY server_id;

SELECT table_name FROM information_schema.TABLES WHERE table_name not like '%t\_log%' AND TABLE_SCHEMA = 'final_swap_db0' limit 100;
SELECT table_name FROM information_schema.TABLES WHERE table_name  like '%t\_log%_20180702' AND TABLE_SCHEMA = 'final_swap_db0';

SELECT * FROM T_EMAIL WHERE ID%10000=1222 AND ANNEXPACK='[]';
UPDATE T_EMAIL SET TITLEPARAMPACK='[]' WHERE ID%10000=1222;

SELECT * FROM final_swap_db0.t_logNewNewGuide_20180603 WHERE GameCode=4 and serverId=2202 and step=320 and detailedStep=2;

SELECT step,detailedStep FROM final_swap_db0.t_logNewNewGuide_20180604 WHERE GameCode=4 and serverId=2202 and humanId=1001129;


SELECT clientVersion FROM T_ROLE LIMIT 10;
SELECT * FROM final_swap_db0.t_logLoginBeforer_20180603 WHERE gameCode=4 AND LIMIT 10;

SELECT clientVersion,count(1) FROM final_swap_db0.t_logLoginBeforer_20180603 WHERE gameCode=4 GROUP BY clientVersion;

SELECT * FROM final_swap_db0.t_logLogin_20180611 where adSpreadChannel=500 and vipLevel>0 LIMIT 10;

SELECT table_name FROM information_schema.TABLES WHERE table_name  like '%_20180703%' AND TABLE_SCHEMA = 'final_swap_db0';

desc tafang_log_sanguozhi2_s6600.role_login_log_2018_06_26;

mysqldump -h 10.240.2.28 -P 3306 -uroot -p'1qaz@WSX3edc' test> /data/sqlData/Login2Swap/test.sql

UPDATE final_swap_db0.t_logLogin_20180626 a,final_swap_db0.t_logCharge_20180626 b SET b.loginDay=a.loginDay WHERE a.gameCode=b.gameCode and a.serverId=b.serverId and a.passportId=b.passportId and a.humanId=b.humanId and b.gameCode=3 AND b.serverId>=6600 AND b.serverId<=6700;


SELECT dbUniqueId,sdkEnum,serverId,deviceUniqueId,passportId,humanId FROM final_swap_db0.t_logLogin_20180625 where gameCode=3 AND serverId>=6600 AND serverId<=6700 and sdkEnum<>39;

SELECT dbUniqueId,sdkEnum,serverId,deviceUniqueId,passportId,humanId,chargeRmb,chargeDiamond,chargeGiveDiamond FROM final_swap_db0.t_logCharge_20180626 where gameCode=3 AND serverId>=6600 AND serverId<=6700 ORDER BY humanId DESC LIMIT 0,100;

SELECT dbUniqueId,sdkEnum,serverId,deviceUniqueId,passportId,humanId,chargeRmb,chargeDiamond,chargeGiveDiamond FROM final_swap_db0.t_logCharge_20180702 where gameCode=3 AND serverId>=6600 AND serverId<=6700 ORDER BY humanId DESC LIMIT 0,100;


DELETE FROM final_swap_db0.t_logCharge_20180702 where gameCode=3 AND serverId>=6600 AND serverId<=6700 AND LENGTH(deviceUniqueId)>1;

select id,annex,SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4) from t_email where annex like '%2,0,%' and SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4);


select id,annex,SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4) from t_email where annex like '%2,0,%' and CAST(SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4)AS signed)>50000;


select id,uid,title,resume,annex,SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4) from t_email where annex like '%2,0,%' and CAST(SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4)AS signed)>200000;


mysql -uroot -p'zjuNTr7^qEf%o' -h 10.66.161.233 -P 3306 sanguozhi2_gm -e"select id,uid,title,resume,annex,SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4) from t_email where annex like '%2,0,%' and CAST(SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4)AS signed)>50000;" > t_email3.xls;


select userName,a.id,uid,title,resume,annex,num from 
(select * from t_sys_op_log) b,(select id,uid,title,resume,annex,SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4) num from t_email where annex like '%2,0,%' and CAST(SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4)AS signed)>200000) a where  description like CONCAT("'%推送邮件：id:",a.id,",%'");


select userName,a.id,uid,title,resume,annex,num from 
(select * from t_sys_op_log) b,(select id,uid,title,resume,annex,SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4) num from t_email where annex like '%2,0,%' and CAST(SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4)AS signed)>200000) a where  b.description like '推送邮件：id:2856';

select annex,LOCATE(';',annex,LOCATE("2,0,",annex)) from t_email where annex like '%2,0,%' limit 2;

select annex,LOCATE("2,0,",annex) from t_email where annex like '%2,0,%' limit 2;

select description,LOCATE("推送邮件：id",description) from t_sys_op_log  where description like '推送邮件：id%' limit 2;

select SUBSTR(annex,LOCATE("2,0,",annex)+4,LOCATE(';',annex,LOCATE("2,0,",annex))-LOCATE("2,0,",annex)-4) from t_sys_op_log where description like '推送邮件：id%';


update final_login_db0.t_user_charge_order0 set sdkEnum=8,chargeChannel=8 where status=3 and sdkAppId='1114438275';
select * from t_email where UID=1012256;

SELECT * FROM sanguozhi2_gm.t_sys_op_log WHERE description LIKE '%：id9,%' LIMIT 1
select id,uid,title,resume,annex,chargeCount,userName FROM sanguozhi2_gm.t_email WHERE isexport=1;

select MAXWAVE,MAXWAVEESSENCE,MAXHARDWAVE from T_ROLE_WAR where UID=1056416
update  T_ROLE_WAR set MAXWAVE=10101,MAXWAVEESSENCE=0,MAXHARDWAVE=0 where UID=1056416

select count(*) from T_WARBEAN where UID=1056416
select * from t_user_charge_refund0 where status=0 limit 10;

SELECT passportId,passportId,sdkEnum,sdkUin,1,SUM(price),0,0,0,NOW(),NOW() FROM t_user_charge_order0 WHERE status=3 AND gameCode=3 AND serverId IN(8600,8601) GROUP BY passportId;

select count(*),round from t_allstar_pvpReport0 where activityId=16746 and (pvpReportjson is not null) group by round;
INSERT INTO t_tafang_charge_refund0 SELECT passportId,passportId,1,0,SUM(price)*2,0,0,3,'pms123pms6789pms',0,0,NOW(),NOW() FROM t_user_charge_order0 WHERE status=3 AND gameCode=3 AND serverId IN(8600,8601) GROUP BY passportId;

SELECT * FROM final_swap_db0.t_logLogin_20180827 where gameCode=1 and serverId=4604;

SELECT humanId FROM final_swap_db0.t_logLogin_20180827 where gameCode=1 and serverId=4604 group by humanId ORDER BY humanId;

SELECT * FROM final_swap_db0.t_logLogin_20180427 WHERE gameCode=1 and serverId=4604 AND humanId=1000835;

SELECT * FROM final_swap_db0.t_logCharge_20180816 where adSpreadChannel=4;

mysql -uroot -p'zjuNTr7^qEf%o' -h 10.66.126.59 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';SELECT * FROM final_swap_db0.t_logCharge_20180816 where adSpreadChannel=4;"> DLCharge_20180816.xls;

SELECT COUNT(1) FROM final_swap_db0.t_logLogin_20180827 WHERE insertFlag<>20180827;

SELECT * FROM t_user_report WHERE gameCode=1 AND timeFlag=20180827 AND serverId>=4600 and serverId<=4700;

SELECT SUM(activeUser) FROM t_user_report WHERE gameCode=1 AND timeFlag=20180827 AND serverId>=4600 and serverId<=4700;

SELECT * FROM retention_info WHERE gameCode=3 AND timeFlag=20180828 AND serverId=8115;

SELECT * FROM retention_info WHERE gameCode=3 AND adSpreadChannel=0 AND  serverId>=4200 AND  serverId<=4210 AND newUserTimeFlag>=20180101 AND  newUserTimeFlag<20190101 ORDER BY serverId, adSpreadChannel,newUserTimeFlag LIMIT 100;


SELECT * FROM final_login_db7.t_sdkUin_passportId12 WHERE sdkUin="18007282906";
SELECT * FROM final_login_db3.t_user_info9 WHERE passportId=1353669;

UPDATE final_login_db7.t_sdkUin_passportId12 SET passportId=903177 WHERE sdkUin="18007282906";
UPDATE final_login_db3.t_user_info9 SET sdkUin="15810279525",passWord="19861107",bindPhone="15810279525" WHERE passportId=1353669;

update T_COUNTRY_WAR set INITTIME=0,SUBCLUBAREAPACK='[]';
update T_CLUB set CITYID=0,INITTIME=0,MAPMARKPACK='[]',SPYPACK='[]';
update T_PLAYER set TEAMPACK='[]';

SELECT humanUniqueId,clubUniqueId,teamPack FROM t_player WHERE humanUniqueId=68770009;

SELECT CWARROUNDID,SUM(MEMBERNUM),COUNT(1) FROM t_club WHERE CWARROUNDID=10;

SELECT a.CWARROUNDID,a.CWHERONUM,COUNT(b.UID) FROM t_player a,t_heroinfo b WHERE a.HUMANUNIQUEID=b.UID AND a.CWARROUNDID=10 GROUP BY a.HUMANUNIQUEID;

SELECT HUMANUNIQUEID,CWARROUNDID FROM t_player WHERE CLUBUNIQUEID=130783360009;

select * from t_cwar_club0 where  cwarRoundId=9012 and  memberNum>=20;  
select groupUniqueId,count(1) from t_cwar_club0 where cwarRoundId=9012 and  memberNum>=20 group by groupUniqueId;

CREATE DATABASE `gzf_sanguozhi2_s8888` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

SELECT serverCacheKey,serverId,showServerId,gameCode,serverIp,serverPort,createTime FROM t_game_server0 WHERE gameCode=1;


SELECT GROUPUNIQUEID,SUM(MEMBERNUM) FROM T_CLUB GROUP BY GROUPUNIQUEID;


SELECT GUARDROBOTPACK,GUARDTEAMPACK  FROM T_CITY WHERE CLUBUNIQUEID=0;

SELECT *  FROM T_CW_REWARD WHERE REWARDTYPE=1 LIMIT 10;

select * from t_user_charge_order0 where gameCode=3 AND status=3 AND orderId>=4416623 AND serverId>=5500 AND serverId<=5580 AND productId="com.shanggame.tfsgz2.gift1026";
update t_user_charge_order0 set status=1 where gameCode=3 AND status=3 AND orderId>=4416623 AND serverId>=5500 AND serverId<=5580;
update t_user_charge_order0 set status=1 where gameCode=3 AND status=3 AND and DATE_FORMAT(chargeTime,'%Y%m%d')=20190816;

select COUNT(1) from t_user_charge_order0 where gameCode=3 AND status=3 AND orderId>=4416623 AND serverId>=6000 AND serverId<=6210 limit 100;
select ID,ACTIVITYID,RECRUITID,GOLDSWAPNEWLIMITHEROPACK,REDSWAPNEWLIMITHEROPACK,SWAPNEWLIMITMSUSTBEVALUE,NEWLIMITMSUSTBEVALUE from T_RECRUIT where UID=1000976 AND ACTIVITYID=11429;

SELECT a.SERVERID,a.USERID,a.UID,a.NAME,a.SDKUIN,SUM(b.PRICE) FROM T_ROLE a,T_CHARGE b where a.UID=b.UID;

SELECT a.SERVERID,a.USERID,a.UID,a.NAME,a.SDKUIN,b.RECHARGEDIAMOND,b.PRODUCEDIAMOND,SUM(c.PRICE) FROM T_ROLE a,T_ROLE_RES b,T_CHARGE c where a.UID>0 and a.UID=b.UID and  a.UID=c.UID  LIMIT 10;


select serverId,linkServerId,serverIp,serverPort,gameDbIp,gameDbPort,gameDbUser,gameDbPassWord,gameDbName,logDbIp,logDbPort,logDbUser,logDbPassWord,logDbName,regionMaskId from t_game_server where regionMaskId=256 and (serverId>=8000 and serverId<8200) order by serverId;
UPDATE t_game_server SET 
gameDbIp='10.66.127.26',gameDbPort=3306,gameDbUser='root',gameDbPassWord='zjuNTr7^qEf%o',gameDbName='tafang_log_sanguozhi2_s8044',
logDbIp='10.66.127.26',logDbPort=3306,logDbUser='root',logDbPassWord='zjuNTr7^qEf%o',logDbName='tafang_log_sanguozhi2_s8044'  
where regionMaskId=256 and (serverId>=8046 and serverId<=8055) ;

select serverId,linkServerId,serverIp,serverPort,gameDbIp,gameDbPort,gameDbUser,gameDbPassWord,gameDbName,logDbIp,logDbPort,logDbUser,logDbPassWord,logDbName,regionMaskId from t_game_server where (regionMaskId=128 OR regionMaskId=192) and (serverId>=6000 and serverId<6300) order by serverId;

INSERT INTO tafang_sanguozhi2_s2025.T_GUIDEFUNCTION SELECT human,9999,human,'',9999 FROM  test.t_random_passport0 ON DUPLICATE KEY UPDATE DETAILEDSTEP=9999,STEP=9999;

CREATE TABLE  `t_logRecruitPet_Pms` (
`serverId` int(11) default 0,
`humanId` bigint(20) default 0,
`passportId` bigint(20) default 0,
`sunCount` int(11) default 0,
`petA` int(11) default 0,
`petA1` int(11) default 0,
`petB` int(11) default 0,
`petB1` int(11) default 0,
`petC` int(11) default 0,
`petC1` int(11) default 0,
`petD` int(11) default 0,0
`petD1` int(11) default 0
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


CREATE  TABLE `t_PMS_Temp_ParseAttack`(
`rowNo` bigint(20) NOT NULL AUTO_INCREMENT,
`tableName` VARCHAR(64) DEFAULT '',
`serverId` int(11) DEFAULT 0,
`humanId` bigint(20) DEFAULT 0,
`reason` int(11) DEFAULT 0,
`logTime` bigint(20) DEFAULT 0,
`logCount` int(11) DEFAULT 0,
PRIMARY KEY (`rowNo`)
)ENGINE=InnoDB DEFAULT CHARSET=utf8;

delete from test.t_logRecruitPet_Pms;
SELECT * FROM tafang_log_sanguozhi2_s5500.recruit_log_2019_03_23 WHERE recruit_type=3 LIMIT 10;
mysql -uroot -p'zjuNTr7^qEf%o' -h 10.66.162.2 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';select * from test.t_logRecruitPet_Pms;">RecruitPet_HF1.xls;

select count(*),round from t_allstar_pvpreport0 where activityId=4785 and (pvpReportjson is not null) group by round;
select myAllStarRolePack from t_allstar_pvpreport0 where activityId=4785 and round=39 and (pvpReportjson is  null) limit 1;

mysqldump -uroot -p\zjuNTr7^qEf%o -h 10.66.105.181 -P 3306 tafang2_log_s8002> tafang2_log_s8002.sql

4.导入数据测试
use tafang2_log_s8000_2016_01;
source tafang2_log_s8000_2016_01.sql;

DROP DATABASE tafang2_log_s8000_2016_01;

五。处理日常数据
mysqldump -h1000105213302.db.zqdaemon.com -utafang2 -P13302 -p1f0adb393e3166e9 tafang2_s6000_bak T_CLIMB> T_CLIMB.sql


1.修改表名
ALTER TABLE userreport_info RENAME t_user_report;

2.修改字段名
ALTER TABLE t_user_report CHANGE id primaryKey bigint(20) NOT NULL AUTO_INCREMENT COMMENT '唯一主键';
ALTER TABLE t_user_report CHANGE newuser `newUser` int(11) DEFAULT 0 COMMENT '新增用户数';

3.增加字段
ALTER TABLE t_user_report ADD COLUMN spreadChannel int(11) DEFAULT 0 COMMENT '推广渠道' AFTER sdkEnum;

4.修改索引
SHOW INDEX FROM t_charge_report;
ALTER TABLE t_charge_report ADD UNIQUE chargeReportIndex (`gameCode`,`serverId`,`sdkEnum`,`packageChannel`,`spreadChannel`,`adSpreadChannel`,`timeFlag`);
ALTER TABLE t_charge_report DROP INDEX chargeReportIndex ;

5.调整列顺序
SELECT * FROM information_schema.COLUMNS where table_name='t_user_report' AND TABLE_SCHEMA='pub_world_test';

-- 无权限操作
UPDATE information_schema.COLUMNS SET ORDINAL_POSITION=7 where table_name='t_user_report' AND TABLE_SCHEMA='pub_world_test' AND COLUMN_NAME='timeFlag';

6.调整顺序方法:字段不变使用AFTER实现
ALTER TABLE t_user_report CHANGE firstServerId  `rollUser` int(11) DEFAULT 0 COMMENT '混服用户数' FIRST;
ALTER TABLE t_user_report CHANGE firstServerId  `rollUser` int(11) DEFAULT 0 COMMENT '混服用户数' AFTER startup;

alter table pub_world_test.t_user_ltv_report modify column chargeRecordPack LONGTEXT;

/////////////////////////////////////////////统计相关表格///////////////////////////////////////////////////////
-- 游戏库收集日志
SELECT * FROM final_swap_db0.t_logCharge_20161228 LIMIT 10;

DELETE FROM final_swap_db0.t_MonthLogin_201807;

SELECT SUM(chargeRmb) FROM final_swap_db0.t_logCharge_20200409 WHERE gameCode=3 and serverId>=3000 and serverId<=3010;

alter table final_swap_db0.t_logLogin_20190602 add column packageChannel int DEFAULT 0 after sdkEnum;
alter table final_swap_db0.t_logOnLineUser_20190602 add column packageChannel int DEFAULT 0 after sdkEnum;

ALTER TABLE final_swap_db0.t_MonthLogin_201709 DROP primary key;

SELECT SUM(COUNT(1))  FROM final_swap_db0.t_logLogin_20191201 where gameCode=3 and serverId=8130 and loginDay=0 group by humanId;

ALTER TABLE final_swap_db0.t_MonthCharge_202005 ADD COLUMN sourceType int(11) DEFAULT 0 COMMENT '充值来源类型' AFTER chargeGiveDiamond;

SELECT * FROM final_swap_db0.t_logCharge_20200623 WHERE sourceType<>0;

SELECT table_name FROM information_schema.TABLES WHERE table_name like 't_logCharge_2020%' AND TABLE_SCHEMA = 'final_swap_db0';

/////////////////////////////////////////////数据临时捞取需求////////////////////////////////////////////////////
1.注册用户分布
DROP  TABLE  t_DAUDayPrase;
CREATE TABLE  t_DAUDayPrase (
 `id` bigint(20) NOT NULL AUTO_INCREMENT,
  gameCode int(11) default 0,
  beginServerId int(11) default 0,
  endServerId int(11) default 0,
  loginDay int(11) default 0,
  parseFlag varchar(32) DEFAULT '0',
  monthDau int(11) default 0,
  humanCount int(11) default 0,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

mysql -uroot -p'zjuNTr7^qEf%o' -h 10.66.126.59 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';SELECT * FROM  pub_world_test.t_DAUDayPrase;">LiuRui_DAU.xls;

2.注册充值分布
数据在final_swap_db0.t_MonthCharge_201906中

DROP  TABLE  t_DAUDayChargeLog;
CREATE TABLE  t_DAUDayChargeLog (
  id bigint(20) NOT NULL AUTO_INCREMENT,
  gameCode int(11) default 0,
  beginServerId int(11) default 0,
  endServerId int(11) default 0,
  monthFlag int(11) default 0,
  bornMonth int(11) default 0,
  chargeRmbCount int(11) default 0,
  sumChargeRmb bigint(20) default 0,
  chargeRmb0b int(11) default 0,
  sumChargeRmb0b bigint(20) default 0,
  chargeRmb1b int(11) default 0,
  sumChargeRmb1b bigint(20) default 0,
  chargeRmb3b int(11) default 0,
  sumChargeRmb3b bigint(20) default 0,
  chargeRmb5b int(11) default 0,
  sumChargeRmb5b bigint(20) default 0,
  chargeRmb10b int(11) default 0,
  sumChargeRmb10b bigint(20) default 0,
  chargeRmb20b int(11) default 0,
  sumChargeRmb20b bigint(20) default 0,
  chargeRmb30b int(11) default 0,
  sumChargeRmb30b bigint(20) default 0,
  chargeRmb50b int(11) default 0,
  sumChargeRmb50b bigint(20) default 0,
  chargeRmb100b int(11) default 0,
  sumChargeRmb100b bigint(20) default 0,
  chargeRmb200b int(11) default 0,
  sumChargeRmb200b bigint(20) default 0,
  chargeRmb300b int(11) default 0,
  sumChargeRmb300b bigint(20) default 0,
  chargeRmb500b int(11) default 0,
  sumChargeRmb500b bigint(20) default 0,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

mysql -uroot -p'zjuNTr7^qEf%o' -h 10.66.126.59 -P 3306 -e"set names 'utf8';set character_set_database = 'utf8';set character_set_server = 'utf8';SELECT * FROM  pub_world_test.t_DAUDayChargeLog WHERE gameCode=3 AND beginServerId>=6000 AND endServerId<=6350;">LiuRui_DAUDayCharge_2021.xls;

SELECT gameCode,serverId,sdkEnum,packageChannel,spreadChannel,adSpreadChannel,humanId,passportId,firstServerId FROM final_swap_db0.t_logLogin_20210831 WHERE gameCode=3 AND serverId>=6000 AND serverId<=6350  AND loginDay=0 AND firstServerId<>0 AND firstServerId<>serverId ORDER BY passportId;

 SELECT gameCode,serverId,sdkEnum,packageChannel,spreadChannel,adSpreadChannel,humanId,passportId,firstServerId FROM final_swap_db0.t_logLogin_20210831 WHERE gameCode=3 AND serverId>=6000 AND serverId<=6350  AND loginDay=0  AND passportId=5580423;