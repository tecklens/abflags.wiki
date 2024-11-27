## Benchmark with abflags

```curl
curl --location 'http://localhost:3232/ab/v1/feature/frontend?appName=test&environment=&userId=121&sessionId=&currentTime=Wed+Oct+30+2024+10%3A35%3A05+GMT%2B0700+%28Indochina+Time%29' \
--header 'api_key: 995a84362fc6da5228dc12f0e1d06xxx'
```

## Results

> We measure the performance of the system using JMeter

Machine: 4GB - 2vCPU

```
Requests      [total, rate]            16000, 800req/s - 10 seconds continuously
Duration      [total]                  10s
Latencies     [mean, 90, 95, 99, max]  6ms, 134ms, 238ms, 6919ms, 9385ms
Bytes In      [kb/s]                   492.75
Bytes Out     [kb/s]                   1902.67
Success       [ratio]                  100.00%
Status Codes  [code:count]             200:16000
Error Set:
```