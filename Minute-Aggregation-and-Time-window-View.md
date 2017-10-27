```
SELECT date_trunc('day', datetime) AS "Day" , count(*) AS "No. of users"
FROM readings
GROUP BY 1
ORDER BY 1;


CREATE VIEW readings_2017_05_minute_min_avg_max AS
SELECT date_trunc('minute', datetime) AS datetime_minute,
  MAX(value) as max_minute_reading,
  AVG(value) as avg_minute_reading,
  MIN(value) as min_minute_reading,
  device as device,
  sensor
FROM readings
WHERE quality_check_id = 0
  AND datetime >= '2017-05-01 00:00:00'
  AND datetime <= '2017-05-31 23:59:59'
GROUP BY datetime_minute,device,sensor
ORDER BY datetime_minute ASC;
```