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






