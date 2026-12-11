# Benchmark Results

For the public-facing benchmark summary and charts, see the [imagor benchmark docs](https://docs.imagor.net/benchmarks).

Latest canonical release-tag rerun: 2026-12-11 detached AWS benchmark in Singapore.

- region: `ap-southeast-1`
- methodology: `2 VUs`, `5m`, `10s` warmup, `512x512`
- compared runtimes:
	- imagor: `shumc/imagor:1.10.8` (`sha256:db4341be3016045f007ed49dc5945fdec1903c745dfbbe38edbb84dda0702f3d`)
	- imgproxy: `darthsim/imgproxy:latest` (`sha256:04d72e2fbac0b2a20a203b94de28aeb46bba707c5a8dfa0af3e83d8186736cc6`), version `v4.0.27`
	- thumbor: local `benchmark-thumbor:latest` built from `thumbor/Dockerfile` (`python:3.13-slim`); pip resolved `thumbor 7.8.0`, `pillow-avif-plugin 1.6.0`, `pycurl 7.49.0`
- arm64 summary: `results/arm64.md`
- x86_64 summary: `results/x86_64.md`

AWS servers:

- arm64: AWS EC2 `c7g.large` in `ap-southeast-1`, host timestamp `20261211-083102`
- x86_64: AWS EC2 `c7i.large` in `ap-southeast-1`, host timestamp `20261211-082917`

The files in this directory are the committed benchmark summaries.
