---
title: "Curriculum Vitae"
layout: "single"
showToc: true
TocOpen: true
---

<a class="callout" href="/pdf/resume.pdf">
  <span>Download this CV as a <b>PDF</b></span>
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" width="15" height="15" aria-hidden="true">
    <path d="M12 4v12M7 12l5 5 5-5M5 20h14"></path>
  </svg>
</a>

## General Information

|  |  |
| --- | --- |
| **Full name** | Karthikeya Sharma M |
| **Email** | [sharmakarthikeya6@gmail.com](mailto:sharmakarthikeya6@gmail.com) |
| **Website** | [karthikeyasharma16.github.io](https://karthikeyasharma16.github.io/) |
| **Languages** | English (fluent), Hindi (fluent), Tamil (native), Telugu (fluent) |
| **Socials** | [LinkedIn](https://www.linkedin.com/in/karthikeyasharma16/) · [GitHub](https://github.com/KarthikeyaSharma16) · [Google Scholar](https://scholar.google.com/citations?user=O4Tya_YAAAAJ&hl=en) · [Merit Pages](https://meritpages.com/KarthikeyaSharma16) |

## Education

<div class="edu-list">

<div class="edu">
  <div class="edu-top">
    <span class="edu-degree">MS in Electrical and Computer Engineering</span>
    <span class="edu-when">Aug 2023 – May 2025</span>
  </div>
  <div class="edu-inst">
    Georgia Institute of Technology, Atlanta, GA
    <span class="edu-gpa">GPA 3.77/4</span>
  </div>
  <div class="verified">
    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M12 2 4 5v6c0 5 3.4 9.4 8 11 4.6-1.6 8-6 8-11V5l-8-3z"></path>
      <path d="m9 12 2 2 4-4"></path>
    </svg>
    Degree verified by Georgia Tech, Class of 2025 —
    <a href="https://meritpages.com/KarthikeyaSharma16">view on Merit Pages</a>
  </div>
</div>

<div class="edu">
  <div class="edu-top">
    <span class="edu-degree">B.Tech in Electronics and Communication Engineering</span>
    <span class="edu-when">Jul 2019 – May 2023</span>
  </div>
  <div class="edu-inst">
    SRM Institute of Science and Technology, Chennai, India
    <span class="edu-gpa">GPA 9.83/10</span>
  </div>
</div>

</div>

## Technical Skills

| | |
| --- | --- |
| **Coding** | C/C++, CUDA C, *Scripting* (Python, Bash, TCL), *RTL* (Verilog, SystemVerilog), High-Level Synthesis |
| **Tools** | Vivado, Vitis HLS, ModelSim, Questa Sim, Verdi, VCS |
| **Agents** | Claude Code, OpenCode |
| **Protocols** | AXI (AXI-MM, AXIS, AXI-Lite), QDMA, PCIe, RoCEv2 (RDMA), NVMe-over-RDMA |
| **Interconnects** *(research interest)* | CXL, NVLink / NVLink-C2C, UALink |
| **Libraries** | OpenMP, OpenMPI, NeMo Guardrails |
| **Concepts** | RTL design, verification (UVM basics), CPU microarchitecture, interconnection networks, ASIC &amp; FPGA design flow, system optimizations for distributed ML, DPU and NIC architecture, compiler design (basics) |
| **Coursework** | Advanced Computer Architecture, Hardware-Software Co-Design for ML Systems, Parallel Programming for FPGA, Advanced Programming Techniques, Machine Learning, VLSI Design, Microprocessors & Microcontrollers |

## Work Experience

<div class="entry-list">

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">Hardware Engineer</span>
    <span class="entry-when">Jul 2025 – Present</span>
  </div>
  <div class="entry-sub">
    MangoBoost, Inc. — Bellevue, WA
    <span class="pill pill-now">Current</span>
  </div>

  <div class="stint">
    <div class="stint-head">
      <span class="stint-name">System Architecture &amp; Implementation Team — Hardware Development</span>
      <span class="stint-when">Jul 2025 – Aug 2026</span>
    </div>
    <ul>
      <li>Core architect of the <a href="https://www.mangoboost.io/products/boostx/overview"><b>Mango BoostX 400G DPU</b></a> shell architecture <b>(patent filed)</b>, reused across RoCEv2 and NVMe-over-RDMA and extended for network virtualization.</li>
      <li>Owned the shell's <b>DMA data-path IPs</b>, AMD Versal Programmable NoC for routing, the host–card management channel IP, and the reset tree architecture.</li>
      <li>Reduced <b>TNS by 49%</b> through Vivado place-and-route strategy exploration and control/datapath pipelining, alongside resource optimization. Isolated RoCEv2 stalls to host NUMA topology by benchmarking the shell's DMA datapath.</li>
      <li>Built high-performance reference designs (e.g., DMA ring buffer, non-blocking parity filter) with <b>cocotb</b> Python BFMs, backed by robust GitHub CI covering synthesis, functional and performance tests.</li>
      <li>Coordinated production sign-off with DV and driver teams, contributing DV sanity tests and comprehensive design documentation, establishing a documentation template adopted as the team standard.</li>
      <li>Presented the BoostX DPU for <a href="https://drive.google.com/file/d/1b-T073HCLh9jJZc4-zHXGNjnOO0XvNGJ/view?usp=sharing"><b>academic pre-release at FCCM'26</b></a>.</li>
      <li>Built an end-to-end <b>agentic development flow</b> for the DPU with Mango Alice and Data Plane Studio, addressing 5 challenges that set agentic hardware design apart from software.</li>
    </ul>
  </div>

  <div class="stint">
    <div class="stint-head">
      <span class="stint-name">AI Pods Group — Storage &amp; AI Systems Architecture</span>
      <span class="stint-when">Sep 2026 – Present</span>
    </div>
    <ul>
      <li>Co-developed <b>NVMe-over-RDMA (NVMe-oF) IP</b> for an NVMe-based HDD storage server, demonstrated at SC'26.</li>
      <li>Evaluated on-the-fly DPU processing for KV-cache compression and collective-communication acceleration.</li>
      <li>Led competitive analysis of rack-scale AI systems (e.g., NVIDIA DGX and STX, AMD Helios), mapping workload-driven design trends and DPU use cases (e.g., BlueField-4 KV-cache I/O) into a baseline reference rack for AI inference.</li>
      <li>Modeled 5-year TCO for <a href="https://www.mangoboost.io/products/alphonso"><b>Mango Alphonso</b></a> servers ($/GPU-hour, tokens/$) to identify which network datapath and AI infrastructure software (e.g., LLMBoost) optimizations improve TCO for LLM serving and agentic workloads.</li>
    </ul>
  </div>
</div>

</div>

## Research Experience

<div class="entry-list">

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">Cryptonite: Scalable Accelerator Design for Cryptographic Primitives</span>
    <span class="entry-when">Jan 2024 – May 2025</span>
  </div>
  <div class="entry-sub">
    <a class="pill" href="https://arxiv.org/abs/2505.14657">Paper ↗</a>
  </div>
  <ul>
    <li>Built an HLS design-space-exploration toolchain that compiles formally verified Fiat-Cryptography C into <b>hundreds of correct-by-design Pareto-optimal</b> elliptic-curve accelerators.</li>
    <li>Designed an <b>analytical pre-synthesis QoR estimator</b> for latency and DSP usage, achieving <b>89% lower resources</b> and <b>54% lower latency</b> than the straight-line baseline.</li>
  </ul>
</div>

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">APEX: Automated Platform for Exploring Collective Communication</span>
    <span class="entry-when">Apr 2024 – Dec 2024</span>
  </div>
  <div class="entry-sub">
    <a class="pill" href="https://github.com/davendramaharaj1/apex_tacos">Code ↗</a>
  </div>
  <ul>
    <li>Built an execution-trace-driven DSE toolchain for collective communication across link bandwidth, latency and message size, showing 64% of ML workloads are bandwidth- and topology-dependent.</li>
    <li>Added network contention modeling on a 2D-mesh baseline, fixing a load-independent link-latency gap to expose localized bottlenecks under uneven collectives.</li>
    <li>Translated TACOS outputs to MSCCLang IR and Chakra traces, bypassing ASTRA-Sim's system layer to cut engineering effort <b>10×</b>.</li>
  </ul>
</div>

</div>

## Projects

<div class="entry-list">

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">Federated Training and Profiling of Large-Scale ML Models</span>
    <span class="entry-when">Mar 2024 – Apr 2024</span>
  </div>
  <ul>
    <li>Implemented single and distributed GPU training (2 GPUs) of a GPT-like (gpt2-large architecture) model on an NVIDIA RTX 6000 server using Megatron-LM, utilizing tensor, data, and pipeline parallelism.</li>
    <li>Profiled training with TensorBoard, showing tensor parallelism achieving a <b>1.84× speedup</b> over pipeline parallelism.</li>
  </ul>
</div>

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">Performance-Aware Accelerator Design for ML Workloads</span>
    <span class="entry-when">Feb 2024 – Mar 2024</span>
  </div>
  <ul>
    <li>Conducted DSE using Scale-Sim to optimize systolic array configurations for the LeNet CNN, achieving 57% average mapping efficiency for operators while evaluating performance trade-offs across dataflow configurations.</li>
    <li>Developed a mapping strategy (84.375% mapping efficiency) to mitigate faulty processing elements in a weight-stationary 3×3 systolic array, optimizing GEMM computation latency (54 cycles).</li>
  </ul>
</div>

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">MIPS CPU and CMP Memory Simulator</span>
    <span class="entry-when">Sep 2023 – Dec 2023</span>
  </div>
  <ul>
    <li>Developed a 5-stage (8-pipe) MIPS CPU simulator with out-of-order execution, GShare branch prediction, and an optimized cache hierarchy, reducing <b>CPI by 50%</b> and latency by 10%.</li>
    <li>Engineered a dual-core simulator with L1 and shared L2 caches (LRU &amp; random eviction) and DRAM, optimizing L2 utilization via SWP &amp; DWP for a 0.85% performance gain.</li>
  </ul>
</div>

</div>

## Teaching Experience

<div class="entry-list">

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">Graduate Teaching Assistant — CS 6340, Software Analysis &amp; Testing</span>
    <span class="entry-when">Aug 2024 – Dec 2024</span>
  </div>
  <div class="entry-sub">
    School of Computer Science, Georgia Institute of Technology — Atlanta, GA
  </div>
  <ul>
    <li>Delivered a class session for 35 students on the SVF framework, including a live tutorial and debugging strategies.</li>
    <li>Conducted weekly office hours mentoring students on assignments and the final project. Developed 21 test cases for the project and evaluated students' implementation strategies for technical rigor.</li>
  </ul>
</div>

</div>

## Conference Presentations

<div class="entry-list">

<div class="entry-card">
  <div class="entry-top">
    <span class="entry-title">FCCM 2026 — Demo Night</span>
    <span class="entry-when">2026</span>
  </div>
  <div class="entry-sub">
    <a class="pill" href="https://drive.google.com/file/d/1b-T073HCLh9jJZc4-zHXGNjnOO0XvNGJ/view?usp=drive_link">Slides &#8599;</a>
  </div>
  <ul>
    <li>Represented MangoBoost with a live demonstration of the BoostX DPU and Data Plane Studio (DPS), covering host MMIO control, QDMA-based bulk data transfer with on-board processing, and a packet counter implemented in both RTL and HLS.</li>
  </ul>
</div>

</div>

## Academic Achievements

- Secured 5th academic position throughout B.Tech, awarded by the Department of ECE, SRM University, May 2023.
- Secured the Best Project Runner-Up award for innovation in "Terahertz Imaging for Aerospace Applications" at the COMSPRO Capstone Project Expo 2023, SRM University.
- Three-time successive recipient of the **Performance-Based Scholarship**, annually awarded by the Department of ECE, SRM University, 2021–23.

## Publications

<div class="pub-list">

<div class="pub">
  <div class="pub-year">Sep 2026</div>
  <div>
    <div class="pub-title">Embedded System Integration of a Resonant MEMS Gas Sensor</div>
    <div class="pub-meta">
      H. Guo, B. D. Haile, <span class="me">K. Sharma</span>, W. Hom, D. Gajula, S. Schwartz, B. M. Casper, C. Hao, L. A. Beardslee<br>
      <span class="venue">IEEE Sensors Journal</span> · early access · <a href="https://doi.org/10.1109/JSEN.2026.3733603">doi:10.1109/JSEN.2026.3733603</a>
    </div>
  </div>
</div>

<div class="pub">
  <div class="pub-year">Oct 2025</div>
  <div>
    <div class="pub-title">Ultra-high Information-content Chemical Imaging with Broadband Coherent Anti-Stokes Raman and Two-photon Fluorescence Lifetime Microscopy</div>
    <div class="pub-meta">
      Xu, H., Chen, W., Dixon, J. Z., Maharaj, D. S., <span class="me">Sharma, K. M.</span>, Audier, X., Cicerone, M. T.<br>
      <span class="venue">Journal of Visualized Experiments</span> (224), e68845 · doi:10.3791/68845
    </div>
  </div>
</div>

<div class="pub">
  <div class="pub-year">Jul 2025</div>
  <div>
    <div class="pub-title">Cryptonite: Scalable Accelerator Design for Cryptographic Primitives and Algorithms</div>
    <div class="pub-meta">
      <span class="me">K. S. Maheswaran</span>, C. Bossut, A. Wanna, Q. Zhang, C. Hao<br>
      <span class="venue">IEEE 36th International Conference on Application-specific Systems, Architectures and Processors (ASAP)</span>, Vancouver, BC · pp. 17–24 · doi:10.1109/ASAP65064.2025.00013
    </div>
  </div>
</div>

<div class="pub">
  <div class="pub-year">May 2023</div>
  <div>
    <div class="pub-title">Terahertz Imaging for Aerospace Applications</div>
    <div class="pub-meta">
      <span class="me">K. S. M.</span>, A. Rao, K. Kumar, T. R. Rao<br>
      <span class="venue">International Conference on Wireless Communications Signal Processing and Networking (WiSPNET)</span>, Chennai, India · pp. 01–05 · doi:10.1109/WiSPNET57748.2023.10134245
    </div>
  </div>
</div>

</div>

## Contact

- **Email:** [sharmakarthikeya6@gmail.com](mailto:sharmakarthikeya6@gmail.com)
- **LinkedIn:** [linkedin.com/in/karthikeyasharma16](https://www.linkedin.com/in/karthikeyasharma16/)
- **GitHub:** [github.com/KarthikeyaSharma16](https://github.com/KarthikeyaSharma16)
- **Google Scholar:** [scholar.google.com](https://scholar.google.com/citations?user=O4Tya_YAAAAJ&hl=en)
