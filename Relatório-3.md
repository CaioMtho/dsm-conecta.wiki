# Relatório de Iteração 3

**Projeto:** DSM Conecta  
**Status:** Em Andamento  
**Período:** Semanas 8 e 9  
**Objetivo:** Modelar a base de séries temporais no TimescaleDB com particionamento, compressão e política de retenção, implementar o serviço assíncrono de ingestão MQTT com validação estrita, deduplicação e controle de concorrência, consolidar a cobertura de testes TDD (> 70%) e demonstrar comparativamente o desempenho sob carga sintética de 1.000.000 de registros.

---

## 1. Entregáveis da Iteração 3 (Conforme Rubrica)

De acordo com a **Rubrica de Avaliação por Iteração (Seção 5.4)**:
* **Serviço de ingestão assíncrono, com validação, deduplicação e persistência.**
* **Base de série temporal modelada, com particionamento e política de retenção.**
* **Carga sintética de pelo menos um milhão de registros.**

**Evidências esperadas ao encerramento:** relatório de medição de desempenho, registro de execução da carga sintética e relatório de cobertura de testes.

---

## 2. Entregas e Implementações Realizadas (Até o Momento)

### 2.1. Modelagem de Hiper-tabela no TimescaleDB, Compressão e Retenção — Issue `#21` (PR `#30` — Concluída e integrada na `main`)
* **Script Idempotente (`deployments/docker/init-timescaledb.sql`):**
  * Montado automaticamente no `deployments/docker-compose.yml` em `/docker-entrypoint-initdb.d/init-timescaledb.sql` (com `NO_TS_TUNE: "true"` para respeitar o teto de 256 MB de RAM do container `db`).
  * Criação da tabela `telemetry_events` com tipagem estrita: `event_id UUID`, `timestamp TIMESTAMPTZ` (preservando o instante original da origem — **RF18**), `session_id UUID`, `source VARCHAR(32)`, `category VARCHAR(64)`, `payload JSONB` e `created_at TIMESTAMPTZ`.
  * Chave primária composta `(event_id, timestamp)` atendendo à restrição estrutural de particionamento do TimescaleDB e habilitando deduplicação idempotente via `ON CONFLICT (event_id, timestamp) DO NOTHING` (**RNF07**).
* **Particionamento, Índices e Ciclo de Vida de Dados:**
  * Conversão em *hypertable* com chunks de **7 dias** (`create_hypertable('telemetry_events', 'timestamp', chunk_time_interval => INTERVAL '7 days', create_default_indexes => FALSE, if_not_exists => TRUE)`).
  * Índices compostos de alta seletividade alinhados aos padrões de consulta dos dashboards: `idx_telemetry_events_timestamp_category (timestamp DESC, category)` e `idx_telemetry_events_session_timestamp (session_id, timestamp DESC)`.
  * Compressão colunar nativa habilitada (`segmentby = 'category'`, `orderby = 'timestamp DESC, event_id'`) com política automática após **14 dias** (`add_compression_policy`).
  * Política de retenção automática (`add_retention_policy`) realizando expurgo de eventos brutos após **90 dias** (**RNF20**).
* **Suíte Automatizada (`tests/test_timescaledb_schema.py`):**
  * 5 testes estáticos de contrato e idempotência do DDL + 9 testes de integração contra o container TimescaleDB verificando colunas/tipos, PK composta, chunks de 7 dias, índices compostos, políticas de compressão (14 dias) e retenção (90 dias), `ON CONFLICT` inclusive em chunks comprimidos e reaplicação segura do script.

### 2.2. Serviço Assíncrono de Ingestão MQTT, Validação de Esquemas e Logs Estruturados — Issue `#22` (PR `#33` — Implementado, em revisão com CI verde)
* **Alinhamento Estrito de Contrato (`packages/schemas/src/schemas/events.py`):**
  * Validação e normalização estrita de `UUID` em `event_id` e `session_id` em `TelemetryEvent` (alinhando o contrato às colunas `UUID` de `telemetry_events` da PR `#30`, evitando erros de cast no PostgreSQL e garantindo descarte em log estruturado — **RF17**).
  * Exigência de `timestamp` timezone-aware com normalização automática para UTC.
  * Adequação das fixtures de testes em `packages/schemas`, `apps/simulator` e `tests/` para identificadores UUID válidos.
* **Motor Assíncrono de Ingestão (`apps/ingestor/src/ingestor/`):**
  * **Cliente MQTT Assíncrono (`service.py`, `aiomqtt`):** conexão autenticada como `ingestor_user` assinando `dsm/prod/#` com **QoS 1**, verificação explícita dos códigos `SUBACK` contra rejeições de ACL, limite de fila de entrada (`max_queued_incoming_messages=1000`), suporte opcional a `MQTT_CLEAN_SESSION`, reconexão automática com backoff exponencial, reinscrição de tópicos em oscilações do broker e encerramento gracioso (`SIGINT`/`SIGTERM`) aguardando a conclusão de `INSERT` em voo (**RNF09**).
  * **Validação e Processamento (`processor.py`):** validação estrita contra `TelemetryEvent` exigindo `schema_version` explícito (**RF16**), rejeição de constantes fora da RFC 8259 (`NaN`/`Infinity`), detecção iterativa de caracteres NUL (`\u0000`) incompatíveis com `JSONB` (protegida contra `RecursionError`), segregação de mensagens operacionais `/status`, teto de tamanho de payload (`64 KB`) e descarte sem interrupção do serviço com log JSON contendo `topic`, `error`, `validation_errors` e `raw_payload` truncado com segurança para o limite de 128 MB do container (**RF17**).
  * **Persistência Assíncrona (`repository.py`):** pool de conexões `asyncpg` configurado para `telemetry_events` com `INSERT ... ON CONFLICT (event_id, timestamp) DO NOTHING`, distinção entre inserção efetiva (`event_persisted`) e duplicata ignorada (`event_duplicate_ignored`), retry com backoff na conexão inicial ao banco e `close()` com timeout e fallback para `terminate()`.
  * **Configuração e Observabilidade (`config.py`, `logging_config.py`):** `IngestorConfig.from_env()` compatível com `docker-compose.yml` e `.env.example` (credenciais ocultadas em `repr`, escape seguro no DSN fallback), `JsonLogFormatter` protegendo chaves reservadas do envelope e preservação do entrypoint `python -m src.main` no `Dockerfile.ingestor`.
* **Testes Unitários e Cobertura TDD (`apps/ingestor/tests/`):**
  * Suíte modular (`test_config.py`, `test_logging.py`, `test_repository.py`, `test_processor.py`, `test_service.py`, `test_main.py`) com **125 testes unitários passando**, `ruff check .` sem avisos e **97% de cobertura combinada** em `apps/ingestor/src` e `packages/schemas/src`.

### 2.3. Execução Automatizada de Testes de Integração no CI (Apoio Transversal) — Issue `#31` (PR `#32` — Implementado, em revisão com CI verde)
* **Pipeline de Integração (`.github/workflows/ci.yml`):**
  * Separação entre feedback rápido unitário (`test-python` com `-m "not integration"`) e novo job paralelo `test-integration` provisionando `db`, `broker`, `gateway` e `nginx` via `docker compose up -d --build --wait`.
  * Adição de `healthcheck` em `broker`, `gateway` e `nginx` em `deployments/docker-compose.yml`.
  * Guarda anti-skip silencioso em `conftest.py` (`CI_REQUIRE_INTEGRATION=1`), convertendo qualquer `skip` inesperado em falha explícita no CI, coberta por `tests/test_ci_integration_guard.py`.

---

## 3. Aderência à Rubrica da Iteração 3

| Critério Específico da Rubrica (Seção 5.4) | Peso | Status Atual | Evidência / Pendência |
| :--- | :---: | :---: | :--- |
| **Tratamento correto de concorrência, mensagens duplicadas e entradas inválidas** | 30% | **Em andamento** | Validação estrita, descarte com log JSON (RF17) e `ON CONFLICT DO NOTHING` implementados na PR `#33` (`#22`). Pendente: Shared Subscriptions (`$share/ingestors/dsm/prod/#`), cache LRU+TTL em memória, fila finita de contrapressão (`asyncio.Queue`) e micro-batching (`#23`). |
| **Adequação do modelo de dados ao volume e ao padrão de consulta previstos** | 30% | **Atendido** | Hypertable `telemetry_events` com chunks de 7 dias, PK `(event_id, timestamp)`, índices compostos para dashboards, compressão após 14 dias e retenção de 90 dias integrados na `main` via PR `#30` (`#21`, commit `b4eb6d2`) e validados em `tests/test_timescaledb_schema.py`. |
| **Demonstração comparativa de desempenho com e sem as estratégias de particionamento e agregação** | 25% | **Pendente** | Issue `#24` desbloqueada com o merge da PR `#30`; pendente geração da massa de 1.000.000 de registros, tabela espelho plana e coleta comparativa (p50/p95/p99, CPU, disco e latência `< 2s` do RNF08). |
| **Cobertura de testes do serviço de ingestão** | 15% | **Em andamento** | PR `#33` (`#22`) já atinge **97% de cobertura unitária** em `apps/ingestor/src` e `packages/schemas/src`. Pendente: testes de concorrência/deduplicação (`#23`), testes de integração real do ingestor com TimescaleDB e publicação do relatório `--cov` no `make test` e `ci.yml` (`#25`). |

---

## 4. Acompanhamento de Tarefas da Iteração 3

* [x] **T03.01:** Modelar tabela `telemetry_events` com tipagem estrita e PK composta `(event_id, timestamp)` no TimescaleDB (`#21` — PR `#30`).
* [x] **T03.02:** Converter `telemetry_events` em *hypertable* (chunks de 7 dias) e criar índices compostos otimizados para consultas analíticas (`#21` — PR `#30`).
* [x] **T03.03:** Configurar políticas automatizadas de compressão colunar (14 dias) e retenção de dados brutos (90 dias) com script idempotente e testes de integração (`#21` — PR `#30`).
* [x] **T03.04:** Alinhar validação estrita de `UUID` (`event_id`, `session_id`) e `timestamp` UTC no contrato `TelemetryEvent` em `packages/schemas` (`#22` — PR `#33`, em revisão).
* [x] **T03.05:** Implementar cliente MQTT assíncrono (`aiomqtt`) autenticado como `ingestor_user` em `dsm/prod/#` (QoS 1), com validação de `SUBACK`, reconexão automática e shutdown gracioso (`#22` — PR `#33`, em revisão).
* [x] **T03.06:** Implementar validação estrita de payloads, descarte seguro de malformadas com logs estruturados JSON e persistência assíncrona via pool `asyncpg` (`#22` — PR `#33`, em revisão).
* [x] **T03.07:** Integrar execução automatizada dos testes de integração (TimescaleDB e Mosquitto) no GitHub Actions com proteção anti-skip (`#31` — PR `#32`, em revisão).
* [ ] **T03.08:** Implementar balanceamento concorrente com Shared Subscriptions (`$share/ingestors/dsm/prod/#`), cache LRU+TTL de deduplicação, contrapressão (`asyncio.Queue`) e persistência em micro-lotes (`#23`).
* [ ] **T03.09:** Implementar gerador de carga sintética de 1.000.000 de registros em `apps/simulator` e executar benchmark comparativo (TimescaleDB vs. tabela plana) anexando evidências neste relatório (`#24`).
* [ ] **T03.10:** Consolidar suíte completa de testes unitários, resiliência e integração real do ingestor com banco e ativar relatório de cobertura `pytest --cov=apps/ingestor` no `make test` e CI (`#25`).

---

## 5. Estado Atual e Pendências para Encerramento da Iteração 3

1. **Issues do Milestone 2 (Iteração 3):** 1/5 fechada (`#21` via PR `#30`), 1/5 implementada aguardando revisão/merge (`#22` via PR `#33`), 3/5 pendentes (`#23`, `#24`, `#25`).
2. **Pull Requests Abertos (CI verde, aguardando revisão cruzada):**
   * PR `#32` (`feat/31-ci-integration-tests`) — execução de testes de integração na pipeline de CI (`#31`).
   * PR `#33` (`feat/22-async-mqtt-ingestor`) — motor assíncrono de ingestão MQTT, validação UUID/UTC e persistência `asyncpg` (`#22`).
3. **Evidências Pendentes para Fechamento:**
   * Tabela/gráficos do ensaio comparativo de desempenho com 1.000.000 de registros (**Issue `#24`**, peso 25%).
   * Relatório consolidado de cobertura de testes (`pytest --cov=apps/ingestor`) após `#23` e `#25` (peso 15%).
   * Aplicação da **avaliação entre pares** prevista na Seção 6 da Rubrica ao término da Iteração 3.

---

## 6. Próximos Passos Imediatos

1. Concluir a revisão por pares e o merge das PRs `#32` (`#31`) e `#33` (`#22`) na `main`, desbloqueando `#23` e `#25`.
2. Executar a **Issue `#24`** (já desbloqueada pela `#21`) para gerar a carga de 1 milhão de registros, medir latências p50/p95/p99, CPU e uso de disco (com e sem particionamento/compressão) e incorporar os resultados neste relatório.
3. Implementar **Issue `#23`** (Shared Subscriptions, cache LRU+TTL, `asyncio.Queue` e micro-batching) e **Issue `#25`** (testes de integração real do ingestor + relatório de cobertura no CI).
4. Preparar a transição para a **Iteração 4 (Semanas 10 e 11 — Interface de Programação e Análise em Tempo Real)**: API REST/WebSocket em FastAPI (`apps/gateway`) e motor de análise em janelas deslizantes.
