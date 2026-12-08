<p align="center">
  <img src="./mountain-clouds-header.webp" alt="Mountains above the clouds" width="100%" />
</p>

# Felipe Marques

Software Engineer | Applied AI | AI Agents in Production | Full-Stack & AWS

[Portfolio](https://felipersas-dev.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/felipemarques-dev/)

## Experience

**Mid-Level Full-Stack Developer | AI Agents & Fintech, Keeper** · Jun 2026 – present

- Architected the company's AI assistant platform with three agents (support, graduation committee and student) across admin panel, web and mobile app, serving more than 5,000 users a month and cutting human support by 60%.
- Built more than 30 FastAPI tools connecting the agents to balances, sales, installments, tickets and contracts, with OpenAI models, RAG over a versioned knowledge base and prompt injection blocking.
- Implemented streamed replies across three frontends with a TypeScript kit, so users pay installments, reissue bills and download reports inside the chat.
- Cut average CPU and memory usage on ECS by 25% through AWS and HTTP client reuse and Granian and Docker tuning.

**Co-Founder & Software Engineer | Agentic AI & Automation, FazzLeads** · Jun 2024 – present

- Shipped a WhatsApp AI agent for 7 paying real estate clients and thousands of leads a month, replying within seconds and booking around 200 property visits a month.
- Replaced GoHighLevel's native AI, limited to fixed actions, with an architecture on Mastra AI, function calling and an in-house MCP server, keeping the client's CRM.
- Split the service into function-specific agents with human handoff and versioned prompts with rollback, and implemented RAG with pgvector over property data.
- Created reactivation campaigns prepared by the AI and approved by the client, raising the response rate by 62%.

## Projects

- **[Fraud Detection](https://github.com/felipersas/fraud-detection):** neural network on 1.85M simulated card transactions. Features from each card's previous 24 hours raised PR-AUC from 0.855 to 0.966. Served with ONNX and FastAPI.
- **[Mini-GPT](https://github.com/felipersas/mini-gpt):** decoder-only GPT written from scratch in PyTorch, trained on Machado de Assis and Portuguese Wikipedia.
- **[Crash Game](https://github.com/felipersas/crash-game):** real-time multiplayer game with a saga over RabbitMQ, a double-entry ledger and provably fair rounds.
- **[Democraft](https://github.com/felipersas/democraft):** product demos written in TypeScript, run by Playwright and rendered with Remotion.

## Stack

- **AI:** LLM agents, RAG, MCP, pgvector, Mastra AI, LangChain, LangGraph, OpenAI API, PyTorch, TensorFlow
- **Backend:** TypeScript, Python, Go, NestJS, FastAPI, Flask
- **Data and infra:** PostgreSQL, Redis, RabbitMQ, AWS, Docker
- **Frontend:** React, Next.js, Angular, React Native
