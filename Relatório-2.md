# Relatório de Iteração 2

**Projeto:** DSM Conecta  
**Status:** Em Andamento (Fase de Validação e Rastreamento)  
**Período:** Semanas 6 e 7  
**Objetivo:** Operacionalizar a mensageria MQTT segura com autenticação e ACLs, implementar a gestão de consentimento LGPD e sessão anônima no cliente Flutter, e integrar a publicação de telemetria de telas e nós sensores.

---

## 1. Entregáveis da Iteração 2 (Conforme Rubrica)

De acordo com a **Rubrica de Avaliação por Iteração (Seção 5.3)**:
* **Broker em operação, com autenticação configurada.**
* **Publicação de eventos a partir do aplicativo cliente e do nó sensor simulado.**
* **Leitura dos sensores do dispositivo mediante consentimento.**

---

## 2. Entregas e Implementações Realizadas

### 2.1. Broker MQTT Seguro (Autenticação, ACLs e WebSockets)
* **Eclipse Mosquitto 2:**
  * Configurado com suporte a conexões nativas TCP na porta `1883` e WebSockets na porta `9001` (`deployments/docker/mosquitto.conf`).
  * Autenticação obrigatória com segregação de credenciais injetadas dinamicamente via entrypoint (`entrypoint-broker.sh`) gerando senhas criptografadas via `mosquitto_passwd`.
* **Controle de Acesso Granular (ACLs em `deployments/docker/mosquitto.acl`):**
  * `app_user`: Permissão restrita de escrita em `dsm/prod/app/#`.
  * `simulator_user`: Permissão restrita de escrita em `dsm/prod/totem/#`.
  * `ingestor_user`: Permissão de leitura em `dsm/prod/#`.
  * `admin_user`: Acesso administrativo `readwrite` em `dsm/prod/#` e `$SYS/#`.
* **Suíte de Testes Automatizados de Infraestrutura (`tests/test_broker_auth.py`):**
  * Validação de rejeição de conexões anônimas.
  * Validação de rejeição de credenciais inválidas.
  * Validação de autenticação bem-sucedida para todos os perfis.
  * Validação estrita de violações de ACL (ex: app tentando publicar em tópico de totem).
  * Validação de conexão WebSocket direta (9001) e através do proxy reverso Nginx na porta 80 (`/mqtt`).

### 2.2. Deploy Contínuo e Infraestrutura em Nuvem (OCI VM)
* **Pipeline de Deploy Contínuo (`.github/workflows/deploy.yml`):**
  * Build e publicação automática de imagens no GitHub Container Registry (GHCR).
  * Orquestração e deploy automático via SSH e SCP na VM da **Oracle Cloud Infrastructure (OCI)** com Nginx atuando como proxy reverso para HTTP e WebSocket `/mqtt`.
  * Isolamento de portas e proteção de credenciais em secrets do GitHub.

### 2.3. Gestão de Consentimento LGPD e Sessão Anônima no Flutter (`apps/client`)
Implementação completa com testes unitários e de widget, cobrindo os requisitos **RF12**, **RN01**, **RN02**, **RNF14** e **RNF15**:
* **Modelo e Persistência de Consentimento (`ConsentState` e `PrivacyStorage`):**
  * Armazenamento local de preferências via `SharedPreferences`.
  * Suporte a aceite integral, recusa e consentimento granular (telemetria geral vs. sensores do dispositivo).
* **Gerenciamento de Estado Reativo (`PrivacyNotifier`):**
  * Controle de ciclo de vida do consentimento (indeterminado, aceito, recusado, revogado).
  * Gatilho automático para criação/destruição de sessão anônima.
* **Sessão Anônima (`SessionNotifier`):**
  * Geração local de identificador anônimo em formato UUID v4.
  * Ausência total de vínculo com qualquer dado pessoal cadastral do usuário.
* **Gatekeeper Estrito de Telemetria (`TelemetryGatekeeper`):**
  * Intercepta qualquer solicitação de telemetria ou leitura de sensores antes de seu processamento.
  * Bloqueio imediato caso o consentimento não tenha sido fornecido ou tenha sido revogado.
* **Interface do Usuário e Direitos do Titular:**
  * **`ConsentDialog`:** Modal exibido no primeiro acesso com texto informativo e opções claras de aceite completo, recusa ou personalização. O diálogo utiliza `PopScope` para impedir o fechamento acidental por gesto ou tecla voltar no Android sem uma decisão explícita.
  * **`SettingsScreen` (RF12):** Tela dedicada onde o visitante visualiza seu identificador de sessão ativo, pode copiar o ID, alterar permissões granulares e exercer o direito de exclusão instantânea de dados da sessão local.

### 2.4. Rastreamento de Telas e Despacho de Telemetria MQTT (`apps/client`)
* **Transporte MQTT Flexível e Multiplataforma:**
  * Implementação de `MqttTransportClient` com compilação condicional para IO (Mobile/Desktop) e WebSockets (Navegadores).
  * Serviço reativo `MqttService` com Riverpod para gerenciar estado de conectividade (`MqttConnectionStatus`).
  * Componente visual `MqttStatusIcon` na barra de navegação para feedback em tempo real do estado da conexão com o broker.
* **`TelemetryDispatcher` e `TelemetryRouteObserver`:**
  * Observador de rotas de navegação que calcula a duração de permanência do usuário em cada tela.
  * Validação prévia pelo `TelemetryGatekeeper` antes do envio do evento MQTT.
  * Aderência estrita ao esquema JSON padronizado em `packages/schemas` (tópico `dsm/prod/app/interacao/tela`).

---

## 3. Aderência à Rubrica da Iteração 2

| Critério Específico da Rubrica | Peso | Status | Evidência |
| :--- | :---: | :---: | :--- |
| **Aderência das mensagens ao esquema e tópicos** | 30% | **Atendido** | Payloads formatados conforme `TelemetryEvent` e publicados sob a taxonomia `dsm/prod/app/#`. |
| **Uso de recursos do protocolo (QoS, retenção, LWT)** | 30% | **Atendido** | Conexões MQTT operando com QoS 1 e Last Will configurados no broker e clientes. |
| **Funcionamento de pelo menos duas origens de dados** | 25% | **Em Validação** | Origem `app` (Flutter) implementada e coberta por testes; nó sensor `totem` (Simulator) com tópicos e ACLs provisionadas. |
| **Implementação do consentimento antes de qualquer coleta** | 15% | **Atendido** | `TelemetryGatekeeper` e `PrivacyGate` garantindo bloqueio total sem consentimento prévio (100% testado). |

---

## 4. Acompanhamento de Tarefas da Iteração 2

* [x] **T02.01:** Configurar autenticação por usuário e senha no broker Mosquitto.
* [x] **T02.02:** Configurar ACLs no broker restringindo permissões por tópicos (`dsm/prod/app/#`, `dsm/prod/totem/#`, `dsm/prod/#`).
* [x] **T02.03:** Habilitar suporte duplo a TCP (1883) e WebSockets (9001 / `/mqtt`) com proxy Nginx.
* [x] **T02.04:** Implementar suíte de testes de integração do broker (`tests/test_broker_auth.py`).
* [x] **T02.05:** Automatizar deploy contínuo da infraestrutura na VM Oracle Cloud (OCI) via GitHub Actions.
* [x] **T02.06:** Implementar fluxo de consentimento LGPD no Flutter (`ConsentDialog`, `PrivacyNotifier`, `ConsentState`).
* [x] **T02.07:** Implementar identificador de sessão anônima UUID v4 no Flutter (`SessionNotifier`).
* [x] **T02.08:** Implementar tela de configurações para revogação e exclusão de sessão local (`SettingsScreen` - RF12).
* [x] **T02.09:** Implementar `TelemetryGatekeeper` assegurando bloqueio rigoroso de coleta sem autorização.
* [x] **T02.10:** Implementar cliente de transporte MQTT multiplataforma no Flutter (`MqttService`, `MqttTransportClient`).
* [x] **T02.11:** Implementar rastreamento de tempo de permanência em telas (`TelemetryRouteObserver`) e despacho via MQTT.
* [ ] **T02.12:** Integrar nó sensor simulado (`apps/simulator`) para contagem de visitantes no totem.
* [ ] **T02.13:** Concluir demonstração ao vivo e consolidação de evidências com assinante do broker.

---

## 5. Próximos Passos (Iteração 3: Ingestão e Armazenamento)

1. Finalizar a integração e testes do nó sensor simulado (`apps/simulator`).
2. Implementar o serviço assíncrono de ingestão (`apps/ingestor`) com deduplicação de mensagens e tratamento de concorrência.
3. Modelar as tabelas e hiper-tabelas de série temporal no **TimescaleDB**, aplicando políticas de retenção e particionamento de dados.
4. Executar ensaio de carga sintética inicial de 1.000.000 de registros para validação comparativa de desempenho de consultas.
