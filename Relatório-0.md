# Relatório de Iteração 0

**Projeto:** DSM Conecta
**Status:** Em elaboração
**Período:** Semanas 1 a 3
**Objetivo:** Estabelecer requisitos, arquitetura, contratos de interface e ambiente de desenvolvimento.

---

## 1. Documento de Visão e Backlog Priorizado

O documento de visão foi consolidado seguindo as diretrizes de escopo do projeto. O backlog necessita de priorização para orientar o fluxo de versionamento e as revisões de código requeridas.

### 1.1. Backlog Preliminar (Épicos)

Os épicos abaixo derivam dos Requisitos Funcionais e Não Funcionais estabelecidos:

* **Épico 1: Fundação e Infraestrutura (Iterações 1 a 3)**
  * Configuração do CI/CD, repositório principal protegido e testes iniciais.
  * Subida da infraestrutura base (broker MQTT e TimescaleDB).
  * Implementação do Serviço de Ingestão (Python) para deduplicação e persistência.

* **Épico 2: Interface de Programação - API (Iteração 4)**
  * Desenvolvimento dos endpoints REST de conteúdo e métricas (FastAPI).
  * Implementação do canal WebSocket para análise em tempo real.

* **Épico 3: Aplicativos Clientes (Iteração 5)**
  * Telas de conteúdo público multiplataforma (Flutter).
  * Módulos de registro de presença e quiz vocacional.
  * Construção do Painel Administrativo.

* **Épico 4: Análise e Encerramento (Iteração 6)**
  * Motor de detecção de anomalias estatísticas sobre o fluxo.
  * Publicação do painel público de métricas e exportação de dados abertos.

### 1.2. Detalhamento Granular de Tarefas (Iteração 1)

* **T01.01:** Criar o repositório Git único e configurar a branch `main` como protegida, exigindo revisão de PR por integrante de outra equipe.
* **T01.02:** Padronizar as mensagens de commit para permitir a geração automática de changelog.
* **T01.03:** Implementar o arquivo `Makefile` com as rotinas básicas (`install`, `up-all`, `up-infra`, `run-simulator`, `test`).
* **T01.04:** Configurar a base do projeto backend (Python com `uv`) com bibliotecas de lint/formatação e framework de testes (`pytest`).
* **T01.05:** Configurar a base do projeto do aplicativo cliente (Flutter) e suíte nativa `flutter test`.
* **T01.06:** Configurar pipeline de Integração Contínua (GitHub Actions) executando análise estática e a suíte de testes a cada envio/PR.
* **T01.07:** Criar exemplos mínimos de testes (red-green-refactor) para garantir que a pipeline e os frameworks de teste estejam operantes.
* **T01.08:** Criar a tag/release da versão ao final da Iteração 1.

> [GitHub Projects](https://github.com/users/CaioMtho/projects/1)

## 2. Contratos de Interface

Para garantir a propriedade de *openness* e evitar bloqueios recíprocos entre as equipes, os contratos de interface tornam-se estáveis nesta iteração.

### 2.1. Esquema de Mensagens (MQTT)

A mensageria obedecerá à taxonomia de tópicos: `dsm/ambiente/origem/categoria/identificador`.


**Draft do Payload JSON Padrão:**

```json
{
  "schema_version": "1.0",
  "timestamp": "2026-08-26T19:30:00Z",
  "event_id": "evt_12345",
  "session_id": "sess_abcde123",
  "source": "app_mobile",
  "category": "interacao_tela",
  "payload": {
    "screen_name": "matriz_curricular",
    "duration_ms": 1200
  }
}
```

> **Validação da Telemetria para o Motor de Análise:**
> As chaves base parecem atender as necessidades iniciais (identificação anônima, tempo, origem). Contudo, a flexibilidade da `payload` deve ser suficiente para absorver:
> 1. Dados de geolocalização e sensores (RF14).
> 2. Respostas do questionário vocacional (RF09).
> 3. Marcações de presença via QR (RF10).
> A estrutura apresentada comporta essas variações dentro de `payload`.

### 2.2. Especificação Preliminar da API

A interface de programação exporá o histórico e as métricas agregadas.

**Endpoints previstos:**

**Conteúdo Público:**
* `GET /api/v1/content/course` - Apresentação do curso e matriz curricular.
* `GET /api/v1/content/projects` - Vitrine de projetos desenvolvidos.
* `GET /api/v1/content/testimonials` - Depoimentos de estudantes e egressos.
* `GET /api/v1/content/events` - Agenda de eventos e processo seletivo.
* `GET /api/v1/content/faq` - Perguntas frequentes.
* `POST /api/v1/contact` - Envio de mensagem à coordenação.

**Interação e Eventos:**
* `GET /api/v1/quiz/questions` - Questões do teste vocacional.
* `POST /api/v1/quiz/submit` - Submissão do teste vocacional para resultado.
* `POST /api/v1/events/attendance` - Registro de presença (QR/Geolocalização).
* `GET /api/v1/sessions/{session_id}/history` - Histórico de interações da sessão.
* `DELETE /api/v1/sessions/{session_id}` - Exclusão de dados da sessão do visitante.

**Métricas e Administrativo:**
* `GET /api/v1/metrics/realtime` - Contagem de visitantes e acessos.
* `GET /api/v1/metrics/ranking` - Ranking dos conteúdos mais acessados.
* `GET /api/v1/metrics/quiz` - Distribuição de resultados do quiz vocacional.
* `GET /api/v1/metrics/export` - Exportação de dados agregados (CSV/JSON).
* `GET /api/v1/metrics/public` - Painel público de métricas anonimizadas.
* `WS /ws/v1/telemetry` - Canal WebSocket para atualização de painéis.

*(Obs: Endpoints administrativos de CRUD para gestão de conteúdo sob `/api/v1/admin/content/...` também estão previstos e requerem autenticação).*

---

## 3. Ambiente de Desenvolvimento e Repositório

O projeto prevê orquestração por contêineres e inicialização simplificada para toda a equipe.

### 3.1. Orquestração (Docker Compose)

A estrutura de serviços no ambiente local contemplará:

1. **db**: Instância do `TimescaleDB` (extensão sobre PostgreSQL) para persistência particionada no tempo. As migrações iniciais de tabelas e hiper-tabelas deverão ser mapeadas via scripts `.sql` no *entrypoint* ou via Alembic.
2. **broker**: Instância do `Eclipse Mosquitto` com suporte a autenticação.
3. **gateway**: Serviço da API FastAPI.
4. **ingestor**: Worker Python assíncrono para processamento da fila.

### 3.2. Automação e Instalação (Makefile)

Para agilizar o fluxo de desenvolvimento pelo terminal, o repositório contará com um `Makefile` configurado para gerenciar contêineres e dependências, o uv será usado como gerenciador de pacotes Python.

**Comandos previstos:**

* `make install`: Instala as dependências locais de desenvolvimento para Python e Flutter.
* `make up-all`: Inicializa toda a stack via docker-compose.
* `make up-infra`: Inicializa apenas a camada de transporte e persistência (`TimescaleDB` e `Mosquitto`).
* `make run-simulator`: Executa isoladamente o gerador sintético de carga para simulação do nó sensor sem precisar subir o contêiner respectivo.
* `make test`: Aciona a suíte de testes automatizados (pytest e flutter test).
