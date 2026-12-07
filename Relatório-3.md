# Relatório de Iteração 3

**Projeto:** DSM Conecta  
**Status:** Concluída  
**Período:** Semanas 8 e 9  
**Objetivo:** Modelar a base de séries temporais no TimescaleDB com particionamento, compressão e política de retenção, implementar o serviço assíncrono de ingestão MQTT com validação estrita, deduplicação e controle de concorrência, consolidar a cobertura de testes TDD (> 70%) e demonstrar comparativamente o desempenho sob carga sintética de 1.000.000 de registros.

---

## 1. Entregáveis da Iteração 3 (Conforme Rubrica)

De acordo com a **Rubrica de Avaliação por Iteração (Seção 5.4)**:
* **Serviço de ingestão assíncrono, com validação, deduplicação e persistência.**
* **Base de série temporal modelada, com particionamento e política de retenção.**
* **Carga sintética de pelo menos um milhão de registros.**

---

## 2. Entregas e Implementações Concluídas

### 2.1. Hiper-tabela TimescaleDB, Compressão e Retenção — Issue `#21` (PR `#30`)
* Script idempotente `deployments/docker/init-timescaledb.sql` criando a hypertable `telemetry_events` com chunks de **7 dias**, chave primária composta `(event_id, timestamp)` habilitando `ON CONFLICT DO NOTHING` (`RNF07`), índices compostos, compressão colunar após **14 dias** e retenção automática de **90 dias** (`RNF20`).
* Validado por suíte unitária e de integração em `tests/test_timescaledb_schema.py`.

### 2.2. Serviço Assíncrono de Ingestão MQTT e Logs Estruturados — Issue `#22` (PR `#33`)
* Contrato `TelemetryEvent` (`packages/schemas`) reforçado com validação estrita de `UUID` (`event_id`, `session_id`) e `timestamp` UTC.
* Motor assíncrono em `apps/ingestor/src/ingestor/` (`aiomqtt` + `asyncpg`), validação de `SUBACK`, rejeição segura de payloads malformados com log JSON estruturado (`RF17`), reconexão com backoff exponencial e shutdown gracioso (`RNF09`).

### 2.3. Testes de Integração Automatizados no CI — Issue `#31` (PR `#32`)
* Job `test-integration` em `.github/workflows/ci.yml` provisionando `db`, `broker`, `gateway` e `nginx` reais com proteção anti-skip (`CI_REQUIRE_INTEGRATION=1` em `conftest.py`).

### 2.4. Carga Sintética de 1 Milhão de Registros e Benchmark Comparativo — Issue `#24` (PR `#42`)
* Gerador de carga sintética de **1.000.000 de eventos** (janela de 30 dias) em `apps/simulator` (`make benchmark-load`) e relatório consolidado em `docs/benchmarks/relatorio_benchmark_iteracao3.md` com gráficos `latencia_comparativa.png` e `armazenamento_comparativo.png`.
* **Resultados objetivos (25 iterações por consulta):**
  * `Q1_janela_temporal_7d`: TimescaleDB **`p95 = 619,26 ms`** vs. Tabela Controle `2.961,58 ms` (**4,8x mais rápido**).
  * `Q2_ranking_telas_25d`: TimescaleDB **`p95 = 1.220,47 ms`** vs. Tabela Controle `1.739,11 ms`.
  * `Q3_sessoes_unicas_7d`: TimescaleDB **`p95 = 882,36 ms`** vs. Tabela Controle `3.547,63 ms` (**4,0x mais rápido**).
  * **Armazenamento em disco:** `195,06 MB` (Hypertable comprimida 14d) vs. `320,32 MB` (Tabela Controle) — **redução de 39,1%**.
  * **Status `RNF08` (< 2,0 s):** **APROVADO**.

### 2.5. Cobertura TDD e Testes de Integração do Ingestor — Issue `#25` (PR `#44`)
* Consolidação da suíte unitária e de integração real (Mosquitto + TimescaleDB) do `apps/ingestor` e ativação do gate `--cov=apps/ingestor --cov-fail-under=70` no `Makefile` e no CI.
* **Cobertura consolidada medida (`apps/ingestor/src`):** **92%** (736 statements, com `100%` em `processor.py`, `repository.py` e `logging_config.py`, e `97%` em `dedup_cache.py`).

### 2.6. Concorrência, Deduplicação LRU+TTL, Backpressure e Micro-Batching — Issue `#23` (PR `#71`)
* Assinatura compartilhada MQTT 5 (`$share/ingestors/dsm/prod/#`), cache LRU+TTL em memória (`INGESTOR_DEDUP_CACHE_MAX_SIZE=20000`), fila finita de contrapressão (`asyncio.Queue`, `INGESTOR_QUEUE_MAX_SIZE=5000`) e persistência assíncrona em micro-lotes (`INGESTOR_BATCH_SIZE=100`, flush `0,1 s`), garantindo 0% de duplicatas e 0% de perda mesmo sob escala horizontal.

---

## 3. Aderência Final à Rubrica da Iteração 3

| Critério Específico da Rubrica (Seção 5.4) | Peso | Status Final | Evidência Objetiva |
| :--- | :---: | :---: | :--- |
| **Tratamento correto de concorrência, mensagens duplicadas e entradas inválidas** | 30% | **Atendido** | PRs `#33` e `#71` (Shared Subscriptions, cache LRU+TTL, fila de contrapressão, micro-batching, logs JSON RF17 e `ON CONFLICT DO NOTHING`). |
| **Adequação do modelo de dados ao volume e ao padrão de consulta previstos** | 30% | **Atendido** | PR `#30` (`init-timescaledb.sql` com chunks 7d, PK composta, compressão 14d e retenção 90d) validada por `tests/test_timescaledb_schema.py`. |
| **Demonstração comparativa de desempenho com e sem particionamento e agregação** | 25% | **Atendido** | PR `#42` (`docs/benchmarks/relatorio_benchmark_iteracao3.md` com 1.000.000 registros, `EXPLAIN ANALYZE`, gráficos e `-39,1%` de disco). |
| **Cobertura de testes do serviço de ingestão** | 15% | **Atendido** | PR `#44` (`make test` e `ci.yml` exigindo `--cov=apps/ingestor --cov-fail-under=70` com suíte unitária + integração real). |
