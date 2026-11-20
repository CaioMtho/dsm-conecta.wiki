# Relatório de Iteração 2

**Projeto:** DSM Conecta  
**Status:** Concluído  
**Período:** Semanas 6 e 7  
**Objetivo:** Operacionalizar a mensageria MQTT segura com autenticação e ACLs, implementar a gestão de consentimento LGPD, sessão anônima, sensores e buffer offline no cliente Flutter, entregar o nó sensor simulado e validar a conformidade do protocolo com suíte automatizada de integração.

---

## 1. Entregáveis da Iteração 2 (Conforme Rubrica)

De acordo com a **Rubrica de Avaliação por Iteração (Seção 5.3)**:
* **Broker em operação, com autenticação configurada.**
* **Publicação de eventos a partir do aplicativo cliente e do nó sensor simulado.**
* **Leitura dos sensores do dispositivo mediante consentimento.**

---

## 2. Entregas e Implementações Realizadas

### 2.1. Broker MQTT Seguro (Autenticação, ACLs e WebSockets) — Issue `#3` (PR `#12`)
* **Eclipse Mosquitto 2:**
  * Configurado com suporte a conexões nativas TCP na porta `1883` e WebSockets na porta `9001` (`deployments/docker/mosquitto.conf`).
  * Autenticação obrigatória com segregação de credenciais injetadas dinamicamente via entrypoint (`entrypoint-broker.sh`) gerando senhas criptografadas via `mosquitto_passwd`.
* **Controle de Acesso Granular (ACLs em `deployments/docker/mosquitto.acl`):**
  * `app_user`: Permissão restrita de escrita em `dsm/prod/app/#`.
  * `simulator_user`: Permissão restrita de escrita em `dsm/prod/totem/#`.
  * `ingestor_user`: Permissão de leitura em `dsm/prod/#`.
  * `admin_user`: Acesso administrativo `readwrite` em `dsm/prod/#` e `$SYS/#`.
* **Suíte de Testes Automatizados de Infraestrutura (`tests/test_broker_auth.py`):**
  * Validação de rejeição de conexões anônimas e credenciais inválidas.
  * Validação de autenticação bem-sucedida para todos os perfis.
  * Validação estrita de violações de ACL (ex.: `app_user` tentando publicar em `dsm/prod/totem/*`).
  * Validação de conexão WebSocket direta (`9001`) e através do proxy reverso Nginx na porta `80` (`/mqtt`).

### 2.2. Deploy Contínuo e Infraestrutura em Nuvem (OCI VM) — Issue `#10` (PRs `#11`, `#13`)
* **Pipeline de Deploy Contínuo (`.github/workflows/deploy.yml`):**
  * Build e publicação automática de imagens no GitHub Container Registry (GHCR).
  * Orquestração e deploy automático via SSH e SCP na VM da **Oracle Cloud Infrastructure (OCI)** com Nginx atuando como proxy reverso para HTTP e WebSocket `/mqtt`.
  * Isolamento de portas e proteção de credenciais em secrets do GitHub.

### 2.3. Gestão de Consentimento LGPD e Sessão Anônima no Flutter (`apps/client`) — Issue `#5` (PR `#14`)
Implementação completa com testes unitários e de widget, cobrindo os requisitos **RF12**, **RN01**, **RN02**, **RNF14** e **RNF15**:
* **Modelo e Persistência de Consentimento (`ConsentState` e `PrivacyStorage`):**
  * Armazenamento local de preferências via `SharedPreferences`.
  * Suporte a aceite integral, recusa e consentimento granular (telemetria geral vs. sensores do dispositivo).
* **Gerenciamento de Estado Reativo (`PrivacyNotifier` e `SessionNotifier`):**
  * Controle de ciclo de vida do consentimento (indeterminado, aceito, recusado, revogado) com geração local de identificador anônimo UUID v4 sem vínculo a dados pessoais.
* **Gatekeeper Estrito de Telemetria (`TelemetryGatekeeper`):**
  * Bloqueio imediato de qualquer captura ou despacho caso o consentimento não tenha sido concedido ou tenha sido revogado.
* **Interface do Usuário e Direitos do Titular:**
  * **`ConsentDialog`:** Modal exibido no primeiro acesso com `PopScope` impedindo fechamento sem decisão explícita.
  * **`SettingsScreen` (RF12):** Visualização/cópia do ID de sessão anônimo, controle granular de permissões e exclusão instantânea dos dados locais.

### 2.4. Rastreamento de Telas e Despacho de Telemetria MQTT (`apps/client`) — Issue `#6` (PR `#15`)
* **Transporte MQTT Multiplataforma (`MqttTransportClient` e `MqttService`):**
  * Compilação condicional para IO (Mobile/Desktop) e WebSockets (Web), com estado reativo via Riverpod e indicador visual `MqttStatusIcon`.
* **`TelemetryDispatcher` e `TelemetryRouteObserver`:**
  * Cálculo de tempo de permanência por tela, validação prévia pelo `TelemetryGatekeeper` e publicação em `dsm/prod/app/interacao/tela` aderente a `TelemetryEvent`.

### 2.5. Coleta de Leituras de Sensores do Dispositivo com Consentimento Granular (`apps/client`) — Issue `#7` (PR `#17`)
* **Pipeline de Sensores (`MotionSensorSource`, `SensorCaptureService`, `SensorCollectionCoordinator`, `SensorTelemetryDispatcher`):**
  * Coleta controlada de sensores de movimento condicionada exclusivamente ao consentimento granular de sensores.
  * Publicação no tópico `dsm/prod/app/sensor/dispositivo` com categoria `leitura_sensor` aderente ao contrato `TelemetryEvent`.
  * Inclusão da permissão `NSMotionUsageDescription` no iOS e cobertura completa por testes unitários.

### 2.6. Buffer Local de Telemetria e Tolerância a Falhas Offline (`apps/client`) — Issue `#8` (PR `#16`)
* **Persistência Offline (`TelemetryBufferStorage`, `TelemetryBufferService`, `TelemetrySyncWorker`):**
  * Armazenamento persistente local com Hive para enfileirar eventos quando o broker MQTT está inacessível (`RF08`, `RNF11`).
  * Sincronização automática assim que a conectividade é restabelecida.
  * Integração à governança LGPD com purga imediata do buffer local em caso de revogação de consentimento.

### 2.7. Adequação do Ambiente Local, Hot Reload e Paridade CI/Produção — Issues `#18` (PR `#19`) e `#27` (PR `#28`)
* **Paridade Local/Produção (`#18`):** Adição de `deployments/docker-compose.dev.yml` com hot-reload, script de inicialização do TimescaleDB, perfis `dev.json` e `remote.json` no Flutter, targets unificados no `Makefile` e guia `CONTRIBUTING.md`.
* **Paridade FVM/CI (`#27`):** Fixação determinística do SDK Flutter em `3.47.9` via `apps/client/.fvmrc` e leitura direta por `flutter-version-file` em `.github/workflows/ci.yml`, restaurando a execução verde do job `test-flutter`.

### 2.8. Nó Sensor Simulado de Contagem de Visitantes (`apps/simulator`) — Issue `#4` (PR `#26`)
* **Contrato e Geração Estatística (`generator.py`):** Publicação de eventos `TelemetryEvent` (`source=SENSOR_SIMULATOR`, `category=CONTAGEM_ESTANDE`) com amostragem de Poisson configurável por taxa de visitantes/minuto e intervalo (`config.py`, via CLI ou variáveis de ambiente).
* **Resiliência e Protocolo MQTT (`client.py`, `main.py`):**
  * Publicação com **QoS 1** no tópico `dsm/prod/totem/sensor/contagem`.
  * Configuração de **Last Will and Testament (LWT)** emitindo `{"status": "offline"}` (`qos=1`, `retain=True`) em `dsm/prod/totem/sensor/status`, além de `{"status": "online"}` retido ao conectar.
  * Reconexão automática com backoff exponencial, tratamento de `SIGINT`/`SIGTERM` e suíte de testes unitários em `apps/simulator/tests/test_simulator.py`.

### 2.9. Suíte de Testes de Integração e Conformidade MQTT (`apps/simulator`, `tests/`) — Issue `#9` (PR `#29`)
* **Utilitário de Verificação (`apps/simulator/src/simulator/verifier.py`):**
  * `MqttComplianceVerifier` e `MqttComplianceMonitor` conectam-se autenticados (`ingestor_user`), assinam `dsm/prod/#` com **QoS 1**, validam todas as mensagens contra `TelemetryEvent` (`packages/schemas`), segregam mensagens de status/LWT (`*/status`), detectam anomalias de schema e emitem logs estruturados em JSON.
  * Disponível via CLI (`make verify-mqtt` ou `uv run python -m simulator.verifier --duration 30 --require-multi-source`) para demonstração ao vivo.
* **Suíte Automatizada (`tests/test_mqtt_integration.py` e `tests/test_mqtt_verifier.py`):**
  * 13 testes unitários do verificador/monitor + 3 testes de integração ao vivo contra o Mosquitto (validação multi-origem `SENSOR_SIMULATOR` + `APP_MOBILE` com QoS 1, detecção de anomalia de schema e comprovação de entrega do LWT após encerramento forçado via `SIGKILL`).
  * Execução simplificada via `make test-integration` (`uv run pytest -m integration -v -s`), totalizando **51 testes Python** (43 unitários + 8 integração MQTT) e **26 arquivos de testes Flutter**.

---

## 3. Aderência à Rubrica da Iteração 2

| Critério Específico da Rubrica | Peso | Status | Evidência |
| :--- | :---: | :---: | :--- |
| **Aderência das mensagens ao esquema e tópicos** | 30% | **Atendido** | Payloads validados estritamente contra `TelemetryEvent` v1.0 (`packages/schemas`) sob `dsm/prod/app/#` e `dsm/prod/totem/#`, com ACLs ativas no Mosquitto e monitor `simulator.verifier`. |
| **Uso de recursos do protocolo (QoS, retenção, LWT)** | 30% | **Atendido** | Publicação e assinatura com **QoS 1**, mensagens de status retidas (`retain=True`) e entrega de **LWT** (`{"status": "offline"}`) comprovada após `SIGKILL` em `test_simulator_lwt_delivered_on_forced_termination`. |
| **Funcionamento de pelo menos duas origens de dados** | 25% | **Atendido** | Origens `SENSOR_SIMULATOR` (`apps/simulator`) e `APP_*` (`apps/client`) operando simultaneamente e validadas em `test_wildcard_subscription_validates_multiple_sources_and_qos1` e via `--require-multi-source`. |
| **Implementação do consentimento antes de qualquer coleta** | 15% | **Atendido** | `TelemetryGatekeeper`, `PrivacyNotifier`, consentimento granular de sensores e purga do buffer offline em caso de revogação (cobertos por testes unitários, widget e integração). |

---

## 4. Acompanhamento de Tarefas da Iteração 2

* [x] **T02.01:** Configurar autenticação por usuário e senha no broker Mosquitto (`#3`).
* [x] **T02.02:** Configurar ACLs no broker restringindo permissões por tópicos (`dsm/prod/app/#`, `dsm/prod/totem/#`, `dsm/prod/#`) (`#3`).
* [x] **T02.03:** Habilitar suporte duplo a TCP (`1883`) e WebSockets (`9001` / `/mqtt`) com proxy Nginx (`#3`, `#10`).
* [x] **T02.04:** Implementar suíte de testes de integração do broker (`tests/test_broker_auth.py`) (`#3`).
* [x] **T02.05:** Automatizar deploy contínuo da infraestrutura na VM Oracle Cloud (OCI) via GitHub Actions (`#10`).
* [x] **T02.06:** Implementar fluxo de consentimento LGPD no Flutter (`ConsentDialog`, `PrivacyNotifier`, `ConsentState`) (`#5`).
* [x] **T02.07:** Implementar identificador de sessão anônima UUID v4 no Flutter (`SessionNotifier`) (`#5`).
* [x] **T02.08:** Implementar tela de configurações para revogação e exclusão de sessão local (`SettingsScreen` - RF12) (`#5`).
* [x] **T02.09:** Implementar `TelemetryGatekeeper` assegurando bloqueio rigoroso de coleta sem autorização (`#5`).
* [x] **T02.10:** Implementar cliente de transporte MQTT multiplataforma no Flutter (`MqttService`, `MqttTransportClient`) (`#6`).
* [x] **T02.11:** Implementar rastreamento de tempo de permanência em telas (`TelemetryRouteObserver`) e despacho via MQTT (`#6`).
* [x] **T02.12:** Implementar coleta de leituras de sensores do dispositivo com consentimento granular no Flutter (`#7`).
* [x] **T02.13:** Implementar buffer local persistente (Hive) e sincronização offline no Flutter (`#8`).
* [x] **T02.14:** Adequar ambiente local de desenvolvimento com hot-reload e paridade com produção/CI (`#18`, `#27`).
* [x] **T02.15:** Integrar nó sensor simulado (`apps/simulator`) para contagem de visitantes no totem com QoS 1 e LWT (`#4`).
* [x] **T02.16:** Implementar suíte de integração MQTT e utilitário de verificação de conformidade (`make test-integration` / `make verify-mqtt`) (`#9`).

---

## 5. Encerramento Formal da Iteração 2

Todos os entregáveis, critérios específicos e critérios transversais da Iteração 2 foram concluídos e verificados:
1. **Issues do Milestone 1:** 9/9 fechadas (`#3`, `#4`, `#5`, `#6`, `#7`, `#8`, `#9`, `#10`, `#18`), além da correção de paridade CI/FVM (`#27`).
2. **Revisões e Merges na `main`:** Todos os PRs (`#11`–`#17`, `#19`, `#26`, `#28`, `#29`) revisados e integrados até o commit `3381231`.
3. **Integridade da Esteira CI/CD:** Workflows `CI Pipeline` (`test-python` + `test-flutter`), `Lint PR` e `Deploy to OCI` 100% verdes na `main`.
4. **Roteiro de Demonstração ao Vivo:**
   ```bash
   make up-infra
   make test-integration
   uv run python -m simulator.verifier --duration 30 --require-multi-source
   ```

---

## 6. Próximos Passos (Iteração 3: Ingestão e Armazenamento)

1. Modelar as tabelas e hiper-tabelas de série temporal no **TimescaleDB**, aplicando políticas de retenção e particionamento (`#21`).
2. Implementar o serviço assíncrono de ingestão MQTT (`apps/ingestor`) com validação de schemas e logs estruturados (`#22`).
3. Tratar concorrência, idempotência e deduplicação de mensagens no ingestor (`#23`).
4. Gerar carga sintética de 1.000.000 de registros e executar ensaio comparativo de desempenho (`#24`).
5. Consolidar suíte automatizada de testes e cobertura TDD (>70%) do serviço ingestor (`#25`), em paralelo ao Design System institucional no Flutter (`#20`).
