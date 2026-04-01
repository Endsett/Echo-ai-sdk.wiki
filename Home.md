# Welcome to the Echo AI SDK Wiki

Welcome to the official developer documentation for the **Echo AI SDK**. 

## Our Vision

The AI ecosystem is currently fractured. Developers who want to build a truly production-ready AI application typically have to stitch together five different libraries: one for calling the LLM (like OpenAI), one for managing complex vectors/RAG (like LangChain), one to orchestrate chat history, another for Voice capabilities, and entirely arbitrary architectures for routing around rate limits or tracking ROI.

**Our vision for Echo AI** is to provide a unified, enterprise-grade, "batteries-included" SDK. We believe that building Tier-1 Customer Support conversational agents, multi-agent swarms, and voice systems should be declarative, inherently type-safe, and infinitely scalable without relying on black-box microservices.

## What Makes Echo Different?

Echo isn't just another API wrapper. It is heavily engineered to handle the complexities of production scale:

1. **Unbreakable Reliability (The Gateway):** The `AIModelGateway` acts as a load-balancer. If OpenAI is rate-limiting you, Echo instantly falls back to Anthropic or AWS Bedrock invisibly. It supports mathematically perfect exponential backoff out of the box.
2. **Real Semantic Memory (Honcho):** Instead of storing raw chat arrays that exceed token limits, Echo natively integrates with [Honcho](https://honcho.dev/) to provide your stateless Agents with actual semantic reasoning, continuous tracking, and entity insights across thousands of historic sessions.
3. **Structured Execution (Zod to MCP):** LLMs frequently hallucinate JSON objects. Echo SDK forces models into geometric compliance using `agent.executeStructured(...)`, meaning your backend receives native TypeScript objects confidently, 100% of the time.
4. **Native Realtime Voice:** You can seamlessly weave Whisper Speech-to-Text, Neural TTS, and Cosine-Similarity Speaker Enrolling algorithms into your pipeline without setting up external Python servers.
5. **Business ROI Tracking:** Built-in hooks automatically calculate Token Cost Burn versus your explicitly logged Value Generation, making it trivial to build executive tracking dashboards.

---

## The Complete Developer Guide

Dive into the library sequentially to master building orchestrations from scratch, or jump straight to the exact feature you need.

### 📚 Getting Started
- [01. Installation and Environment Setup](./01-Installation-and-Setup.md)
- [02. Quickstart Guide (Your first server & Widget)](./02-Quickstart.md)

### 🏗️ Core Architecture
- [03. The AI Gateway (Failover & Load Balancing)](./03-The-AI-Gateway.md)
- [04. Prompts and Completions (A/B Registries & Streaming)](./04-Prompts-and-Completions.md)
- [05. Middleware Pipeline (Intercepting Logic)](./05-Middleware-Pipeline.md)

### 🤖 Building Agents
- [06. Tools and Actions (Zod Schema execution)](./06-Tools-and-Actions.md)
- [07. Structured Outputs (Forcing JSON Compliance)](./07-Structured-Outputs.md)
- [08. Multi-Agent Orchestration (Pipelines & Routing)](./08-Multi-Agent-Orchestration.md)

### 🧠 Memory & Knowledge
- [09. Memory Management (Integrating Honcho.dev)](./09-Memory-Management.md)
- [10. RAG and Grounding (Ingesting PDFs & URLs)](./10-RAG-and-Grounding.md)

### 🎤 Voice AI (EchoVoice)
- [11. Speech-to-Text Transcription](./11-Speech-to-Text-Whisper.md)
- [12. Text-to-Speech Synthesis](./12-Text-to-Speech-Synthesis.md)
- [13. Speaker Recognition (Voiceprint Verification)](./13-Speaker-Recognition.md)

### 💼 Enterprise & Operations
- [14. Analytics and ROI Tracking](./14-Analytics-and-ROI.md)
- [15. Human Handoff and Sentiment Escalation](./15-Human-Handoff-and-Sentiment.md)

---

*Ready to start? Head directly to [Installation and Setup](./01-Installation-and-Setup.md).*
