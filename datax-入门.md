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