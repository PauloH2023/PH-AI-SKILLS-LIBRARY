# aws-agentic-ai (cópia de terceiros)

- **Origem:** https://github.com/zxkane/aws-skills (commit `68530c6f296ccd2f5e99c79782f3e0fbf962c51a`, copiado em 08/12/2026)
- **Item da biblioteca:** 57
- **Licença:** MIT — Copyright (c) 2025 Mengxin Zhu. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills para trabalhar com AWS no Claude Code: infraestrutura como código (CDK e SST), arquiteturas serverless orientadas a eventos, custos e operações, IA agentic na AWS e configuração do MCP da AWS.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> AWS Bedrock AgentCore comprehensive expert for deploying and managing AI agents at scale. Use when working with any AgentCore service including Gateway, Runtime, Memory, Identity, Code Interpreter, Browser, Observability, Agent Registry, or Evaluations. Covers agent deployment, MCP tool integration, credential management, agent discovery, governance workflows, and automated quality assessment. Essential when user mentions AgentCore, agent runtime, agent registry, agent evaluation, MCP gateway, deploy agent, register MCP server, discover agents, evaluate agent quality, agent credentials, or wants to build, deploy, catalog, or monitor AI agents on AWS.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> AWS Bedrock AgentCore provides a complete platform for deploying and scaling AI agents with nine core services. This skill covers service selection, deployment patterns, and integration workflows using AWS CLI.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `cross-service/agent-persistence-patterns.md`
- `cross-service/credential-management.md`
- `cross-service/registry-integration.md`
- `cross-service/security-resource-policies.md`
- `references/agentcore-oauth-integration.md`
- `references/agentcore-runtime-core.md`
- `references/agentcore-runtime-deploy.md`
- `references/agentcore-runtime-protocols.md`
- `scripts/Dockerfile.runtime-template`
- `scripts/a2a-server-template.py`
- `scripts/agui-server-template.py`
- `scripts/gateway-custom-resource-lambda.py`
- `scripts/mcp-server-template.py`
- `scripts/runtime-fastapi-template.py`
- `services/browser/README.md`
- `services/code-interpreter/README.md`
- `services/evaluations/README.md`
- `services/gateway/README.md`
- `services/gateway/deploy-template.sh`
- `services/gateway/deployment-strategies.md`
- `services/gateway/troubleshooting-guide.md`
- `services/gateway/validate-deployment.sh`
- `services/identity/README.md`
- `services/memory/README.md`
- `services/observability/README.md`
- `services/registry/README.md`
- `services/registry/getting-started.md`
- `services/registry/governance-workflows.md`
- `services/registry/mcp-endpoint.md`
- `services/registry/sync-configuration.md`
- `services/runtime/README.md`

## Como usar

Copie a pasta para `~/.claude/skills/aws-agentic-ai/` e invoque com `/aws-agentic-ai` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
