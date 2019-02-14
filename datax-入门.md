## 安装，build和使用DataX:

https://github.com/alibaba/DataX/blob/master/userGuid.md

python /opt/datax/bin/datax.py xx.json

解压之后:

+ /bin:用于执行的python脚本
+ /lib:是core common两个库jar包的位置
+ /plugin：是各种插件的位置
+ /job:自带的存放各类job配置的地方

```shell 
hduser@master:/opt/datax/job$ python /opt/datax/bin/datax.py job.json
```

### 生成Job的Json文件
```shell
python datax.py -r {YOUR_READER} -w {YOUR_WRITER}
EG: python /opt/datax/bin/datax.py -r streamreader -w streamwriter
```

这个例子用来生成最简单的往console上打印的例子

https://github.com/alibaba/DataX
READER和WRITER就是代码仓库当中的那些reader和writer

python /opt/datax/bin/datax.py stream2stream.json
会打印出50次   hello，你好，世界-DataX

## 一个从mysql抽往hdfs的例子

https://github.com/alibaba/DataX/blob/master/mysqlreader/doc/mysqlreader.md
这个例子将Mysql当中的元素取出，并且在stream上输出出来

https://github.com/alibaba/DataX/blob/master/hdfswriter/doc/hdfswriter.md
这个例子是将数据写入到hdfs当中

hive conf当中有hive-site.conf这个配置文件当中会指定hive在hdfs上保存文件的位置。
/user/hive/warehouse/

https://cwiki.apache.org/confluence/display/Hive/LanguageManual

```sql
create table text_table(
col1  SMALLINT,
col2  VARCHAR(255),
col3  VARCHAR(255)
)
row format delimited
fields terminated by "\t"
STORED AS TEXTFILE;
```

最后的job配置如下
```json
{
    "job": {
        "setting": {
            "speed": {
                 "channel": 3
            },
            "errorLimit": {
                "record": 0,
                "percentage": 0.02
            }
        },
        "content": [
            {
                "reader": {
                    "name": "mysqlreader",
                    "parameter": {
                        "username": "root",
                        "password": "123",
                        "column": [
                            "film_id",
                            "title",
							"description"
                        ],
                        "splitPk": "film_id",
                        "connection": [
                            {
                                "table": [
                                    "film"
                                ],
                                "jdbcUrl": [
     "jdbc:mysql://127.0.0.1:3306/sakila"
                                ]
                            }
                        ]
                    }
                },
               "writer": {
                    "name": "hdfswriter",
                    "parameter": {
                        "defaultFS": "hdfs://192.168.13.128:9000",
                        "fileType": "text",
                        "path": "/user/hive/warehouse/db_hive_edu.db/text_table",
                        "fileName": "hdfsText.txt",
                        "column": [
                            {
                                "name": "col1",
                                "type": "SMALLINT"
                            },
                            {
                                "name": "col2",
                                "type": "STRING"
                            },
                            {
                                "name": "col3",
                                "type": "STRING"
                            }
                        ],
                        "writeMode": "append",
                        "fieldDelimiter": "\t",
                        "compress":"GZIP"
                    }
                }
            }
        ]
    }
}
```

一个简单的抽取job设置完成，当中hive表的建立现在DATAX是完成不了的

## dataX相关概念

+ Job: Job是DataX用以描述从一个源头到一个目的端的同步作业，是DataX数据同步的最小业务单元。比如：从一张mysql的表同步到odps的一个表的特定分区。
+ Task: Task是为最大化而把Job拆分得到的最小执行单元。比如：读一张有1024个分表的mysql分库分表的Job，拆分成1024个读Task，用若干个并发执行。
+ TaskGroup: 描述的是一组Task集合。在同一个TaskGroupContainer执行下的Task集合称之为TaskGroup
+ JobContainer: Job执行器，负责Job全局拆分、调度、前置语句和后置语句等工作的工作单元。类似Yarn中的JobTracker
+ TaskGroupContainer: TaskGroup执行器，负责执行一组Task的工作单元，类似Yarn中的TaskTracker。

运行模式：
+ Standalone: 单进程运行，没有外部依赖。（默认的模式）
+ Local: 单进程运行，统计信息、错误信息汇报到集中存储。
+ Distrubuted: 分布式多进程运行，依赖DataX Service服务。

主要有三类产生脏数据的原因：

+ Reader读到不支持的类型、不合法的值。
+ 不支持的类型转换，比如：Bytes转换为Date。
+ 写入目标端失败，比如：写mysql整型长度超长。

看两张图：图1：
![](https://github.com/zhougit86/dataX_output/blob/master/plugin_dev_guide_1.png)
； 图2：
![](https://github.com/zhougit86/dataX_output/blob/master/plugin_dev_guide_2.png)

重编plugin，在项目总目录下运行下列的命令（可以根据需要注释掉不需要的module）
```shell
mvn clean package -DskipTests assembly:assembly
```
