# Relatório de Iteração 6

**Projeto:** DSM Conecta  
**Status:** Em Encerramento (Entregas técnicas e documentais concluídas; pendente ação presencial `#60`)  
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

---

## 3. Aderência à Rubrica da Iteração 6 e Último Marco (`#60`)

| Critério da Rubrica (Seção 5.7) | Peso | Status | Evidência / Próxima Ação |
| :--- | :---: | :---: | :--- |
| **Escala, desempenho e confiabilidade (1.000 clientes, 50 msg/s)** | 25% | **Atendido** | PR `#72` (`docs/reports/load_test_report.md` — 100% aprovado em `RNF04–RNF07`). |
| **Painel público anonimizado, dados abertos e dicionário de dados** | 20% | **Atendido** | PR `#69` (`/metricas`, `GET /api/v1/metrics/public/export`, `docs/open-data/data-dictionary.md`). |
| **Qualidade da documentação final, LGPD e apresentação pública** | 30% | **Atendido** | Issue `#59` (`seed-content.sql`, `termo-de-consentimento.md`, `README.md`, Wiki e `docs/presentation/`). |
| **Efetividade da ação presencial de divulgação e devolutiva aos parceiros** | 25% | **Próximo passo (`#60`)** | Realizar ação presencial, publicar datasets em `docs/open-data/datasets/`, versionar `docs/social-action/relatorio-devolutiva.md` e publicar release `v1.0.0`. |
