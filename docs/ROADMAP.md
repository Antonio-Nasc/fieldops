# Roadmap — Fieldops

> Plataforma multi-tenant de gestão de manutenção e ordens de serviço em campo.
> Projeto de formação Full Stack / Backend Node.js / Cloud.

- **Roadmap aprovado em:** 2026-12-05 (web alterado para Next.js na mesma data)
- **Dedicação planejada:** ~1h/dia (~7h/semana)
- **Fase atual:** Fase 0 — aula 0.2

---

## 1. Objetivo

Terminar o processo sendo capaz de:

- Construir APIs robustas com Node.js e Fastify, entendendo o runtime por baixo do framework.
- Modelar e operar bancos relacionais (PostgreSQL), escrevendo SQL de verdade e não apenas usando ORM.
- Desenvolver aplicações Next.js e React Native profissionais.
- Escrever testes automatizados em todas as camadas.
- Containerizar aplicações com Docker e criar pipelines de CI/CD.
- Desenhar, justificar e codificar (IaC) uma arquitetura AWS.
- Entender como uma aplicação funciona em produção (segurança, logs, métricas, tracing).
- Defender cada decisão técnica numa entrevista.

## 2. Domínio do projeto

Empresas que possuem equipamentos (indústrias, condomínios, redes de lojas, clínicas) precisam cadastrar ativos, abrir chamados, planejar manutenções preventivas, despachar técnicos a campo e controlar as peças consumidas.

| Necessidade de aprendizado | Onde aparece no domínio |
|---|---|
| Mobile com papel próprio | App do técnico: OS offline, fotos, checklist, assinatura, sincronização |
| Regras de negócio | Ciclo de vida da OS (máquina de estados), SLA por prioridade, permissões por transição |
| Concorrência e transações | Reserva de peças do estoque disputada por várias OS |
| Jobs e filas | Preventivas recorrentes, alertas de SLA, relatórios PDF, processamento de imagens |
| Upload e armazenamento | Fotos e anexos com storage compatível com S3 e URLs assinadas |
| Autenticação e autorização | Multi-tenant, RBAC (admin, gestor, técnico, solicitante) |
| SQL avançado | Relatórios: MTBF, MTTR, custo por ativo, ranking de falhas |
| Streams do Node | Exportação CSV de grandes volumes |

## 3. Stack

| Camada | Escolha | Observação |
|---|---|---|
| Linguagem | TypeScript (strict) | Em todo o monorepo |
| Monorepo | pnpm workspaces + Turborepo | Contratos compartilhados entre API, web e mobile |
| Backend | Node.js LTS + Fastify | Única fonte das regras de negócio |
| Validação | Zod (`packages/contracts`) | Mesmo schema na API, no web e no mobile; gera OpenAPI |
| Banco | PostgreSQL | |
| ORM | Prisma | SQL-first: schema escrito em SQL antes; queries críticas em SQL puro |
| Fila / cache | Redis + BullMQ | Local, via Docker |
| Web | Next.js (App Router) + TanStack Query + React Hook Form + Zod + Tailwind/shadcn | Next não acessa banco nem contém regra de negócio |
| Mobile | Expo + Expo Router + expo-sqlite | Offline-first |
| Testes | Vitest, `fastify.inject`, Testcontainers, React Testing Library, Playwright, jest-expo, Maestro | Testes desde a Fase 4 |
| Infra local | Docker + Docker Compose | |
| CI/CD | GitHub Actions | Repositório público |
| Observabilidade | Pino, OpenTelemetry, Prometheus, Grafana, Jaeger | Tudo local |
| IaC | Terraform / OpenTofu | Validado contra emuladores locais |

## 4. Decisões arquiteturais principais

Cada uma terá um ADR em `docs/adr/`.

| # | Decisão | Status |
|---|---|---|
| ADR-001 | Monorepo com pnpm workspaces + Turborepo | A registrar |
| ADR-002 | Domínio: gestão de manutenção em campo | A registrar |
| ADR-003 | Prisma como ORM (comparado com Drizzle), com abordagem SQL-first | A registrar |
| ADR-004 | Next.js como camada de apresentação; Fastify como única API e dono das regras | A registrar |
| — | Monólito modular (não microserviços) | A registrar na Fase 4 |
| — | Camada de domínio rica apenas em OS e estoque | A registrar na Fase 6 |

## 5. Fases

Estimativas considerando ~7h/semana. Testes acompanham todas as fases a partir da Fase 4.

```
F0 Setup ─> F1 Node ─> F2 Docker I ─> F3 SQL ─> F4 Fastify+Prisma+Testes+CI
   ─> F5 Auth/Segurança ─> F6 Backend avançado ─┬─> F7 Next.js ─┐
                                                └─> F8 Mobile ──┴─> F9 E2E/Qualidade
   ─> F10 Docker II + CI/CD ─> F11 Cloud/AWS ─> F12 Observabilidade ─> F13 Refinamento
```

| Fase | Tema | Estimativa | Status |
|---|---|---|---|
| 0 | Fundamentos de engenharia e setup | 2–3 sem | 🟡 Em andamento |
| 1 | Fundamentos de Node.js (sem framework) | 3–4 sem | ⬜ |
| 2 | Docker I — containers para desenvolvimento | 2–3 sem | ⬜ |
| 3 | SQL e modelagem relacional | 4–5 sem | ⬜ |
| 4 | Fastify + Prisma + testes + CI básico | 5–6 sem | ⬜ |
| 5 | Autenticação, autorização e segurança | 3–4 sem | ⬜ |
| 6 | Backend avançado | 5–6 sem | ⬜ |
| 7 | Next.js e React avançado | 7–9 sem | ⬜ |
| 8 | Mobile React Native (Expo) | 6–8 sem | ⬜ |
| 9 | Qualidade e E2E | 2–3 sem | ⬜ |
| 10 | Docker II e CI/CD completo | 3–4 sem | ⬜ |
| 11 | Cloud e AWS (custo zero) | 6–7 sem | ⬜ |
| 12 | Observabilidade | 3 sem | ⬜ |
| 13 | Refinamento e preparação para entrevistas | 3–4 sem | ⬜ |

**Total estimado:** ~14 a 17 meses. **Prioridade absoluta:** Fases 0–6 (~6–7 meses), núcleo mais valorizado em vagas backend/full stack. Reavaliar o plano ao final da Fase 6.

---

### Fase 0 — Fundamentos de engenharia e setup

- **Objetivo:** ambiente profissional desde o primeiro dia.
- **Conceitos:** WSL2 e Linux básico, PATH e ambiente de processos, gerenciador de versões do Node, Git (working directory, staging, commits, branches, rebase × merge), Conventional Commits, fluxo de PR, versionamento semântico, monorepo, TypeScript strict, ESLint/Prettier, ADRs.
- **Entregáveis:** repositório público, monorepo configurado, README, ADR-001 a ADR-004, `docs/PROGRESS.md`.
- **Concluída quando:** lint e typecheck rodam em todos os pacotes; você explica rebase × merge e o modelo de áreas do Git.

### Fase 1 — Fundamentos de Node.js

- **Objetivo:** entender o runtime antes de usar framework.
- **Conceitos:** V8 × libuv, fases do event loop, microtasks × macrotasks, `process.nextTick`, bloqueio do loop, Promises e async/await, EventEmitter, Buffer, Streams e backpressure, `pipeline`, ESM × CommonJS, `process` e sinais, variáveis de ambiente, `unhandledRejection`, graceful shutdown.
- **Prática:** exercícios isolados + servidor HTTP com `node:http` puro.
- **Concluída quando:** você prevê a ordem de execução de código assíncrono misto e explica backpressure.

### Fase 2 — Docker I

- **Conceitos:** virtualização × containers, namespaces e cgroups, Docker Engine (client, daemon, socket), imagens e camadas, registries, containers, portas, volumes, variáveis de ambiente, redes, Docker Compose, persistência.
- **Prática:** PostgreSQL + Redis via Compose; provar persistência removendo containers.
- **Concluída quando:** você explica por que `localhost` dentro de um container não é sua máquina.

### Fase 3 — SQL e modelagem relacional

- **Conceitos:** modelagem ER, normalização (até 3FN) e desnormalização consciente, PK/FK, `ON DELETE`, constraints, tipos, JOINs, subconsultas, CTEs, agregações, window functions, índices (compostos, parciais, ordem das colunas), `EXPLAIN ANALYZE`, transações, ACID, níveis de isolamento, `SELECT ... FOR UPDATE`, deadlocks, estratégias multi-tenant (coluna, schema, RLS).
- **Prática:** schema completo em SQL puro, seed volumoso, 15 consultas de relatório otimizadas.
- **Concluída quando:** você lê um plano de execução e justifica um índice; demonstra e corrige uma race condition no estoque.

### Fase 4 — Fastify + Prisma + testes + CI básico

- **Conceitos:** ciclo de vida da requisição, plugins e encapsulamento, decorators, hooks, schemas e serialização, tratamento global de erros, configuração validada, Swagger/OpenAPI, paginação (offset × cursor), filtros, ordenação; Prisma (migrations, SQL gerado, transações, N+1); pirâmide de testes; GitHub Actions (lint, typecheck, testes em PR).
- **Funcionalidades:** tenants, usuários, ativos, locais, ordens de serviço com transições de estado.
- **Concluída quando:** API documentada, cobertura > 80% nos services, PR bloqueada se os testes falharem.

### Fase 5 — Autenticação, autorização e segurança

- **Conceitos:** hash de senha (argon2), sessões × JWT, access + refresh token com rotação e detecção de reuso, armazenamento de tokens (cookie httpOnly / SecureStore), RBAC, isolamento entre tenants, rate limiting, CORS, headers de segurança, OWASP API Top 10, gestão de segredos.
- **Concluída quando:** existe teste automatizado provando o isolamento entre tenants; você explica o fluxo de refresh com reuso detectado.

### Fase 6 — Backend avançado

- **Conceitos:** máquina de estados de domínio, reserva de estoque com transação e lock, idempotência, upload multipart com streaming, abstração de storage, BullMQ (retries, backoff, dead letter, jobs recorrentes), cache (cache-aside, invalidação), exportação CSV com streams, geração de PDF, padrão outbox.
- **Funcionalidades:** estoque de peças, planos de preventiva, alertas de SLA, anexos, relatórios (MTBF, MTTR, custos).
- **Concluída quando:** o job de preventivas é idempotente; um teste prova que o estoque nunca fica negativo sob concorrência.

### Fase 7 — Next.js e React avançado

- **Conceitos:** Server × Client Components, limite `"use client"`, renderização estática × dinâmica, streaming com Suspense, `loading`/`error`/`not-found`, layouts aninhados, route groups, rotas paralelas e interceptadas, data fetching no servidor, camadas de cache e revalidação, Server Actions (e sua segurança), TanStack Query com hidratação, cliente tipado via OpenAPI, autenticação por cookies httpOnly, proteção de rotas, RHF + Zod compartilhado, error boundaries, code splitting, análise de bundle, Web Vitals, acessibilidade, design system.
- **Testes:** Vitest + RTL (Client Components), Playwright (fluxos e Server Components).
- **Funcionalidades:** painel do gestor, gestão de OS, ativos, estoque, relatórios com gráficos, administração de usuários.
- **Concluída quando:** para qualquer componente, você justifica Server × Client e explica o que é cacheado, onde e por quanto tempo.

### Fase 8 — Mobile React Native

- **Conceitos:** Expo Router, autenticação mobile, offline-first (SQLite local, outbox de mutações, sincronização incremental, resolução de conflitos), NetInfo, câmera, upload resiliente, FlashList, builds Android/iOS, testes (jest-expo, Maestro).
- **Funcionalidades:** app do técnico — minhas OS, execução com checklist, fotos, assinatura, consumo de peças, operação offline.
- **Concluída quando:** uma OS completa executada em modo avião sincroniza ao reconectar sem duplicidade.

### Fase 9 — Qualidade e E2E

- Playwright (web), Maestro (mobile), testes de contrato com OpenAPI, teste de carga com k6.

### Fase 10 — Docker II e CI/CD completo

- **Conceitos:** Dockerfiles multi-stage (API e Next standalone), imagens mínimas, usuário não-root, cache de camadas, `.dockerignore`, healthchecks, compose prod-like com reverse proxy e TLS local, scan de imagens (Trivy), variáveis de build × runtime, pipeline completo com publicação no GitHub Container Registry, ambientes (dev, homologação, produção), estratégias de deploy (rolling, blue-green, canary), migrations no deploy.
- **Concluída quando:** imagens < ~200 MB rodando como não-root; pipeline publica imagem por tag.

### Fase 11 — Cloud e AWS (custo zero)

- **Conceitos:** IaaS/PaaS/SaaS, regiões e AZs, responsabilidade compartilhada, IAM, VPC, subnets, NAT, Security Groups, EC2 × ECS/Fargate × Lambda, ECR, RDS, S3 e URLs assinadas, ALB, Auto Scaling, CloudWatch, Route 53, CloudFront, API Gateway, SQS, hospedagem de Next.js na AWS (ECS, Amplify, OpenNext).
- **Prática:** arquitetura de produção desenhada, Terraform completo validado contra emuladores locais, estimativa de custo no AWS Pricing Calculator.

### Fase 12 — Observabilidade

- Logs estruturados com correlation ID, métricas RED/USE, tracing distribuído (Next → API → fila → worker), dashboards e alertas, health/readiness checks, mapeamento para CloudWatch e X-Ray.

### Fase 13 — Refinamento e entrevistas

- Revisão de segurança, README final, diagramas, vídeo de demonstração, seed de demonstração, histórias técnicas (STAR), simulações de entrevista técnica e de system design.

---

## 6. Política de custo zero (AWS e serviços externos)

1. Nenhum recurso real na AWS é criado sem autorização explícita, e só após verificar a documentação de cobrança vigente.
2. Free Tier não é tratado como garantia de custo zero.
3. Nenhuma atividade exige cartão de crédito.
4. Prioridade para execução local e emuladores (moto server, DynamoDB Local, SAM CLI, imagem fixa do LocalStack Community).
5. Quando não houver forma segura de praticar, o serviço é estudado por arquitetura, documentação e simulação.
6. Estudar AWS não exige hospedar a aplicação na AWS.

| Nível | Atividade | Risco |
|---|---|---|
| N0 | Teoria, diagramas, documentação, cursos gratuitos, Pricing Calculator | Zero |
| N1 | Emuladores locais + Terraform apontando para eles | Zero |
| N2 | Simulação local da arquitetura (Compose ≈ ECS, Postgres ≈ RDS, etc.) | Zero |
| N3 | AWS real — opcional, somente com autorização explícita | Não garantido |

## 7. Entregáveis finais

1. Monorepo público com histórico limpo e PRs revisadas
2. API Fastify documentada (OpenAPI) com auth, RBAC, multi-tenant, filas, uploads e relatórios
3. Aplicação web Next.js (painel do gestor)
4. App mobile Expo offline-first (app do técnico)
5. Testes unitários, de integração (Postgres real) e E2E
6. Docker Compose de desenvolvimento e prod-like com imagens otimizadas
7. Pipeline completo no GitHub Actions
8. Terraform da arquitetura AWS validado localmente, com estimativa de custo
9. Stack de observabilidade local com dashboards
10. Documentação: arquitetura (C4/Mermaid), ADRs, infraestrutura, learning log
11. README profissional, vídeo de demonstração e roteiro de histórias técnicas

## 8. Organização da documentação

```
docs/
├── ROADMAP.md          # este arquivo
├── PROGRESS.md         # fase/aula atual e próximos passos
├── adr/                # Architecture Decision Records
├── architecture/       # diagramas e visão de componentes
├── infra/              # documentação de infraestrutura
└── learning-log/       # resumo por fase, escrito por você
```

Ao final de cada fase: resumo do que foi aprendido, do que foi implementado e do que falta, além da avaliação (0–4) em qualidade de código, organização, arquitetura, fundamentos, resolução de problemas e capacidade de explicar decisões.
