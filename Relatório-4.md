# Relatório de Iteração 4

**Projeto:** DSM Conecta  
**Status:** Concluída  
**Período:** Semanas 10 e 11  
**Objetivo:** Construir a camada de API REST e WebSocket em FastAPI (`apps/gateway`), modelar o banco relacional e as agregações contínuas no TimescaleDB, implementar o motor de análise em tempo real com detecção de anomalias, habilitar HTTPS/TLS em produção na OCI e validar os SLAs de latência (`RNF04`, `RNF05`).

---

## 1. Entregáveis da Iteração 4 (Conforme Rubrica)

De acordo com a **Rubrica de Avaliação por Iteração (Seção 5.5)**:
* **Interface de programação estruturada (OpenAPI 3) com autenticação, RBAC e endpoints de conteúdo, interações e métricas.**
* **Motor de análise em tempo real conectado ao broker MQTT com janelas deslizantes, alertas de anomalia e canal WebSocket.**
* **Comunicação cifrada HTTPS/TLS para rotas administrativas e WebSocket (`RNF12`).**
* **Medição objetiva de latência HTTP concorrente (`<= 500 ms`) e ponta a ponta MQTT → WebSocket (`<= 3 s`).**

---

## 2. Entregas e Implementações Concluídas

### 2.1. Schema Relacional e Agregações Contínuas — Issue `#34` (PR `#41`)
* `deployments/docker/init-aggregates.sql`: criação das *Continuous Aggregates* `telemetry_hourly` (refresh a cada 15 min) e `telemetry_daily` (refresh a cada 1 h), ambas sem `session_id`/`event_id` e com retenção automática de **5 anos** (`RNF20`).
* `deployments/docker/init-relational.sql`: criação idempotente das 12 tabelas relacionais (`admin_users`, `course_info`, `curriculum_subjects`, `projects`, `testimonials`, `events`, `faqs`, `quiz_questions`, `quiz_options`, `contact_messages`, `event_checkins`, `quiz_submissions`) com índices e constraints (`CHECK`, `UNIQUE`, janelas válidas).
* Cobertura validada por `tests/test_relational_and_aggregates_schema.py`.

### 2.2. Fundação do Gateway FastAPI, JWT, RBAC e OpenAPI 3 — Issue `#35` (PR `#43`)
* Estrutura modular em `apps/gateway/src/gateway/` com lifespan assíncrono (`asyncpg`), bootstrap idempotente de coordenador inicial, senhas com **Argon2id**, tokens JWT (`HS256`), controle de acesso baseado em papéis (`editor` e `coordenador`), tratamento padronizado de erros (`ErrorResponse`) e documentação interativa OpenAPI 3 em `/docs`.

### 2.3. Conteúdo Público e CRUD Administrativo com Workflow RN07 — Issue `#36` (PR `#47`)
* Endpoints públicos (`GET /api/v1/course`, `/curriculum`, `/projects`, `/testimonials`, `/events`, `/faqs`, `/quiz/questions`) filtrando estritamente registros `status = 'publicado'` e ocultando `qr_token` e pesos do quiz.
* Endpoints administrativos (`/api/v1/admin/*`) com fluxo editorial `rascunho` → `pendente_aprovacao` → `publicado` (`RF23`, `RN07`), garantindo via RBAC que apenas `coordenador` pode aprovar/publicar ou gerenciar usuários.

### 2.4. Interações do Visitante e Direitos LGPD — Issue `#37` (PRs `#45` e `#48`)
* Envio de dúvidas (`POST /api/v1/contact-messages` — `RF06`).
* Questionário de afinidade vocacional (`POST /api/v1/quiz/submissions` — `RF09`, `RN06`) com cálculo de pesos e aviso orientativo obrigatório.
* Check-in em eventos (`POST /api/v1/events/{event_id}/check-in` — `RF10`, `RF11`) validando janela temporal (`RN03`), geofence de 150 m (`RN04`) e unicidade por sessão/evento (`RN05`, HTTP `409`).
* Autoatendimento LGPD (`GET /api/v1/sessions/{session_id}/history` e `DELETE /api/v1/sessions/{session_id}` — `RF12`, `RN02`), removendo telemetria, quizzes, check-ins e desvinculando mensagens de contato.

### 2.5. Motor de Análise em Tempo Real e Consumidor MQTT — Issue `#38` (PR `#46`)
* Consumidor MQTT integrado ao ciclo de vida do Gateway alimentando o `RealtimeAnalyticsEngine` em memória (janelas deslizantes `1m`, `5m`, `15m`, `60m`, retenção volátil de 60 min).
* Detecção estatística de anomalias (z-score / baseline configurável via `ANOMALY_*`) gerando eventos `anomaly_alert` exclusivos do canal administrativo (`RF22`).

### 2.6. Canais WebSocket, Métricas, Exportação CSV/JSON e Benchmark de Latência — Issue `#39` (PR `#49`)
* Endpoints REST históricos e tempo real (`/api/v1/admin/metrics/*`, `/api/v1/metrics/public`), exportação CSV/JSON com proteção contra *CSV Formula Injection* (`RF24`, `RNF03`) e streaming WebSocket (`/api/v1/ws/metrics` e `/api/v1/ws/public-metrics`) com coalescência (`250 ms`) e heartbeat (`30 s`).
* **Benchmark de Latência (`docs/reports/latency_benchmark_report.md`):**
  * **Streaming MQTT → WebSocket (`RNF05` <= 3.000 ms):** `100/100` eventos recebidos, **`p95 = 241,84 ms`**, `max = 254,29 ms` — **APROVADO**.
  * **HTTP concorrente (`RNF04` <= 500 ms):** `200` reqs (concorrência 20), `0` erros, **`p95 = 341,88 ms`** — **APROVADO**.

### 2.7. HTTPS/TLS (DuckDNS + Let's Encrypt) e Gate de Cobertura do Gateway — Issue `#40` (PR `#50`)
* Templates Nginx HTTP/HTTPS (`deployments/docker/nginx/*.template`), script idempotente `deployments/docker/setup-tls-duckdns.sh` com renovação automática via `crontab` e validação `REQUIRE_HTTPS_ADMIN=true` (`RNF12`).
* Gate obrigatório `--cov=apps/gateway/src --cov-fail-under=70` em `Makefile` e `.github/workflows/ci.yml`, protegido por `tests/test_ci_coverage_guard.py` e `tests/test_nginx_tls_config.py`.
* **Cobertura consolidada medida (`apps/gateway/src`):** **98,26%** (3.382 statements, incluindo **100%** em `analytics/engine.py`, `repositories/content_repo.py`, `routers/public_content.py`, `routers/admin_content.py`, `routers/visitor_interactions.py`, `services/quiz_service.py`, `services/checkin_service.py` e `services/sessions_service.py`).

---

## 3. Aderência Final à Rubrica da Iteração 4

| Critério | Status Final | Evidência Objetiva |
| :--- | :---: | :--- |
| **API REST/OpenAPI 3 completa com autenticação JWT e RBAC (`RN07`)** | **Atendido** | PRs `#43`, `#47`, `#45`, `#48` (`/docs`, Argon2id, workflow `editor` → `coordenador`). |
| **Agregações contínuas e conformidade LGPD (`RF12`, `RNF20`)** | **Atendido** | PRs `#41`, `#45` (`telemetry_hourly`, `telemetry_daily`, histórico e exclusão de sessão). |
| **Análise em tempo real, alertas de anomalia e WebSocket (`RNF05`)** | **Atendido** | PRs `#46`, `#49` (`p95 = 241,84 ms` em `docs/reports/latency_benchmark_report.md`). |
| **Segurança TLS (`RNF12`) e cobertura automatizada >= 70%** | **Atendido** | PR `#50` (`setup-tls-duckdns.sh`, `test_nginx_tls_config.py`, `test_ci_coverage_guard.py`). |
