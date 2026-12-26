<div align="center">

# CROOPER

**Inline RoPE KV-Cache Compression Silicon IP & Disaggregated Transport Fabric**

*Post-Route Silicon Sign-Off: **278.94 MHz** on AMD Alveo™ U280 (`WNS = 0.000 ns`) · **`0%` GPU SMs** · **`< 1 µs`** Cut-Through Stream · **`6.96 W`** Dynamic Power · UK Patent Pending `GB2628272.3`*

[![Website](https://img.shields.io/badge/crooper.net-Official_Site-0D0D10?style=flat-square)](https://crooper.net)
[![Hardware Pilot](https://img.shields.io/badge/Alveo_U280_Pilot-40_Days_/_500M_Tokens-34D399?style=flat-square)](https://crooper.net/pilot)
[![X @crooper_corp](https://img.shields.io/badge/X-@crooper__corp-0D0D10?style=flat-square)](https://x.com/crooper_corp)

</div>

---

### Why Crooper Exists

In disaggregated LLM serving (`NVIDIA Dynamo / NIXL`, `vLLM`, `SGLang`, `Mooncake`) and **CXL 2.0 / 3.0** pooled memory fabrics, shipping BF16 KV-caches over `400GbE / 800GbE` RDMA or PCIe Gen5/Gen6 links stalls GPUs before the first decode token is emitted.

- **Hardware LZ4 (CXL Controllers / QAT)** stalls at **`1.00×`** (`-0.2%` expansion) on real RoPE-rotated KV-caches.
- **Static FP8 Quantization** clips Attention-Sink outliers and degrades reasoning perplexity across 48–64 layer models.
- **GPU Compression Kernels** burn active SMs and HBM bandwidth while adding multi-millisecond buffering latency.

**Crooper KVCX-Engine™** moves RoPE-aware KV-cache compression off the GPU and **inline onto the wire / SmartNIC / CXL controller** in synthesizable SystemVerilog-2012.

---

### Verified Live Frontier LLM Results (`8B → 14.8B → 32.8B` Pure `BF16`)

| Frontier Model (Live Weights) | Hardware LZ4 (CXL/QAT) | Zstd-3 | **KVCX `0-ULP` Lossless** | **KVCX Outlier-Exact Hybrid** | **KVCX MXFP8 Residual** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`Meta-Llama-3.1-8B-Instruct`** (`32L`) | `1.00×` (`-0.3%`) | `1.27×` | **`1.52×`** *(100% bit-exact)* | **`3.51×`** *(`0.999553` cos)* | **`4.13×`** *(`0.999443` cos)* |
| **`DeepSeek-R1-Distill-Qwen-14B`** (`48L`) | `1.00×` (`-0.1%`) | `1.28×` | **`1.56×`** *(100% bit-exact)* | **`3.51×`** *(**`100%` Top-1**)* | **`4.12×`** *(`0.999687` cos)* |
| **`DeepSeek-R1-Distill-Qwen-32B`** (`64L`) | `1.00×` (`-0.2%`) | `1.28×` | **`1.58×`** *(100% bit-exact)* | **`3.49×`** *(`0.999900` cos)* | **`4.12×`** *(`75.7%` wire cut)* |

---

### Featured Repositories & Evaluation Programs

- **[`crooper-corp/crooper-kvcx-nixl`](https://github.com/crooper-corp/crooper-kvcx-nixl)** — Hardware-accurate evaluation SDK (`Linux x86_64` & `Windows x64`), `NVIDIA NIXL` C++17 southbound transport plugin, Python bindings, and 60-second reproducible RoPE KV shootout.
- **Tier-1 Hardware Evaluation (AMD Alveo™ U280 / U250, 40 Days / 500M KV-Tokens, Zero Upfront Paper NDA):** [https://crooper.net/pilot](https://crooper.net/pilot)
- **SmartNIC / DPU / CXL ASIC RTL Licensing:** `pilot@crooper.net` · `legal@crooper.net`
