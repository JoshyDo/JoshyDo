# Joshua Dorst

**Linux kernel development · Low-latency C++ · Dresden, Germany**

I’m a computer science student working on GPU drivers in Rust and trading infrastructure in C++20. I’m moving from Infineon to **CHECK24 Reise Tech Hub** in January 2027 as a working student in software development.

My [HFT project](https://github.com/JoshyDo/HFT-Engine) helped me land the role. One problem I’d like to explore there is how to ingest, sort and process large streams of travel offers on Linux. I’m especially interested in where data gets copied, how long it waits in queues and what happens to tail latency under load.

## Selected work

### [nvdriver](https://github.com/nvdriver/nvdriver) · Linux GPU driver in Rust

I work on GPU initialization and test how our driver behaves on real hardware. On an RTX 5070 Ti, I [documented how NVML and CUDA clients interact with the driver](https://github.com/nvdriver/nvdriver/pull/1255) and [recorded a baseline with NVIDIA’s driver](https://github.com/nvdriver/nvdriver/pull/2982) for comparison.

### [HFT-Engine](https://github.com/JoshyDo/HFT-Engine) · C++20 microbenchmarks

I built a lock-free single-producer/single-consumer queue, a zero-copy message decoder and an allocation-free limit order book. I measure latency through p99.99 and use an `io_uring` TCP loopback harness to study networking costs separately.

### [ClickHouse #119555](https://github.com/ClickHouse/ClickHouse/pull/119555) · Merged upstream

I optimized two filter-counting functions on ARM64 using NEON vector registers. The PR benchmarks showed up to **15× higher throughput** for filter counting. I also fixed a case where nonzero filter bytes such as `42` could cause a null row to be counted.

### [Backtest-API](https://github.com/JoshyDo/Backtest-API) · Python and C++

I use multithreaded C++ to evaluate moving-average crossover strategies across a grid of parameters from Python.

[LinkedIn](https://www.linkedin.com/in/jdorst/) · [Email](mailto:joshua.dorst06@gmail.com)

<img src="koi/koi.gif" width="256" alt="My koi" />
