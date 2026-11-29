# Dmitrii Suchkov

Senior AI engineer · AI agents · LLM evals · MCP · Buenos Aires, Argentina

7+ years on production products, 4 of them on AI products. I build AI agent features and the tooling that keeps them reliable.

- Now: Sumsub (identity verification). I own the generative UI of our AI assistant (RAG over our docs and each client's data, on an LLM trained in-house, used by 100+ business clients). The model fills a schema of 20+ UI components and the chat renders them as the answer streams, so users turn features on right in the chat. Feature-setup questions reaching support fell 90% in 3 months.
- Evals: co-built the assistant's LLM-as-judge eval pipeline: ~350 regression cases from real client queries, graders checked against human labels, and a CI gate on every prompt or model change. It caught 20+ regressions and cut hallucinations from 25% to 8%.
- Agent tooling: Claude Code skills used by up to 500 engineers at Sumsub for code review and multi-step dev tasks.
- Building: [mcp-tollgate](https://github.com/Koobi33/mcp-tollgate), an open source MCP gateway. It dedupes side-effect tool calls, stops loops, asks a human before risky calls, pins tool schemas in a lockfile, and replays recorded calls as regression tests or promptfoo evals. Every call gets an OpenTelemetry trace.
- Open source: contributor to LangChain JS, Vercel AI SDK, goose and other MCP clients.
- Before: Prisma Labs (Lensa Magic Avatars, on-device content moderation with TensorFlow.js).
- Education: 42 Paris.

[LinkedIn](https://www.linkedin.com/in/suchkov-dv/) · Telegram [@koobi33](https://t.me/Koobi33) · koobi33@gmail.com
