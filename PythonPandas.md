***

* [十分钟入门](http://www.cnblogs.com/chaosimple/p/4153083.html)

***

#### 基础方法

* cut和quct的区别
```
1. cut是等距分割、qcut是等频分割
2. qcut
   a. 不是绝对意义上的等频，相同数是不分分割的，也就是说10个0和1个1，划分成2段，是10:1
   b. duplicates默认为raise意思是数据严格按照指定段数分割，不满足则跑出异常，duplicates='drop'则不受限制(意思是3个1，2个2，分成三段drop不报错，默认则报错)

报错信息：
No positive samples in y_true, true positive value should be meaningless
解决方法：设置参数pos_label，如pos_label=1表示1为正样本，其他为负样本

```



***