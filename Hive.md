***

* 执行hql语句
  * hive -e "select * from test where dt=20160622 limit 10"
* 执行hql文件
  * hive --hivevar dt=20160622 -f "test.hql"

* 行转列
```

```

* 设置任务名字
```
set mapred.job.queue.name=mbu-mobile-userprofile-off;
set mapred.job.name=browser_play_video_${day}_xuehaixia;
（set mapred.job.priority=VERY_HIGH;）
```

***