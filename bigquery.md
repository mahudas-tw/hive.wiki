# 修改Partitioned Table的生命週期
在SQL裡
```
ALTER TABLE `projectId.dataSet.tableName`
SET OPTIONS (partition_expiration_days=365);
```