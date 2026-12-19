# aws-sst-development (cópia de terceiros)

- **Origem:** https://github.com/zxkane/aws-skills (commit `68530c6f296ccd2f5e99c79782f3e0fbf962c51a`, copiado em 08/12/2026)
- **Item da biblioteca:** 57
- **Licença:** MIT — Copyright (c) 2025 Mengxin Zhu. O arquivo `LICENSE` original está nesta pasta.
- **Conteúdo:** `SKILL.md` sem nenhuma alteração.

## O que faz

Conjunto de skills para trabalhar com AWS no Claude Code: infraestrutura como código (CDK e SST), arquiteturas serverless orientadas a eventos, custos e operações, IA agentic na AWS e configuração do MCP da AWS.

Descrição original do autor (em inglês, do frontmatter do `SKILL.md`):

> SST v4 (Ion) expert for managing AWS resources as code with the Pulumi-backed framework. Use when writing or editing sst.config.ts, building infra/ modules (sst.aws.Function/Bucket/Dynamo/Cron/Service/Router, sst.Secret, sst.Linkable, raw aws.* Pulumi resources), wiring resource links, scoping IAM, or running sst deploy/dev/diff/remove. Essential when the user mentions SST, sst.config.ts, $config, $transform, $interpolate, sst.aws.*, sst.Secret, Pulumi/Ion, "sst deploy", a failed SST deploy (ConflictException on a resource-type change, "Identifier '__filename' has already been declared", MalformedPolicyDocument on an Output<T>), or wants to scaffold/troubleshoot AWS infrastructure with SST. Also use when a request to "deploy my AWS stack" or "add a Lambda/bucket/table" is made in a repo that already contains an sst.config.ts (using $config) or an sst dependency. Do NOT use when the task is primarily AWS CDK, Terraform, raw CloudFormation, or SAM with no SST present — those have their own tooling.

Primeiro parágrafo do `SKILL.md` (em inglês, original do autor):

> SST v4 (the "Ion" engine) is a Pulumi-backed IaC framework: you describe AWS resources in TypeScript and SST/Pulumi reconciles them into your account. It gives you high-level `sst.aws.*` components (Function, Bucket, Dynamo, Cron, Service, …) that expand into many underlying resources, plus an escape hatch to *any* raw Pulumi `aws.*` resource for the long tail. This skill encodes a production-proven way to author, link, test, deploy, and troubleshoot SST stacks on AWS — distilled from real multi-stack projects that have paid for each lesson with a prod incident.

## Conteúdo desta pasta

- `LICENSE`
- `SKILL.md`
- `references/authoring.md`
- `references/deploy-and-troubleshoot.md`
- `references/testing.md`

## Como usar

Copie a pasta para `~/.claude/skills/aws-sst-development/` e invoque com `/aws-sst-development` no Claude Code, ou adapte para o Muse seguindo o padrão das outras skills da biblioteca.
