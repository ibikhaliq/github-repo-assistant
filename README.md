# RepoLens | AI GitHub Repository Assistant

**RepoLens** is a full-stack GitHub repository analysis tool that helps developers understand unfamiliar codebases with AI-generated summaries, hybrid search, and retrieval-augmented question answering.

**Live demo:** https://repolens.18.190.128.162.sslip.io  
**Source code:** https://github.com/ibikhaliq/github-repo-assistant

> **Deployment status:** Hosted on AWS EC2 behind a Dockerized Caddy HTTPS reverse proxy. The demo is password-protected; access credentials are available upon request. HTTPS and authenticated and unauthenticated health checks have been verified. End-to-end indexing and Q&A remain under testing. The demo URL uses the instance's public IP and may change.

## Features

- Clone and analyze public GitHub repositories.
- Summarize source files with OpenAI.
- Create 768-dimensional semantic embeddings using **Nomic Embed Text** served by **Ollama**.
- Combine keyword and semantic retrieval for repository-specific RAG answers.
- Cache indexes based on the repository's Git commit to avoid unnecessary reprocessing.
- Run repository indexing asynchronously with **Redis + RQ** workers.
- Poll job status from the web UI.
- Run automated tests and Docker builds through GitHub Actions.

## Architecture

```text
Browser
   |
   v
Caddy (HTTPS + HTTP Basic Authentication, AWS EC2)
   |
   v
FastAPI + Jinja2 frontend
   |                      \
   | enqueue job           \ ask question
   v                       v
Redis / RQ              Hybrid retrieval
   |                       |
   v                       v
Indexing worker         OpenAI answer generation
   |
   +--> Clone repository / summarize files (OpenAI)
   |
   +--> Embed summaries (Ollama + nomic-embed-text)
   |
   +--> Persist commit-aware summaries and embeddings
```

The current EC2 deployment uses **Docker Compose** and a shared host-mounted `repositories/` directory for the API and worker. Redis and Ollama are not intended to be publicly exposed. A separate local Kubernetes/kind proof of concept has also been built; **EKS is not the current hosting environment**.

## Technology

| Layer | Tools |
| --- | --- |
| Backend | Python, FastAPI, REST API, Jinja2 |
| AI / RAG | OpenAI API, Ollama, Nomic Embed Text, hybrid retrieval |
| Async processing | Redis, RQ, separate worker container, job polling |
| Data / caching | Git repositories, JSON summaries / embeddings, commit-aware cache |
| Containers | Docker, Docker Compose |
| Cloud | AWS EC2, Amazon ECR, IAM / GitHub Actions OIDC |
| CI | GitHub Actions, pytest, Python compilation, Docker build |
| Reverse proxy | Caddy, HTTPS / Let's Encrypt |
| Kubernetes experiments | kind, kubectl, local Redis / worker / Ollama deployments |

## Run locally

Prerequisites: Docker and Docker Compose.

```bash
git clone https://github.com/ibikhaliq/github-repo-assistant.git
cd github-repo-assistant
```

Create a local, **untracked** `.env` file:

```dotenv
OPENAI_API_KEY=replace_with_your_openai_api_key
OLLAMA_EMBEDDING_MODEL=nomic-embed-text
```

Start the stack and download the embedding model:

```bash
docker compose up -d --build
docker compose exec ollama ollama pull nomic-embed-text
curl http://127.0.0.1:8000/health
```

Open http://127.0.0.1:8000.

**Security:** Never commit `.env` or API keys. The checked-in `docker-compose.yml` is a local-development configuration; it publishes development ports. Do **not** run it unchanged on a public host. The EC2 deployment uses private service bindings and a separate Caddy configuration.

## Security and production readiness

RepoLens is deployed on AWS EC2 using Docker Compose and Caddy as an HTTPS reverse proxy.

The hosted demo uses HTTP Basic Authentication to restrict access. Unauthenticated requests to the demo's health endpoint return `401 Unauthorized`, and authenticated requests return `200 OK` (verified December 16, 2026). Backend services such as Redis and Ollama communicate through private Docker networking rather than publicly exposed ports.

The project is under active development, with ongoing improvements focused on:

- Application security and input validation.
- API reliability and resource management.
- Background job performance and scalability.
- Automated testing and deployment robustness.

RepoLens is currently intended as a controlled demonstration and portfolio project rather than a production-scale service.

**Deployment note:** The live EC2 Caddy configuration includes authentication settings not present in the public example Caddyfile. Do not overwrite the live configuration with the public example without preserving access controls. Never commit credentials or password hashes.

## Continuous integration / image publishing

On pull requests, GitHub Actions installs dependencies, compiles Python files, runs pytest, and builds the Docker image.

On pushes to `main`, the workflow additionally assumes a narrowly scoped AWS IAM role using **GitHub OIDC**, logs into Amazon ECR in `us-east-2`, and pushes an image tagged with the commit SHA. No long-lived AWS access keys are required in GitHub Actions.

ECR image publishing and EC2 application deployment are **separate steps** in the current setup. An automatic EC2 rollout is not yet configured.

## Example questions

- Which files implement the API endpoints?
- How does repository indexing work?
- Where are embeddings generated and stored?
- How does the application retrieve code context?
- What happens when a repository's latest commit changes?

## Current limitations and planned work

- Complete end-to-end public demo testing and continue security and resource-management improvements.
- Maintain a sanitized, deployment-ready example configuration without publishing live credentials.
- Stabilize the demo hostname (e.g. Elastic IP and custom domain).
- Add durable cloud storage and job metadata before scaling API and worker pods independently.
- Expand integration tests, monitoring, and production authentication / rate limits.
- Continue the Kubernetes / EKS migration after the public demo is reliable.

## License

See repository licensing information if a license file is added.
