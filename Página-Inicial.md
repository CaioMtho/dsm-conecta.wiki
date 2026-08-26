## 1. Visão Geral do Projeto

* O **DSM Conecta** é um aplicativo multiplataforma projetado para divulgar o curso de Desenvolvimento de Software Multiplataforma.
* O produto inclui o aplicativo cliente voltado ao público visitante, um painel analítico administrativo destinado à coordenação e um painel público de métricas agregadas.
* O sistema conta com uma infraestrutura integrada para coletar e analisar dados em tempo real, permitindo avaliar objetivamente o alcance e o interesse gerado pelas ações de divulgação.

## 2. Arquitetura Técnica e Estrutura de Arquivos

A solução utiliza uma arquitetura distribuída e orientada a eventos, organizada em um monorepo com quatro camadas principais: borda (clientes e sensores), transporte (mensageria), processamento (ingestão e API) e persistência (banco de dados).

A estrutura de arquivos do projeto reflete essa divisão arquitetural:

```text
dsm-conecta/
├── .github/
│   └── workflows/
│       ├── ci-backend.yml      # CI/CD para serviços Python (FastAPI, Ingestor)
│       ├── ci-flutter.yml      # CI/CD para o aplicativo cliente
│       └── ci-simulator.yml    # CI/CD para o nó sensor simulado
├── apps/
│   ├── client/                 # Aplicativo multiplataforma em Flutter (Mobile, Web, Desktop)
│   │   ├── lib/
│   │   ├── pubspec.yaml
│   │   └── test/
│   ├── gateway/                # Interface de Programação (API Rest/WebSocket em FastAPI)
│   │   ├── src/
│   │   ├── pyproject.toml
│   │   └── tests/
│   ├── ingestor/               # Serviço Python de ingestão de dados MQTT
│   │   ├── src/
│   │   ├── pyproject.toml
│   │   └── tests/
│   └── simulator/              # Nó sensor simulado e gerador de carga (Python)
│       ├── src/
│       ├── pyproject.toml
│       └── tests/
├── packages/
│   └── schemas/                # Modelos de dados e contratos de mensagens compartilhados
│       ├── src/
│       │   └── schemas/
│       └── pyproject.toml
├── deployments/
│   ├── docker/                 # Arquivos de imagem e configuração de infraestrutura
│   │   ├── Dockerfile.gateway
│   │   ├── Dockerfile.ingestor
│   │   └── mosquitto.conf      # Configuração do broker Eclipse Mosquitto
│   └── docker-compose.yml      # Orquestração local dos contêineres e banco de dados
├── docs/                       # Documentação técnica, dicionário de dados e arquitetura
├── Makefile                    # Automação de comandos frequentes
└── README.md
```

## 3. Stack Tecnológico e Ferramentas

* **Front-end / Cliente**: Desenvolvido em **Flutter** compilado simultaneamente a partir de uma única base.
* **Mensageria**: Implementada utilizando o broker **Eclipse Mosquitto** em contêiner, operando sob o protocolo MQTT.
* **Processamento / Ingestão**: Serviço assíncrono em **Python** que assina tópicos, valida, deduplica e persiste as mensagens.
* **Interface de Programação (API)**: **FastAPI** (Python), com endpoints documentados em OpenAPI 3 e canal WebSocket.
* **Banco de Dados**: **PostgreSQL** com extensão específica para dados de série temporal, agregando tabelas relacionais e métricas.
* **DevOps e Qualidade**: Orquestração via **Docker Compose**. Integração contínua (CI/CD) via **GitHub Actions**, com TDD validado por pytest (back-end) e suíte nativa do Flutter.

## 4. Requisitos Cruciais e Regras de Negócio

* **Desempenho e Escalabilidade**: O sistema deve manter resposta < 500ms para 95% das requisições e suportar até 1000 clientes com 50 mensagens/segundo.
* **Testes Automatizados (TDD)**: Obrigatório que testes sejam escritos *antes* do código de produção (TDD), cobrindo no mínimo 70% das linhas do back-end.
* **Segurança e Privacidade (LGPD)**: É estritamente proibida a coleta de telemetria sem o consentimento prévio do usuário[cite: 1]. Identificação ocorre unicamente por IDs de sessão aleatórios descartáveis.
* **Funcionalidades de Borda**: O aplicativo deve operar com dados locais na ausência de rede e registrar presença via QR Code ou geolocalização (limite de 150m).

## 6. Cronograma de Iterações (16 semanas)

* **Iteração 0 (Sem 1-3)**: Arquitetura, contratos, ambiente de desenvolvimento e repositório.
* **Iteração 1 (Sem 4-5)**: Pipeline CI/CD operante, fluxos de revisão (PRs) e primeira suíte TDD.
* **Iteração 2 (Sem 6-7)**: Broker MQTT, captura de dados no Flutter e nó sensor simulado.
* **Iteração 3 (Sem 8-9)**: Serviço de ingestão deduplicado, banco de série temporal e ensaio de carga.
* **Iteração 4 (Sem 10-11)**: API FastAPI estruturada e motor de análise em tempo real.
* **Iteração 5 (Sem 12-14)**: Telas do aplicativo (Flutter) e painel administrativo.
* **Iteração 6 (Sem 15-16)**: Ensaio de carga final, liberação dos dados abertos e ação social.

## Documentos auxiliares

[DSM_Conecta_Rubrica_de_Avaliacao_1.pdf](https://github.com/user-attachments/files/31490316/DSM_Conecta_Rubrica_de_Avaliacao_1.pdf)

[DSM_Conecta_Documento_de_Visao_e_Requisitos_1.pdf](https://github.com/user-attachments/files/31490323/DSM_Conecta_Documento_de_Visao_e_Requisitos_1.pdf)

