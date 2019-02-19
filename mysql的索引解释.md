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

### 无法查询到索引的场景

```mysql
EXPLAIN SELECT
	create_time
FROM
	execution_record 
WHERE
	DATE_FORMAT( update_time, '%Y-%m-%d %T' ) < DATE_FORMAT( "2019-02-25 00:00:00.0", '%Y-%m-%d %T' ) 
```

使用没有加索引的字段进行检索，type为all，应该是最糟糕的情况

## ken_len的字段

就是实际使用到的索引的列的长度，参考文章

https://www.cnblogs.com/shamo89/p/8335386.html

一般索引建议为not null，否则这个key_len会加1。

并且如果是varchar的话也会+2

```mysql
EXPLAIN SELECT
	job_id 
FROM
	execution_record 
WHERE
	 job_id = 31
```

这时使用的type为ref,key_len是8（long是8个字节）

```mysql
EXPLAIN SELECT
	job_id 
FROM
	execution_record 
WHERE
	job_id = 31
	AND create_time < "2019-02-25 00:00:00.0"
```

此时则type变为Range，key_len是16  

```mysql
EXPLAIN SELECT
	id,
	job_id,
	create_time 
FROM
	execution_record 
WHERE
	job_id = 1 
	AND create_time > ( SELECT create_time FROM execution_record WHERE create_time < '2019-02-13 00:00:00.0' AND job_id = 2 ORDER BY create_time DESC LIMIT 1 ) 
	AND create_time < '2019-02-13 00:00:00.0'
```

此时主查询（外部的那个查询）由于在create_time上有两个条件，所以key_len为8，而如果去掉后一个create_time的条件，key_len会重新变为16

很自然的，会想看一下使用between的时候能否使两个索引都生效

```mysql
EXPLAIN SELECT
	id,
	job_id,
	create_time 
FROM
	execution_record 
WHERE
	job_id = 1 
	AND create_time BETWEEN ( SELECT create_time FROM execution_record WHERE create_time < '2019-02-13 00:00:00.0' AND job_id = 2 ORDER BY create_time DESC LIMIT 1 ) 
	AND  '2019-02-13 00:00:00.0'
```

当语句改为Between的时候，显然两列的索引都用到了，但是使用between有一个问题是

但是当没有子查询的时候，使用两个and也是可以的，这点要研究一下

## max是不是会用到索引

查找表中的最大值有两种方法

+ order by XX desc limit 1
+ max(XX)

比较后发现当查询列上有索引的时候，Extra一栏会显示 Select tables optimized away

感觉上应该说是优于order by的方法

## 索引的顺序问题

```mysql
EXPLAIN SELECT
	* 
FROM
	job_record 
WHERE
	plan_start_time < '2019-02-13 00:00:00' 
	AND job_id = 1 
ORDER BY
	plan_start_time DESC 
	LIMIT 1
```

针对以上SQL语句，建立一个有两列的索引，当plan_start_time在前的时候，只能用到一个索引

但是当job_id在前的时候可以用到两个列

根据这个是否可以推断出在查询的时候先用到了等号再用了<号