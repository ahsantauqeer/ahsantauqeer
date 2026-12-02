# Mohammed Ahsan Tauqeer

AI / LLM engineer based in Hyderabad, India. I build LLM systems and measure whether they actually work: retrieval, agents, model serving and small fine-tuned models.

B.E. Computer Science (Artificial Intelligence and Data Science), Muffakham Jah College of Engineering and Technology, 2026.

## Projects

The three projects below fit together. The gateway serves every model call, ResearchPilot is the application built on it, and rp-judge is a small model trained to take over one step of ResearchPilot's agent.

- **[LLMOps Platform](https://github.com/ahsantauqeer/llmops-platform)**: an OpenAI-compatible gateway in front of local and hosted models, with routing, failover, streaming, caching and Prometheus/Grafana metrics.
- **[ResearchPilot](https://github.com/ahsantauqeer/researchpilot)**: an agentic RAG assistant built with LangGraph. It answers questions across PDFs with citations that are checked in code, and says so when the documents do not contain the answer.
- **[rp-judge](https://github.com/ahsantauqeer/rp-judge)**: a Qwen2.5-1.5B model distilled from gpt-oss-120b with LoRA. Inside ResearchPilot it cut the median time per question from 29 s to 6 s with no loss in answer quality. Published on Ollama as [ahsanashlad2011/rp-judge](https://ollama.com/ahsanashlad2011/rp-judge).

Each repository includes technical documentation covering the design decisions and measured results.

## Tools

Python, FastAPI, LangGraph, Qdrant, Ollama, vLLM, PostgreSQL, Redis, Docker, Kubernetes, AWS, Prometheus, Grafana.
