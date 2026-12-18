# Craig McDaniel

**IT professional · Software developer · Independent researcher**

*Cybersecurity, infrastructure observability, network intelligence, AI-assisted engineering — and the art of asking "What if?"*

I explore how open-source software, commodity hardware and reproducible engineering can make sophisticated analytical capabilities accessible to individuals and small teams. My work connects IT support and software development with independent research in networking, automation, observability and AI.

**[Technical portfolio](https://craigmcdaniel.github.io/#styx)** · **[STYX source](https://github.com/craigmcdaniel/STYX)** · **[Hosted STYX preview](https://styx-155-preview-1.black-goose-8168.chatgpt.site/)** · **[Guided walkthrough](https://styx-155-guided-walkthrough.black-goose-8168.chatgpt.site/#welcome)**

## Featured project — STYX

### Execute. Observe. Understand.

**STYX 1.5.5 Preview 1** is a public, AI-independent operational workbench exploring MCP provider discovery, explicit capability approval, JSON-validated workflow composition, controlled execution boundaries, provenance receipts, infrastructure observability and portable DuckDB analytics.

It began with a practical question: *When an AI interacts with tools, what was actually executed, what was reported, and what happened to the infrastructure?*

- **[Explore the hosted interactive workbench](https://styx-155-preview-1.black-goose-8168.chatgpt.site/)** — synthetic data and simulated capabilities, not unrestricted live orchestration.
- **[Follow the guided walkthrough](https://styx-155-guided-walkthrough.black-goose-8168.chatgpt.site/#welcome)** — explore discovery, composition, validation, execution simulation, receipts and analytics.
- **[Inspect the public source](https://github.com/craigmcdaniel/STYX)** — 1.5.5 Preview 1 source and qualification evidence.
- **[Read the security controls and local setup guidance](https://craigmcdaniel.github.io/#styx)** — including reader pairing, eight-hour credential expiry and regression evidence.

The release candidate passed **345/345 independently reproduced regression tests** with no failures or skips; engineering qualification also included **16/16 browser acceptance checks** and automated privacy scans with no findings. These results describe tested behavior, not a security certification.

**Why GPT-first?** STYX was developed using the Astra 6.3 environment and hosted on ChatGPT Sites because mature development and preview capabilities were already available there. Reusing them kept attention on the architecture rather than reinventing supporting infrastructure. **GPT is the development environment, Sites is the preview platform, and neither is required to run the public STYX source locally.**

**Roadmap:** 1.5.6 explores STYX-driven local build/test workflows with independently inspectable receipts; controlled live orchestration is an ongoing engineering objective. **Container-native deployment is envisioned for 2.0.** No claim is made that those milestones have shipped.

## Active research projects

| Project | Research focus | Technologies |
| --- | --- | --- |
| [**STYX — MCP Workbench**](https://github.com/craigmcdaniel/STYX) | AI-independent capability discovery, workflow validation, execution evidence and portable analytics | MCP, Node.js, Python, DuckDB, browser-based workbench |
| [**OSIRIS — PCAP Analytics**](https://github.com/craigmcdaniel/PCAP-Analytics) | On-demand network investigation, from capture-level analytics to original Wireshark frames | Python, TShark, Wireshark, DuckDB, Grafana, Prometheus, Elasticsearch, Kibana, Docker Compose |
| [**DERP — Rememory Protocol**](https://github.com/craigmcdaniel/Derived-Entropic-Rememory-Protocol) | Evidence-driven research, versioned knowledge and cross-session AI engineering continuity | Obsidian, Markdown, Git, Python, AI-assisted workflows |
| [**THOTH Weather**](https://github.com/craigmcdaniel/weather) | Reusable containerized observability appliance with a live weather reference workload | Python, Docker Compose, Linux, Prometheus, PromQL, Grafana, NWS API |
| [**NYAAI-DOYA — YOLO26 Surveillance**](https://github.com/craigmcdaniel/YOLO26-Surveillance) | Experimental ONNX output-channel selection and object-detection integration | YOLO26, ONNX, Python, DirectML, Blue Iris, CodeProject.AI |

These are independent research projects. Each repository documents its own validation results, limitations and development status. THOTH Weather is the original observability appliance; the THOTH virtual machine below is a separate lab host.

### Featured research result: from 37,858 packets to two original frames

OSIRIS isolated a **12.017 ms HTTP transaction** from a 37,858-packet capture. The request and response, frames 17168 and 17171, were verified against the original capture in Wireshark.

[<img src="https://raw.githubusercontent.com/craigmcdaniel/PCAP-Analytics/8a7caff977e8701da440bf067ec0c4c2199b071b/docs/screenshots/08-wireshark-verification.png" alt="Wireshark verification of the original request and response frames" width="680">](https://github.com/craigmcdaniel/PCAP-Analytics#4-return-to-the-original-packet-evidence)

[Explore the full capture-to-frame investigation](https://github.com/craigmcdaniel/PCAP-Analytics#from-37858-packets-to-two-original-frames).

## Development environment

A heterogeneous home lab spanning modern GPU computing, repurposed workstation hardware and legacy virtualization. Workloads are distributed according to their resource requirements rather than concentrated on a single machine.

| System | Hardware | Platform | Primary research role |
| --- | --- | --- | --- |
| **INFINITY** | AMD Ryzen 9 7950X3D (16C/32T), Radeon RX 9070 XT 16 GB, 32 GB RAM, Samsung 990 PRO 2 TB NVMe | Windows 11 Pro, WSL2, Docker Desktop | Development, GPU inference, containerized PCAP processing and analytics |
| **CHARON** | HP ZBook Fury 17 G7, Intel Core i9-10885H (8C/16T), NVIDIA Quadro RTX 4000 Max-Q, 48 GB RAM, 16 TB external storage | Windows Server 2025 Datacenter, Hyper-V, WSL2 | Surveillance, virtual machines and extended Elasticsearch/Kibana investigation |
| **HORUS** | AMD FX-8350, 8 logical CPUs | Proxmox VE | Legacy hardware testing, virtualization and storage infrastructure |
| **THOTH** | Hyper-V guest on CHARON, 4 vCPUs, 8 GB allocated RAM, 100 GB virtual disk | Ubuntu 26.04 LTS | Linux automation, orchestration and telemetry services |

*Inventory snapshot: December 5, 2026. INFINITY, CHARON and THOTH were queried directly; HORUS hardware is based on previously recorded inventory. Internal network details and access configuration are intentionally omitted.*

## Engineering approach

**Persistent evidence. Ephemeral infrastructure. On-demand intelligence.**

The [Derived Entropic Rememory Protocol (DERP)](https://github.com/craigmcdaniel/Derived-Entropic-Rememory-Protocol) explores how technical knowledge and development context can persist independently of the individual AI session or runtime environment.

My workflow combines human-directed architecture, GPT-first prototyping where appropriate, AI-assisted remote development through Desktop Commander, version-controlled source and research artifacts, empirical acceptance tests, and documented handoffs. Git is the authoritative record; observed results are distinguished from hypotheses and future milestones.

OSIRIS PCAP Analytics is one practical application of this methodology: deterministic exports, repeatable indexing and original frame provenance have been demonstrated. Portable installation and complete lifecycle restoration remain development objectives.

> The infrastructure should be disposable. The evidence should not be.

---

* Earth, Alpha Quadrant.*
