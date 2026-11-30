<h1 align="center">Satyam Mishra</h1>

<p align="center">
  <b>Staff AI Engineer</b> · LLM Agents · Multi-Agent Systems · RAG · MCP · SLM Fine-tuning
</p>

<p align="center">
  <a href="https://linkedin.com/in/satyamml"><img src="https://img.shields.io/badge/LinkedIn-satyamml-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Experience-5%2B%20years%20AI%2FML-111827?style=for-the-badge" alt="5+ years">
  <img src="https://img.shields.io/badge/Based%20in-Noida%2C%20India-111827?style=for-the-badge" alt="Noida, India">
</p>

---

I build **production AI systems that real businesses run on**: multi-agent platforms, permission-aware RAG, fine-tuned small models and real-time voice agents, all with eval gates and latency budgets.

I own the architecture and reliability of AI services for a B2B SaaS platform serving **200+ companies**, end to end.

## ⚡ Impact at a glance

| | |
|---|---|
| 🧠 **200+ companies** | served by a multi-agent assistant I architected, at **under 3s P95** |
| 🚀 **29s → 5.2s** | P95 latency on an LLM document parser (**5x faster**) |
| 💸 **30%+** | lower LLM spend from per-node model routing |
| 🎯 **31.1%** | better retrieval relevance, **90%+** answer accuracy on permission-aware RAG |
| ⚙️ **~17.9K RPM** | at **168ms P95** with **0% errors** on a GPU duplicate-detection service |
| ⏱️ **Half a day → under a minute** | to build a no-code workflow from a plain-English prompt |
| 📞 **6,000+ calls/day** | on a production voice agent at **99.5% uptime** |
| 📈 **3x CTR** | (+200%) from a recommender system serving **1M+ readers** |

## 🛠️ What I've built

**🤖 Multi-agent assistant over MCP**
A LangGraph supervisor routes each request to action, policy or analytics agents. The ReAct action agent runs 15+ tools through tenant-scoped MCP servers. A dedicated decision model handles routing, safety checks and output validation, with LLM fallback. It cut manual ops workload by 30% and drives new deals and renewals.

**🧩 Prompt-to-workflow builder with a fine-tuned SLM**
It turns plain English into a runnable no-code workflow across 70+ node types. I fine-tuned a small language model (LoRA/QLoRA) to write the DSL that the nodes execute. A 200+ prompt eval harness blocks any release below 95% valid workflows.

**🔐 Permission-aware RAG**
MongoDB hybrid search with re-ranking over 200K+ document chunks. Every user only retrieves what their access level allows, so documents can't leak. Answers come back 85% faster.

**⚡ LLM latency and cost engineering**
I profiled parsers in New Relic and found that LLM inference was the bottleneck. I moved inference to GPT-OSS-120B on Cerebras, with OpenAI fallback and TPM circuit breaking, which made the parser 5x faster. I also cut agent LLM cost by 30%+ with per-node model routing.

**👁️ Visual and text duplicate detection at scale**
Hybrid matching with CLIP/DINOv2, pHash and OCR runs on RunPod GPUs, with async Azure Service Bus ingestion. It holds ~17.9K RPM at 168ms P95 with 0% errors.

**🎙️ Real-time voice agents**
An outbound calling agent on LiveKit with Sarvam STT/TTS that handles streaming audio, turn-taking and interruptions live. Before that, I shipped a Plivo voice agent running 6,000+ calls a day at 99.5% uptime and 89% call completion.

**🎬 Generative AI video reports**
A pipeline that creates a personalised, lip-synced video of a doctor explaining each patient's results, built with Wav2Lip and neural TTS and rendered on GPU. Report creation time dropped 90%.

**📰 Recommender system for 1M+ readers**
Collaborative filtering (ALS) combined with content embeddings in TensorFlow, fed by a BigQuery → Dask → Airflow → MongoDB pipeline. In A/B tests, CTR tripled and engagement rose 70%.

## 🧰 Tech stack

**AI systems:** LLM agents · multi-agent orchestration · MCP · tool calling · RAG · hybrid search · re-ranking · LLM evals · guardrails

**Fine-tuning:** LoRA · QLoRA · quantization (GGUF, AWQ, GPTQ)

<p>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=anthropic&logoColor=white" alt="MCP">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Qwen-615CED?style=flat-square" alt="Qwen">
  <img src="https://img.shields.io/badge/GPT--OSS-10A37F?style=flat-square" alt="GPT-OSS">
  <img src="https://img.shields.io/badge/Cerebras-F15A29?style=flat-square" alt="Cerebras">
</p>
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/MongoDB%20Vector%20Search-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white" alt="BigQuery">
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" alt="Airflow">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure">
  <img src="https://img.shields.io/badge/RunPod-673AB7?style=flat-square" alt="RunPod">
  <img src="https://img.shields.io/badge/New%20Relic-1CE783?style=flat-square&logo=newrelic&logoColor=black" alt="New Relic">
  <img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white" alt="k6">
</p>
<p>
  <img src="https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square" alt="LiveKit">
  <img src="https://img.shields.io/badge/Plivo-4B286D?style=flat-square" alt="Plivo">
  <img src="https://img.shields.io/badge/Sarvam%20STT%2FTTS-FF6B00?style=flat-square" alt="Sarvam">
  <img src="https://img.shields.io/badge/CLIP%20%2F%20DINOv2-0467DF?style=flat-square" alt="CLIP / DINOv2">
  <img src="https://img.shields.io/badge/Wav2Lip-555555?style=flat-square" alt="Wav2Lip">
  <img src="https://img.shields.io/badge/ResNet50-555555?style=flat-square" alt="ResNet50">
</p>

## 🧭 How I engineer AI

- **Evals before releases.** No model or prompt change ships without passing an eval gate.
- **Latency is a feature.** I profile first, then route each step to the right model and provider.
- **Fail soft.** Every system I build has provider fallback, circuit breakers and tracing.
- **Load-test before launch.** I run k6/Locust against production-shaped traffic, not happy paths.
- **Permissions are part of retrieval.** RAG has to respect who is asking.

I also lead design reviews and mentor engineers, and I set team standards for tracing, provider fallback and pre-release load testing.

---

<p align="center">
  💬 Open to conversations on agentic systems, production RAG and LLM infra. <a href="https://linkedin.com/in/satyamml">Reach out on LinkedIn</a>.
</p>
