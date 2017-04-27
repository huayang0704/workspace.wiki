***

* [hive2kafka udf](Hive2Kafka)
* [Hive随机抽样](http://www.tuicool.com/articles/MZFVFb)
* [hive insert方式](Hive2Inster)

* 执行hql语句   
```    
hive -e "select * from test where dt=20160622 limit 10"     
```    
* 执行hql文件     
```        
hive --hivevar dt=20160622 -f "test.hql"
hive --hivevar dt=20160622 --hivevar city=cq -f "test.hl"       
```      

* 查看元数据      
```     
* 查看表字段信息
  * desc table;
* 查看表的字段信息及元数据存储路径
  * desc formatted table;
* 查看普通表的大小(byte)
  * hadoop fs -ls  /user/hive/warehouse/table_name|awk -F ' ' '{print $5}'|awk '{a+=$1}END{print a}'
* 查看分区表的大小(byte)
  * hadoop fs -ls  /user/hive/warehouse/table_name/yyyymm=201601|awk -F ' ' '{print $5}'|awk '{a+=$1}END
  *  hadoop fs -du /user/hive/warehouse/table_name|awk '{ SUM += $1 } END { print SUM/(1024*1024*1024)}'(单位G)
```      

* 查看建表语句
```   
  show create table table name
```    

* 去掉重复数据row_number       
```    
select * from (
  select *,row_number() over (partition by COL1 order by COL2 asc) num from table
 ) t where t.num=1;
表示根据COL1分组,在分组内按照COL2排序,num=1取第一条数据
```     

* 设置任务名字     
```
set mapred.job.queue.name=mbu-mobile-userprofile-off;
set mapred.job.name=browser_play_video_${day}_xuehaixia;
（set mapred.job.priority=VERY_HIGH;）
```    

* 删除分区     
```
ALTER TABLE shphonefeature DROP IF EXISTS PARTITION(year = 2015, month = 10, day = 1);
```


***