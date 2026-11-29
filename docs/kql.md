# KQL queries (Application Insights appi-nutesh)

## 1. Inferences per hour
requests | where name has 'predict' | summarize inferences=count() by bin(timestamp, 1h) | order by timestamp asc

## 2. Five slowest files
traces | where message startswith 'DONE' | project operation_Id, file=extract('DONE ([^ ]+)', 1, message) | join kind=inner (requests | where name == 'worker' | project operation_Id, duration) on operation_Id | top 5 by duration desc | project file, duration_ms=duration

## 3. Distribution of result codes
requests | summarize count() by resultCode | order by count_ desc

## Bonus: average model latency per hour (custom metric)
customMetrics | where name == 'model_latency_ms' | summarize avg_ms = sum(valueSum) / sum(valueCount) by bin(timestamp, 1h)
