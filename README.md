# Image processing servers benchmark

This repository contains the setup and scripts used to benchmark image processing servers. The servers tested are:

* imagor
* imgproxy
* thumbor

> [!NOTE]
> For charts and analysis, see the [imagor benchmark docs](https://docs.imagor.net/benchmarks). The latest committed summaries cover the 2026-12-11 AWS EC2 rerun (`imagor 1.10.8`, `imgproxy 4.0.27`, `thumbor 7.8.0`) in the [results](results) directory.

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
