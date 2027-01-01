# Awesome LLMOps



[![Awesome Lists](https://srv-cdn.himpfen.io/badges/awesome-lists/awesomelists-flat.svg)](https://github.com/awelist/awesome) [![GitHub Sponsor](https://srv-cdn.himpfen.io/badges/github/github-flat.svg)](https://github.com/sponsors/awelist) [![Buy Me a Coffee](https://srv-cdn.himpfen.io/badges/buymeacoffee/buymeacoffee-flat.svg)](https://buymeacoffee.com/awesomelists) [![Ko-Fi](https://srv-cdn.himpfen.io/badges/kofi/kofi-flat.svg)](https://ko-fi.com/awesomelists) [![X](https://srv-cdn.himpfen.io/badges/twitter/twitter-flat.svg)](https://x.com/awelist) [![Facebook](https://srv-cdn.himpfen.io/badges/facebook-pages/facebook-pages-flat.svg)](https://www.facebook.com/awesomelists) [![PayPal](https://srv-cdn.himpfen.io/badges/paypal/paypal-flat.svg)](https://www.paypal.com/donate/?hosted_button_id=3LLKRXJU44EJJ) [![DOI](https://zenodo.org/badge/1010316756.svg)](https://doi.org/10.5281/zenodo.19680500)

📌 This repository is archived with Zenodo and can be cited using the DOI above.

> A curated list of tools, frameworks, platforms, and resources for Large Language Model Operations (LLMOps) — enabling production-ready, scalable, and reliable LLM applications.

LLMOps is the emerging practice of managing the lifecycle of large language models, including fine-tuning, deployment, monitoring, evaluation, versioning, and observability — similar to MLOps but optimized for LLMs and generative AI systems.

_Support ongoing maintenance and curation via [GitHub Sponsors](https://github.com/sponsors/awelist)._

## Table of Contents

- [Overview & Learning](#overview-learning)
- [Model Training & Fine-Tuning](#model-training-fine-tuning)
- [Evaluation & Benchmarking](#evaluation-benchmarking)
- [Serving & Inference](#serving-inference)
- [Monitoring & Observability](#monitoring-observability)
- [Prompt Engineering & Management](#prompt-engineering-management)
- [Data Management](#data-management)
- [Security & Safety](#security-safety)
- [Platforms & Frameworks](#platforms-frameworks)
- [Tooling Ecosystem](#tooling-ecosystem)
- [Related Awesome Lists](#related-awesome-lists)
- [Contribute](#contribute)
- [License](#license)

## Overview & Learning

- [LLMOps Guide (Weights & Biases)](https://wandb.ai/site/articles/llmops-the-new-mlops) – High-level overview of LLMOps concepts and tools.
- [LLMOps Field Guide (Fiddler)](https://www.fiddler.ai/blog/llmops-a-field-guide) – A breakdown of the infrastructure stack for LLMOps.
- [LangChain Cookbook](https://github.com/hwchase17/langchain-cookbook) – Recipes for building with LangChain and LLMs.
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) – Practical LLM lifecycle, from training to deployment.

## Model Training & Fine-Tuning

- [Hugging Face Transformers](https://github.com/huggingface/transformers) – Leading library for pre-trained and fine-tunable LLMs.
- [PEFT](https://github.com/huggingface/peft) – Parameter-Efficient Fine-Tuning methods for LLMs.
- [LoRA](https://arxiv.org/abs/2106.09685) – Lightweight fine-tuning strategy for large models.
- [Colossal-AI](https://github.com/hpcaitech/ColossalAI) – Framework for efficient distributed LLM training.

## Evaluation & Benchmarking

- [Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard) – Benchmarking open LLMs.
- [Helm](https://crfm.stanford.edu/helm/latest/) – Stanford’s framework for evaluating LLMs across tasks.
- [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) – Test harness for LLM evaluation.
- [TruLens](https://github.com/truera/trulens) – LLM observability and feedback tracking.
- [ShardEval](https://github.com/aniketatgithub/shardeval) – Shards eval tasks into multi-turn conversations and measures the FULL vs CONCAT vs SHARDED accuracy drop, with a CI gate.
- [Evalkeeper](https://github.com/seanhudson/evalkeeper) – TypeScript evaluation harness for testing AI features against human-confirmed answer keys, comparing models on accuracy, must-pass checks, latency, and cost, and monitoring model performance drift.
- [Rook](https://github.com/LambdaTest/rook) – CLI for testing AI agents with generated functional and adversarial scenarios, live execution, and evidence-based evaluation of tool calls, outputs, and side effects.
- [AnonArk Promptfoo Deadline Checker](https://anonark.com/article-media/promptfoo-deadline) – Browser-based utility for comparing graded Promptfoo JSON exports by on-time pass rates and generation tokens per on-time passing case, using configurable latency deadlines.

## Serving & Inference

- [vLLM](https://github.com/vllm-project/vllm) – Fast and memory-efficient inference for LLMs with continuous batching.
- [TGI (Text Generation Inference)](https://github.com/huggingface/text-generation-inference) – High-performance inference server by Hugging Face.
- [DeepSpeed MII](https://github.com/microsoft/DeepSpeed-MII) – Low-latency inference for Hugging Face models.
- [Ray Serve](https://docs.ray.io/en/latest/serve/) – Scalable model serving via Ray.

## Monitoring & Observability

- [PromptLayer](https://www.promptlayer.com/) – Log, monitor, and manage prompts across LLM providers.
- [Arize AI](https://arize.com/) – LLM monitoring, evaluation, and prompt tracing.
- [Opik](https://github.com/comet-ml/opik) – Open-source LLM observability, evaluation, and tracing platform.
- [Latitude](https://github.com/latitude-dev/latitude-llm) – Open-source, MIT-licensed platform for improving production AI agents: observe traces, search semantically, and track recurring failures as issues.
- [WhyLabs](https://whylabs.ai/) – Observability for ML and LLM deployments.
- [TruLens](https://trulens.org/) – Feedback loop framework for evaluating and improving LLM apps.
- [Heron](https://github.com/Netis/heron) – Passive, SDK-free observability for LLM and agent traffic with wire-level tracing and topology reconstruction.
- [Uncoil](https://uncoil.dev) – Open-source (MIT) tracing for AI agents and LLM apps: step-by-step runs, the step that failed, and cost per run.

## Prompt Engineering & Management

- [LangChain](https://www.langchain.com/) – Modular framework for chaining LLM calls and prompts.
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) – Structured guide to writing effective prompts.
- [PromptFoo](https://github.com/promptfoo/promptfoo) – Compare, test, and evaluate LLM prompts easily.
- [Guidance](https://github.com/microsoft/guidance) – Prompt programming with structured control over model output.
- [AgentMark](https://github.com/agentmark-ai/agentmark) – Git-native platform to author prompts as Markdown, version them in your repo, and evaluate in CI.

## Data Management

- [Label Studio](https://github.com/heartexlabs/label-studio) – Open-source data labeling for fine-tuning and RAG pipelines.
- [Weaviate](https://weaviate.io/) – Vector database for semantic search and hybrid retrieval.
- [Pinecone](https://www.pinecone.io/) – Managed vector DB for similarity search and retrieval-augmented generation.
- [ChromaDB](https://www.trychroma.com/) – Open-source embeddings DB built for LLMs.

## Security & Safety

- [Guardrails AI](https://github.com/shreya-sharma/guardrails) – Validating and controlling LLM outputs.
- [Rebuff](https://github.com/sail-sg/Rebuff) – Open-source framework for prompt injection defense.
- [Giskard](https://github.com/Giskard-AI/giskard) – Testing, debugging, and securing LLM applications.
- [OpenAI Moderation API](https://platform.openai.com/docs/guides/moderation) – API for detecting harmful or unsafe content.

## Platforms & Frameworks

- [LangChain](https://github.com/hwchase17/langchain) – Infrastructure to build end-to-end LLM-powered apps.
- [LLamaIndex](https://github.com/jerryjliu/llama_index) – Connect data sources to LLMs via indexing.
- [RAGStack (Haystack)](https://haystack.deepset.ai/) – Retrieval-augmented generation framework.
- [FastChat](https://github.com/lm-sys/FastChat) – Open platform for serving and fine-tuning chat LLMs.
- [Agent Barn](https://agentbarn.dev) – Open-source control plane for AI agents on your own Kubernetes cluster, with per-agent costs, access controls and audit logs.

## Tooling Ecosystem

- [ai-panel](https://github.com/ai-dashboad/ai-panel) — MIT-licensed, self-hosted AI API gateway with OpenAI and Anthropic-compatible endpoints, provider key pools, routing and failover, rate limits, usage tracking, and prepaid customer billing.
- [Weights & Biases](https://wandb.ai/) – Track and visualize model training and performance.
- [MLflow](https://mlflow.org/) – Platform for managing the ML lifecycle.
- [PromptLayer](https://github.com/promptlayer/promptlayer-python) – Middleware for logging and versioning prompt inputs and outputs.
- [OpenLLM](https://github.com/bentoml/OpenLLM) – Open-source platform to deploy and manage LLMs in production.
- [Kaeso](https://github.com/logicplanes/kaeso) – Self-hosted model gateway with request routing, spend limits, and OpenTelemetry trace export.
- [RK Gateway](https://github.com/ReiKappel/rk-gateway-public) – Self-hosted Python/FastAPI AI gateway with OpenAI and native Anthropic `/v1/messages` APIs, cost routing, exact-match response caching, per-key USD budgets, and an Agent Loop Guard.
-  [SeasAGI](https://github.com/SeasX/SeasAGI) – Open-source local LLM gateway that unifies multiple model provider channels behind a single endpoint, with smart routing, session stickiness, cost optimization, observability, and team governance; API keys stay on the local machine.

## Related Awesome Lists

- [Awesome Prompt Engineering](https://github.com/awelist/awesome-prompt-engineering)
- [Awesome Generative AI](https://github.com/awelist/awesome-generative-ai)
- [Awesome ChatGPT](https://github.com/awelist/awesome-chatgpt)
- [Awesome MLOps](https://github.com/awelist/awesome-mlops)

## Contribute

Contributions are welcome. Please ensure your submission fully follows the requirements outlined in [`CONTRIBUTING.md`](CONTRIBUTING.md), including formatting, scope alignment, and category placement.

Pull requests that do not adhere to the contribution guidelines may be closed.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
