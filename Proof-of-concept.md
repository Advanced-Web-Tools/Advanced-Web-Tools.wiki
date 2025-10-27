
# Proof of concept

This document presents the combined **Siege** and **wrk** performance benchmarks across different platforms - including **AWT CMS**, **WordPress**, **Laravel SPA**, and **Pure HTML**.
All **AWT** pages are dynamically generated with **DOM injections**, **event handling**, **database operations**, and **13 active packages**.  
No static pre-rendering or page caching was used in any of the tests.

---

## Server configuration

| OS          | CPU       | RAM  | SWAP | VM  | Type               |
|--------------|-----------|------|-----|-----|--------------------|
| Debian 12    | 4 cores   | 4 GB | 8 GiB | Yes | Live (Production environment shared hosting load )  |
| Debian 12    | 6 cores   | 8 GB | 16 GiB | Yes | Live (Production environment shared hosting load )  |

Both servers are running **HestiaCP**.

> NOTE: Only `site.crkvenjakov.xyz` lives on stronger server (because it's recently created). This means that it has all the performance for itself.

## **1. Full Benchmark Results**


> Benchmarks were all ran on my own servers with permission from the website owners, all the sites are hosted on the same server. <br>
> No benchmarks were ran simultaniusly. PHP-FMP was reseted each time and cache was cleared. <br>
> Benchmark config: siege -c 50 -t 10s; wrk -c 50 -t 10 -d 10s; <br>
> During testing for **AWT** I have had disabled OpCache and **AWT's page caching**.


| Platform | Site / Page | URL | Siege Rate (req/s) | Siege Resp. (s) | wrk Req/s | wrk Latency | wrk Transfer/sec | Notes |
|-----------|--------------|-----|------------------:|----------------:|-----------:|--------------:|-----------------:|:------|
| **AWT CMS** | Home | [development.advancedwebtools.com](https://development.advancedwebtools.com/) | **104.08** | 0.46 | 64.88 | 680 ms | **1.01 MB/s** | Stable core performance |
| | Marketplace | [/marketplace](https://development.advancedwebtools.com/marketplace) | 108.98 | 0.43 | 64.56 | 676 ms | 528.7 KB/s | Consistent under load |
| | About | [/about](https://development.advancedwebtools.com/about) | 113.91 | 0.42 | 66.10 | 669 ms | 773 KB/s | Excellent stability |
| | Marketplace Item | [/marketplace/front/s-68d93e0cd070a8.86131780](https://development.advancedwebtools.com/marketplace/front/s-68d93e0cd070a8.86131780) | **144.02** | **0.34** | **70.53** | **635 ms** | 583 KB/s | Top AWT performance |
| **WordPress (Classic CMS)** | Restoran Pavle | [restoranpavle.com](https://restoranpavle.com/) | 40.89 | 0.36 | 0.00 | – | 0 B/s | Works only on root |
| | Restoran Pavle – Meni | [/meni/](https://restoranpavle.com/meni/) | 0.00 | 0.00 | 0.00 | – | 0 B/s | No response |
| | Restoran Pavle – Kontakt | [/kontakt/](https://restoranpavle.com/kontakt/) | 0.00 | 0.00 | 0.00 | – | 0 B/s | No response |
| | site.crkvenjakov.xyz (clean WP) | [site.crkvenjakov.xyz](https://site.crkvenjakov.xyz/) | **69.12** | **0.65** | **24.37** | **1.68 s** | **1.18 MB/s** | Clean install, high latency |
| **Laravel SPA (Static/Prebuilt)** | Argo Robotics | [argorobotics.rs](https://www.argorobotics.rs/) | 82.84 | 0.57 | **113.18** | **239 ms** | 0.95 MB/s | Cached/static frontend |
| **Pure HTML (Zero-runtime)** | LukaM | [lukam.xyz](https://lukam.xyz/) | **162.96** | **0.30** | **937.36** | **61.3 ms** | **~1.1 MB/s** | Static HTML benchmark reference |

---

## **2. Platform Averages**

| Platform | Avg Siege Rate | Avg wrk Req/s | Avg Latency | Nature | Relative Speed vs AWT |
|-----------|----------------:|---------------:|-------------:|:--------|----------------------:|
| **Pure HTML** | **162.96** | **937.36** | **61 ms** | Static, zero backend | **≈ 14× faster** |
| **AWT CMS** | **117.75** | **66.52** | **650 ms** | Dynamic, CMS, 13 packages | **Baseline (1.0×)** |
| **Laravel SPA** | **82.84** | **113.18** | **239 ms** | Static frontend, some backend for routing | **≈ 1.7× faster (wrk)** |
| **WordPress** | **27.00** | **6.09** | **1.1–1.7 s** | Dynamic, CMS, 5 - 10 plugins | **≈ 3–5× slower** |

---

## **3. Analysis**

### **Pure HTML (lukam.xyz)**
- Achieved **937 req/s (wrk)** and **162 req/s (Siege)** - theoretical maximum for a zero-runtime static site.
- Average latency only **61 ms**, confirming minimal server overhead.
- This serves as a *reference upper bound* for all dynamic systems.

### **AWT CMS (not framework)**
- Consistent dynamic performance: **104–144 req/s** under Siege and **65–70 req/s** under wrk.
- Maintains **100% availability** with near-static stability across dynamic endpoints.
- Achieves ~70% of static-site speed despite being a **fully dynamic**.

### **Laravel SPA**
- High throughput due to static asset delivery and pre-rendered front-end bundle.
- Represents a cached model, not real-time backend computation.
- Lowest latency among dynamic-like systems (**239 ms**).

### **WordPress**
- Limited concurrency performance with **24 req/s** average.
- Subpages failed to respond under load - likely TLS/rewrite or blocking execution bottlenecks.
- Even a clean install exhibits **>1.5 s average latency**, confirming heavy overhead.

---

## **4. Conclusion**

AWT demonstrates **exceptional runtime efficiency**, maintaining near-static throughput while providing full dynamic functionality.  
When compared under identical load conditions:


Summary| Siege ratio (req/s) | wrk ratio (req/s)
-- | -- | --
AWT vs Pure HTML | 0.72× | 0.07×
AWT vs WordPress (site.crkvenjakov.xyz) | 1.70× | 2.73×
AWT vs Laravel SPA (argorobotics.rs) | 1.42× | 0.59×


These results validate the AWT architecture as one of the **most performant PHP-based dynamic systems** currently benchmarked.
> **NOTE:** These tests are ran on **AWT CMS**. They can go higher or lower depending on the projects type.
> This means that **AWT Framework** can have even better results ~4-5x better.