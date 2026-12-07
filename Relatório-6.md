# Relatório de Iteração 6

**Projeto:** DSM Conecta  
**Status:** Concluída (`v1.0.0` publicada; registro fotográfico presencial previsto para complementação pós-evento em campo)  
**Período:** Semanas 15 e 16  
**Objetivo:** Comprovar a escalabilidade do sistema sob carga distribuída real (`1.000` clientes simultâneos e `50 msg/s` QoS 1), disponibilizar o painel público anonimizado com dados abertos e dicionário de dados, consolidar o seed institucional, o Termo de Consentimento LGPD, a documentação final e o material da apresentação pública, preparando a ação presencial de divulgação e a release `v1.0.0`.

---

## 1. Entregáveis da Iteração 6 (Conforme Rubrica — Seção 5.7)

* **Ensaio de carga distribuído e relatório de escalabilidade (`RNF04–RNF07`)** — peso 25%.
* **Painel público de métricas agregadas, dados abertos e dicionário de dados (`RF25`, `RNF03`, `RNF16`, `RN08`)** — peso 20%.
* **Documentação final, Termo LGPD, seed institucional e apresentação pública** — peso 30%.
* **Ação presencial de divulgação, publicação do dataset da ação, devolutiva aos parceiros e release `v1.0.0`** — peso 25% (Issue `#60`).

---

## 2. Entregas Concluídas na Iteração 6

### 2.1. Painel Público de Métricas Agregadas, Dados Abertos e Dicionário de Dados — Issue `#56` (PR `#69`)
* Endpoints públicos anonimizados:
  * `GET /api/v1/metrics/public` (`PublicMetricsResponse`)
  * `GET /api/v1/metrics/public/export?format=csv|json` (RFC 4180 / RFC 8259, proteção contra *CSV Formula Injection*)
  * `WS /api/v1/ws/public-metrics` (`PublicRealtimeSnapshot`)
* Aplicação rigorosa de **`RN08` (*k*-anonimato >= 10)** em SQL (`HAVING SUM(event_count) >= 10`) e no WebSocket (`suppressed_below_threshold = true` quando `< 10`), com exclusão estrita de `session_id` e `event_id` (`RNF16`).
* Tela pública `/metricas` no aplicativo Flutter com download de dados abertos e aviso transparente de privacidade.
* Publicação oficial do **Dicionário de Dados Abertos** sob licença **CC BY 4.0** em `docs/open-data/data-dictionary.md`.

### 2.2. Ensaio de Carga Distribuído (1.000 Clientes / 50 msg/s QoS 1) e Tuning — Issue `#52` (PR `#72`)
* Ferramenta automatizada de ensaio distribuído em `apps/simulator` (`make load-test-scale`) e relatório completo em `docs/reports/load_test_report.md` (com gráficos `load_test_latency.png`, `load_test_throughput.png` e `load_test_resources.png`).
* **Gargalos diagnosticados na baseline e corrigidos:**
  * Limite de descritores (`nofile = 1024`) no Mosquitto e Nginx → elevado para `8192/16384` e `worker_connections 4096`.
  * Logs verbosos `log_type information` no broker → removidos, preservando `error`, `warning` e `notice`.
  * Ajuste de filas, cache LRU+TTL (`20.000`), micro-batching (`100` / `0,1 s`) e limites de memória mantendo a stack inteira em **`832 MiB`** compatível com a VM OCI.
* **Resultados oficiais (Run `632d2ab7e97d`, 180 s sustentados):**

| Requisito | Critério Alvo | Medido | Status |
| :--- | :--- | :--- | :---: |
| **RNF04** (HTTP concorrente) | `p95 <= 500 ms` e `0` erros | **`p95 = 23,31 ms`** (`0 / 15.566` erros) | **APROVADO** |
| **RNF05** (MQTT → WebSocket) | `p95 <= 3.000 ms` | **`p95 = 156,49 ms`** (`180 / 180` sondas) | **APROVADO** |
| **RNF06** (Escala e throughput) | `1.000` clientes e `>= 50 msg/s` | **`1.000` clientes**, **`50,00 msg/s`** | **APROVADO** |
| **RNF07** (Confiabilidade) | `0%` perda e `0%` duplicatas | **`9.000 / 9.000`**, **0% perda**, **0% duplicatas** | **APROVADO** |

### 2.3. Seed Institucional, Termo LGPD, Documentação Final e Apresentação Pública — Issue `#59` (PR `#73`)
* **Seed Institucional Idempotente (`deployments/docker/seed-content.sql` + `make seed-content`):**
  * Popula com `status = 'publicado'` e UUIDs determinísticos todo o catálogo oficial do curso DSM FATEC Zona Sul: informações do curso (`RF01`), matriz curricular completa dos **6 semestres / 40 disciplinas** (`RF02`), 6 projetos de vitrine (`RF03`), 6 depoimentos de estudantes e egressos (`RF04`), 5 eventos/etapas do vestibular (`RF05`), 8 FAQs (`RF06`) e 8 questões / 32 alternativas do questionário vocacional com pesos rigorosamente balanceados (`40/40/40/40`) nos 4 perfis (`RF09`).
  * Incluído no SCP do `.github/workflows/deploy.yml` para aplicação segura na VM OCI e validado por testes unitários e de integração de idempotência em `tests/test_seed_content.py`.
* **Termo de Consentimento e Política de Privacidade LGPD (`docs/privacy/termo-de-consentimento.md`):**
  * Alinhado ao `ConsentDialog` e `SettingsScreen` do Flutter, formalizando finalidade, `session_id` UUID v4 (`RNF15`, `RN02`), consentimento granular e revogável (`RN01`), consulta/exclusão (`RF12`), retenção `90 dias / 5 anos` (`RNF20`) e anonimização `RN08` (`>= 10`).
* **Documentação Consolidada e Apresentação Pública:**
  * `README.md` atualizado com arquitetura de 4 camadas, execução local/OCI do zero, empacotamento Android/Web/Desktop e links diretos para OpenAPI `/docs`, Dicionário de Dados, Termo LGPD e relatórios.
  * Wiki atualizada (`Home`, `Página Inicial` com ADRs e métricas exatas, `Relatório 3`, `Relatório 4`, `Relatório 5` e `Relatório 6`).
  * `docs/presentation/roteiro-demonstracao.md` e `docs/presentation/apresentacao-final.md`.
* **Evidência Consolidada de Qualidade (CI 100% verde):** `459` testes unitários Python (`92%` cobertura Ingestor, `98,26%` cobertura Gateway) + `44` testes de integração real (`CI_REQUIRE_INTEGRATION=1`) + `371` testes Flutter = **874 testes automatizados passando**.

### 2.4. Publicação de Dados Abertos Auditados, Relatório de Devolutiva, Deploy Verificado na OCI e Release `v1.0.0` — Issue `#60` (PR `#74`)
* **Exportação e Auditoria Automatizada (`scripts/export_open_data.py` + `make export-open-data`):**
  * Valida automaticamente `RNF03` (RFC 4180 CSV e RFC 8259 JSON), `RN08` (`event_count >= 10` em 100% dos grupos) e `RNF16` (zero `session_id`, `event_id` ou PII), gerando `manifest.json` com checksums SHA-256.
* **Conjunto de Dados Abertos Publicado (`docs/open-data/datasets/`):**
  * Arquivos CSV e JSON (`day` e `hour`: `15` grupos agregados, `9.702` eventos, menor grupo = `594 >= 10`, com supressão automática de categorias abaixo de `10`) sob licença **CC BY 4.0** referenciando `docs/open-data/data-dictionary.md`.
* **Relatório de Devolutiva (`docs/social-action/relatorio-devolutiva.md`) e `CHANGELOG.md`:**
  * Consolidados os indicadores agregados auditados, salvaguardas LGPD, estrutura de registro fotográfico/entrega pós-campo e changelog completo das Iterações 0 a 6 (`v0.1.0` → `v1.0.0`).
* **Verificação em Produção na OCI e Empacotamento Completo nas 4 Plataformas:**
  * Corrigido o build Windows Desktop (versionamento de `apps/client/windows/runner/runner.exe.manifest` e branding `"DSM Conecta"`): todos os 4 jobs do `build-client.yml` (**Android APK**, **Flutter Web**, **Linux Desktop** e **Windows Desktop**) aprovados no commit `9c76bc5` (Run `47732976752`).
  * Adicionados bootstrap idempotente de `seed-content.sql` e smoke check pós-deploy (`/health`, `/api/v1/course`, `/api/v1/metrics/public`, Flutter Web `/`) no `deploy.yml`: validado em produção na VM OCI (Run `47732976800` — `{"status":"ok","database":"up","mqtt":"up"}`).
* **GitHub Release `v1.0.0`:**
  * Tag `v1.0.0` e GitHub Release publicadas a partir da `main` com changelog consolidado e artefatos multiplataforma (`dsm-conecta-v1.0.0-android.apk`, `dsm-conecta-v1.0.0-web.zip`, `dsm-conecta-v1.0.0-linux-x64.tar.gz`, `dsm-conecta-v1.0.0-windows-x64.zip` e `SHA256SUMS.txt`).

---

## 3. Aderência Final à Rubrica da Iteração 6

| Critério da Rubrica (Seção 5.7) | Peso | Status | Evidência Objetiva |
| :--- | :---: | :---: | :--- |
| **Escala, desempenho e confiabilidade (1.000 clientes, 50 msg/s)** | 25% | **Atendido** | PR `#72` (`docs/reports/load_test_report.md` — 100% aprovado em `RNF04–RNF07`). |
| **Painel público anonimizado, dados abertos e dicionário de dados** | 20% | **Atendido** | PRs `#69`, `#74` (`/metricas`, `docs/open-data/data-dictionary.md`, `docs/open-data/datasets/` auditados). |
| **Qualidade da documentação final, LGPD e relatórios** | 30% | **Atendido** | PRs `#73`, `#74` (`seed-content.sql`, `termo-de-consentimento.md`, `README.md`, `CHANGELOG.md`, Wiki Relatórios 0–6 e ADRs). |
| **Devolutiva, publicação de datasets e entrega `v1.0.0`** | 25% | **Atendido (engenharia)** | PR `#74` (`docs/social-action/relatorio-devolutiva.md`, deploy OCI verificado e GitHub Release `v1.0.0` com 4 plataformas; fotos presenciais pendentes apenas da execução física em campo). |
