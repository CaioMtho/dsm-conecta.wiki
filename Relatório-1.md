# Relatório de Iteração 1

**Projeto:** DSM Conecta  
**Status:** Em validação / Revisão  
**Período:** Semanas 4 e 5  
**Objetivo:** Estabelecer a fundação de qualidade técnica, automação de ambiente, fluxo de versionamento, integração contínua (CI/CD) e primeira suíte de testes de validação de mensagens via TDD.

---

## 1. Entregas Realizadas na Iteração 1

Nesta iteração, foram consolidadas as bases estruturais, operacionais e de qualidade do projeto **DSM Conecta**, garantindo ambiente reproduzível e esteira automatizada para as próximas etapas de desenvolvimento.

### 1.1. Estrutura de Monorepo e Gerenciamento de Dependências
* Configuração do ecossistema backend em **Python 3.12+** utilizando o gerenciador **uv** no padrão de **uv workspaces** (`pyproject.toml`).
* Centralização dos pacotes e módulos compartilhados em `packages/schemas` e dos serviços em `apps/gateway`, `apps/ingestor` e `apps/simulator`.
* Inicialização da aplicação cliente multiplataforma em **Flutter** (`apps/client`), incluindo árvore de arquivos nativos e suíte de testes básica (`flutter test`).

### 1.2. Orquestração e Automação de Ambiente Local
* **Docker Compose (`deployments/docker-compose.yml`):**
  * **db:** Serviço `TimescaleDB` (PostgreSQL 16) configurado com persistência em volume e *healthcheck* nativo (`pg_isready`).
  * **broker:** Broker `Eclipse Mosquitto 2` operando nas portas 1883 (MQTT TCP) e 9001 (WebSockets), com configuração versionada em `deployments/docker/mosquitto.conf`.
  * **gateway e ingestor:** Estruturados com Dockerfiles base (`deployments/docker/Dockerfile.*`) e limites de recursos para garantir conformidade com o teto de 1 GB de RAM da VM.
* **Makefile:**
  * `make install`: Sincronização unificada do workspace Python (`uv sync --all-packages`) e dependências Flutter.
  * `make up-infra`: Inicialização rápida dos serviços de infraestrutura (`db` e `broker`).
  * `make up-all`: Inicialização completa da stack.
  * `make test`: Execução integrada das suítes de testes (`pytest` e `flutter test`).
  * `make lint`: Verificação estática e formatação (`ruff check .` e `flutter analyze`).

### 1.3. Integração Contínua (CI/CD) e Políticas de Qualidade
* **GitHub Actions (`.github/workflows/`):**
  * **Pipeline Principal (`ci.yml`):** Executa em paralelo a validação estática de código (Ruff / Flutter Analyze) e as suítes de testes unitários para Python e Flutter a cada envio ou Pull Request direcionado à `main`.
  * **Validador Semântico (`pr-title.yml`):** Valida os títulos de Pull Requests no padrão **Conventional Commits** (`feat:`, `fix:`, `chore:`, `test:`, `build:`, `docs:`).
* **Diretrizes e Regras (`AGENTS.md`):** Formalização dos padrões de commit, obrigatoriedade de desenvolvimento orientado a testes (TDD com meta > 70% de cobertura) e fluxo de revisão por pares.

### 1.4. Módulo de Contratos e Validação de Mensagens (TDD)
Implementação da primeira suíte de validação de mensagens MQTT em `packages/schemas` seguindo rigorosamente a disciplina do TDD:
* **Fase RED (Commit `2353ac4`):** Criação antecipada da suíte de testes unitários em `packages/schemas/tests/test_telemetry_event.py`, validando a estrutura do payload, versionamento de schema, integridade de timestamps UTC, preenchimento obrigatório de IDs anônimos e rejeição de entradas inválidas ou malformadas (atendendo **RF16** e **RF17**).
* **Fase GREEN (Commit `69cb9b9`):** Implementação dos modelos Pydantic `TelemetryEvent`, `EventSource` e `EventCategory` em `packages/schemas/src/schemas/events.py` e registro do pacote no `uv workspace` via `hatchling`.
* **Resultado:** 100% dos testes unitários passando em ambiente local e na esteira de CI.

---

## 2. Aderência à Rubrica da Iteração 1

| Critério Específico da Rubrica | Peso | Status | Evidência |
| :--- | :---: | :---: | :--- |
| **Anterioridade dos testes no histórico** | 40% | **Atendido** | Commit de teste `2353ac4` (RED) registrado antes da implementação `69cb9b9` (GREEN). |
| **Configuração e bloqueio do pipeline CI** | 30% | **Atendido** | Workflows `ci.yml` e `pr-title.yml` bloqueando merges em caso de quebra de testes ou lint. |
| **Qualidade das revisões de código entre equipes** | 30% | **Em andamento** | Pull Request aberto aguardando aprovação formal de integrante de outra equipe. |

---

## 3. Acompanhamento de Tarefas da Iteração 1

* [x] **T01.01:** Criar o repositório Git único e configurar a branch `main` protegida com regras de PR.
* [x] **T01.02:** Padronizar mensagens de commit com *Conventional Commits* e validação automatizada.
* [x] **T01.03:** Implementar o `Makefile` com rotinas de instalação, execução (`docker compose`), testes e linter.
* [x] **T01.04:** Configurar o backend Python (`uv workspace`, `pytest`, `ruff`, `pydantic`).
* [x] **T01.05:** Configurar a aplicação cliente Flutter (`apps/client`) com suporte a testes nativos.
* [x] **T01.06:** Configurar GitHub Actions com checagens obrigatórias em Pull Requests.
* [x] **T01.07:** Criar a primeira suíte de testes do módulo de validação de mensagens via TDD.
* [ ] **T01.08:** Concluir revisão por pares, realizar merge na `main` e gerar a tag/release `v0.1.0`.

---

## 4. O que ainda falta para a Conclusão Formal

Para o encerramento definitivo da Iteração 1 perante os ritos da disciplina:

1. **Revisão e Aprovação de Código (Code Review):**
   * Obter a aprovação formal do Pull Request aberto da branch `1-iteração-1-configurações-de-ambiente-e-repositório` por um integrante de outra equipe.
2. **Merge na branch `main`:**
   * Concluir a incorporação do Pull Request com histórico limpo após sucesso em todas as verificações do GitHub Actions.
3. **Marcação de Versão (Release Tag):**
   * Criar e enviar a tag `v0.1.0` na branch principal (`git tag -a v0.1.0 -m "release: marco da iteração 1" && git push origin v0.1.0`).
4. **Atualização da Wiki:**
   * Atualizar o status deste relatório e do `Relatório-0.md` para `Status: Concluído`.

---

## 5. Próximos Passos (Iteração 2: Mensageria e Captura de Dados)

Com a fundação de qualidade estabelecida, a Iteração 2 focará na comunicação assíncrona e captura de telemetria:
* **`apps/simulator`:** Construção do nó sensor simulado para publicação contínua de contagem de visitantes (`RF15`) via MQTT.
* **`apps/client`:** Implementação do diálogo de consentimento LGPD (`RN01`, `RNF14`), geração de `session_id` anônimo e publicação de interações de tela via MQTT (`RF13`).
* **Modo Offline:** Implementação do buffer local de eventos no Flutter para suporte a indisponibilidade de rede (`RF08`, `RNF11`).
