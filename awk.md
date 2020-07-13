
```
换行打印:
cat file.txt | awk -v OFS='\n' '{$1=$2;print}'

输出指定行： 
cat random_1_from_1000_dwm_xin_passenger_train_sample_test_20180318_100w | awk '$36==1{print $0}'

输出平均值
cat t.txt | grep "xxx" | awk -F ',' '{print $14}' | awk -F ' ' '{if($3 < 800) {sum+=$3}} END {print sum/NR}'

求最大值
cat data|awk 'BEGIN {max = 0} {if ($1>max) max=$1 fi} END {print "Max=", max}'

```