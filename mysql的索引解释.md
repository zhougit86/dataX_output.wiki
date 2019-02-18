## 索引调试工具explain

本文主要参考了两篇文章：

https://www.cnblogs.com/yycc/p/7338894.html

https://blog.csdn.net/jeffrey11223/article/details/79100761



由于在加索引的过程中遇到问题，想搞明白mysql的索引中的一些原理。

工欲善其事必先利其器，首先来看一下查询调试工具 Explain输出的各个字段所代表的意思：

![](https://github.com/zhougit86/dataX_output/blob/master/explain%E8%A7%A3%E9%87%8A.jpg)

其中需要着重关注的是：type, key, extra 三个字段

## 使用不同的字段组合产生的效果

```sql
	CREATE TABLE `execution_record` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `job_id` bigint(20) NOT NULL COMMENT '触发当前exec的job_id',
  `create_time` datetime NOT NULL,
  `update_time` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `create_time_jobid` (`job_id`,`create_time`) USING BTREE COMMENT '通过create_time,job_id快速定位到execution inst'
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

### 使用按照多列顺序的查询

```mysql
EXPLAIN SELECT
	create_time 
FROM
	execution_record 
WHERE
	 job_id = 31
	AND DATE_FORMAT( create_time, '%Y-%m-%d %T' ) < DATE_FORMAT( "2019-02-25 00:00:00.0", '%Y-%m-%d %T' ) 
```

在这个场景下，由于where中条件的顺序完全按照创建索引的顺序，所以key这一列为create_time_jobid

且type一列为ref，并且观察到Extra字段中有using index。说明是索引覆盖，在树中可以获得所有的信息。

应该是最好的一种情况。

```mysql
EXPLAIN SELECT
	create_time , update_time
FROM
	execution_record 
WHERE
	 job_id = 31
	AND DATE_FORMAT( create_time, '%Y-%m-%d %T' ) < DATE_FORMAT( "2019-02-25 00:00:00.0", '%Y-%m-%d %T' ) 
```

当在select的字段当中添加了不在索引中的update_time的时候，其他列相同的情况下，在extra当中变为了

using where，没有using index。 没有索引覆盖，但type仍然是ref，差于第一种，但也是比较好的情况。

### 多列索引顺序乱序

```mysql
EXPLAIN SELECT
	create_time
FROM
	execution_record 
WHERE
	DATE_FORMAT( create_time, '%Y-%m-%d %T' ) < DATE_FORMAT( "2019-02-25 00:00:00.0", '%Y-%m-%d %T' ) 
```

在这种情况下，由于create_time在创建索引的时候是在job_id之后，所以会发生索引扫描

因此在其他结果没发生变化的同时，type一列会变为index。

此外值得一提的是在select语句当中where条件的顺序不会影响索引的使用，Mysql会自动识别？

```mysql
EXPLAIN SELECT
	create_time
FROM
	execution_record 
WHERE
	DATE_FORMAT( update_time, '%Y-%m-%d %T' ) < DATE_FORMAT( "2019-02-25 00:00:00.0", '%Y-%m-%d %T' ) 
```

使用没有加索引的字段进行检索，type为all，应该是最糟糕的情况