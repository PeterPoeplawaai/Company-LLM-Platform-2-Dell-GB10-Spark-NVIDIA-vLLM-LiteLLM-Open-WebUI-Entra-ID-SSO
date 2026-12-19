# Company LLM Platform: 2× Dell GB10 "Spark" + NVIDIA vLLM + LiteLLM + Open WebUI + Entra ID SSO

![Company-LLM-Platform-Architecture-Banner](Company-LLM-Platform-Architecture.png)

A self-hosted, SSO-protected AI platform for about 700 users, with **three ready-made ways to divide three open-weight models over two Dell GB10 Spark nodes** (128 GB unified memory each).

- **Three AI models**: one for deep thinking, one for coding, one for everyday use. You choose how they are spread over the two Sparks (Options 1, 2 and 3 in [section 2](#2-choose-your-layout-three-options)).
- **NVIDIA vLLM (NGC container)** is the inference engine that loads the models on the Sparks: one `vllm serve` process per model, with the flags and memory settings that give the best out-of-the-box speed on a GB10. See [section 5](#5-serving-the-models-with-nvidia-vllm-ngc).
- **LiteLLM** is the single OpenAI-compatible gateway in front of vLLM (public model aliases, routing, load balancing, keys, budgets, usage tracking). It never loads a model itself; [section 5.5](#55-how-vllm-and-litellm-work-together) shows the contract between the two.
- **Open WebUI** is the user interface, with **Microsoft Entra ID single sign-on**. **Open MobileUI** is the iOS client for managed iPhones; Intune deploys everything.
- **One `docker-compose.yml` for all three hosts** (gateway VM and both Sparks). A profile in each host's `.env` decides what runs where. All secrets live in `.env` and are **generated for you** by `make-env.sh`.
- The gateway runs on one internal Ubuntu 24.04 VM (`192.168.168.125`) that only has **outbound** internet access. It is published on **your own domain** (`ai.publicdomain.com`) through an **outbound-only tunnel**, so no inbound firewall rule is needed. No DuckDNS or other dynamic-DNS service is involved: you own and manage the domain, so only its DNS zone has to live at Cloudflare.

> Status: revised 2026-12-13. The open-model landscape changes monthly. Model names, Hugging Face repo IDs, container tags and flags marked `VERIFY` must be checked before you deploy. Replace every placeholder (the `publicdomain.com` hostname, Spark IPs, secrets) with your own values. Nothing in this guide has been run on your hardware by the author: test every step on a quiet system first.

---

## Table of contents

- [1. Overview and architecture](#1-overview-and-architecture)
- [2. Choose your layout: three options](#2-choose-your-layout-three-options)
  - [2.1 Memory budget (the numbers every option is built on)](#21-memory-budget-the-numbers-every-option-is-built-on)
  - [2.2 Option 1: all three models on both Sparks, LiteLLM load-balances](#22-option-1-all-three-models-on-both-sparks-litellm-load-balances)
  - [2.3 Option 2: no load balancing, one big model on node 1, two models on node 2](#23-option-2-no-load-balancing-one-big-model-on-node-1-two-models-on-node-2)
  - [2.4 Option 3: combine both Sparks into 256 GB](#24-option-3-combine-both-sparks-into-256-gb)
  - [2.5 Is the dedicated cable between the two nodes advisable?](#25-is-the-dedicated-cable-between-the-two-nodes-advisable)
  - [2.6 Side-by-side comparison and recommendation](#26-side-by-side-comparison-and-recommendation)
  - [2.7 Realistic performance expectations](#27-realistic-performance-expectations)
  - [2.8 Licences](#28-licences)
- [3. Prerequisites and firewall matrix](#3-prerequisites-and-firewall-matrix)
- [4. How the single docker-compose.yml works](#4-how-the-single-docker-composeyml-works)
- [5. Serving the models with NVIDIA vLLM (NGC)](#5-serving-the-models-with-nvidia-vllm-ngc)
  - [5.1 Why the NVIDIA NGC vLLM container](#51-why-the-nvidia-ngc-vllm-container)
  - [5.2 Log in to NGC and pin the image](#52-log-in-to-ngc-and-pin-the-image)
  - [5.3 How the compose file loads one model per process](#53-how-the-compose-file-loads-one-model-per-process)
  - [5.4 Flags that give the best out-of-the-box performance](#54-flags-that-give-the-best-out-of-the-box-performance)
  - [5.5 How vLLM and LiteLLM work together](#55-how-vllm-and-litellm-work-together)
  - [5.6 Model-loading checklist and verification](#56-model-loading-checklist-and-verification)
- [Step 1: Prepare both Sparks](#step-1-prepare-both-sparks)
- [Step 2: Download the models](#step-2-download-the-models)
- [Step 3: Connect the cable (Option 3; optional for the others)](#step-3-connect-the-cable-option-3-optional-for-the-others)
- [Step 4: Prepare the gateway VM and generate the secrets](#step-4-prepare-the-gateway-vm-and-generate-the-secrets)
- [Step 5: Start the models on the Sparks](#step-5-start-the-models-on-the-sparks)
- [Step 6: Register the app in Entra ID](#step-6-register-the-app-in-entra-id)
- [Step 7: Publish on your public domain (outbound-only tunnel)](#step-7-publish-on-your-public-domain-outbound-only-tunnel)
- [Step 8: Start the gateway and configure Open WebUI](#step-8-start-the-gateway-and-configure-open-webui)
  - [8.1 Test the model chain first](#81-test-the-model-chain-first)
  - [8.2 Start everything](#82-start-everything)
  - [8.3 First sign-in](#83-first-sign-in)
  - [8.4 Verify the connection and models](#84-verify-the-connection-and-models)
  - [8.5 Limit who can use the heavy models](#85-limit-who-can-use-the-heavy-models)
  - [8.6 Disable the local password form (after everything works)](#86-disable-the-local-password-form-after-everything-works)
- [Step 9: Deploy to laptops and iPhones with Intune](#step-9-deploy-to-laptops-and-iphones-with-intune)
- [Step 10: Test and verify](#step-10-test-and-verify)
  - [Option 1 (load balancing)](#option-1-load-balancing)
  - [Option 2 (dedicated nodes)](#option-2-dedicated-nodes)
  - [Option 3 (pooled)](#option-3-pooled)
- [Step 11: Hardening and operations](#step-11-hardening-and-operations)
- [Troubleshooting](#troubleshooting)
- [Alternatives](#alternatives)
- [Appendix A: Optional hard failover with HAProxy (Option 1)](#appendix-a-optional-hard-failover-with-haproxy-option-1)
- [Appendix B: Changes from the previous version](#appendix-b-changes-from-the-previous-version)
- [References](#references)
- [License](#license)

---

## 1. Overview and architecture

```mermaid
flowchart LR
  subgraph Clients
    L["Intune laptop<br/>Edge/Chrome web app"]
    P["Managed iPhone<br/>Open MobileUI"]
  end
  CF["Cloudflare edge<br/>ai.publicdomain.com"]
  EN[("Microsoft Entra ID")]

  subgraph VM["Ubuntu 24.04 VM 192.168.168.125"]
    CT["cloudflared<br/>outbound tunnel"]
    OW["Open WebUI"]
    LL["LiteLLM proxy"]
    PG[("PostgreSQL")]
  end

  SP["Spark A + Spark B<br/>NVIDIA vLLM (NGC), layout depends on Option 1, 2 or 3"]

  L --> CF
  P --> CF
  CF --> CT --> OW --> LL --> SP
  OW -. OIDC .-> EN
  L -. sign-in .-> EN
  OW --- PG
  LL --- PG
```

**Request path:** user → Cloudflare → tunnel → Open WebUI → LiteLLM → NVIDIA vLLM (NGC) on a Spark.
Users and mobile apps only ever talk to Open WebUI. LiteLLM and vLLM are never exposed publicly.

| Public alias (LiteLLM) | Served by vLLM as | vLLM port | Purpose |
|---|---|---|---|
| `deep-thinking` | `thinking` | 8001 | Slow, thorough reasoning |
| `coding` | `coding` | 8002 | Code generation, agentic coding |
| `everyday` | `everyday` | 8003 | Fast general assistant for everybody |

The vLLM names `thinking`, `coding` and `everyday` are neutral on purpose: swapping a model later only means changing a Hugging Face repo ID in `.env`.

---

## 2. Choose your layout: three options

### 2.1 Memory budget (the numbers every option is built on)

| Item | Value |
|---|---|
| Memory per Spark | 128 GB unified, about **121.6 GiB** addressable |
| Safe budget per Spark | about **0.85** of that = **~103 GiB** (the rest is OS, CUDA context, page cache) |
| Two Sparks linked by the cable | 256 GB, about 243 GiB addressable, **~206 GiB** safe budget |
| Memory bandwidth per Spark | about 273 GB/s: this, not capacity, limits token speed |

On unified memory, running out of host RAM and running out of GPU memory are the same event, so do not push the `--gpu-memory-utilization` fractions higher than the presets.

### 2.2 Option 1: all three models on both Sparks, LiteLLM load-balances

```mermaid
flowchart LR
  LL["LiteLLM<br/>least-busy + retries"] --> A["Spark A<br/>thinking · coding · everyday"]
  LL --> B["Spark B<br/>thinking · coding · everyday"]
```

Every Spark permanently holds **all three** models, so the three together (weights plus KV cache) must fit in one node. LiteLLM has two deployments per alias and spreads requests with `least-busy`; when one fails it retries on the other and skips the failed one for 15 seconds.

| Role | Model (per Spark) | Weights (NVFP4, approx.) | `--gpu-memory-utilization` |
|---|---|---|---|
| Deep thinking | **Qwen3.8-27B** (dense, 262k context, thinking mode, Apache 2.0) | ~21 GB | 0.22 |
| Coding | **Qwen3-Coder-Next 80B-A3B** (MoE, community GB10 NVFP4 quant) | ~46 GB | 0.42 |
| Everyday | **Qwen3.6-35B-A3B** (MoE, multimodal) | ~22 GB | 0.21 |
| **Total** | | **~89 GB** (~83 GiB) | **0.85** |

- **Capacity:** both Sparks serve every alias, so you get about twice the concurrent capacity of a single node for all three roles.
- **Failover:** if a Spark dies, the other already holds all three models and keeps answering, only slower. Requests that were mid-stream on the dead node are lost and must be resent.
- **Trade-off:** the deep-thinking model is limited to what fits next to the other two (a 27B dense model), and each node splits its 273 GB/s over three models.
- **Weak spot:** if a node loses power abruptly, the first requests sent to it can hang until the `stream_timeout` in the LiteLLM config expires (60 to 300 s) before LiteLLM retries on the other node. [Appendix A](#appendix-a-optional-hard-failover-with-haproxy-option-1) shows how to remove that with HAProxy.

### 2.3 Option 2: no load balancing, one big model on node 1, two models on node 2

```mermaid
flowchart LR
  LL["LiteLLM<br/>one backend per alias"] -->|deep-thinking| A["Spark A<br/>one large model"]
  LL -->|coding + everyday| B["Spark B<br/>coding + everyday"]
```

| Spark | Role | Model | Weights | `--gpu-memory-utilization` |
|---|---|---|---|---|
| A | Deep thinking | **Qwen3.8-Flash-Next** (125B MoE, ~6B active, plus a 51B n-gram table; 262k context) | 76.5 GiB NVFP4 in memory + 47.7 GiB table read from NVMe | 0.78 |
| B | Coding | **Qwen3-Coder-Next 80B-A3B** | ~46 GB | 0.52 |
| B | Everyday | **Qwen3.6-35B-A3B** | ~22 GB | 0.33 |

- **Why Flash-Next:** it is the largest strong model that runs on one Spark in 4-bit (community recipe: 76.5 GiB weights + 17 GiB FP8 KV cache at 262k context). Third parties report 42 to 50 tokens/s single stream, which is roughly **3 to 4× faster than the dense 27B** without speculative decoding.
- **Why Coder-Next + Qwen3.6-35B-A3B on node B:** they are the fastest strong models in their class (MoE with ~3B active parameters), and with a whole node to themselves they get much more KV cache and concurrency than in Option 1. A larger coder would not leave room for the everyday model.
- **Failover:** none, and no load balancing. LiteLLM is configured with a graceful fallback: if the deep-thinking or coding backend is down, requests are answered by the `everyday` model instead (users get a weaker answer, not an error). Spark B is a single point of failure for coding and everyday for all 700 users.
- **Caveats you must accept:**
  - The Flash-Next NVFP4 recipe is **not stock vLLM**: it pins a vLLM nightly and bind-mounts nine patched Python files, cold start is about 13 minutes, and it may break when the nightly moves. Pin and review it (see [Step 2](#step-2-download-the-models)).
  - Its licence is **Qwen Community License 1.0**, not Apache 2.0 (see [2.8](#28-licences)).
  - Safer alternatives for the Spark A slot: **Qwen3.8-27B** (stock, Apache 2.0, ~21 GB) or **GLM-5.3-Flash** (MIT licence, the best independently measured coding/agent score among models that fit one Spark, but only as a 2-bit GGUF of 108.7 GB on llama.cpp at roughly 15 to 24 tokens/s). GLM-5.3-Flash needs a llama.cpp service that this compose file does not contain.

### 2.4 Option 3: combine both Sparks into 256 GB

```mermaid
flowchart LR
  LL["LiteLLM<br/>one backend per alias"] -->|deep-thinking| H["Spark A<br/>pooled model head"]
  LL -->|coding| H
  LL -->|everyday| W["Spark B<br/>everyday"]
  H <-->|"QSFP cable 200 Gb/s, Ray + NCCL"| W
```

The cable lets vLLM shard **one** model over both Sparks (tensor parallel 2), so the model can be larger than 128 GB. Two Sparks hold about 206 GiB safely. These are the free models that need the pool:

| Model | Size | Licence | Fits the pool alone | Fits next to two other models |
|---|---|---|---|---|
| GLM-5.3-Flash, NVFP4 (NVIDIA build) | 204.4 GB | MIT | yes | **no** |
| DeepSeek V4.1 Flash, Q4_K_M | ~225 GB | MIT | barely | **no** |
| DeepSeek V4 Flash 0731, 4-bit | 155 to 168 GB | check the card | yes | **no** |
| **Qwen3-235B-A22B, NVFP4** | 134.1 GB (~125 GiB) | Apache 2.0 | yes | **yes** |

Several of these ship as GGUF (llama.cpp) builds; this compose file serves vLLM-compatible checkpoints only. Because you asked for three models at the same time, the pool has to hold all of them. The giant models above would leave almost nothing for the other two, so the preset is:

| Role | Model | Where | Memory |
|---|---|---|---|
| Deep thinking | **Qwen3-235B-A22B** NVFP4, sharded over both Sparks | Spark A (head) + Spark B (worker) | 0.60 of each node (~62 GiB weights per node + KV cache) |
| Coding | **Qwen3.8-27B** NVFP4 | Spark A | 0.25 |
| Everyday | **Qwen3.6-35B-A3B** NVFP4 | Spark B | 0.25 |

- **Honest assessment:** this is the most complex and most fragile layout. A 235B-class model from 2025 is not necessarily better than Option 2's newer Flash-Next, and the second Spark adds capacity more than speed: one third-party test measured only **+24.5 % decode speed** when a second Spark was added for the same model. It is the right choice only if you specifically need a 200B+ class model.
- **Failover:** none. If either Spark, the cable or one NIC fails, `deep-thinking` is down (LiteLLM falls back to `everyday` if Spark B is up). If Spark B fails, `everyday` is down.
- **If you are willing to run only two models** the pool is better used on one giant model (for example GLM-5.3-Flash 4-bit or DeepSeek V4 Flash) plus one small model. That is a different compose profile and is not included here.
- The Ray/NCCL multi-node settings in this guide follow vLLM's generic multi-node pattern. NVIDIA's own two-Spark playbook and the community `spark-vllm-docker` project are the reference for the cluster launch; **expect to tune it on your hardware**.

### 2.5 Is the dedicated cable between the two nodes advisable?

Each Spark has two QSFP ports (ConnectX-7, up to 200 Gb/s each, **Ethernet only**). Two Sparks can be linked directly with one cable, no switch. NVIDIA lists these approved cables: **Amphenol NJAAKK-N911** (0.4 m; NJAAKK0006 is the 0.5 m version) and **Luxshare LMTQF022-SD-R** (0.4 m). Use a cable rated for at least 200 Gb/s; a faster cable gives nothing because the port is capped at 200 Gb/s. Check the approved-cable list in Dell's documentation for your exact Dell GB10 model.

| | Needed for the models to run? | What the cable would give you | Verdict |
|---|---|---|---|
| **Option 1** | **No.** Both Sparks work independently; LiteLLM talks to each over the normal LAN. | Faster model copy (90 GB: about 14 minutes over 1 GbE, a couple of minutes over the cable). No effect on failover or request speed. | **Optional.** Not worth buying for Option 1 alone, but cheap if you want to keep the door open for Option 3. If you install it, keep user and management traffic on the normal LAN. |
| **Option 2** | **No.** The two nodes never talk to each other. | Same as Option 1: faster one-time model copy only. | **Optional / not advisable as a purchase.** Nothing in this layout uses the cable at run time. |
| **Option 3** | **Yes, mandatory.** Tensor parallelism exchanges data between the two nodes for every generated token; over a 1 or 10 GbE LAN it is unusably slow. | The whole point: one 256 GB pool, RDMA (RoCE) between the nodes. | **Required.** Direct cable, short (0.4 to 0.5 m, so the Sparks sit side by side). It also adds a single point of failure (cable, port, NIC). |

Notes for Option 3: configure the cable network with a private subnet that is used nowhere else ([Step 3](#step-3-connect-the-cable-option-3-optional-for-the-others)), set MTU 9000, and never route user traffic over it. Do not expect a single `iperf3` TCP stream to reach 200 Gb/s.

### 2.6 Side-by-side comparison and recommendation

| | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Load balancing | Yes (LiteLLM) | No | No |
| Survives loss of one Spark | **Yes**, slower | No (fallback to `everyday` if A dies; B is critical) | No |
| Deep-thinking model | Qwen3.8-27B (dense, ~12 to 25 tok/s) | **Qwen3.8-Flash-Next** (125B MoE, ~42 to 50 tok/s) | Qwen3-235B-A22B (pooled, roughly 20 to 25 tok/s, unverified) |
| Coding model | Qwen3-Coder-Next | Qwen3-Coder-Next (more KV cache and concurrency) | Qwen3.8-27B |
| Everyday model | Qwen3.6-35B-A3B | Qwen3.6-35B-A3B (more concurrency) | Qwen3.6-35B-A3B |
| Cable | Optional | Optional | **Required** |
| Complexity | Low | Medium (patched recipe on Spark A) | **High** |
| Stock, supported software | Yes | No (Spark A recipe) | Mostly (Ray multi-node) |

**Recommendation.** For ~700 users, start with **Option 1** if uptime matters more than the last bit of deep-thinking quality: it is the only layout that keeps all three functions alive when a node fails. Choose **Option 2** if the quality of the deep-thinking model matters most and you accept that Spark B is a single point of failure (keep Option 1's model set ready to start on Spark A as an emergency plan; model loading takes several minutes). Choose **Option 3** only for a specific need for a 200B+ class model.

### 2.7 Realistic performance expectations

The numbers below are third-party measurements of one model running alone on one Spark (sources in [References](#references)); with several models sharing 273 GB/s expect clearly less.

| Alias | Single-stream speed | Notes |
|---|---|---|
| `everyday` (Qwen3.6-35B-A3B NVFP4) | about 80 to 120 tok/s (120 measured with MTP drafting on 2026-12-03) | Hundreds of tok/s aggregate at 64 streams. Fine for the whole company |
| `coding` (Qwen3-Coder-Next NVFP4) | about 65 to 85 tok/s | Good for agentic coding for tens of developers |
| `deep-thinking`, Qwen3.8-27B | 12.4 tok/s, 25.6 with MTP drafting | Dense 27B is bandwidth-bound. Long reasoning chains take minutes |
| `deep-thinking`, Qwen3.8-Flash-Next | 41.7 to 50 tok/s single stream; 148 tok/s aggregate over 8 streams, 258 over 32 (SGLang) | Reported by others, not reproduced by the author |

With 700 users you will not have 700 concurrent requests; plan for roughly 20 to 60 at peak. Give `everyday` to everybody and restrict `deep-thinking` and `coding` to groups ([Step 8](#step-8-start-the-gateway-and-configure-open-webui)).

### 2.8 Licences

| Model | Licence | What to check |
|---|---|---|
| Qwen3.8-27B | Apache 2.0 | Fine for internal use |
| Qwen3-Coder-Next | Apache 2.0 base model (per the previous version of this guide, verify); the NVFP4 build is a **community** quant | Pin the commit hash, review the repo |
| Qwen3.6-35B-A3B | Not verified here | Check the card of the NVFP4 build you use |
| Qwen3-235B-A22B | Apache 2.0 | |
| **Qwen3.8-Flash-Next** | **Qwen Community License 1.0** | A "Model as a Service" or "AI Work Assistant" business needs a separate licence from Qwen. The licence text exempts internal use that does not make the model, its outputs or capabilities available to third parties. Read the LICENSE file of the exact checkpoint and ask your legal team if answers reach external parties |

---

## 3. Prerequisites and firewall matrix

**Hardware and software**

- 2× Dell GB10 Spark nodes with DGX OS (Ubuntu-based), Docker and the NVIDIA container runtime (shipped with DGX OS), static IPs. Option 3 additionally needs **one QSFP cable** (see 2.5).
- 1× Ubuntu 24.04 VM on VMware: 8 vCPU, 16 GB RAM, 100 GB disk, VMXNET3, HA enabled.
- **Docker Engine with Compose v2.23 or newer** on all three hosts (the compose file uses inline `configs` and `depends_on ... required: false`). Check with `docker compose version`.
- Entra ID tenant with Intune. Entra ID P1 (or higher) is needed for group-based app assignment and Conditional Access.
- **Your own managed public domain** (`publicdomain.com` in this guide), with an `ai` host or a name of your choice. **No DuckDNS, no dynamic-DNS updater, no free subdomain service**: because you own the domain, you only need the hostname to resolve. This guide keeps its DNS zone on **Cloudflare** (free plan is enough), because the outbound tunnel in [Step 7](#step-7-publish-on-your-public-domain-outbound-only-tunnel) is a Cloudflare Tunnel and therefore needs the zone there. If the zone must stay at your registrar, read [Alternatives](#alternatives) first.
- An **NVIDIA NGC account and API key** (free) to pull the vLLM container from `nvcr.io`. Create a read-only key at <https://org.ngc.nvidia.com/setup/api-keys>; the login command is in [section 5.2](#52-log-in-to-ngc-and-pin-the-image).
- A Hugging Face account/token if a model repo requires one.

**Example addressing (change to yours)**

| Host | Address |
|---|---|
| Ubuntu VM (gateway) | `192.168.168.125` |
| Spark A | `192.168.168.131` |
| Spark B | `192.168.168.132` |
| Cable network (Option 3 only) | Spark A `10.77.0.1`, Spark B `10.77.0.2`, subnet `10.77.0.0/24` |

**Firewall rules**

| From | To | Port | Purpose |
|---|---|---|---|
| VM | Spark A, Spark B | TCP 8001-8003 | vLLM API |
| Spark A ↔ Spark B (cable network, Option 3) | each other | all | Ray, NCCL, RDMA; no firewall between them |
| Admin PC | VM | TCP 22 | SSH |
| VM | Cloudflare (`region1.v2.argotunnel.com`, `region2.v2.argotunnel.com`) | TCP+UDP 7844 | Tunnel (outbound only) |
| VM | `login.microsoftonline.com`, `graph.microsoft.com` | TCP 443 | Open WebUI token exchange with Entra |
| VM | `download.docker.com`, `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com`, `ghcr.io` | TCP 443 | Install and pull images |
| VM, Sparks | `archive.ubuntu.com`, `security.ubuntu.com` | TCP 80/443 | OS updates |
| Sparks | `huggingface.co` and `*.hf.co`, `nvcr.io` or the registry of your vLLM image | TCP 443 | One-time model and image download (can be blocked afterwards) |
| Internet | VM | **none** | Nothing inbound is required |

If UDP 7844 is blocked, run `cloudflared` with `--protocol http2` (TCP 7844).

---

## 4. How the single docker-compose.yml works

The same `docker-compose.yml` is copied to the VM and to both Sparks. Each host has its own `.env` whose `COMPOSE_PROFILES` line selects the services to run. Config files (Postgres init script, LiteLLM configs) are embedded in the compose file, so there is nothing else to copy.

| Host | `COMPOSE_PROFILES` | Services started |
|---|---|---|
| Gateway VM, Option 1 | `gateway-lb` | `postgres`, `litellm-lb`, `litellm-bootstrap`, `open-webui`, `cloudflared` |
| Gateway VM, Options 2 and 3 | `gateway-single` | `postgres`, `litellm-single`, `litellm-bootstrap`, `open-webui`, `cloudflared` |
| Spark A and B, Option 1 | `opt1` | `coding`, `thinking`, `everyday` |
| Spark A, Option 2 | `opt2-node1` | `thinking` |
| Spark B, Option 2 | `opt2-node2` | `coding`, `everyday` |
| Spark A, Option 3 | `opt3-node-a` | `pooled-head`, `coding` |
| Spark B, Option 3 | `opt3-node-b` | `pooled-worker`, `everyday` |

**Secrets and how they are created**

| Variable | Where | How |
|---|---|---|
| `POSTGRES_PASSWORD`, `LITELLM_DB_PASSWORD`, `OPENWEBUI_DB_PASSWORD` | VM | generated by `make-env.sh` |
| `LITELLM_MASTER_KEY`, `LITELLM_SALT_KEY`, `WEBUI_SECRET_KEY` | VM | generated |
| `OPENWEBUI_LITELLM_KEY` | VM | generated, and **registered in LiteLLM automatically** by the `litellm-bootstrap` container (no manual key copy any more) |
| `VLLM_API_KEY` | VM and both Sparks | generated on the VM; you pass the same value to `make-env.sh` on each Spark |
| `MICROSOFT_CLIENT_ID`, `MICROSOFT_TENANT_ID`, `MICROSOFT_CLIENT_SECRET` | VM | **manual**, from the Entra portal (Step 6) |
| `CLOUDFLARE_TUNNEL_TOKEN` | VM | **manual**, from the Cloudflare portal (Step 7) |
| `HF_TOKEN` | the Spark you download on | manual, only if a repo needs it; not stored in `.env` |

`.env` files are written with mode `600`. **Never commit a `.env` to GitHub**; add `.env` to your `.gitignore`.

---

## 5. Serving the models with NVIDIA vLLM (NGC)

vLLM is the process that actually **loads the weights and generates tokens**. Every model in this guide runs as its own `vllm serve` process with the OpenAI-compatible API on a fixed port. LiteLLM never loads a model; it forwards to these servers. This section explains the NVIDIA container, the flags that matter on a GB10, and the exact contract between vLLM and LiteLLM.

### 5.1 Why the NVIDIA NGC vLLM container

Use NVIDIA's own NGC image rather than a generic `vllm/vllm-openai` tag or a hand-built image:

| Item | Detail |
|---|---|
| Image | `nvcr.io/nvidia/vllm:26.11-py3` (latest tag on NGC, updated 2026-11-17, 10.8 GB compressed; pin by digest in `.env`) |
| Registry | `nvcr.io`; needs a free NGC API key and `docker login` (5.2) |
| Architecture | Multi-arch, including the **aarch64** build the GB10 needs. The image is signed |
| Inside the image | vLLM source in `/opt/vllm`, installed into the container's Python 3.12 (`/usr/local/lib/python3.12/dist-packages/vllm`), plus CUDA, cuBLAS, cuDNN, NCCL, DALI and PyTorch. Nothing to compile or install on the Spark |
| Multi-node | Supported, so the same image can do the Ray tensor-parallel model in Option 3 |
| DGX Spark notes | NVIDIA documents dropping the page cache before start if vLLM runs out of memory on DGX Spark / Jetson Thor, and ships `/workspace/README.md` inside the image with image-specific notes |

Why it beats a random tag:

- The CUDA, PyTorch and **NCCL** versions are validated together, and NCCL is the part that matters for the two-node model in Option 3.
- The image is signed, so you can verify it was not altered.
- You get NVIDIA's fixes for Blackwell-class GPUs without building vLLM yourself.

Do not mix up the two layers:

| Layer | Product | Owns |
|---|---|---|
| Inference engine | **NVIDIA vLLM** | Weights, tokenizer, KV cache, continuous batching, CUDA graphs, `/v1/*` API, `--api-key` |
| Gateway | **LiteLLM** | Public aliases, multiple deployments per alias, routing, retries, cooldowns, fallbacks, virtual keys, budgets, spend logs |

### 5.2 Log in to NGC and pin the image

Run this on **each Spark**, once. `$oauthtoken` is a literal user name, not a shell variable, so keep the single quotes.

```bash
# 1. Create a read-only API key at https://org.ngc.nvidia.com/setup/api-keys, then:
read -rsp 'NGC API key: ' NGC_API_KEY && echo
printf '%s' "$NGC_API_KEY" | docker login nvcr.io --username '$oauthtoken' --password-stdin
unset NGC_API_KEY

# 2. Pull the image
docker pull nvcr.io/nvidia/vllm:26.11-py3

# 3. Verify architecture, digest and that the vllm CLI exists
docker image inspect nvcr.io/nvidia/vllm:26.11-py3 --format '{{.Architecture}}  {{index .RepoDigests 0}}'
docker run --rm --gpus all --entrypoint vllm nvcr.io/nvidia/vllm:26.11-py3 --version
```

Expected: `arm64`, a `@sha256:...` digest, and a vLLM version. Then pin **that digest** in every `.env` that references the image:

```bash
VLLM_IMAGE=nvcr.io/nvidia/vllm@sha256:PASTE_THE_DIGEST
```

`make-env.sh` uses `nvcr.io/nvidia/vllm:26.11-py3` as its default; swap in the digest after your tests. `docker login` credentials are stored per host in `~/.docker/config.json`, so repeat the login on the VM only if the VM itself pulls a vLLM image (it does not by default, but Option 2 on Spark A uses its own recipe image).

> If `--entrypoint vllm ... --version` fails, the console script is not on `PATH` in your tag. The container still ships the server: replace `vllm serve` in the compose command with `python3 -m vllm.entrypoints.openai.api_server` (same flags). NVIDIA's own catalog example uses the module form.

### 5.3 How the compose file loads one model per process

The `x-vllm` block in `docker-compose.yml` is shared by every model service. Each service then supplies one command. For the everyday model it resolves to:

```bash
vllm serve nvidia/Qwen3.6-35B-A3B-NVFP4 \
  --served-model-name=everyday \
  --host=0.0.0.0 --port=8003 \
  --api-key="$VLLM_API_KEY" \
  --gpu-memory-utilization=0.21 \
  --max-model-len=65536 \
  --max-num-seqs=48 \
  --kv-cache-dtype=fp8 \
  --reasoning-parser=qwen3 --enable-auto-tool-choice --tool-call-parser=qwen3_coder
```

and it is started with `network_mode: host`, so the port is visible on the Spark itself (not inside a Docker bridge). That is deliberate: `ufw` only filters host-networked ports.

One process per model, one port per process:

| Service | `--served-model-name` | Port | Runs on | Profile(s) |
|---|---|---|---|---|
| `thinking` | `thinking` | 8001 | Spark A (Options 1 and 2) | `opt1`, `opt2-node1` |
| `coding` | `coding` | 8002 | both Sparks (1), Spark B (2), Spark A (3) | `opt1`, `opt2-node2`, `opt3-node-a` |
| `everyday` | `everyday` | 8003 | both Sparks (1), Spark B (2 and 3) | `opt1`, `opt2-node2`, `opt3-node-b` |
| `pooled-head` / `pooled-worker` | `thinking` | 8001 on the head only | both Sparks together (3) | `opt3-node-a` / `opt3-node-b` |

Each process **measures free memory when it starts**, which is why the compose file starts them one after another (`depends_on` with `condition: service_healthy`). On a Spark, "GPU memory" and "host memory" are the same pool, so a container that starts too early sees less free memory and either reserves less KV cache or fails.

### 5.4 Flags that give the best out-of-the-box performance

Most current vLLM releases already default to the fast path: the V1 engine, CUDA graphs plus `torch.compile`, chunked prefill, prefix caching and continuous batching (check `vllm serve --help` for your pinned tag). On a Spark the wins come from **right-sizing memory and concurrency**, not from exotic flags.

| Flag | Value in this guide | What it does and why it matters on a GB10 |
|---|---|---|
| `--gpu-memory-utilization` | 0.22 / 0.42 / 0.21 (Option 1), 0.52 / 0.33 (Option 2 B), 0.60 / 0.25 / 0.25 (Option 3) | Fraction of **unified** memory reserved for weights, KV cache and activations. Overrunning it does not raise a clean CUDA error, it freezes the node. Keep the presets |
| `--max-model-len` | 131072 (thinking, coding), 65536 (everyday), 262144 (Flash-Next) | Context per sequence and the **single biggest KV-cache consumer**: halving it roughly doubles how many sequences fit. Lower this before you lower concurrency |
| `--max-num-seqs` | 16 / 16 / 48 (Option 1), 32 / 64 (Option 2 B), 8 (Flash-Next) | How many requests the scheduler keeps in flight. Set it at or below the "maximum concurrency" that vLLM prints at start-up |
| `--max-num-batched-tokens` | unset (engine default) | Tokens per scheduler step. Raising it (for example 8192 or 16384) helps prefill-heavy traffic, at the cost of activation memory. `VERIFY` the default in your tag before changing it |
| `--kv-cache-dtype=fp8` | on | Halves KV-cache bytes versus bf16, so roughly doubles concurrency at equal context. Already in the compose file and worth keeping |
| Prefix caching / chunked prefill | left on | Reuses the KV cache for shared system prompts and speeds up long prompts. In current releases both are on by default; do not disable them for chat |
| CUDA graphs / `torch.compile` | left on | Do **not** pass `--enforce-eager`; it disables graphs and costs a large share of decode speed |
| `--enable-auto-tool-choice --tool-call-parser` | on for all three | Function calling. The parser must match the model family (`qwen3_coder`, `hermes`); a wrong parser returns tool calls as plain text |
| `--reasoning-parser=qwen3` | on for thinking-capable models | Splits thinking tokens from the answer so Open WebUI shows them correctly |
| `--speculative-config` | off until stable | MTP / DFlash drafting is the one change that roughly doubles the dense 27B. Add it only after the baseline works |
| `--trust-remote-code` | only if the model card requires it | Loading arbitrary model code from a repo is a supply-chain decision, not a performance flag |
| `--served-model-name` | fixed alias | The name LiteLLM calls. Change it only together with the LiteLLM config |

Environment variables that matter (all already handled by the compose file or `.env`):

| Variable | Where | Purpose |
|---|---|---|
| `HF_HOME=/models` | every vLLM service | Points the Hugging Face cache at the mounted model directory |
| `HF_HUB_OFFLINE=1` | every vLLM service | Never phones home at start-up; models are pre-downloaded |
| `VLLM_API_KEY` | VM and both Sparks | Must be the **same value** as `--api-key` and as LiteLLM's `api_key` |
| `VLLM_NVFP4_GEMM_BACKEND=marlin`, `VLLM_MARLIN_USE_ATOMIC_ADD=1` | community NVFP4 builds (Coder-Next) | Enables the fast FP4 GEMM path for that quant. Harmless for models that do not need it; `VERIFY` against the model card |
| `VLLM_ALLOW_LONG_MAX_MODEL_LEN=1` | only if you exceed the model's native context | Removes vLLM's safety check. Use deliberately |
| `VLLM_ATTENTION_BACKEND` | leave unset | vLLM picks the best backend for the GPU. Set it (for example `FLASHINFER`) only if the logs show a poor choice |
| `VLLM_HOST_IP`, `NCCL_SOCKET_IFNAME`, `GLOO_SOCKET_IFNAME`, `NCCL_IB_HCA` | Option 3 only | Binds Ray/NCCL to the QSFP cable instead of the LAN |

Measure instead of guessing. The start-up log prints the KV-cache size and the concurrency it can support:

```bash
docker logs vllm-everyday 2>&1 | grep -Ei 'kv cache|maximum concurrency|graph|compile|startup complete'
```

Read the line that says how many concurrent requests fit at your `--max-model-len`, then set `EVERYDAY_SEQS` (or the matching `*_SEQS`) to that number. If the reported concurrency is far above your setting, raise the setting; if it is below, lower `--max-model-len` or the number of items per prompt first. Never raise `--gpu-memory-utilization` to "make it fit": on unified memory that ends in a frozen Spark.

### 5.5 How vLLM and LiteLLM work together

```mermaid
flowchart LR
  C["Browser or mobile app"] --> OW["Open WebUI"]
  OW -->|"one key, alias names"| LL["LiteLLM :4000"]
  LL -->|"openai/thinking"| T["vLLM :8001<br/>thinking"]
  LL -->|"openai/coding"| K["vLLM :8002<br/>coding"]
  LL -->|"openai/everyday"| E["vLLM :8003<br/>everyday"]
```

Three rules make the two fit together. Break any of them and you get a `404` or `401`, not a wrong answer:

1. **The alias must match.** LiteLLM's `model: openai/<name>` must equal vLLM's `--served-model-name`. vLLM rejects any other model name.
2. **The key must match.** LiteLLM's `api_key: os.environ/VLLM_API_KEY` must equal the Spark's `--api-key`, and the value must be identical on the VM and both Sparks.
3. **The base URL ends in `/v1`.** `api_base: http://<spark-ip>:<port>/v1`, with the port of that specific model.

| LiteLLM alias | LiteLLM `model:` | `api_base` |
|---|---|---|
| `deep-thinking` | `openai/thinking` | `http://<spark>:8001/v1` |
| `coding` | `openai/coding` | `http://<spark>:8002/v1` |
| `everyday` | `openai/everyday` | `http://<spark>:8003/v1` |

The relevant LiteLLM fragment (full configs are in section 4):

```yaml
model_list:
  - model_name: everyday
    litellm_params:
      model: openai/everyday
      api_base: http://192.168.168.132:8003/v1
      api_key: os.environ/VLLM_API_KEY
      timeout: 600
      extra_body: { chat_template_kwargs: { enable_thinking: false } }
```

What each layer adds, and why both are worth keeping:

| Behaviour | vLLM alone | With LiteLLM in front |
|---|---|---|
| Two Sparks for one alias | One port per node; clients must pick | One alias, two deployments, `least-busy` routing |
| A node dies | Client sees a connection error | Retry on the other deployment, cooldown, or fallback to `everyday` |
| Per-user access | One shared key | Virtual keys, models list per key, budgets |
| Usage reporting | Request logs | Spend and request metadata in PostgreSQL |
| Model swap | Restart a container | Change the alias target without touching Open WebUI |

The same request body works at both layers; only the port and the key change:

```bash
# A) Direct to vLLM, on the Spark
curl -s http://127.0.0.1:8003/v1/chat/completions \
  -H "Authorization: Bearer $VLLM_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"everyday","messages":[{"role":"user","content":"Say hello in Dutch."}],"max_tokens":64}'

# B) The same body through LiteLLM, on the VM
curl -s http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" \
  -d '{"model":"everyday","messages":[{"role":"user","content":"Say hello in Dutch."}],"max_tokens":64}'
```

If A works and B fails, the fault is in the LiteLLM config or the key. If A fails, the fault is in vLLM, the model files or the memory settings. That split is the fastest way to debug the chain.

### 5.6 Model-loading checklist and verification

Do these in order on each Spark; a failure early is much cheaper than a host freeze later.

- [ ] `docker login nvcr.io` succeeded and `docker pull` finished
- [ ] `VLLM_IMAGE` is pinned (tag or digest) in that Spark's `.env`
- [ ] `/opt/models` is readable by the container and `HF_HUB_OFFLINE=1` is set
- [ ] Containers start **sequentially** (the compose `depends_on` order already does this)
- [ ] Logs show `Application startup complete` (not a repeated restart)
- [ ] `curl -sf http://127.0.0.1:<port>/health` returns `200`
- [ ] `/v1/models` lists the alias you expect
- [ ] The KV-cache line reports concurrency at or above your `*_SEQS`
- [ ] `free -g` still shows headroom (roughly 10 % of the node) after all models are loaded
- [ ] LiteLLM answers for the same alias (5.5)

Rough first-load times on a Spark (local NVMe, already downloaded; expect longer on the very first pull or after a cold boot):

| Model | Approx. start |
|---|---|
| `everyday` (35B-A3B) | 2 to 4 minutes |
| `coding` (Coder-Next 80B-A3B) | 3 to 6 minutes |
| `thinking` (dense 27B) | 3 to 5 minutes |
| Option 2 Flash-Next | about 13 minutes (community recipe) |
| Option 3 pooled 235B | 15 to 25 minutes; the compose health check allows 25 |

If a model is killed during load, drop the page cache once (`sudo sh -c 'sync; echo 3 > /proc/sys/vm/drop_caches'`) and start it again on its own: `docker compose up -d <service>`.

---

## Step 1: Prepare both Sparks

Run on **both** Spark A and Spark B.

```bash
# 1. Update the OS (follow Dell/NVIDIA guidance for firmware and DGX OS updates)
sudo apt update && sudo apt full-upgrade -y
sudo reboot

# 2. Verify GPU + container runtime + Compose version
nvidia-smi
docker run --rm --gpus all ubuntu:24.04 nvidia-smi
docker compose version                      # must be v2.23 or newer

# 3. Create the model directory
sudo mkdir -p /opt/models && sudo chown "$USER":"$USER" /opt/models

# 4. Restrict the vLLM ports to the gateway VM only
sudo ufw allow OpenSSH
sudo ufw allow from 192.168.168.125 to any port 8001:8003 proto tcp
sudo ufw enable
```

The vLLM containers use **host networking** (`network_mode: host` in the compose file). This is deliberate: ports published by Docker bypass `ufw` completely, so the rule above would not protect them. With host networking `ufw` really applies.

Use **NVIDIA's NGC vLLM container**, `nvcr.io/nvidia/vllm:26.11-py3`. It is multi-arch (so it includes the aarch64 build the GB10 needs), signed, and bundles the CUDA, PyTorch and NCCL versions NVIDIA validated together. Log in to NGC and verify the pull as described in [section 5.2](#52-log-in-to-ngc-and-pin-the-image), then put the image reference (tag, or better the digest) in `.env` in Step 5. `VERIFY` the exact tag, then pin it. The December 2026 community benchmarks used vLLM builds from 0.26 up to 0.34 nightlies, so the model-specific numbers in [2.7](#27-realistic-performance-expectations) can differ from what your pinned container reports; measure on your hardware.

A community build such as `eugr/spark-vllm-docker` is the fallback if an NGC tag cannot see the GB10 after a driver upgrade, and Option 2's Spark A recipe brings its own patched image.

---

## Step 2: Download the models

Download once on Spark A, then copy to Spark B (saves bandwidth, and both nodes get identical files). Download only the models your option needs.

```bash
# On Spark A
python3 -m pip install --user -U "huggingface_hub[cli]"
export HF_HOME=/opt/models
# export HF_TOKEN=hf_xxx        # only if a repo requires it

# Options 1, 2 and 3: coding and everyday models
hf download saricles/Qwen3-Coder-Next-NVFP4-GB10        # coding ~46 GB (community NVFP4 quant for GB10). Options 1 and 2
hf download nvidia/Qwen3.6-35B-A3B-NVFP4                # everyday ~22 GB (VERIFY repo ID). Options 1, 2 and 3

# Option 1 (deep thinking) and Option 3 (coding): the dense 27B
hf download nvidia/Qwen3.8-27B-NVFP4                    # ~21 GB (VERIFY repo ID; alternatives: unsloth NVFP4, Qwen/Qwen3.8-27B-FP8)

# Option 3 only: the pooled model
hf download nvidia/Qwen3-235B-A22B-NVFP4                # ~134 GB (VERIFY repo ID)

du -sh /opt/models/hub/models--*

# Copy to Spark B (use the cable network in Option 3: rsync to 10.77.0.2)
rsync -a --info=progress2 /opt/models/ 192.168.168.132:/opt/models/
```

**Option 2, Spark A: Qwen3.8-Flash-Next.** There is no one-line download. Follow one community recipe end to end, it supplies the NVFP4 weights, the patched vLLM image and the serving flags:

- ai-muninn, part 45: <https://ai-muninn.com/en/blog/qwen38-flash-next-nvfp4-dgx-spark-vllm-recipe> (vLLM nightly, nine patched files, 76.48 GiB weights, 47.68 GiB n-gram table on NVMe, cold start ~13 minutes)
- GitHub: <https://github.com/tonyd2wild/Qwen3.8-Flash-Next-NVFP4-DGX-Spark>

Put the recipe's weights repo in `THINKING_MODEL`, its image in `THINKING_IMAGE`, and its flags in `THINKING_EXTRA` in Spark A's `.env` (Step 5). Make sure the NVMe holding the n-gram table is fast and large enough (50 GiB more).

Supply-chain hygiene (recommended for production):

- The coding model and the Flash-Next weights are **community** builds. Pin the exact Hugging Face commit hash, review the repo, keep an internal copy. An official but larger alternative is `Qwen/Qwen3-Coder-Next-FP8` (about 80 GB; does not fit the Option 1 memory plan).
- The Flash-Next recipe patches vLLM with community code: read the patches before you run them, and pin the image by digest.
- After downloading, vLLM runs offline (`HF_HUB_OFFLINE=1`, already set in the compose file).
- Check the licence on each model card before production use (see 2.8).

---

## Step 3: Connect the cable (Option 3; optional for the others)

Skip this step for Options 1 and 2 unless you want the faster model copy.

1. **Physically connect** one QSFP cable between one QSFP port of Spark A and one of Spark B. Turn each Spark so the back faces you, orient the cable with the pull-tab facing up, and push it in without force. The two ports are interchangeable.
2. **Configure the network.** The easy way is the **NVIDIA Sync Cluster Assistant**, which discovers the devices, applies the ConnectX-7 network settings, checks link performance and sets up SSH between the nodes (up to three Sparks directly cabled). Manual playbooks: *Connect Two Sparks* on build.nvidia.com/spark. If you prefer a manual setup, each QSFP port shows up as **two** Linux interfaces (for example `enp1s0f0np0` and `enP2p1s0f0np0` for the left port). Find them with `ibdev2netdev`, then give one a fixed address:

   ```yaml
   # /etc/netplan/40-cx7.yaml   (Spark A; on Spark B use 10.77.0.2/24)
   network:
     version: 2
     ethernets:
       enp1s0f0np0:               # VERIFY the interface name with ibdev2netdev
         addresses: [10.77.0.1/24]
         mtu: 9000
   ```

   ```bash
   sudo chmod 600 /etc/netplan/40-cx7.yaml && sudo netplan apply
   sudo ufw allow from 10.77.0.0/24            # cluster traffic between the Sparks
   ```
3. **Verify:**

   ```bash
   ping -c 3 -M do -s 8972 10.77.0.2            # from Spark A: jumbo frames must pass
   ibdev2netdev                                 # the cabled port must show (Up)
   ```

   If `ibdev2netdev` lists different names than `enp1s0f0np0` and `rocep1s0f0,roceP2p1s0f0`, change `CLUSTER_IFACE` and `NCCL_IB_HCA` in the Spark `.env` files (Step 5).

---

## Step 4: Prepare the gateway VM and generate the secrets

On `192.168.168.125`:

```bash
sudo apt update && sudo apt install -y ca-certificates curl gnupg ufw
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER" && newgrp docker

# Firewall: SSH only. Nothing else needs to be reachable (the tunnel is outbound).
sudo ufw allow OpenSSH && sudo ufw enable

mkdir -p ~/llm-platform && cd ~/llm-platform
docker compose version        # v2.23 or newer
```

Create `~/llm-platform/docker-compose.yml` with the content below. The **same file** goes on both Sparks (Step 5).

```yaml
# docker-compose.yml: ONE file for all three hosts (gateway VM, Spark A, Spark B).
# The role of a host is chosen with COMPOSE_PROFILES in that host's .env (written by make-env.sh):
#
#   Gateway VM  : gateway-lb       Option 1 (LiteLLM load-balances over both Sparks)
#                 gateway-single   Options 2 and 3 (one backend per model alias)
#   Spark(s)    : opt1             Option 1, both Sparks (3 models each)
#                 opt2-node1       Option 2, Spark A (deep thinking)
#                 opt2-node2       Option 2, Spark B (coding + everyday)
#                 opt3-node-a      Option 3, Spark A (pooled head + coding)
#                 opt3-node-b      Option 3, Spark B (pooled worker + everyday)
#
# Needs Docker Compose v2.23 or newer (inline `configs: content:` and `required: false`).
# Secrets live only in .env. Everything below uses defaults so unused roles never print warnings.

x-health: &health
  interval: 15s
  timeout: 5s
  retries: 10
  start_period: 900s

# ---------------------------------------------------------------- vLLM (Sparks)
x-vllm: &vllm
  image: ${VLLM_IMAGE:-nvcr.io/nvidia/vllm:26.11-py3}   # NVIDIA NGC; pin by digest after validation (section 5.2)
  restart: unless-stopped
  network_mode: host          # host networking: ufw really applies (Docker-published ports bypass ufw)
  ipc: host
  ulimits:
    memlock: -1
    stack: 67108864
  volumes:
    - ${MODELS_DIR:-/opt/models}:/models
  environment:
    HF_HOME: /models
    HF_HUB_OFFLINE: "1"
    VLLM_API_KEY: ${VLLM_API_KEY:-}
  entrypoint: ["/bin/sh", "-c"]
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: all
            capabilities: [gpu]

# ---------------------------------------------------------------- LiteLLM (gateway VM)
x-litellm: &litellm
  image: ${LITELLM_IMAGE:-ghcr.io/berriai/litellm:main-stable}   # pin after validation
  restart: unless-stopped
  command: ["--config", "/app/config.yaml", "--port", "4000"]
  environment:
    LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY:-}
    LITELLM_SALT_KEY: ${LITELLM_SALT_KEY:-}
    DATABASE_URL: postgresql://litellm:${LITELLM_DB_PASSWORD:-}@postgres:5432/litellm
    VLLM_API_KEY: ${VLLM_API_KEY:-}
  ports:
    - "127.0.0.1:4000:4000"      # admin only (SSH tunnel)
  depends_on:
    postgres: { condition: service_healthy }

services:
  # ============================================================ GATEWAY VM
  postgres:
    image: ${POSTGRES_IMAGE:-postgres:16}
    profiles: [gateway-lb, gateway-single]
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-}
      LITELLM_DB_PASSWORD: ${LITELLM_DB_PASSWORD:-}
      OPENWEBUI_DB_PASSWORD: ${OPENWEBUI_DB_PASSWORD:-}
    volumes:
      - pgdata:/var/lib/postgresql/data
    configs:
      - source: pg_init
        target: /docker-entrypoint-initdb.d/10-init.sh
        mode: 0755
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 10

  litellm-lb:                    # Option 1: two deployments per alias, LiteLLM balances and retries
    <<: *litellm
    profiles: [gateway-lb]
    networks:
      default:
        aliases: [litellm]
    configs:
      - source: litellm_lb
        target: /app/config.yaml

  litellm-single:                # Options 2 and 3: one backend per alias
    <<: *litellm
    profiles: [gateway-single]
    networks:
      default:
        aliases: [litellm]
    configs:
      - source: litellm_single
        target: /app/config.yaml

  litellm-bootstrap:             # one-shot: registers the Open WebUI key (created by make-env.sh) in LiteLLM
    image: curlimages/curl:latest
    profiles: [gateway-lb, gateway-single]
    restart: "no"
    environment:
      LITELLM_MASTER_KEY: ${LITELLM_MASTER_KEY:-}
      OPENWEBUI_LITELLM_KEY: ${OPENWEBUI_LITELLM_KEY:-}
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        until curl -sf -o /dev/null http://litellm:4000/health/liveliness; do echo "waiting for LiteLLM"; sleep 5; done
        for i in $$(seq 1 30); do
          if curl -sf -o /dev/null -H "Authorization: Bearer $$LITELLM_MASTER_KEY" "http://litellm:4000/key/info?key=$$OPENWEBUI_LITELLM_KEY"; then
            echo "Open WebUI key present"; exit 0
          fi
          curl -s -o /dev/null -X POST http://litellm:4000/key/generate \
            -H "Authorization: Bearer $$LITELLM_MASTER_KEY" -H "Content-Type: application/json" \
            -d "{\"key\":\"$$OPENWEBUI_LITELLM_KEY\",\"key_alias\":\"open-webui\",\"models\":[\"deep-thinking\",\"coding\",\"everyday\"]}"
          sleep 5
        done
        echo "could not register the Open WebUI key"; exit 1

  open-webui:
    image: ${OPEN_WEBUI_IMAGE:-ghcr.io/open-webui/open-webui:main}   # pin to a release tag after validation
    profiles: [gateway-lb, gateway-single]
    restart: unless-stopped
    environment:
      # --- Backend: only LiteLLM ---
      ENABLE_OLLAMA_API: "false"
      OPENAI_API_BASE_URL: http://litellm:4000/v1
      OPENAI_API_KEY: ${OPENWEBUI_LITELLM_KEY:-}
      ENABLE_FORWARD_USER_INFO_HEADERS: "true"
      # --- Storage ---
      DATABASE_URL: postgresql://openwebui:${OPENWEBUI_DB_PASSWORD:-}@postgres:5432/openwebui
      WEBUI_SECRET_KEY: ${WEBUI_SECRET_KEY:-}
      WEBUI_URL: ${PUBLIC_URL:-https://ai.publicdomain.com}
      ENABLE_WEBSOCKET_SUPPORT: "true"
      # --- Entra ID SSO ---
      ENABLE_OAUTH_SIGNUP: "true"
      OAUTH_MERGE_ACCOUNTS_BY_EMAIL: "true"
      MICROSOFT_CLIENT_ID: ${MICROSOFT_CLIENT_ID:-}
      MICROSOFT_CLIENT_SECRET: ${MICROSOFT_CLIENT_SECRET:-}
      MICROSOFT_CLIENT_TENANT_ID: ${MICROSOFT_TENANT_ID:-}
      MICROSOFT_OAUTH_SCOPE: "openid email profile"
      MICROSOFT_REDIRECT_URI: ${PUBLIC_URL:-https://ai.publicdomain.com}/oauth/microsoft/callback
      ENABLE_OAUTH_ROLE_MANAGEMENT: "true"
      OAUTH_ROLES_CLAIM: roles
      OAUTH_ALLOWED_ROLES: user,admin
      OAUTH_ADMIN_ROLES: admin
      DEFAULT_USER_ROLE: pending
      ENABLE_SIGNUP: "false"
      ENABLE_LOGIN_FORM: ${ENABLE_LOGIN_FORM:-true}      # set to false in .env at the end of Step 7
    volumes:
      - open-webui:/app/backend/data
    ports:
      - "127.0.0.1:3000:8080"        # local test access only
    depends_on:
      postgres: { condition: service_healthy }
      litellm-bootstrap: { condition: service_completed_successfully }

  cloudflared:
    image: ${CLOUDFLARED_IMAGE:-cloudflare/cloudflared:latest}       # pin after validation
    profiles: [gateway-lb, gateway-single]
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN:-}
    depends_on:
      - open-webui

  # ============================================================ SPARKS (vLLM)
  # Start order on one host: coding -> thinking -> everyday (each vLLM instance measures free memory at start).

  coding:                        # port 8002
    <<: *vllm
    container_name: vllm-coding
    profiles: [opt1, opt2-node2, opt3-node-a]
    command:
      - >-
        exec env ${CODING_ENV_VARS:-}
        vllm serve ${CODING_MODEL:-saricles/Qwen3-Coder-Next-NVFP4-GB10}
        --served-model-name=coding
        --host=0.0.0.0 --port=8002
        --api-key=$$VLLM_API_KEY
        --gpu-memory-utilization=${CODING_UTIL:-0.42}
        --max-model-len=${CODING_MAXLEN:-131072}
        --max-num-seqs=${CODING_SEQS:-16}
        --kv-cache-dtype=fp8
        ${CODING_EXTRA:---enable-auto-tool-choice --tool-call-parser=qwen3_coder}
    healthcheck:
      <<: *health
      test: ["CMD", "python3", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:8002/health', timeout=4)"]

  thinking:                      # port 8001 (single-node deep-thinking model)
    <<: *vllm
    image: ${THINKING_IMAGE:-${VLLM_IMAGE:-nvcr.io/nvidia/vllm:26.11-py3}}
    container_name: vllm-thinking
    profiles: [opt1, opt2-node1]
    depends_on:
      coding: { condition: service_healthy, required: false }
    command:
      - >-
        exec env ${THINKING_ENV_VARS:-}
        vllm serve ${THINKING_MODEL:-nvidia/Qwen3.8-27B-NVFP4}
        --served-model-name=thinking
        --host=0.0.0.0 --port=8001
        --api-key=$$VLLM_API_KEY
        --gpu-memory-utilization=${THINKING_UTIL:-0.22}
        --max-model-len=${THINKING_MAXLEN:-131072}
        --max-num-seqs=${THINKING_SEQS:-16}
        --kv-cache-dtype=fp8
        ${THINKING_EXTRA:---reasoning-parser=qwen3 --enable-auto-tool-choice --tool-call-parser=qwen3_coder}
    healthcheck:
      <<: *health
      test: ["CMD", "python3", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:8001/health', timeout=4)"]

  everyday:                      # port 8003
    <<: *vllm
    container_name: vllm-everyday
    profiles: [opt1, opt2-node2, opt3-node-b]
    depends_on:
      thinking: { condition: service_healthy, required: false }
      coding: { condition: service_healthy, required: false }
      pooled-worker: { condition: service_started, required: false }
    command:
      - >-
        exec env ${EVERYDAY_ENV_VARS:-}
        vllm serve ${EVERYDAY_MODEL:-nvidia/Qwen3.6-35B-A3B-NVFP4}
        --served-model-name=everyday
        --host=0.0.0.0 --port=8003
        --api-key=$$VLLM_API_KEY
        --gpu-memory-utilization=${EVERYDAY_UTIL:-0.21}
        --max-model-len=${EVERYDAY_MAXLEN:-65536}
        --max-num-seqs=${EVERYDAY_SEQS:-48}
        --kv-cache-dtype=fp8
        ${EVERYDAY_EXTRA:---reasoning-parser=qwen3 --enable-auto-tool-choice --tool-call-parser=qwen3_coder}
    healthcheck:
      <<: *health
      test: ["CMD", "python3", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:8003/health', timeout=4)"]

  # ---- Option 3 only: one big model sharded over BOTH Sparks (tensor parallel 2, Ray) via the cable ----
  pooled-head:                   # Spark A: Ray head + vLLM API on port 8001
    <<: *vllm
    image: ${POOLED_IMAGE:-${VLLM_IMAGE:-nvcr.io/nvidia/vllm:26.11-py3}}
    container_name: vllm-pooled-head
    profiles: [opt3-node-a]
    environment:
      HF_HOME: /models
      HF_HUB_OFFLINE: "1"
      VLLM_API_KEY: ${VLLM_API_KEY:-}
      VLLM_HOST_IP: ${CABLE_IP:-10.77.0.1}
      NCCL_SOCKET_IFNAME: ${CLUSTER_IFACE:-enp1s0f0np0}
      GLOO_SOCKET_IFNAME: ${CLUSTER_IFACE:-enp1s0f0np0}
      NCCL_IB_HCA: ${NCCL_IB_HCA:-rocep1s0f0,roceP2p1s0f0}
    command:
      - |
        ray start --head --port=6379 --node-ip-address=$$VLLM_HOST_IP
        until [ "$$(ray status 2>/dev/null | grep -c ' node_')" -ge 2 ]; do echo "waiting for the Ray worker on Spark B"; sleep 5; done
        exec vllm serve ${POOLED_MODEL:-nvidia/Qwen3-235B-A22B-NVFP4} \
          --served-model-name=thinking \
          --host=0.0.0.0 --port=8001 \
          --api-key=$$VLLM_API_KEY \
          --tensor-parallel-size=2 --distributed-executor-backend=ray \
          --gpu-memory-utilization=${POOLED_UTIL:-0.60} \
          --max-model-len=${POOLED_MAXLEN:-65536} \
          --max-num-seqs=${POOLED_SEQS:-16} \
          --kv-cache-dtype=fp8 \
          ${POOLED_EXTRA:---reasoning-parser=qwen3 --enable-auto-tool-choice --tool-call-parser=hermes}
    healthcheck:
      <<: *health
      start_period: 1500s
      test: ["CMD", "python3", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:8001/health', timeout=4)"]

  pooled-worker:                 # Spark B: Ray worker only (no API); its memory is managed by the head
    <<: *vllm
    image: ${POOLED_IMAGE:-${VLLM_IMAGE:-nvcr.io/nvidia/vllm:26.11-py3}}
    container_name: vllm-pooled-worker
    profiles: [opt3-node-b]
    environment:
      HF_HOME: /models
      HF_HUB_OFFLINE: "1"
      VLLM_HOST_IP: ${CABLE_IP:-10.77.0.2}
      NCCL_SOCKET_IFNAME: ${CLUSTER_IFACE:-enp1s0f0np0}
      GLOO_SOCKET_IFNAME: ${CLUSTER_IFACE:-enp1s0f0np0}
      NCCL_IB_HCA: ${NCCL_IB_HCA:-rocep1s0f0,roceP2p1s0f0}
      HEAD_CABLE_IP: ${HEAD_CABLE_IP:-10.77.0.1}
    command:
      - exec ray start --address=$$HEAD_CABLE_IP:6379 --node-ip-address=$$VLLM_HOST_IP --block

configs:
  # --- Postgres: one database + user per application (runs once, on an empty data volume) ---
  pg_init:
    content: |
      #!/bin/bash
      set -e
      psql -v ON_ERROR_STOP=1 --username "$$POSTGRES_USER" <<-EOSQL
        CREATE USER litellm WITH PASSWORD '$$LITELLM_DB_PASSWORD';
        CREATE DATABASE litellm OWNER litellm;
        CREATE USER openwebui WITH PASSWORD '$$OPENWEBUI_DB_PASSWORD';
        CREATE DATABASE openwebui OWNER openwebui;
      EOSQL

  # --- LiteLLM, Option 1: every alias has two deployments (Spark A + Spark B); LiteLLM balances and retries ---
  litellm_lb:
    content: |
      model_list:
        - model_name: deep-thinking
          litellm_params:
            model: openai/thinking
            api_base: http://${SPARK_A_IP:-192.168.168.131}:8001/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 1800
            stream_timeout: 300
          model_info: { description: "Deep reasoning (slow, thorough)" }
        - model_name: deep-thinking
          litellm_params:
            model: openai/thinking
            api_base: http://${SPARK_B_IP:-192.168.168.132}:8001/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 1800
            stream_timeout: 300
        - model_name: coding
          litellm_params:
            model: openai/coding
            api_base: http://${SPARK_A_IP:-192.168.168.131}:8002/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 900
            stream_timeout: 120
          model_info: { description: "Code generation and agentic coding" }
        - model_name: coding
          litellm_params:
            model: openai/coding
            api_base: http://${SPARK_B_IP:-192.168.168.132}:8002/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 900
            stream_timeout: 120
        - model_name: everyday
          litellm_params:
            model: openai/everyday
            api_base: http://${SPARK_A_IP:-192.168.168.131}:8003/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 600
            stream_timeout: 60
            extra_body: { chat_template_kwargs: { enable_thinking: false } }
          model_info: { description: "Fast general assistant" }
        - model_name: everyday
          litellm_params:
            model: openai/everyday
            api_base: http://${SPARK_B_IP:-192.168.168.132}:8003/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 600
            stream_timeout: 60
            extra_body: { chat_template_kwargs: { enable_thinking: false } }

      litellm_settings:
        drop_params: true
        request_timeout: 1800

      router_settings:
        routing_strategy: least-busy      # spread load over both Sparks
        num_retries: 2                    # a failed call is retried on the other Spark
        allowed_fails: 1                  # after 1 failure ...
        cooldown_time: 15                 # ... skip that Spark for 15 s, then try it again

      general_settings:
        master_key: os.environ/LITELLM_MASTER_KEY
        user_header_name: X-OpenWebUI-User-Email

  # --- LiteLLM, Options 2 and 3: one backend per alias (hosts come from .env) ---
  litellm_single:
    content: |
      model_list:
        - model_name: deep-thinking
          litellm_params:
            model: openai/thinking
            api_base: http://${THINKING_HOST:-192.168.168.131}:8001/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 1800
          model_info: { description: "Deep reasoning (slow, thorough)" }
        - model_name: coding
          litellm_params:
            model: openai/coding
            api_base: http://${CODING_HOST:-192.168.168.132}:8002/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 900
          model_info: { description: "Code generation and agentic coding" }
        - model_name: everyday
          litellm_params:
            model: openai/everyday
            api_base: http://${EVERYDAY_HOST:-192.168.168.132}:8003/v1
            api_key: os.environ/VLLM_API_KEY
            timeout: 600
            extra_body: { chat_template_kwargs: { enable_thinking: false } }
          model_info: { description: "Fast general assistant" }

      litellm_settings:
        drop_params: true
        request_timeout: 1800

      router_settings:
        num_retries: 1
        disable_cooldowns: true           # single deployment per alias: do not lock users out after a blip
        # Graceful degradation: if the big model's node is down, answer with the everyday model instead.
        fallbacks: [{"deep-thinking": ["everyday"]}, {"coding": ["everyday"]}]

      general_settings:
        master_key: os.environ/LITELLM_MASTER_KEY
        user_header_name: X-OpenWebUI-User-Email

volumes:
  pgdata:
  open-webui:
```

Create `~/llm-platform/make-env.sh`:

```bash
#!/usr/bin/env bash
# make-env.sh: writes a ready-to-use .env for this host and generates every secret that can be generated.
#
#   Gateway VM : OPTION=1|2|3 ./make-env.sh gateway
#   Spark      : OPTION=1|2|3 NODE=a|b VLLM_API_KEY=<value from the VM's .env> ./make-env.sh spark
#
# Optional: SPARK_A_IP, SPARK_B_IP, VLLM_IMAGE, ENV_FILE, FORCE=1 (overwrite an existing file).
set -euo pipefail
umask 077

ROLE="${1:-}"; OPTION="${OPTION:-}"; NODE="${NODE:-}"; ENV_FILE="${ENV_FILE:-.env}"
SPARK_A_IP="${SPARK_A_IP:-192.168.168.131}"; SPARK_B_IP="${SPARK_B_IP:-192.168.168.132}"
VLLM_IMAGE="${VLLM_IMAGE:-nvcr.io/nvidia/vllm:26.11-py3}"

die() { echo "ERROR: $*" >&2; exit 1; }
rand() { openssl rand -hex "$1"; }

[[ "$ROLE" == gateway || "$ROLE" == spark ]] || die "usage: OPTION=1|2|3 [NODE=a|b] ./make-env.sh gateway|spark"
[[ "$OPTION" =~ ^[123]$ ]] || die "set OPTION=1, 2 or 3"
[[ ! -e "$ENV_FILE" || "${FORCE:-0}" == 1 ]] || die "$ENV_FILE exists (FORCE=1 overwrites it; secrets would change)"

write_gateway() {
  local profile=gateway-single th ch ev
  case "$OPTION" in
    1) profile=gateway-lb; th=$SPARK_A_IP; ch=$SPARK_A_IP; ev=$SPARK_A_IP ;;
    2) th=$SPARK_A_IP; ch=$SPARK_B_IP; ev=$SPARK_B_IP ;;
    3) th=$SPARK_A_IP; ch=$SPARK_A_IP; ev=$SPARK_B_IP ;;
  esac
  cat > "$ENV_FILE" <<EOF
# ===== Gateway VM .env (Option $OPTION), generated $(date -u +%F) =====
COMPOSE_PROJECT_NAME=llm-platform
COMPOSE_PROFILES=$profile

# --- Generated secrets (do not share, chmod 600) ---
POSTGRES_PASSWORD=$(rand 16)
LITELLM_DB_PASSWORD=$(rand 16)
OPENWEBUI_DB_PASSWORD=$(rand 16)
LITELLM_MASTER_KEY=sk-$(rand 24)
LITELLM_SALT_KEY=sk-$(rand 24)          # cannot be changed after the first start
OPENWEBUI_LITELLM_KEY=sk-$(rand 24)     # registered in LiteLLM automatically
WEBUI_SECRET_KEY=$(rand 32)
VLLM_API_KEY=$(rand 32)                 # copy this value to both Sparks (make-env.sh spark)

# --- Fill in by hand (Steps 5 and 6) ---
PUBLIC_URL=https://ai.publicdomain.com
MICROSOFT_CLIENT_ID=
MICROSOFT_CLIENT_SECRET=
MICROSOFT_TENANT_ID=
CLOUDFLARE_TUNNEL_TOKEN=
ENABLE_LOGIN_FORM=true                  # set to false once SSO works (Step 7)

# --- Where the models run ---
SPARK_A_IP=$SPARK_A_IP
SPARK_B_IP=$SPARK_B_IP
THINKING_HOST=$th
CODING_HOST=$ch
EVERYDAY_HOST=$ev

# --- Image tags (pin after validation) ---
POSTGRES_IMAGE=postgres:16
LITELLM_IMAGE=ghcr.io/berriai/litellm:main-stable
OPEN_WEBUI_IMAGE=ghcr.io/open-webui/open-webui:main
CLOUDFLARED_IMAGE=cloudflare/cloudflared:latest
EOF
}

write_spark() {
  [[ -n "${VLLM_API_KEY:-}" ]] || die "pass the key from the VM's .env: VLLM_API_KEY=... ./make-env.sh spark"
  [[ "$OPTION" == 1 || "$NODE" =~ ^[ab]$ ]] || die "set NODE=a or NODE=b"
  local profile cable=10.77.0.1
  case "$OPTION$NODE" in
    1*) profile=opt1 ;;      2a) profile=opt2-node1 ;;   2b) profile=opt2-node2 ;;
    3a) profile=opt3-node-a ;; 3b) profile=opt3-node-b; cable=10.77.0.2 ;;
  esac
  cat > "$ENV_FILE" <<EOF
# ===== Spark .env (Option $OPTION${NODE:+, node $NODE}), generated $(date -u +%F) =====
COMPOSE_PROJECT_NAME=spark-llm
COMPOSE_PROFILES=$profile
VLLM_API_KEY=$VLLM_API_KEY
VLLM_IMAGE=$VLLM_IMAGE                  # NVIDIA NGC; pin by digest after validation
MODELS_DIR=/opt/models
EOF
  case "$OPTION$NODE" in
    1*) cat >> "$ENV_FILE" <<'EOF'

# Option 1: all three models on every Spark (fractions add up to 0.85)
THINKING_MODEL=nvidia/Qwen3.8-27B-NVFP4            # VERIFY repo ID
THINKING_UTIL=0.22
CODING_MODEL=saricles/Qwen3-Coder-Next-NVFP4-GB10
CODING_UTIL=0.42
CODING_ENV_VARS="VLLM_NVFP4_GEMM_BACKEND=marlin VLLM_MARLIN_USE_ATOMIC_ADD=1"
EVERYDAY_MODEL=nvidia/Qwen3.6-35B-A3B-NVFP4        # VERIFY repo ID
EVERYDAY_UTIL=0.21
EOF
    ;;
    2a) cat >> "$ENV_FILE" <<'EOF'

# Option 2, Spark A: the biggest model that fits one Spark, alone (follow the recipe for image and flags)
THINKING_MODEL=REPLACE_WITH_QWEN3.8-FLASH-NEXT_NVFP4_REPO   # see the recipe in Step 2
THINKING_IMAGE=REPLACE_WITH_THE_RECIPE_IMAGE
THINKING_UTIL=0.78
THINKING_MAXLEN=262144
THINKING_SEQS=8
THINKING_EXTRA="--reasoning-parser=qwen3 --enable-auto-tool-choice --tool-call-parser=qwen3_coder"   # VERIFY against the recipe
EOF
    ;;
    2b) cat >> "$ENV_FILE" <<'EOF'

# Option 2, Spark B: the two largest sensible models, sharing one node (fractions add up to 0.85)
CODING_MODEL=saricles/Qwen3-Coder-Next-NVFP4-GB10
CODING_UTIL=0.52
CODING_SEQS=32
CODING_ENV_VARS="VLLM_NVFP4_GEMM_BACKEND=marlin VLLM_MARLIN_USE_ATOMIC_ADD=1"
EVERYDAY_MODEL=nvidia/Qwen3.6-35B-A3B-NVFP4        # VERIFY repo ID
EVERYDAY_UTIL=0.33
EVERYDAY_MAXLEN=131072
EVERYDAY_SEQS=64
EOF
    ;;
    3*) cat >> "$ENV_FILE" <<EOF

# Option 3: pooled model over the cable + one small model per node (0.60 + 0.25 per node)
CABLE_IP=$cable
HEAD_CABLE_IP=10.77.0.1
CLUSTER_IFACE=enp1s0f0np0                          # VERIFY with: ibdev2netdev
NCCL_IB_HCA=rocep1s0f0,roceP2p1s0f0                # VERIFY with: ibdev2netdev
POOLED_MODEL=nvidia/Qwen3-235B-A22B-NVFP4          # VERIFY repo ID
POOLED_UTIL=0.60
POOLED_MAXLEN=65536
POOLED_SEQS=16
CODING_MODEL=nvidia/Qwen3.8-27B-NVFP4              # VERIFY repo ID
CODING_UTIL=0.25
CODING_ENV_VARS=
EVERYDAY_MODEL=nvidia/Qwen3.6-35B-A3B-NVFP4        # VERIFY repo ID
EVERYDAY_UTIL=0.25
EVERYDAY_MAXLEN=65536
EOF
    ;;
  esac
}

"write_$ROLE"
chmod 600 "$ENV_FILE"
echo "Wrote $ENV_FILE (mode 600). Review it, then run: docker compose up -d"
```

Generate the gateway `.env` for the option you chose. Everything that can be random is created for you:

```bash
cd ~/llm-platform
chmod +x make-env.sh
OPTION=1 ./make-env.sh gateway        # or OPTION=2 / OPTION=3
# different Spark addresses? add: SPARK_A_IP=... SPARK_B_IP=...
grep -E '^(COMPOSE_PROFILES|VLLM_API_KEY)=' .env      # you need the VLLM_API_KEY value for the Sparks
```

The remaining empty values (`MICROSOFT_*`, `CLOUDFLARE_TUNNEL_TOKEN`) are filled in Steps 6 and 7. Add a `.gitignore` containing `.env` if this folder is a Git repository.

---

## Step 5: Start the models on the Sparks

On **each Spark**, put the same `docker-compose.yml` and `make-env.sh` from Step 4 in `/opt/llm/` (for example with `scp` from the VM), then generate that Spark's `.env`. Use the `VLLM_API_KEY` value from the VM's `.env`.

```bash
sudo mkdir -p /opt/llm && sudo chown "$USER":"$USER" /opt/llm
# from the VM:  scp docker-compose.yml make-env.sh <user>@192.168.168.131:/opt/llm/   (and the same for .132)

cd /opt/llm && chmod +x make-env.sh
export VLLM_API_KEY=PASTE_THE_VALUE_FROM_THE_VM_ENV
export VLLM_IMAGE=nvcr.io/nvidia/vllm:26.11-py3    # or pin the digest (section 5.2)

# Option 1 (both Sparks):   OPTION=1 ./make-env.sh spark
# Option 2, Spark A:        OPTION=2 NODE=a ./make-env.sh spark
# Option 2, Spark B:        OPTION=2 NODE=b ./make-env.sh spark
# Option 3, Spark A / B:    OPTION=3 NODE=a ./make-env.sh spark     and     OPTION=3 NODE=b ./make-env.sh spark
```

Open the generated `.env` and check every line marked `VERIFY` (repo IDs, parser flags, interface names). For **Option 2 on Spark A** replace the three `REPLACE_WITH_...` values with the Flash-Next recipe values from Step 2.

Start order matters because each vLLM instance measures free memory when it starts:

| Option | What to run |
|---|---|
| **1** | On **Spark A** run `docker compose up -d`, wait until `docker compose ps` shows all three healthy (the compose file already starts coding → thinking → everyday), then do the same on **Spark B**. |
| **2** | The two nodes are independent: `docker compose up -d` on each. Spark A's Flash-Next can take about 13 minutes to start. |
| **3** | On **Spark B** run `docker compose up -d pooled-worker`, then on **Spark A** run `docker compose up -d` (the head waits until the worker has joined Ray, then loads the model over both nodes). Finally run `docker compose up -d` on Spark B to add `everyday`. |

```bash
docker compose ps
docker compose logs -f everyday          # or thinking / coding / pooled-head; wait for "Application startup complete"

# Smoke test on each Spark (replace the port: 8001 thinking, 8002 coding, 8003 everyday)
set -a; source .env; set +a
curl -s http://localhost:8003/v1/models -H "Authorization: Bearer $VLLM_API_KEY" | head
free -g                                   # confirm there is still free memory
```

Tuning notes (the flag-by-flag explanation is in [section 5.4](#54-flags-that-give-the-best-out-of-the-box-performance)):

- If a container is killed or the host freezes, lower the `*_UTIL` values in `.env` by 0.02 to 0.03 each, or reduce `*_MAXLEN`. Read the vLLM start-up log line about the KV cache and "maximum concurrency": if it is below your `*_SEQS` or too low for your context, change the numbers.
- If vLLM cannot allocate memory at start-up, free the page cache once: `sudo sh -c 'sync; echo 3 > /proc/sys/vm/drop_caches'`.
- `/health` is not protected by `--api-key`; that is why the ports are firewalled to the VM (and with host networking `ufw` really enforces it).
- Speculative decoding (MTP / DFlash drafters) can raise `deep-thinking` on the dense 27B from ~12 to ~25 tok/s. Add the flags to `THINKING_EXTRA` only after the base setup is stable.
- Switching a model later: change the repo ID (and the fraction if the size differs) in `.env`, then `docker compose up -d <service>`.

---

## Step 6: Register the app in Entra ID

In the **Microsoft Entra admin center**:

1. **App registrations → New registration**
   - Name: `Company AI (Open WebUI)`
   - Supported account types: **Single tenant**
   - Redirect URI: platform **Web**, value `https://ai.publicdomain.com/oauth/microsoft/callback`
2. Copy **Application (client) ID** and **Directory (tenant) ID** into the VM's `.env` (`MICROSOFT_CLIENT_ID`, `MICROSOFT_TENANT_ID`).
3. **Certificates & secrets → New client secret.** Copy the *value* into `MICROSOFT_CLIENT_SECRET`. Put the expiry date in your calendar; an expired secret breaks sign-in for everybody.
4. **API permissions → Add → Microsoft Graph → Delegated:** `openid`, `email`, `profile`, `User.Read`. Click **Grant admin consent**.
5. **App roles → Create app role** (twice):
   - Display name `Admin`, value `admin`, allowed member types *Users/Groups*
   - Display name `User`, value `user`, allowed member types *Users/Groups*
6. **Token configuration → Add optional claim → ID:** `email` (accept the Graph permission prompt).
7. **Enterprise applications → Company AI (Open WebUI) → Properties:** set **Assignment required = Yes**.
8. **Users and groups → Add assignment:**
   - Group `SG-AI-Users` (all 700 users) with role `User`
   - Group `SG-AI-Admins` (few people) with role `Admin`
9. **Conditional Access (recommended):** create a policy targeting this app that requires **MFA** and a **compliant device** (Intune). Exclude a break-glass account.

Why app roles instead of the `groups` claim: users in many groups hit Entra's group-overage limit and the token then contains no groups. App roles stay small and predictable.

> **iPhone note:** a *compliant device* requirement can only be evaluated in Safari / in-app browser sessions if the iPhone has the Microsoft Authenticator app and the **Microsoft Enterprise SSO plug-in** deployed through Intune (Device configuration → Apple → Single sign-on app extension). Without it, Conditional Access will block mobile sign-in even on a compliant device. On Entra-joined Windows laptops, Edge presents the device identity automatically.

---

## Step 7: Publish on your public domain (outbound-only tunnel)

The VM can only initiate outbound connections, so a tunnel is the cleanest way to publish it. This guide uses a Cloudflare Tunnel (free) on a hostname in **your own domain**. There is no DuckDNS step, no dynamic-DNS client and no cron updater: you already own `publicdomain.com`, and the tunnel creates and maintains the DNS record itself. The tunnel client dials out to Cloudflare, and public traffic to `ai.publicdomain.com` flows back through that connection.

1. **Put the `publicdomain.com` zone on Cloudflare** (free plan) by changing the nameservers at your registrar. The hostname must be in a zone Cloudflare manages, because the tunnel's DNS record is created there. If your DNS provider must keep the zone, skip to the publishing alternatives in [Alternatives](#alternatives) instead of this step.
2. Remove any existing `ai` A or CNAME record for `publicdomain.com`; the tunnel creates its own. Leave the apex (`publicdomain.com`) untouched unless you want to publish something there too.
3. **Cloudflare Zero Trust → Networks → Tunnels → Create a tunnel → Cloudflared.** Name it `llm-platform`.
4. Copy the **tunnel token** into `CLOUDFLARE_TUNNEL_TOKEN` in the VM's `.env`. Also set `PUBLIC_URL=https://ai.publicdomain.com` (exact host, no trailing slash).
5. **Public hostname:** subdomain `ai`, domain `publicdomain.com`, service type **HTTP**, URL `open-webui:8080`.
6. TLS is terminated at Cloudflare; the origin stays plain HTTP inside the VM. The tunnel starts together with the rest of the gateway in Step 8.

Publish **only** Open WebUI. Never add LiteLLM or vLLM as public hostnames.

Recommended Cloudflare settings: WAF managed rules on, a rate-limiting rule for `/api/*` and `/oauth/*`, and "Always use HTTPS".

> **Privacy trade-off:** with this option Cloudflare terminates TLS, so prompts and answers pass through its network in decrypted form. If your policy does not allow that, use Option B or C in [Alternatives](#alternatives).

---

## Step 8: Start the gateway and configure Open WebUI

### 8.1 Test the model chain first

With the Sparks running, start only the database and LiteLLM on the VM:

```bash
cd ~/llm-platform
docker compose up -d postgres litellm-lb litellm-bootstrap       # Option 1
# docker compose up -d postgres litellm-single litellm-bootstrap # Options 2 and 3
docker compose logs -f litellm-bootstrap        # expect: "Open WebUI key present"

set -a; source .env; set +a
for m in everyday coding deep-thinking; do
  echo "== $m"
  curl -s http://127.0.0.1:4000/v1/chat/completions \
    -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" \
    -d "{\"model\":\"$m\",\"messages\":[{\"role\":\"user\",\"content\":\"Say hello in Dutch.\"}],\"max_tokens\":200}"
  echo
done
```

Optional admin UI: `ssh -L 4000:127.0.0.1:4000 you@192.168.168.125`, then `http://localhost:4000/ui`. End users never use LiteLLM directly, so its own SSO is not needed in this design; keep it internal and protected by the master key.

### 8.2 Start everything

Only after Steps 6 and 7 are filled in:

```bash
docker compose up -d
docker compose ps
docker compose logs -f open-webui cloudflared    # expect "Registered tunnel connection"
```

> Open WebUI adds and renames SSO variables between releases. Cross-check the variable names in the compose file with the [Open WebUI SSO documentation](https://docs.openwebui.com/) for the version you pin.

### 8.3 First sign-in

Browse to `https://ai.publicdomain.com` and choose **Continue with Microsoft**. Make sure the first user who signs in is someone in `SG-AI-Admins`. Check **Admin Panel → Users** that roles were applied as expected.

### 8.4 Verify the connection and models

**Admin Panel → Settings → Connections:** the OpenAI-compatible connection to `http://litellm:4000/v1` should list `deep-thinking`, `coding` and `everyday`.

**Admin Panel → Settings → Models:** give them friendly names and descriptions (for example "Deep Thinking (slow, thorough)", "Coding", "Everyday (fast)") and set `everyday` as the default model.

### 8.5 Limit who can use the heavy models

In **Admin Panel → Settings → Models → (model) → Access**, make `everyday` available to all users and restrict `deep-thinking` and `coding` to Open WebUI groups (for example "Developers", "Power users"). This is the single most effective capacity control for 700 users on two nodes.

### 8.6 Disable the local password form (after everything works)

Create/keep one documented break-glass admin first. Then set `ENABLE_LOGIN_FORM=false` in `.env` and run `docker compose up -d open-webui`. From then on only Entra ID can sign people in.

---

## Step 9: Deploy to laptops and iPhones with Intune

### 9.1 Windows laptops: Open WebUI as an installed web app

**Intune → Devices → Configuration → Create → Settings catalog → Microsoft Edge → "Configure list of force-installed Web Apps"** (`WebAppInstallForceList`):

```json
[
  {
    "url": "https://ai.publicdomain.com",
    "default_launch_container": "window",
    "create_desktop_shortcut": true,
    "fallback_app_name": "Company AI"
  }
]
```

Assign it to the user group. Users on Entra-joined / hybrid-joined laptops sign in with their existing Windows session: one click on *Continue with Microsoft*, no password prompt.

### 9.2 iPhones: Open MobileUI

Open MobileUI is a free third-party iPhone client for Open WebUI ([App Store](https://apps.apple.com/app/open-mobileui/id6754266176), iOS 15.1+, developer Ronas IT OU).

1. **Intune → Apps → iOS/iPadOS → Add → iOS store app → Search the App Store →** "Open MobileUI".
2. Assign as **Required** (silent install needs Apple Business Manager / VPP licences) or **Available** in Company Portal.
3. Users open the app and enter `https://ai.publicdomain.com` as the server, then sign in with Microsoft.

Before rolling out to everybody:

- **Pilot the SSO flow** with 5 to 10 users. The app's description only mentions "strong authentication support", so confirm that the Entra sign-in works end to end, together with your Conditional Access policy and the Enterprise SSO plug-in from Step 6.
- Do a security review of this third-party app (data handling, token storage). It is a small vendor.
- Fallback 1: an Intune **Web link** (managed web clip) to `https://ai.publicdomain.com`, which opens in Safari and always works with Entra.
- Fallback 2: **Conduit**, an open-source (GPLv3) Open WebUI client that lists OAuth/SSO support ([App Store](https://apps.apple.com/app/id6749840287), paid).

---

## Step 10: Test and verify

Run these on the VM on a quiet system. Load the `.env` first (`set -a; source .env; set +a`).

```bash
ask() { curl -s http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" \
  -d "{\"model\":\"$1\",\"messages\":[{\"role\":\"user\",\"content\":\"What is 17*23? Think step by step.\"}],\"max_tokens\":400}"; echo; }
```

### Option 1 (load balancing)

1. **Both nodes used:** send 10 to 20 requests to `everyday` at the same time and watch `docker logs vllm-everyday` on both Sparks: both should log requests.
2. **Container failure:** on Spark A run `docker stop vllm-everyday`, then `ask everyday`. It must still answer (LiteLLM retries on Spark B). Restore: `docker start vllm-everyday`. LiteLLM uses Spark A again after the 15-second cooldown.
3. **Whole-node failure:** power off Spark B (or pull its network cable). All three aliases must keep answering from Spark A. Note how long the first request takes: if it hangs for about the `stream_timeout`, add HAProxy ([Appendix A](#appendix-a-optional-hard-failover-with-haproxy-option-1)). Power Spark B back on; vLLM needs several minutes to load the models.
4. **Memory on the survivor:** `free -g && nvidia-smi`. If it is above about 90 % while serving all three models, reduce `*_MAXLEN` or `*_SEQS`.

### Option 2 (dedicated nodes)

1. `ask deep-thinking`, `ask coding`, `ask everyday` all answer, and `docker logs` shows each request on the expected Spark (A for deep thinking, B for the other two).
2. **Fallback:** on Spark A run `docker stop vllm-thinking`, then `ask deep-thinking`. LiteLLM should answer through the `everyday` model. Restore with `docker start vllm-thinking` (allow up to about 13 minutes for Flash-Next).
3. **Memory on Spark B:** `free -g && nvidia-smi`; both models share one node.

### Option 3 (pooled)

1. `ibdev2netdev` shows the cabled port `(Up)` on both nodes. In the head's log (`docker compose logs pooled-head`) look for the Ray cluster with two nodes and the model loading with tensor parallel size 2.
2. `ask deep-thinking`, `ask coding` and `ask everyday` all answer.
3. **Failure test:** `docker stop vllm-pooled-worker` on Spark B. `deep-thinking` must degrade to the `everyday` answer. Start the worker again and restart the head: `docker compose restart pooled-head` on Spark A.
4. **Cable test:** pull the cable and confirm the failure looks like the previous test (NCCL timeouts in the head's log). Re-plug and restart both pooled containers.

---

## Step 11: Hardening and operations

**Security**

- Only Open WebUI is public. LiteLLM is bound to localhost on the VM; vLLM listens on the Sparks and is firewalled to the VM (host networking, so `ufw` applies).
- Keep `.env` at `chmod 600` and out of Git, rotate the Entra client secret before it expires, and keep the vLLM key identical on the VM and all Sparks.
- Keep inference servers patched. Several AI serving stacks had critical advisories in 2026, especially when exposed without authentication.
- Content filtering / guardrails: open-weight models can be talked into things. Add a system prompt in Open WebUI, and consider LiteLLM guardrails if your policy requires it.
- Tell users what is logged. Open WebUI stores chats in PostgreSQL; LiteLLM stores request metadata.

**Backups**

```bash
# nightly cron on the VM, in ~/llm-platform
docker compose exec -T postgres pg_dumpall -U postgres | gzip > /backup/pg-$(date +%F).sql.gz
docker run --rm -v llm-platform_open-webui:/data -v /backup:/backup ubuntu tar czf /backup/openwebui-$(date +%F).tgz /data
cp .env /backup/env-$(date +%F).bak && chmod 600 /backup/env-*.bak     # the salt key cannot be regenerated
```

**Updates**

1. Pin image tags in `.env` after your tests (`LITELLM_IMAGE`, `OPEN_WEBUI_IMAGE`, `CLOUDFLARED_IMAGE`, `POSTGRES_IMAGE`, `VLLM_IMAGE`).
2. Option 1: update **Spark B first**, test, then Spark A. Because each node holds all three models, you can patch one node at a time without downtime. Options 2 and 3: plan a maintenance window.
3. Re-check the model landscape every quarter; swapping a model only means changing the repo ID and the fraction in `.env`. Worth watching: **Qwen4-35B-A3B** (Apache 2.0, released 2026-12-03, currently slower than Qwen3.6 on a Spark, fits one Spark).

**Monitoring**

- `docker compose ps` on every host, and an uptime check against `https://ai.publicdomain.com/health`.
- vLLM exposes Prometheus metrics on each Spark at `http://<spark-ip>:8001-8003/metrics` (KV-cache usage, queue depth, token throughput). Scrape it if you already run Prometheus; it is the only place where saturation is visible per model.
- LiteLLM spend/usage dashboard (per key and per forwarded user).
- Alert when a vLLM container becomes unhealthy: running on one node silently is the main operational risk in Option 1, and an unnoticed fallback to `everyday` is the main risk in Options 2 and 3.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| `docker compose` errors on `content`, `required` or `configs` | Compose is older than v2.23. Update the `docker-compose-plugin` package. |
| Warnings about unset variables | You ran compose in a folder without the `.env`, or `COMPOSE_PROFILES` is missing. Run it where `.env` lives. |
| vLLM container exits with out-of-memory or the Spark freezes | Fractions too high. Lower each `*_UTIL` by 0.02-0.03 or reduce `*_MAXLEN`. Start containers sequentially. Free the page cache (see Step 5). |
| `Free memory ... less than desired GPU memory utilization` | Another container already took memory, or the page cache is full. Start in the compose order and drop caches. |
| Tool calls come back as plain text | Wrong `--tool-call-parser` for the model. Compare with the model card and change `*_EXTRA` in `.env`. |
| `deep-thinking` answer is empty or shows raw `<think>` text | Missing `--reasoning-parser=qwen3` (or the parser name for your model) in `THINKING_EXTRA` / `POOLED_EXTRA`. |
| Entra error `AADSTS50011` (redirect URI mismatch) | The redirect URI in Entra must equal `${PUBLIC_URL}/oauth/microsoft/callback` exactly (https, no trailing slash). |
| User signs in but sees "pending" | No app role in the token. Check Enterprise app → *Users and groups* assignments and `OAUTH_ROLES_CLAIM=roles`. |
| Login loop / redirect problems behind the tunnel | `PUBLIC_URL` must be the public HTTPS URL. |
| Cloudflare 524 on long answers | Cloudflare closes connections that send no bytes for ~100 s. Reasoning tokens stream continuously, so this mainly hits stuck backends. Check vLLM logs. |
| `cloudflared` cannot connect | Outbound TCP/UDP 7844 is blocked. Open it or start with `--protocol http2`. |
| Open WebUI shows no models | Check `docker compose logs litellm-bootstrap`. It must say the key is present; if it keeps waiting, LiteLLM is not up (see `docker compose logs litellm-lb` or `litellm-single`). |
| LiteLLM reports `no healthy deployments` (Options 2 and 3) | Confirm `disable_cooldowns: true` is accepted by your LiteLLM version, and that the vLLM container for that alias is healthy. |
| Option 1: first request after a node loses power hangs for minutes | LiteLLM waits for `stream_timeout` before retrying. Lower it, or add HAProxy (Appendix A). |
| Option 3: head waits forever at "waiting for the Ray worker" | The worker did not join. Check `docker logs vllm-pooled-worker`, the cable IPs (`CABLE_IP`, `HEAD_CABLE_IP`), `ufw allow from 10.77.0.0/24` on both Sparks, and MTU 9000 on both ends. |
| Option 3: NCCL timeout or hang at model load | Wrong interface or RoCE device names. Compare `CLUSTER_IFACE` and `NCCL_IB_HCA` with `ibdev2netdev`; check the cable is fully inserted. |
| Option 2: Flash-Next container fails after an image update | The recipe pins a vLLM nightly and patched files. Go back to the recipe's pinned image digest. |
| `docker pull nvcr.io/nvidia/vllm...` says `unauthorized` or `denied` | Not logged in to NGC, or the API key has no access. Run `docker login nvcr.io --username '$oauthtoken' --password-stdin` with a fresh key (5.2) |
| `vllm: not found` inside the NGC container | The console script is not on `PATH` in that tag. Replace `vllm serve` with `python3 -m vllm.entrypoints.openai.api_server` in the service command |
| vLLM exits with `no kernel image is available` or an unsupported-GPU error | That tag does not include your GPU architecture, or the host driver is older than the container's CUDA. Try the previous NGC tag or the community GB10 build (Step 1) |
| NGC image pulls on the VM but not on a Spark, or the other way round | `docker login` credentials are per host. Log in on each Spark; the VM does not need vLLM access at all |
| vLLM reports far lower "maximum concurrency" than expected | `--max-model-len` or `--max-num-seqs` is too high for the fraction. Lower context first, then raise the fraction only if `free -g` shows headroom |
| Open MobileUI cannot sign in | Check Conditional Access (compliant device) and the Enterprise SSO plug-in; fall back to the Intune web link. |

---

## Alternatives

**Publishing options (Step 7)**

| Option | How it works | Pros | Cons |
|---|---|---|---|
| **A. Cloudflare Tunnel** (this guide) | Outbound tunnel from the VM | Free, simple, WebSockets work, no inbound rules | TLS terminates at a third party; DNS zone must be on Cloudflare |
| **B. Entra Application Proxy** | Connector on a Windows Server in the server VLAN dials out to Microsoft | Stays inside your Microsoft tenant, pre-authentication and Conditional Access at the edge | Needs a Windows Server connector host and P1 licences; test WebSocket/streaming behaviour with Open WebUI |
| **C. Publish via DMZ reverse proxy / WAF** | Your firewall team forwards 443 to a hardened reverse proxy | Full control, no third party | Needs an inbound rule, which this VLAN does not allow today |

**Hybrid of Options 1 and 2:** run Option 2's layout, but make Spark B an Option 1 node (`OPTION=1`, fractions 0.42 / 0.22 / 0.21), so it also holds a stock Qwen3.8-27B, and point the LiteLLM fallback of `deep-thinking` at that model instead of `everyday`. Normal operation keeps the big model on Spark A, and a failure of Spark A degrades to a real deep-thinking model. The price is less KV cache and concurrency on Spark B, and a hand-edited `litellm_single` config.

**Cold standby:** keep only the primary models loaded and start the standby containers from a watchdog. This frees memory for larger primaries, but failover takes minutes (model load time), not seconds.

---

## Appendix A: Optional hard failover with HAProxy (Option 1)

LiteLLM can retry and fall back between deployments, but a powered-off node can leave connections hanging until a timeout expires. If your failover test (Step 10) shows long hangs, put a small HAProxy with active health checks in front of the Sparks: it marks a dead node down within 4 to 6 seconds. Add this service to the **VM's** `docker-compose.yml` (profile `gateway-lb`) with the config below mounted at `/usr/local/etc/haproxy/haproxy.cfg` (for example as another inline entry under `configs:`), then change every `api_base` in the `litellm_lb` config from `http://<spark-ip>:800x` to `http://haproxy:900x`, and use **one** deployment per alias there.

```yaml
  haproxy:
    image: haproxy:lts
    profiles: [gateway-lb]
    restart: unless-stopped
    ports: ["127.0.0.1:8404:8404"]        # stats page, local only
```

```haproxy
global
    log stdout format raw local0
    maxconn 4096

defaults
    mode http
    log global
    option httplog
    option dontlognull
    option redispatch
    retries 2
    timeout connect 2s
    timeout client  30m
    timeout server  30m
    timeout tunnel  30m
    # Probe every 2 s, down after 2 misses, up after 3 successes; drop sessions to a dead server.
    default-server inter 2s fastinter 1s downinter 2s fall 2 rise 3 on-marked-down shutdown-sessions

frontend stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 5s

frontend fe_thinking
    bind *:9001
    default_backend be_thinking
backend be_thinking
    balance leastconn
    option httpchk
    http-check send meth GET uri /health
    http-check expect status 200
    server spark-a 192.168.168.131:8001 check
    server spark-b 192.168.168.132:8001 check

frontend fe_coding
    bind *:9002
    default_backend be_coding
backend be_coding
    balance leastconn
    option httpchk
    http-check send meth GET uri /health
    http-check expect status 200
    server spark-a 192.168.168.131:8002 check
    server spark-b 192.168.168.132:8002 check

frontend fe_everyday
    bind *:9003
    default_backend be_everyday
backend be_everyday
    balance leastconn
    option httpchk
    http-check send meth GET uri /health
    http-check expect status 200
    server spark-a 192.168.168.131:8003 check
    server spark-b 192.168.168.132:8003 check
```

---

## Appendix B: Changes from the previous version

| # | Finding in the previous README | Change |
|---|---|---|
| 1 | **Docker bypasses `ufw`.** The vLLM ports were published with `ports:` and protected only by a `ufw` rule, which does not filter Docker-published ports. | vLLM now uses `network_mode: host`, so the `ufw` rule really applies. |
| 2 | Qwen3.8-Flash-Next was described as "about 99 GiB" and as "memory-mapping part of the model". Community recipes report 76.48 GiB NVFP4 weights plus a 47.68 GiB n-gram table read from NVMe, and it needs a patched vLLM nightly. Its licence (Qwen Community License 1.0) was not mentioned. | Corrected, and now the Option 2 deep-thinking model with the caveats and licence note. |
| 3 | Weights table: Qwen3.8-27B NVFP4 "~16-18 GB" (17.6 GB is the Q4 GGUF; NVFP4 is reported at ~21 GB), Coder-Next "~43 GB" (reported 46 GB). Total ~89 GB, not ~82 GB. | Corrected; the 0.85 fraction plan still fits but is tighter. |
| 4 | "Public benchmarks used vLLM 0.31". | The December 2026 community benchmarks used builds from 0.26 up to 0.34 nightlies; reworded. |
| 5 | Health checks used `curl` inside the vLLM image, which may not exist there. | Health checks use Python's `urllib` (the image always has Python). |
| 6 | The Open WebUI key had to be created by hand and pasted into `.env` (chicken-and-egg with the first start). | The key is generated in `.env` and registered in LiteLLM by the `litellm-bootstrap` container. |
| 7 | Secrets were `CHANGE_ME` placeholders. | `make-env.sh` generates every secret that can be generated. |
| 8 | Two compose files, a separate HAProxy config, a LiteLLM config and a Postgres init script. | One `docker-compose.yml` with profiles and inline configs; HAProxy removed from the default stack (Appendix A). |
| 9 | One fixed layout (all models on both nodes with HAProxy failover). | Three options with memory budgets, failover behaviour and cable advice. |
| 10 | Benchmark links (EdgeBench, ThreatFrontier) could not be re-verified. | Replaced by the sources listed in References, checked on 2026-12-13. |
| 11 | Entra, Cloudflare, Intune and Open WebUI steps. | Reviewed, unchanged in substance. Variable names still need a cross-check against the Open WebUI version you pin. |
| 12 | vLLM was described only as "use a GB10 build"; the image, the NGC login and the tuning flags were left to the reader. | Added [section 5](#5-serving-the-models-with-nvidia-vllm-ngc): the NVIDIA NGC container, registry login, digest pinning, one-process-per-model layout, the flags that matter on a GB10 and how to read vLLM's own KV-cache/concurrency numbers. |
| 13 | The relationship between vLLM and LiteLLM was implicit. | [Section 5.5](#55-how-vllm-and-litellm-work-together) now states the three-part contract (alias, key, `/v1` base URL), the alias mapping table and a direct-vs-gateway test that isolates which layer is broken. |
| 14 | The public hostname was a generic placeholder, and other guides in this series use DuckDNS. | The guide now uses **your own domain** (`ai.publicdomain.com`), explains why no DuckDNS updater is needed, and keeps the Cloudflare Tunnel as the only supported publishing path on the default stack. |

---

## References

- [NVIDIA NGC: vLLM container](https://catalog.ngc.nvidia.com/orgs/nvidia/-/containers/vllm) — image `nvcr.io/nvidia/vllm:26.11-py3`, signed, multi-arch
- [NVIDIA NGC: create an API key](https://org.ngc.nvidia.com/setup/api-keys) and [NGC container user guide](https://docs.nvidia.com/ngc/ngc-catalog-user-guide/index.html)
- [NVIDIA vLLM container release notes](https://docs.nvidia.com/deeplearning/frameworks/vllm-release-notes/index.html)
- [vLLM documentation](https://docs.vllm.ai/en/latest/), [CLI `serve` reference](https://docs.vllm.ai/en/latest/cli/serve.html) and [optimization guide](https://docs.vllm.ai/en/latest/configuration/optimization.html)
- [NVIDIA DGX Spark User Guide: ConnectX-7 networking and approved QSFP cables](https://docs.nvidia.com/dgx/dgx-spark/spark-clustering.html)
- [NVIDIA playbook: Connect Two Sparks](https://build.nvidia.com/spark/connect-two-sparks)
- [GPUwerk: best open-weight coding models, December 2026](https://gpuwerk.com/blog/best-open-weight-coding-models/)
- [GPUwerk: Qwen3.8-Flash-Next on a DGX Spark](https://gpuwerk.com/docs/models/qwen3-8-flash-next/)
- [GPUwerk DGX Spark benchmarks](https://gpuwerk.com/docs/benchmarks/)
- [OpenClaw DC: best models for DGX Spark, 1 to 4 Sparks](https://openclawdc.com/blog/best-models-dgx-spark/)
- [Tokenstead: which models run on a DGX Spark](https://tokenstead.ai/dgx-spark)
- [Qwen3-Coder-Next NVFP4 for GB10 (model card)](https://huggingface.co/saricles/Qwen3-Coder-Next-NVFP4-GB10)
- [LiteLLM proxy documentation](https://docs.litellm.ai/docs/simple_proxy)
- [Open WebUI documentation](https://docs.openwebui.com/)
- [Open MobileUI on the App Store](https://apps.apple.com/app/open-mobileui/id6754266176)
- [Conduit (Open WebUI client)](https://github.com/cogwheel0/conduit)

Treat all speed numbers as third-party measurements of a single model running alone; most are reported by their authors and not reproduced here.

## License

MIT
