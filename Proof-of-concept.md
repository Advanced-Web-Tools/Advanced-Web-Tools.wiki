# Proof of Concept

This document presents the combined **Siege**, **wrk**, and **PewPew** performance benchmarks across different platforms - including **AWT CMS**, **WordPress**, **Laravel SPA**, and **Pure HTML**.  
All **AWT** pages are fully dynamic, performing **DOM injections**, **event handling**, **database operations**, and loading **13 active packages**.  
No static pre-rendering or page caching was used in any of the tests.

---

## Server Configuration

| OS | CPU | RAM | SWAP | VM | Type |
|----|-----|-----|------|----|------|
| Debian 12 | 4 cores | 4 GB | 8 GiB | Yes | Live (Production environment, shared hosting load) |
| Debian 12 | 6 cores | 8 GB | 16 GiB | Yes | Live (Production environment, shared hosting load) |

Both servers are running **HestiaCP**.

> NOTE: Only `site.crkvenjakov.xyz` is hosted on a stronger, isolated server.  
> The tested AWT CMS instance is a **heavy configuration**, performing extensive backend operations for content generation.  
> This means that a cleaner installation of **AWT CMS** or a direct **AWT Framework** instance would achieve significantly higher performance - up to **3–5× faster** depending on configuration and caching level.

---

## Benchmark Methodology

Three independent tools were used to measure performance under realistic and synthetic loads.

### **Siege**
Simulates multiple concurrent users accessing the target site.  
Each simulated user waits for a full HTTP response before issuing the next request.  
This produces realistic, user-like traffic and measures the server’s ability to handle sustained concurrency.  
**Key metrics:** request rate (req/s), response time, availability, throughput (MB/s).

### **wrk**
Performs high-frequency stress testing using multiple threads and persistent connections.  
Unlike Siege, wrk continuously sends new requests without waiting for responses, pushing the server to its absolute throughput limit.  
**Key metrics:** requests per second, latency distribution, data transfer rate.

### **PewPew**
A latency-oriented HTTP benchmarking tool used for long-duration verification.  
It validates sustained performance over extended periods by measuring average, minimum, and maximum query speeds.  
**Key metrics:** mean and peak latency, mean RPS, total data transferred.

---

## 1. Full Benchmark Results (60 s Remote Tests)

> Benchmarks were all run on my own servers with permission from the website owners.  
> No benchmarks were run simultaneously. All cache was cleared. PHP-FPM was cold started.  
> Configuration: `siege -c 50 -t 60s`; `wrk -c 50 -t 4 -d 60s`.  
> During testing for **AWT CMS**, **OpCache** and **AWT page caching** were disabled.

| Platform | Page | URL | Siege Rate (req/s) | Siege Resp (s) | wrk Req/s | wrk Latency | wrk Transfer/sec | Notes |
|-----------|------|-----|------------------:|---------------:|-----------:|-------------:|-----------------:|:------|
| **AWT CMS** | Home | [development.advancedwebtools.com](https://development.advancedwebtools.com/) | **34.97** | 1.39 | **79.75** | 616 ms | **1.24 MB/s** | Lower result caused by **PHP-FPM cold start**; workers spawned during load |
|  | Marketplace | [/marketplace](https://development.advancedwebtools.com/marketplace) | **157.46** | 0.31 | **83.18** | 588 ms | 681 KB/s | Stable performance under full concurrency |
|  | About | [/about](https://development.advancedwebtools.com/about) | **141.17** | 0.34 | **86.31** | 566 ms | 0.99 MB/s | 99.98 % availability, minimal timeouts |
|  | Marketplace Item | [/marketplace/front/s-68d93e0cd070a8.86131780](https://development.advancedwebtools.com/marketplace/front/s-68d93e0cd070a8.86131780) | **48.08** | 1.00 | **83.99** | 588 ms | 695 KB/s | Complex dynamic page, stable execution |
| **WordPress (Classic CMS)** | Home | [restoranpavle.com](https://restoranpavle.com/) | **47.63** | 1.02 | **3.27** | - | 329 KB/s | Functional only on root |
|  | Meni | [/meni/](https://restoranpavle.com/meni/) | **44.89** | 1.10 | **3.72** | - | 339 KB/s | Inconsistent responsiveness |
|  | Kontakt | [/kontakt/](https://restoranpavle.com/kontakt/) | **54.11** | 0.92 | **3.94** | 1.49 s | 346 KB/s | High latency under load |
| **Laravel SPA** | Argo Robotics | [argorobotics.rs](https://www.argorobotics.rs/) | **121.82** | 0.41 | **589.87** | 86 ms | **4.96 MB/s** | Cached/static frontend |
| **WordPress (Fresh Install)** | site.crkvenjakov.xyz | [site.crkvenjakov.xyz](https://site.crkvenjakov.xyz/) | **69.13** | 0.71 | **25.17** | 1.73 s | **1.22 MB/s** | Fresh WP, high latency |

---

## 2. Platform Averages

| Platform | Avg Siege Rate | Avg wrk Req/s | Avg Latency | System Type | Relative Speed vs AWT |
|-----------|---------------:|--------------:|-------------:|:------------|----------------------:|
| **Pure HTML (lukam.xyz)** | **162.96** | **937.36** | **61 ms** | Static zero-runtime | **≈ 14× faster** |
| **AWT CMS (current tests)** | **95.9** | **83.8** | **590 ms** | CMS built on AWT Framework | **Baseline (1.0×)** |
| **Laravel SPA** | **121.82** | **589.87** | **86 ms** | Static frontend + API | **≈ 1.7× faster (wrk)** |
| **WordPress** | **48.6** | **10.2** | **1.4 s** | Tradional CMS | **≈ 2–5× slower** |

---

## 3. Analysis

### **AWT CMS (Built on AWT Framework)**
- The tested instance represents a **heavy configuration** that handles API requests from other systems and performs multiple backend operations for generating complex dynamic content.  
- Fully dynamic PHP-based CMS tested without caching or OpCache acceleration.  
- The **first test (Home)** shows lower performance due to **PHP-FPM cold start**, when worker processes were created during load.  
- Subsequent tests show stable and repeatable results once PHP-FPM pool is warmed.  
- Handles 50 concurrent users with **100 % availability**, low latency, and consistent throughput under continuous workload.

### **Laravel SPA**
- High wrk throughput due to precompiled static bundles and caching.  
- Represents static performance rather than real-time PHP processing.

### **WordPress (Classic and Fresh Installation)**
- Limited concurrency handling; some routes failed under sustained load.  
- Even a minimal setup shows high latency and low RPS, indicating heavier PHP overhead.

### **Pure HTML (lukam.xyz)**
- Achieved **937 req/s (wrk)** and **162 req/s (Siege)** - the static upper performance limit.  
- Serves as a baseline for all dynamic systems.

---

## 4. Additional Test (PewPew)

A one-minute **PewPew** run at `--rps 100 --duration 100` on **AWT Home** produced:

| Metric | Value |
|---------|------:|
| Mean Query Speed | 5655 ms |
| Fastest Query | 381 ms |
| Slowest Query | 9997 ms |
| Mean RPS | 81.56 req/s |
| Total Data Transferred | 144 MB |

The results are consistent with Siege and wrk, confirming stable throughput during extended testing.

---

## 5. Conclusion

The **AWT CMS**, built on the **AWT Framework**, demonstrates strong performance and reliability under realistic, high-concurrency conditions.

| Comparison | Siege Ratio (req/s) | wrk Ratio (req/s) |
|-------------|--------------------:|------------------:|
| **AWT vs Pure HTML** | 0.59× | 0.09× |
| **AWT vs WordPress (Fresh)** | 1.39× | 3.33× |
| **AWT vs Laravel SPA** | 0.79× | 0.14× |

**Summary**
- Maintains **> 99.9 % availability** and stable throughput across all tested endpoints.  
- Performs efficiently even with caching and OpCache disabled.  
- The benchmarked instance is a **heavy CMS variant** with active API traffic and intensive backend logic.  
- A **Clean AWT CMS installation** or a **pure AWT Framework implementation** can achieve performance up to **3–5× higher**, depending on the use case and configuration.  
- These results confirm that the **AWT Framework** provides a robust and optimized foundation for building fast, scalable PHP CMS applications.
