# Image processing servers benchmark

This repository contains the setup and scripts used to benchmark image processing servers. The servers tested are:

* imagor
* imgproxy
* thumbor

> [!NOTE]
> For charts and analysis, see the [imagor benchmark docs](https://docs.imagor.net/benchmarks). The latest committed summaries cover the 2026-12-11 AWS EC2 rerun (`imagor 1.10.8`, `imgproxy 4.0.27`, `thumbor 7.8.0`) in the [results](results) directory.

## Latest results (2026-12-11)

Detached AWS EC2 runs in `ap-southeast-1`, `512x512` resize, `2 VUs`, `5m`, `10s` warmup (`0.00%` error rate across all 24 runs). Full k6 output summaries live in [results/x86_64.md](results/x86_64.md) and [results/arm64.md](results/arm64.md).

### AWS `c7i.large` (`x86_64`)

| Format | `imagor 1.10.8` | `imgproxy 4.0.27` | `thumbor 7.8.0` |
| --- | ---: | ---: | ---: |
| JPEG | 103.62 req/s | 82.92 req/s | 59.02 req/s |
| PNG | 19.61 req/s | 17.40 req/s | 10.12 req/s |
| WebP | 29.45 req/s | 24.11 req/s | 16.60 req/s |
| AVIF | 18.85 req/s | 17.89 req/s | 14.17 req/s |

### AWS `c7g.large` (`arm64`)

| Format | `imagor 1.10.8` | `imgproxy 4.0.27` | `thumbor 7.8.0` |
| --- | ---: | ---: | ---: |
| JPEG | 81.49 req/s | 67.42 req/s | 59.50 req/s |
| PNG | 23.96 req/s | 21.32 req/s | 12.25 req/s |
| WebP | 30.65 req/s | 25.60 req/s | 20.02 req/s |
| AVIF | 19.68 req/s | 20.36 req/s | 14.66 req/s |

## Running the benchmarks

Run the benchmarks on a dedicated machine. Compute-optimized AWS EC2 instances (`c7i.large`, `c7g.large`) provide dedicated CPU resources.

### Running the benchmarks on AWS EC2

1. Create a CloudFormation stack with [cloudformation.yml](cloudformation.yml). The template provisions an EC2 instance and prepares the benchmark dataset.
2. Run a benchmark over SSH:

    ```bash
    ssh ubuntu@<instance-ip> -t "cd ~/benchmark; make bench-<tool> FORMAT=<format>"
    ```

    Replace `<instance-ip>` with the instance public IP from the CloudFormation stack outputs, `<tool>` with `imagor`, `imgproxy`, or `thumbor`, and `<format>` with `jpeg`, `png`, `webp`, or `avif`.

    For example, to benchmark imagor with JPEG images:

    ```bash
    ssh ubuntu@<instance-ip> -t "cd ~/benchmark; make bench-imagor FORMAT=jpeg"
    ```

### Running the benchmarks locally

1. Install Docker along with `curl`, `unzip`, and `vips` (needed to prepare the dataset).
2. Clone this repository and `cd` into it.
3. Prepare the dataset:

    ```bash
    make prepare-dataset
    ```
4. Run a benchmark:

    ```bash
    make bench-<tool> FORMAT=<format>
    ```

    Replace `<tool>` with `imagor`, `imgproxy`, or `thumbor`, and `<format>` with `jpeg`, `png`, `webp`, or `avif`.

    For example, to benchmark imagor with JPEG images:

    ```bash
    make bench-imagor FORMAT=jpeg
    ```

    Override the duration and output dimensions from the command line:

    ```bash
    make bench-imagor FORMAT=avif DURATION=30s WIDTH=512 HEIGHT=512
    ```

    Benchmark a specific or locally built imagor image instead of the default tag:

    ```bash
    IMAGOR_IMAGE=shumc/imagor:1.10.8 make bench-imagor FORMAT=avif DURATION=30s
    ```
