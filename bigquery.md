# 修改Partitioned Table的生命週期
在SQL裡
```
ALTER TABLE `projectId.dataSet.tableName`
SET OPTIONS (partition_expiration_days=365);
```

# 修改既有Table的Clustering
在GCP Console的終端機模式下
```
bq update --clustering_fields=tool,qualifier,user_id my_dataset.my_table
```
> 舊的資料不會套用到新的clustering，只有更改之後的資料才會生效

# 取得Table目前有儲存資料的Partition
SQL:
```
SELECT partition_id, total_rows FROM `projectId.dataSet.INFORMATION_SCHEMA.PARTITIONS`
WHERE table_name = 'tableName'
ORDER BY partition_id DESC
```