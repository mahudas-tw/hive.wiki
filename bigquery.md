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