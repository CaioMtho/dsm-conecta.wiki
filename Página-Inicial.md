## 1. Visão Geral do Projeto

* O **DSM Conecta** é uma plataforma multiplataforma (Android, Web e Desktop) projetada para divulgar o curso superior público e gratuito de **Desenvolvimento de Software Multiplataforma (DSM)** da **FATEC Zona Sul (Dom Paulo Evaristo Arns)**.
* O produto reúne:
  1. **Aplicativo do visitante** (catálogo institucional offline-first, quiz vocacional, check-in por QR/geolocalização, envio de dúvidas e autoatendimento LGPD);
  2. **Painel analítico e editorial administrativo** destinado à coordenação e editores (métricas em tempo real `< 3s`, detecção de anomalias, workflow `editor` → `coordenador` — `RN07`, gestão de dúvidas e usuários);
  3. **Painel público de métricas agregadas e dados abertos** (`/metricas`, exportação CSV/JSON CC BY 4.0 com *k*-anonimato >= 10 — `RN08`).

## 2. Arquitetura Técnica (4 Camadas) e Estrutura Final do Monorepo

A solução utiliza arquitetura distribuída orientada a eventos (*event-driven*) dividida em **4 camadas**:
1. **Borda:** Aplicativo Flutter multiplataforma (Android, Web, Linux/Windows Desktop) + Nó sensor simulado e gerador de carga (`apps/simulator`).
2. **Transporte:** Proxy reverso **Nginx** (HTTPS/TLS DuckDNS + Let's Encrypt, SPA Flutter Web `/`, proxy REST `/api`, WebSocket `/api/v1/ws/*` e MQTT-over-WS `/mqtt`) + Broker **Eclipse Mosquitto 2** (autenticação individual, ACLs por tópico, QoS 1 e Shared Subscriptions).
3. **Processamento:** **API Gateway FastAPI** (`apps/gateway`: JWT + RBAC, OpenAPI 3 `/docs`, motor de análise em tempo real e anomalias) + **Ingestor Assíncrono** (`apps/ingestor`: validação Pydantic, cache LRU+TTL, contrapressão `asyncio.Queue` e micro-batching).
4. **Persistência:** **TimescaleDB / PostgreSQL 16** (hypertable `telemetry_events` com chunks de 7 dias, compressão após 14 dias e retenção de 90 dias; agregações contínuas `telemetry_hourly` e `telemetry_daily` com retenção de 5 anos; 12 tabelas relacionais).

```text
dsm-conecta/
├── .github/workflows/
│   ├── build-client.yml              # Empacotamento Android APK, Web, Linux e Windows Desktop
│   ├── ci.yml                        # CI integrado: Ruff, Pytest (cov >= 70% Ingestor/Gateway), Integração real e Flutter
│   ├── deploy.yml                    # Deploy contínuo OCI (GHCR + Flutter Web + scripts SQL idempotentes)
│   └── pr-title.yml                  # Validação semântica de PRs (Conventional Commits)
├── apps/
│   ├── client/                       # Flutter (Android, Web, Desktop) + Design System Ds* + Offline Hive + LGPD + RNF19
│   ├── gateway/                      # FastAPI REST/WebSocket, JWT/RBAC, Analytics em tempo real e Dados Abertos
│   ├── ingestor/                     # Ingestor assíncrono MQTT 5 ($share/ingestors), LRU+TTL e micro-batching
│   └── simulator/                    # Nó sensor MQTT, verificador, benchmark 1M e ensaio de carga 1.000 clientes
├── packages/schemas/                 # Contratos Pydantic compartilhados (TelemetryEvent)
├── deployments/
│   ├── docker/
│   │   ├── init-timescaledb.sql      # Hypertable telemetry_events + compressão 14d + retenção 90d
│   │   ├── init-aggregates.sql       # Continuous Aggregates telemetry_hourly e telemetry_daily (5 anos)
│   │   ├── init-relational.sql       # 12 tabelas relacionais + índices + constraints
│   │   ├── seed-content.sql          # Seed idempotente institucional DSM FATEC Zona Sul (make seed-content)
│   │   ├── seed-dev.sql              # Seed mínimo dev + workflow RN07 (make seed-dev)
│   │   ├── setup-tls-duckdns.sh      # Emissão e renovação automática TLS Let's Encrypt + DuckDNS
│   │   └── nginx/                    # Templates HTTP/HTTPS + SPA Flutter Web + proxy API/WS/MQTT
│   ├── docker-compose.yml            # Orquestração produção/OCI (~832 MiB de limite somado)
│   └── docker-compose.dev.yml        # Sobreposição dev com hot-reload (Gateway + Ingestor)
├── docs/
│   ├── design-system.md              # Design System institucional e diretrizes WCAG 2.1 AA
│   ├── open-data/data-dictionary.md  # Dicionário de Dados Abertos (CC BY 4.0, RN08, RNF16)
│   ├── privacy/termo-de-consentimento.md # Termo de Consentimento e Política de Privacidade LGPD (RNF14)
│   ├── benchmarks/                   # Relatório e gráficos do benchmark de 1M de registros
│   ├── reports/                      # Relatórios de latência (Iteração 4) e carga 1.000 clientes (Iteração 6)
│   └── presentation/                 # Roteiro de demonstração ao vivo e slides da apresentação final
├── tests/                            # Testes de contrato, ACLs MQTT, schema, seeds, Nginx TLS e CI guards
├── AGENTS.md / CONTRIBUTING.md / Makefile / README.md
```

## 3. Stack Tecnológica e Ferramentas

* **Cliente Multiplataforma:** **Flutter** (gerenciado via **FVM**), **Riverpod**, **GoRouter**, **Hive** (cache offline e buffer persistente) e Design System institucional (`Ds*`).
* **Mensageria e Borda:** **Eclipse Mosquitto 2** (MQTT 5, TCP 1883, WebSocket 9001, autenticação + ACLs) e **Nginx** (HTTPS/TLS Let's Encrypt, SPA Web e proxy reverso).
* **API e Processamento:** **FastAPI** (Python 3.12+, `asyncpg`, JWT + Argon2id, OpenAPI 3, WebSockets) e **Ingestor Assíncrono** (`aiomqtt`, Pydantic v2, cache LRU+TTL, micro-batching).
* **Banco de Dados:** **TimescaleDB** (PostgreSQL 16) combinando séries temporais comprimidas, agregações contínuas e dados relacionais.
* **DevOps e Qualidade:** **uv** Workspaces, **Docker Compose**, **GitHub Actions** (CI unitário, integração real com containers, builds multiplataforma e CD na **OCI**), **Ruff**, **Pytest** (`>= 70%` cobertura obrigatória) e **Flutter Test** (unitário, widget, acessibilidade e golden tests).

## 4. Indicadores Consolidados de Qualidade e Desempenho

* **Benchmark 1 Milhão de Registros (`#24` / PR `#42`):** Todas as consultas analíticas `< 2 s` (`Q1 p95 = 619,26 ms`, `Q2 p95 = 1.220,47 ms`, `Q3 p95 = 882,36 ms`) e **-39,1% de espaço em disco** frente à tabela plana (`RNF08`).
* **Ensaio de Carga Distribuído (`#52` / PR `#72`):** `1.000` clientes MQTT simultâneos sustentando `50,00 msg/s` (QoS 1) por `180 s` (`9.000/9.000` mensagens persistidas), **0% de perda**, **0% de duplicatas** (`RNF07`), HTTP concorrente **`p95 = 23,31 ms`** (`0 / 15.566` erros — `RNF04`) e latência ponta a ponta MQTT → WebSocket **`p95 = 156,49 ms`** (`180/180` sondas — `RNF05`).
* **Privacidade e Dados Abertos (`#56` / `#59`):** Conformidade LGPD publicada em `docs/privacy/termo-de-consentimento.md`, Dicionário de Dados em `docs/open-data/data-dictionary.md`, *k*-anonimato >= 10 (`RN08`) e exclusão de sessão `RF12`.

## 5. Cronograma e Estado Final das Iterações (16 semanas)

* **[Iteração 0](Relatório-0) (Semanas 1–3) — Concluída:** Arquitetura, contratos de dados, ambiente base e repositório.
* **[Iteração 1](Relatório-1) (Semanas 4–5) — Concluída:** Pipeline CI/CD, governança de PRs, release `v0.1.0` e suíte TDD inicial de validação (`packages/schemas`).
* **[Iteração 2](Relatório-2) (Semanas 6–7) — Concluída:** Broker Mosquitto autenticado + ACLs + OCI deploy, LGPD (`ConsentDialog`, `TelemetryGatekeeper`, UUID v4), sensores granulares, buffer offline Hive, nó sensor simulado e conformidade MQTT.
* **[Iteração 3](Relatório-3) (Semanas 8–9) — Concluída:** Hypertable TimescaleDB (`#21`), Ingestor assíncrono (`#22`), Shared Subscriptions + LRU/TTL + contrapressão/micro-batching (`#23`), benchmark de 1M de registros (`#24`) e testes/cobertura TDD (`#25`, `#31`).
* **[Iteração 4](Relatório-4) (Semanas 10–11) — Concluída:** Schema relacional + agregações contínuas (`#34`), Gateway FastAPI + JWT/RBAC (`#35`), conteúdo público e CRUD/RN07 (`#36`), interações/quiz/check-in/LGPD (`#37`), motor de análise em tempo real (`#38`), WebSockets + exportação + benchmark (`#39`) e HTTPS/TLS DuckDNS + Let's Encrypt + gate de cobertura (`#40`).
* **[Iteração 5](Relatório-5) (Semanas 12–14) — Concluída:** Design System institucional (`#20`), rede + cache offline + navegação (`#51`), telas públicas (`#53`), quiz/check-in/LGPD (`#54`), auth + dashboard tempo real (`#55`), gestão editorial RN07 (`#57`), empacotamento Android/Web/Desktop + deploy Web Nginx + acessibilidade RNF19 (`#58`) e harness dev/UI (`#61`).
* **[Iteração 6](Relatório-6) (Semanas 15–16) — Em Encerramento:** Ensaio de carga 1.000 clientes (`#52`), painel público + dados abertos + dicionário de dados (`#56`), seed institucional + Termo LGPD + documentação final + apresentação (`#59`); pendente apenas a execução presencial da ação social, publicação dos datasets da ação, devolutiva aos parceiros e release `v1.0.0` (`#60`).
