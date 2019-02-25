## 工程拆解

将 datax-core datax-common datax-transfer三个jar包编译出来，在其他项目中调用core的main函数即可

确保conf和plugin目录在对应的resource目录


## dataX JAVA启动时的参数解析

```
java -server -Xms1g -Xmx1g 
-XX:+HeapDumpOnOutOfMemoryError 
-XX:HeapDumpPath=~/log
-Dloglevel=info -Dfile.encoding=UTF-8 
-Dlogback.statusListenerClass=ch.qos.logback.core.status.NopStatusListener 
-Djava.security.egd=file:///dev/urandom -Ddatax.home=/opt/datax 
-Dlogback.configurationFile=/opt/datax/conf/logback.xml -classpath /opt/datax/lib/*:.  
-Dlog.file.name=ob_mysql2stream_json 
com.alibaba.datax.core.Engine -mode standalone -jobid -1 -job /opt/datax/job/mysql2stream.json
```

| 参数名 | 说明 | 
| --------- | ---------------------------------------------------------------: |
| -server | JVM的启动方式,java version可以查看，这里时强制指定 | 
| -Xms1g -Xmx1g | JAVA占用的内存以及最大内存 |
| XX:HeapDump | 发生溢出时候的处理方式 |
| 后面D开头的见Config中注释 | |


## 线程方式调用dataX 可能会出现的一些问题

在main函数启动的过程当中

DataX/core/src/main/java/com/alibaba/datax/core/util/container/LoadUtil.java

```java
    public static void bind(Configuration pluginConfigs) {
        pluginRegisterCenter = pluginConfigs;
        System.err.println(pluginRegisterCenter);
    }
```

当使用同一个进程当中的多个线程同时启动job的时候会发生覆盖

且多个任务启动的时候，可能会在JVM中互相干扰，造成不必要的麻烦


## dataX 测试连接的函数

分析DataX的运行日志可以发现以下日志

```json
2019-02-13 03:05:25.678 [job-0] INFO  OriginalConfPretreatmentUtil - Available jdbcUrl:jdbc:mysql://127.0.0.1:3306/sakila?yearIsDateType=false&zeroDateTimeBehavior=convertToNull&tinyInt1isBit=false&rewriteBatchedStatements=true.
2019-02-13 03:05:25.717 [job-0] INFO  OriginalConfPretreatmentUtil - table:[film] has columns:[film_id,title,description,release_year,language_id,original_language_id,rental_duration,rental_rate,length,replacement_cost,rating,special_features,last_update].
```

可以发现reader在初始化的时候是会尝试连接数据库的

调用链是在mysqlReader的init阶段会去

```java
    this.commonRdbmsReaderJob = new CommonRdbmsReader.Job(DATABASE_TYPE);
    this.commonRdbmsReaderJob.init(this.originalConfig);
```

这个init函数就是会尝试去连接数据库的，应该将这个函数引入到我们的项目中来

to be continued...
