# Relatório de Iteração 5

**Projeto:** DSM Conecta  
**Status:** Concluída  
**Período:** Semanas 12 a 14  
**Objetivo:** Implementar todas as interfaces públicas e administrativas do aplicativo Flutter a partir de uma única base de código multiplataforma (Android, Web e Desktop), obedecendo ao Design System institucional, suporte offline-first (`RF08`), conformidade LGPD, acessibilidade WCAG 2.1 AA (`RNF19`) e empacotamento automatizado.

---

## 1. Entregáveis da Iteração 5 (Conforme Rubrica)

De acordo com a **Rubrica de Avaliação por Iteração (Seção 5.6)**:
* **Aplicativo Flutter multiplataforma (Android, Web e Desktop) com telas públicas completas e operação offline (`RF01–RF12`).**
* **Painel administrativo completo em tempo real com exportação e gestão de conteúdo `RN07` (`RF19–RF24`).**
* **Design System institucional, acessibilidade `RNF19` e empacotamento/deploy multiplataforma.**

---

## 2. Entregas e Implementações Concluídas

### 2.1. Design System Institucional e Biblioteca de Componentes — Issue `#20` (PR `#63`)
* Documentação oficial em `docs/design-system.md` e implementação centralizada em `apps/client/lib/core/design_system/`.
* Tokens de geometria (`AppSpacing`, `AppRadius`, `AppElevation`), temas claro/escuro com contraste WCAG 2.1 AA e componentes reutilizáveis (`DsButton`, `DsCard`, `DsTextField`, `DsBadge`, `DsChip`, `DsAppBar`), proibindo cores ou estilos hardcoded fora do Design System.

### 2.2. Fundação de Rede, Cache Offline e Navegação Responsiva — Issue `#51` (PR `#64`)
* Camada HTTP/WebSocket autenticada com resolução automática de ambiente (`config/dev.json`, `config/remote.json`).
* Cache local persistente com **Hive** (`RF08`) exibindo banner de modo offline sem perda de navegação e shell responsivo adaptável a Mobile (bottom bar), Web e Desktop (navigation rail/drawer).

### 2.3. Telas Públicas de Conteúdo, Dúvidas e Compartilhamento — Issue `#53` (PR `#66`)
* Implementação completa das rotas públicas: Início (`/`), Matriz Curricular por semestre (`/matriz`), Vitrine e Detalhe de Projetos (`/projetos`, `/projetos/:id`), Depoimentos (`/depoimentos`), Agenda e Detalhe de Eventos (`/eventos`, `/eventos/:id`), Dúvidas/FAQ (`/duvidas`) e compartilhamento nativo (`RF01–RF08`).

### 2.4. Interações do Visitante e Autoatendimento LGPD — Issue `#54` (PR `#68`)
* Questionário de afinidade vocacional (`/quiz` — `RF09`, `RN06`) com gráfico de percentuais e aviso orientativo.
* Fluxo de check-in em eventos por **QR Code** (`RF10`) e **Geolocalização** (`RF11`) tratando janelas, geofence e duplicidade (`RN03–RN05`).
* Consulta de histórico de sessão e **exclusão coordenada remota + local/buffer offline** em `/privacidade` (`RF12`, com diálogo transparente de recuperação em modo offline).

### 2.5. Autenticação, Dashboard Analítico em Tempo Real e Exportação — Issue `#55` (PR `#65`)
* Tela `/admin/login` (JWT), dashboard `/admin/dashboard` conectado ao WebSocket `/api/v1/ws/metrics` com seleção de janela (`1m`–`60m`), gráficos em tempo real, alertas visuais de anomalia (`RF19–RF22`) e exportação direta de relatórios CSV/JSON (`RF24`).

### 2.6. Painel Administrativo de Conteúdo (RN07), Dúvidas e Usuários — Issue `#57` (PR `#67`)
* Gestão completa (CRUD + fluxo editorial `rascunho` → `pendente_aprovacao` → `publicado`) em `/admin/conteudo` respeitando rigorosamente as permissões de `editor` e `coordenador` (`RF23`, `RN07`).
* Telas `/admin/duvidas` (triagem e resolução de mensagens) e `/admin/usuarios` (gestão restrita ao coordenador).

### 2.7. Ambiente Dev, Paridade CI e Harness de Revisão de UI — Issue `#61` (PR `#62`)
* Hot-reload do ingestor em dev (`deployments/docker/reload-ingestor.py`), seed mínimo de desenvolvimento (`make seed-dev`), porta web determinística (`make run-client-web` na `8080`) e suíte de golden tests/revisão visual.

### 2.8. Empacotamento Multiplataforma, Deploy Web no Nginx e Acessibilidade RNF19 — Issue `#58` (PR `#70`)
* Workflow `.github/workflows/build-client.yml` compilando e publicando artefatos para **Android APK**, **Flutter Web**, **Linux Desktop** e **Windows Desktop** + alvos `make build-client-apk`, `make build-client-web` e `make build-client-linux`.
* Deploy contínuo do bundle **Flutter Web** servido diretamente na raiz (`/`) do Nginx em produção (`.github/workflows/deploy.yml`).
* Auditoria e testes automatizados de acessibilidade **WCAG 2.1 AA (`RNF19`)**: `Semantics`, foco por teclado, estados hover/pointer, alvos de toque `>= 48x48 dp` e suporte a `TextScaler` ampliado sem overflow.
* **Suíte automatizada do cliente (`apps/client`):** **371 testes passando** (`fvm flutter test` + `fvm flutter analyze` limpo no CI), cobrindo unitários, widgets, acessibilidade e golden tests.

---

## 3. Aderência Final à Rubrica da Iteração 5

| Critério | Status Final | Evidência Objetiva |
| :--- | :---: | :--- |
| **Aplicativo multiplataforma (Android, Web e Desktop) com base única** | **Atendido** | PR `#70` (`.github/workflows/build-client.yml`, `tests/test_client_packaging_workflows.py`, deploy Web no Nginx). |
| **Funcionalidades públicas, offline, quiz, check-in e LGPD (`RF01–RF12`)** | **Atendido** | PRs `#64`, `#66`, `#68` com testes unitários e de widget verdes no CI. |
| **Painel administrativo tempo real e governança `RN07` (`RF19–RF24`)** | **Atendido** | PRs `#65`, `#67` com WebSocket em tempo real, alertas de anomalia e controle RBAC. |
| **Design System institucional e acessibilidade WCAG 2.1 AA (`RNF19`)** | **Atendido** | PRs `#63`, `#70` (`docs/design-system.md`, temas claro/escuro e testes de acessibilidade/goldens). |
