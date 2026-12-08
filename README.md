# 𝙷𝚒 𝚝𝚑𝚎𝚛𝚎, 𝙸'𝚖 𝚆𝚒𝚕𝚕𝚒𝚊𝚖 𝙲𝚘𝚘𝚔𝚎 👋

**Elixir engineer obsessed with knowledge organisation and search, from the data model up.**

[![My Skills](https://skillicons.dev/icons?i=elixir,rust,python,pytorch,postgres,docker,terraform,ansible,cloudflare,linux)](https://skillicons.dev)

I build systems that turn data into **searchable, indexed insights**, while securely owning their production. My search engine, [**Pons**](https://pons.williamcooke.net), is **Elixir and OTP** coordinating **Python**, **Rust** and **RocksDB**. It serves **100M+ records** as hybrid semantic search with a **p50 under 100 ms** from an 8 GB server. My non-profit startup, [**Tesserarum**](https://tesserarum.org), models **42,550 painters** on **CIDOC CRM** and **Linked Art** and reconciles every source's competing claims.

## **Search & Knowledge Systems**

- [**Pons**](https://pons.williamcooke.net) - Hybrid semantic search over **100M+ academic records**. Fuses dense retrieval (**FAISS**) and sparse **BM25** (**Tantivy**) with **Reciprocal Rank Fusion** in Elixir, and ranks papers by how far their influence reaches beyond their field, using a **Rao-Stirling** diversity measure over **2.8B citation edges**. Topic-sharded FAISS index, served from an 8 GB, **€17-a-month** server. **DVC**-versioned build pipeline, deployed with **GitHub Actions**. Stack: **Elixir · OTP · Bumblebee · Rust · FAISS · RocksDB · ClickHouse**
- [**Tesserarum**](https://tesserarum.org) - Non-profit art history atlas of **42,550 painters**, built from **Wikidata** and cross-referenced with **ULAN** and **RKD**. Reconciles competing claims from each source and detects date conflicts automatically. Serves **154k requests a month** at **99.96% reachability** from a hardened **€5.90** VPS. Stack: **Julia · Go · SQLite · Terraform · Ansible**
- [**New Model Army**](https://github.com/WillC33/new-model-army) - **Elixir** semantic model router. Uses local embeddings (**Bumblebee** + MiniLM) to classify prompts and route them to the right model tier, so the routing decision needs no API call

## **Machine Learning**

- [**midi-gpt**](https://github.com/WillC33/midi-gpt) - Custom decoder-only **transformer** for conditioned symbolic music generation, built from first principles. Trained on **230M tokens** of piano MIDI (GiantMIDI + MAESTRO) with a **REMI** tokenisation pipeline and a conditioning vocabulary (composer, period, form, key) derived from **music21** analysis. Validated a pretrain → fine-tune strategy against published benchmarks, and preparing a **300M-parameter** training run (H200, **RoPE** + sliding-window attention) on a ~5B-token corpus. Stack: **PyTorch · miditok · DVC · music21**
- [**william-tell**](https://github.com/WillC33/william-tell) - Local **RAG** CLI that indexes Unix **man pages** into **ChromaDB**, retrieves relevant sections by semantic search, and asks a local LLM (**Ollama/phi4**) for a single shell command, ready to pipe into standard Unix workflows

## **Systems & Infrastructure**

- [**Pangea**](https://github.com/WillC33/pangea) - Fault-tolerant distributed monitoring platform in **Elixir**. Nodes cluster over **distributed Erlang**, with real-time **Phoenix LiveView** dashboards
- [**Ambrosia**](https://github.com/WillC33/ambrosia) - Production **Elixir** Gemini server with TLS, benchmarked at around **1,000 simultaneous connections**, with security tests in **ExUnit**
- [**pwyll**](https://github.com/WillC33/pwyll) - File and dependency security monitor for **Void Linux**. Combines **ClamAV**, **YARA** and **osv-scanner** in a runit-managed daemon with **inotify** watching and a **Textual** TUI for reviewing results

## **Web**

- [**traceinertia**](https://traceinertia.net) - A **JavaScript** code-as-art project exploring broken interfaces, memory and digital decay

## **Professional Experience**

**4+ years**

- Started in WordPress and web development
- Built enterprise ERP add-ons in **C#/.NET and React** for financial and enterprise products, where software has to be correct and secure. Working with legacy .NET honed my judgement for reliably modifying, refactoring and extending production code, and showed me the **BEAM** as an alternative
- Built a subscription SaaS platform in **Elixir** and **Phoenix LiveView** (Clamber Digital), with **Stripe**, **Oban** and **OAuth**

## **The Tools I Use**

- **Elixir and the BEAM:** Elixir, OTP, Phoenix, LiveView, Ecto, Oban, Bumblebee, Nx, Bandit, ExUnit
- **Knowledge and search:** FAISS, Tantivy, BM25, RocksDB, ontological data modelling
- **Infrastructure:** Linux, Docker, Terraform, Ansible, Caddy, systemd, Cloudflare, GitHub Actions
- **Data:** PostgreSQL, SQLite, ClickHouse, Python
- **Other languages:** Rust, Go, Julia, F#, OCaml, C#/.NET, TypeScript
- **Machine learning:** PyTorch, Hugging Face, sentence-transformers, ONNX, MLflow, DVC

## **Let's Connect**

I am open to discussing projects that align, or connecting with other passionate engineers.

- [Website](https://williamcooke.net)
- [LinkedIn](https://linkedin.com/in/williamcooke_)
- [Email](mailto:hello@williamcooke.net)
