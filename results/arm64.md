# ARM64

For the public-facing benchmark summary and charts, see the [imagor benchmark docs](https://docs.imagor.net/benchmarks).

Updated 2026-12-11 from detached Singapore AWS rerun.

- AWS server: EC2 `c7g.large` in `ap-southeast-1`
- compared runtimes:
  - imagor: `shumc/imagor:1.10.8` (`sha256:db4341be3016045f007ed49dc5945fdec1903c745dfbbe38edbb84dda0702f3d`)
  - imgproxy: `darthsim/imgproxy:latest` (`sha256:04d72e2fbac0b2a20a203b94de28aeb46bba707c5a8dfa0af3e83d8186736cc6`), version `v4.0.27`
  - thumbor: local `benchmark-thumbor:latest`, resolved from `thumbor/Dockerfile` to `thumbor 7.8.0`
- host timestamp: `20261211-083102`
- benchmark shape: `c7g.large`, `2 VUs`, `5m`, `10s` warmup, `512x512`

## JPEG

### imgproxy

```
    checks_total.......: 20227   67.418072/s
    checks_succeeded...: 100.00% 20227 out of 20227
    checks_failed......: 0.00%   0 out of 20227

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=29.4ms  min=15.52ms med=28.72ms max=74.85ms p(90)=36.31ms p(95)=39.34ms
      { expected_response:true }...: avg=29.4ms  min=15.52ms med=28.72ms max=74.85ms p(90)=36.31ms p(95)=39.34ms
    http_req_failed................: 0.00%  0 out of 20227
    http_reqs......................: 20227  67.418072/s

    EXECUTION
    iteration_duration.............: avg=29.63ms min=15.69ms med=28.95ms max=75.04ms p(90)=36.54ms p(95)=39.59ms
    iterations.....................: 20227  67.418072/s
    vus............................: 2      min=2          max=2
    vus_max........................: 2      min=2          max=2

    NETWORK
    data_received..................: 870 MB 2.9 MB/s
    data_sent......................: 2.5 MB 8.4 kB/s
```

### thumbor

```
    checks_total.......: 17852   59.501685/s
    checks_succeeded...: 100.00% 17852 out of 17852
    checks_failed......: 0.00%   0 out of 17852

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=33.4ms  min=17ms    med=33.08ms max=68.38ms p(90)=40.58ms p(95)=43.49ms
      { expected_response:true }...: avg=33.4ms  min=17ms    med=33.08ms max=68.38ms p(90)=40.58ms p(95)=43.49ms
    http_req_failed................: 0.00%  0 out of 17852
    http_reqs......................: 17852  59.501685/s

    EXECUTION
    iteration_duration.............: avg=33.59ms min=17.16ms med=33.28ms max=68.48ms p(90)=40.78ms p(95)=43.67ms
    iterations.....................: 17852  59.501685/s
    vus............................: 2      min=2          max=2
    vus_max........................: 2      min=2          max=2

    NETWORK
    data_received..................: 763 MB 2.5 MB/s
    data_sent......................: 2.5 MB 8.2 kB/s
```

### imagor

```
    checks_total.......: 24448   81.486587/s
    checks_succeeded...: 100.00% 24448 out of 24448
    checks_failed......: 0.00%   0 out of 24448

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=24.33ms min=13.32ms med=23.81ms max=61.91ms p(90)=29.42ms p(95)=31.78ms
      { expected_response:true }...: avg=24.33ms min=13.32ms med=23.81ms max=61.91ms p(90)=29.42ms p(95)=31.78ms
    http_req_failed................: 0.00%  0 out of 24448
    http_reqs......................: 24448  81.486587/s

    EXECUTION
    iteration_duration.............: avg=24.52ms min=13.51ms med=24ms    max=62.1ms  p(90)=29.61ms p(95)=31.96ms
    iterations.....................: 24448  81.486587/s
    vus............................: 2      min=2          max=2
    vus_max........................: 2      min=2          max=2

    NETWORK
    data_received..................: 1.1 GB 3.7 MB/s
    data_sent......................: 3.3 MB 11 kB/s
```

## PNG

### imgproxy

```
    checks_total.......: 6396    21.317908/s
    checks_succeeded...: 100.00% 6396 out of 6396
    checks_failed......: 0.00%   0 out of 6396

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=93.58ms min=33.94ms med=92.4ms  max=171.13ms p(90)=114.14ms p(95)=122.31ms
      { expected_response:true }...: avg=93.58ms min=33.94ms med=92.4ms  max=171.13ms p(90)=114.14ms p(95)=122.31ms
    http_req_failed................: 0.00%  0 out of 6396
    http_reqs......................: 6396   21.317908/s

    EXECUTION
    iteration_duration.............: avg=93.79ms min=34.49ms med=92.63ms max=171.88ms p(90)=114.35ms p(95)=122.47ms
    iterations.....................: 6396   21.317908/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 2.1 GB 7.0 MB/s
    data_sent......................: 793 kB 2.6 kB/s
```

### thumbor

```
    checks_total.......: 3679    12.253388/s
    checks_succeeded...: 100.00% 3679 out of 3679
    checks_failed......: 0.00%   0 out of 3679

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=162.98ms min=78.18ms med=162.76ms max=304.74ms p(90)=197.21ms p(95)=212.12ms
      { expected_response:true }...: avg=162.98ms min=78.18ms med=162.76ms max=304.74ms p(90)=197.21ms p(95)=212.12ms
    http_req_failed................: 0.00%  0 out of 3679
    http_reqs......................: 3679   12.253388/s

    EXECUTION
    iteration_duration.............: avg=163.16ms min=78.29ms med=162.9ms  max=304.89ms p(90)=197.41ms p(95)=212.76ms
    iterations.....................: 3679   12.253388/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 1.2 GB 4.0 MB/s
    data_sent......................: 508 kB 1.7 kB/s
```

### imagor

```
    checks_total.......: 7188    23.957626/s
    checks_succeeded...: 100.00% 7188 out of 7188
    checks_failed......: 0.00%   0 out of 7188

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=83.27ms min=31.54ms med=82.69ms max=160.14ms p(90)=101.07ms p(95)=107.68ms
      { expected_response:true }...: avg=83.27ms min=31.54ms med=82.69ms max=160.14ms p(90)=101.07ms p(95)=107.68ms
    http_req_failed................: 0.00%  0 out of 7188
    http_reqs......................: 7188   23.957626/s

    EXECUTION
    iteration_duration.............: avg=83.46ms min=31.73ms med=82.88ms max=160.52ms p(90)=101.24ms p(95)=107.85ms
    iterations.....................: 7188   23.957626/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 3.1 GB 10 MB/s
    data_sent......................: 985 kB 3.3 kB/s
```

## WebP

### imgproxy

```
    checks_total.......: 7683    25.604552/s
    checks_succeeded...: 100.00% 7683 out of 7683
    checks_failed......: 0.00%   0 out of 7683

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=77.85ms min=34.36ms med=76.12ms max=155.29ms p(90)=101.48ms p(95)=110.47ms
      { expected_response:true }...: avg=77.85ms min=34.36ms med=76.12ms max=155.29ms p(90)=101.48ms p(95)=110.47ms
    http_req_failed................: 0.00%  0 out of 7683
    http_reqs......................: 7683   25.604552/s

    EXECUTION
    iteration_duration.............: avg=78.08ms min=34.53ms med=76.33ms max=155.5ms  p(90)=101.74ms p(95)=110.64ms
    iterations.....................: 7683   25.604552/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 240 MB 800 kB/s
    data_sent......................: 968 kB 3.2 kB/s
```

### thumbor

```
    checks_total.......: 6008    20.022065/s
    checks_succeeded...: 100.00% 6008 out of 6008
    checks_failed......: 0.00%   0 out of 6008

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=99.7ms  min=55.36ms med=97.9ms  max=242.12ms p(90)=121.15ms p(95)=131.6ms
      { expected_response:true }...: avg=99.7ms  min=55.36ms med=97.9ms  max=242.12ms p(90)=121.15ms p(95)=131.6ms
    http_req_failed................: 0.00%  0 out of 6008
    http_reqs......................: 6008   20.022065/s

    EXECUTION
    iteration_duration.............: avg=99.87ms min=55.5ms  med=98.06ms max=242.27ms p(90)=121.32ms p(95)=131.78ms
    iterations.....................: 6008   20.022065/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 195 MB 650 kB/s
    data_sent......................: 841 kB 2.8 kB/s
```

### imagor

```
    checks_total.......: 9198    30.654127/s
    checks_succeeded...: 100.00% 9198 out of 9198
    checks_failed......: 0.00%   0 out of 9198

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=65.03ms min=29.4ms  med=64.11ms max=134.84ms p(90)=83.82ms p(95)=89.83ms
      { expected_response:true }...: avg=65.03ms min=29.4ms  med=64.11ms max=134.84ms p(90)=83.82ms p(95)=89.83ms
    http_req_failed................: 0.00%  0 out of 9198
    http_reqs......................: 9198   30.654127/s

    EXECUTION
    iteration_duration.............: avg=65.21ms min=29.56ms med=64.29ms max=135.02ms p(90)=84ms    p(95)=90.02ms
    iterations.....................: 9198   30.654127/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 288 MB 960 kB/s
    data_sent......................: 1.3 MB 4.3 kB/s
```

## AVIF

### imgproxy

```
    checks_total.......: 6108    20.358059/s
    checks_succeeded...: 100.00% 6108 out of 6108
    checks_failed......: 0.00%   0 out of 6108

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=97.99ms min=48.52ms med=95.89ms max=191.98ms p(90)=129.67ms p(95)=139.85ms
      { expected_response:true }...: avg=97.99ms min=48.52ms med=95.89ms max=191.98ms p(90)=129.67ms p(95)=139.85ms
    http_req_failed................: 0.00%  0 out of 6108
    http_reqs......................: 6108   20.358059/s

    EXECUTION
    iteration_duration.............: avg=98.21ms min=48.84ms med=96.1ms  max=192.49ms p(90)=129.87ms p(95)=140ms
    iterations.....................: 6108   20.358059/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 194 MB 648 kB/s
    data_sent......................: 770 kB 2.6 kB/s
```

### thumbor

```
    checks_total.......: 4399    14.659623/s
    checks_succeeded...: 100.00% 4399 out of 4399
    checks_failed......: 0.00%   0 out of 4399

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=136.23ms min=55.8ms  med=132.82ms max=283.58ms p(90)=175.66ms p(95)=197.83ms
      { expected_response:true }...: avg=136.23ms min=55.8ms  med=132.82ms max=283.58ms p(90)=175.66ms p(95)=197.83ms
    http_req_failed................: 0.00%  0 out of 4399
    http_reqs......................: 4399   14.659623/s

    EXECUTION
    iteration_duration.............: avg=136.4ms  min=55.94ms med=132.98ms max=283.73ms p(90)=175.83ms p(95)=197.98ms
    iterations.....................: 4399   14.659623/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 139 MB 463 kB/s
    data_sent......................: 616 kB 2.1 kB/s
```

### imagor

```
    checks_total.......: 5904    19.677152/s
    checks_succeeded...: 100.00% 5904 out of 5904
    checks_failed......: 0.00%   0 out of 5904

    ✓ is status 200

    HTTP
    http_req_duration..............: avg=101.42ms min=52.51ms med=99.27ms max=190.9ms  p(90)=131.93ms p(95)=143.41ms
      { expected_response:true }...: avg=101.42ms min=52.51ms med=99.27ms max=190.9ms  p(90)=131.93ms p(95)=143.41ms
    http_req_failed................: 0.00%  0 out of 5904
    http_reqs......................: 5904   19.677152/s

    EXECUTION
    iteration_duration.............: avg=101.61ms min=52.67ms med=99.5ms  max=191.05ms p(90)=132.16ms p(95)=143.59ms
    iterations.....................: 5904   19.677152/s
    vus............................: 2      min=2         max=2
    vus_max........................: 2      min=2         max=2

    NETWORK
    data_received..................: 188 MB 625 kB/s
    data_sent......................: 821 kB 2.7 kB/s
```
