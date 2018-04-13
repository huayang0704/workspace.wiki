
```
换行打印:
cat file.txt | awk -v OFS='\n' '{$1=$2;print}'

输出指定行： 
cat random_1_from_1000_dwm_xin_passenger_train_sample_test_20180318_100w | awk '$36==1{print $0}'

```