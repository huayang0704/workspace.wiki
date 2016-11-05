***

* 执行hql语句
  * hive -e "select * from test where dt=20160622 limit 10"
* 执行hql文件
  * hive --hivevar dt=20160622 -f "test.hql"
  * hive --hivevar dt=20160622 --hivevar city=cq -f "test.hql"

* 查看表字段信息
  * desc table;
* 查看表的字段信息及元数据存储路径
  * desc formatted table;
* 查看普通表的大小(byte)
  * hadoop fs -ls  /user/hive/warehouse/table_name|awk -F ' ' '{print $5}'|awk '{a+=$1}END{print a}'
* 查看分区表的大小(byte)
  * hadoop fs -ls  /user/hive/warehouse/table_name/yyyymm=201601|awk -F ' ' '{print $5}'|awk '{a+=$1}END
  *  hadoop fs -du /user/hive/warehouse/table_name|awk '{ SUM += $1 } END { print SUM/(1024*1024*1024)}'(单位G)


* 行转列


* 设置任务名字
```
set mapred.job.queue.name=mbu-mobile-userprofile-off;
set mapred.job.name=browser_play_video_${day}_xuehaixia;
（set mapred.job.priority=VERY_HIGH;）
```

***