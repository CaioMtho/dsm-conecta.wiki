## 1. Visão Geral do Projeto

* O **DSM Conecta** é um aplicativo multiplataforma projetado para divulgar o curso de Desenvolvimento de Software Multiplataforma da FATEC Zona Sul.
* O produto inclui o aplicativo cliente voltado ao público visitante, um painel analítico administrativo destinado à coordenação e um painel público de métricas agregadas.
* O sistema conta com uma infraestrutura integrada para coletar e analisar dados em tempo real, permitindo avaliar objetivamente o alcance e o interesse gerado pelas ações de divulgação.

## 2. Arquitetura Técnica e Estrutura de Arquivos

A solução utiliza uma arquitetura distribuída e orientada a eventos (*event-driven*), organizada em um monorepo com quatro camadas principais: borda (clientes e sensores), transporte (mensageria), processamento (ingestão e API) e persistência (banco de dados).

A estrutura de arquivos do projeto reflete essa divisão arquitetural:

```text
dsm-conecta/
├── .github/
│   └── workflows/
│       ├── ci.yml              # CI/CD integrado para Python (Ruff, Pytest) e Flutter (Analyze, Test)
│       ├── deploy.yml          # Deploy contínuo na VM OCI via SSH/Docker Compose e GHCR
│       └── pr-title.yml        # Validação semântica de PRs (Conventional Commits)
├── apps/
│   ├── client/                 # Aplicativo multiplataforma em Flutter (Mobile, Web, Desktop)
│   │   ├── lib/
│   │   │   ├── core/privacy/   # Gestão de consentimento LGPD e persistência local
│   │   │   ├── core/session/   # Identificador anônimo de sessão UUID v4
│   │   │   ├── core/telemetry/ # Gatekeeper de telemetria e despacho de eventos
│   │   │   └── features/       # Diálogo LGPD, SettingsScreen e telas do produto
│   │   ├── pubspec.yaml
│   │   └── test/
│   ├── gateway/                # Interface de Programação (API REST/WebSocket em FastAPI)
│   │   ├── src/
│   │   ├── pyproject.toml
│   │   └── tests/
│   ├── ingestor/               # Serviço Python assíncrono de ingestão de dados MQTT
│   │   ├── src/
│   │   ├── pyproject.toml
│   │   └── tests/
│   └── simulator/              # Nó sensor simulado e gerador de carga (Python)
│       ├── src/
│       ├── pyproject.toml
│       └── tests/
├── packages/
│   └── schemas/                # Modelos de dados e contratos de mensagens compartilhados (Pydantic)
│       ├── src/
│       │   └── schemas/events.py
│       ├── pyproject.toml
│       └── tests/
├── deployments/
│   ├── docker/                 # Imagens, scripts e configurações de infraestrutura
│   │   ├── Dockerfile.gateway
│   │   ├── Dockerfile.ingestor
│   │   ├── entrypoint-broker.sh # Gerador dinâmico de senhas e hashes do Mosquitto
│   │   ├── mosquitto.acl        # Controle de acesso estrito por tópico
│   │   ├── mosquitto.conf       # Listeners TCP (1883) e WebSockets (9001)
│   │   └── nginx.conf           # Proxy reverso HTTP e WebSocket /mqtt
│   └── docker-compose.yml      # Orquestração local e produção (TimescaleDB, Mosquitto, Nginx, Apps)
├── tests/
│   └── test_broker_auth.py     # Testes de integração de autenticação e ACLs do broker
├── docs/                       # Documentação técnica, especificações de design e planos
├── AGENTS.md                   # Diretrizes técnicas (Conventional Commits, TDD >70%, uv, fvm)
├── Makefile                    # Automação de comandos de ambiente, testes e linter
├── pyproject.toml              # Definição do uv workspace
└── README.md
```

## 3. Stack Tecnológica e Ferramentas

* **Front-end / Cliente**: Desenvolvido em **Flutter** compilado a partir de uma única base de código para Android, Web e Desktop, utilizando **Riverpod** para gerenciamento de estado e **FVM** para controle de versão do SDK.
* **Mensageria**: Broker **Eclipse Mosquitto 2** operando nas portas 1883 (TCP) e 9001 (WebSockets), integrado via proxy reverso **Nginx** na porta 80 (`/mqtt`). Autenticação e ACLs obrigatórias para todos os clientes.
* **Processamento / Ingestão**: Serviço assíncrono em **Python** que assina tópicos sob `dsm/prod/#`, valida os esquemas com Pydantic, deduplica mensagens e persiste em banco de dados.
* **Interface de Programação (API)**: **FastAPI** (Python 3.12+), com endpoints documentados em OpenAPI 3 e canal WebSocket para atualização de métricas em tempo real.
* **Banco de Dados**: **TimescaleDB** (PostgreSQL 16) com suporte nativo a hiper-tabelas e séries temporais particionadas.
* **DevOps, Nuvem e Qualidade**: Orquestração via **Docker Compose**. CI/CD via **GitHub Actions** com deploy contínuo em VM na **Oracle Cloud Infrastructure (OCI)** e imagens no **GHCR**. TDD validado via **pytest** e **flutter test** com cobertura acima de 70%.

## 4. Requisitos Cruciais e Regras de Negócio

* **Desempenho e Escalabilidade**: O sistema deve manter resposta < 500ms para 95% das requisições e suportar até 1000 clientes com 50 mensagens/segundo.
* **Testes Automatizados (TDD)**: Obrigatório que testes sejam escritos *antes* do código de produção (TDD Red-Green-Refactor), mantendo cobertura do backend superior a 70%.
* **Segurança e Privacidade (LGPD)**: É estritamente proibida a coleta de telemetria sem o consentimento prévio do usuário (RN01, RNF14). A identificação ocorre unicamente por IDs de sessão aleatórios descartáveis (RN02, RNF15).
* **Direito à Exclusão (RF12)**: O visitante pode revogar o consentimento a qualquer momento e excluir os dados da sessão localmente.
* **Funcionalidades de Borda**: O aplicativo deve operar com dados locais na ausência de rede (RF08) e armazenar eventos para envio posterior (RNF11).

## 5. Cronograma e Estado Atual das Iterações (16 semanas)

* **Iteração 0 (Semanas 1-3) - Concluída**: Arquitetura, contratos de dados, ambiente de desenvolvimento (`docker-compose`, `Makefile`) e repositório.
* **Iteração 1 (Semanas 4-5) - Concluída**: Pipeline CI/CD operante, fluxos de revisão (PRs protegidos), release `v0.1.0` e primeira suíte TDD do validador de telemetria (`packages/schemas`).
* **Iteração 2 (Semanas 6-7) - Concluída**:
  * Broker Mosquitto com autenticação, ACLs estritas e WebSockets operante local e em VM OCI.
  * Conformidade com LGPD implementada no cliente Flutter: `ConsentDialog`, `PrivacyNotifier`, `TelemetryGatekeeper`, geração anônima de `session_id` UUID v4 e tela de configurações `SettingsScreen` (RF12).
  * Despacho de telemetria de navegação, sensores do dispositivo com consentimento granular e buffer offline persistente (Hive).
  * Nó sensor simulado (`apps/simulator`) com QoS 1 e LWT + suíte de conformidade e integração MQTT (`make verify-mqtt`).
* **Iteração 3 (Semanas 8-9) - Em Andamento**:
  * Hypertable `telemetry_events` modelada no TimescaleDB com chunks de 7 dias, índices compostos, compressão (14 dias) e retenção (90 dias) integrada na `main` (`#21` / PR `#30`).
  * Serviço assíncrono de ingestão MQTT (`apps/ingestor`) com validação estrita UUID/UTC, logs estruturados JSON e pool `asyncpg` implementado em revisão (`#22` / PR `#33`), acompanhado da automação de testes de integração no CI (`#31` / PR `#32`).
  * Próximas entregas: concorrência/deduplicação/backpressure (`#23`), carga sintética de 1 milhão de registros com benchmark comparativo (`#24`) e consolidação da suíte/cobertura TDD (`#25`).
* **Iteração 4 (Semanas 10-11) - Planejada**: API FastAPI estruturada (endpoints de conteúdo e métricas), canal WebSocket e motor de análise em tempo real com janelas deslizantes.
* **Iteração 5 (Semanas 12-14) - Planejada**: Telas públicas completas no Flutter multiplataforma e Painel Administrativo.
* **Iteração 6 (Semanas 15-16) - Planejada**: Ensaio de carga final, publicação do painel de métricas públicas e dados abertos, devolutiva da ação social de divulgação.
