# Mohamad Kabalan

**Senior Software Engineer · Applied AI: agents, RAG, MCP, evals**

11 years building and running production web systems in PHP/Laravel, Python/FastAPI, TypeScript/React and PostgreSQL on AWS. For the last 3 years I've been shipping LLM features to production: tool-using agents with human approval, retrieval, and the evaluation needed to trust them.

### What I build

- **Agents that are safe to put near real data.** Authorization lives in the transport, not the prompt. Writes are confirm-then-commit, risky actions wait for a human, and red-team evals check that the policy holds.
- **AI inside existing products.** I add LLM features to Laravel and Python systems without a rewrite, keeping them observable and cost-controlled.
- **Reliable backends.** Idempotent APIs, transactional job dispatch, distributed locks and rate limits, zero-downtime deploys with rollback.
- **Legacy modernisation.** I take old applications to current framework versions with tests, static analysis and CI/CD.

### Featured work

| Project | What it shows |
|---|---|
| [relay-support-agent](https://github.com/Mohamadkabalan/relay-support-agent) | A customer-support agent that acts only through its own **MCP server**. It has a hand-written agent loop on the Claude API, per-turn signed identity, a policy engine, **human-in-the-loop** approvals, vector retrieval chosen by a retrieval eval, and an eval harness with 23 scenarios (8 red-team) that grades the final database state. |
| [flights](https://github.com/Mohamadkabalan/flights) | An idempotent asynchronous REST API in Laravel 12 / PHP 8.5. Jobs are dispatched only after the database commit, stuck work is recovered automatically, and it ships in a production container with an AWS CodeBuild → ECR → ECS pipeline. |
| [just-lite](https://github.com/Mohamadkabalan/just-lite) | A live client site taken from Laravel 8 to 13. It now has Larastan, ~70 security, SEO and accessibility tests, and an SSH deploy pipeline with backup, health check and rollback. |
| [capslock-event-handler](https://github.com/Mohamadkabalan/capslock-event-handler) | A distributed event loader in Symfony with ports and adapters, atomic Redis throttling (Lua), distributed locks, persistent cursors and exponential backoff. |
| [dynamic-portfolio](https://github.com/Mohamadkabalan/dynamic-portfolio) | Next.js 16 and React 19 with an embedded Sanity Studio, typed GROQ, and signed-webhook cache revalidation, deployed on Netlify. |

### Stack

**Languages:** PHP · Python · TypeScript · JavaScript · SQL
**Backend:** Laravel · Symfony · FastAPI · Node.js · PostgreSQL / pgvector · MySQL / MariaDB · Redis
**Frontend:** React · Next.js · Vue · Tailwind CSS
**AI:** Claude and OpenAI APIs · MCP · agents and tool use · RAG and embeddings · evals and red-teaming · OpenTelemetry / Phoenix tracing
**Delivery:** Docker · AWS (ECS, ECR, CodeBuild, CloudFront) · GitHub Actions · Terraform · Kubernetes

Open to remote Senior, Staff and AI Engineer roles.
