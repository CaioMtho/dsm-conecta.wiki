## Requisitos Funcionais

**Módulo de conteúdo público**

* **RF01** Exibir a apresentação institucional do curso, contemplando perfil do egresso, duração, turnos e formas de ingresso.


* **RF02** Disponibilizar a matriz curricular com a descrição resumida de cada disciplina.


* **RF03** Apresentar vitrine de projetos desenvolvidos pelos estudantes, com imagem, descrição e tecnologias empregadas.


* **RF04** Exibir depoimentos de estudantes e egressos em formato de texto e imagem.


* **RF05** Apresentar a agenda de eventos, prazos e etapas do processo seletivo.


* **RF06** Disponibilizar canal de dúvidas com perguntas frequentes e envio de mensagem à coordenação.


* **RF07** Permitir o compartilhamento de conteúdos do aplicativo em aplicativos de mensagem e redes sociais.


* **RF08** Operar com o conteúdo armazenado localmente quando não houver conexão de rede.



**Módulo de interação e eventos**

* **RF09** Permitir que o visitante responda ao questionário de afinidade vocacional e receba um resultado orientativo.


* **RF10** Registrar a presença do visitante em evento de divulgação por leitura de código QR.


* **RF11** Registrar a presença por proximidade geográfica quando o visitante autorizar o uso da localização.


* **RF12** Apresentar ao visitante o histórico das próprias interações e permitir a exclusão dos dados associados à sessão.



**Módulo de telemetria e captura de dados**

* **RF13** Publicar cada interação relevante do aplicativo como mensagem em tópico do broker de mensageria.


* **RF14** Coletar leituras dos sensores do dispositivo, tais como localização aproximada, luminosidade e movimento, mediante consentimento prévio.


* **RF15** Receber leituras provenientes de nó sensor externo simulado, responsável pela contagem de visitantes no estande do curso.


* **RF16** Validar o formato e a versão do esquema de cada mensagem recebida antes da persistência.


* **RF17** Descartar mensagens duplicadas ou malformadas, registrando a ocorrência em log estruturado.


* **RF18** Persistir as mensagens válidas na base de série temporal preservando o instante de origem.



**Módulo analítico e administrativo**

* **RF19** Exibir, em tempo real, a contagem de visitantes ativos e de registros de presença por evento.


* **RF20** Apresentar o ranking dos conteúdos mais acessados em janela deslizante configurável.


* **RF21** Exibir a distribuição dos resultados do questionário de afinidade vocacional.


* **RF22** Emitir alerta quando o volume de acessos ultrapassar o limiar estatístico definido para a janela corrente.


* **RF23** Permitir a gestão do conteúdo do aplicativo, com inclusão, alteração e remoção por usuário autenticado.


* **RF24** Permitir a exportação dos dados agregados nos formatos CSV e JSON.


* **RF25** Publicar painel público de métricas agregadas e anonimizadas, acessível sem autenticação.

## Requisitos Não Funcionais

**Portabilidade e interoperabilidade**

* **RNF01** O aplicativo cliente deve ser gerado para Android, navegador web e desktop a partir de uma única base de código.


* **RNF02** As interfaces de programação devem ser descritas em OpenAPI 3, e o transporte de telemetria deve seguir o protocolo MQTT na versão 3.1.1 ou superior.


* **RNF03** Os dados abertos devem ser publicados em formatos não proprietários, com dicionário de dados disponível.



**Desempenho e escalabilidade**

* **RNF04** Noventa e cinco por cento das requisições à interface de programação devem ser respondidas em até 500 milissegundos sob carga nominal.


* **RNF05** Um evento publicado no broker deve estar visível no painel em tempo real em até 3 segundos.


* **RNF06** O sistema deve sustentar 1000 clientes conectados e 50 mensagens por segundo sem perda de mensagens em qualidade de serviço 1.


* **RNF07** O serviço de ingestão deve permitir a execução de múltiplas instâncias simultâneas sem duplicação de registros.


* **RNF08** A base de dados deve manter o tempo de consulta dos painéis abaixo de 2 segundos com pelo menos um milhão de registros armazenados.



**Concorrência e transparência**

* **RNF09** A ingestão de dados deve ser assíncrona e concorrente, com tratamento de contrapressão quando a taxa de chegada superar a de gravação.


* **RNF10** O cliente deve permanecer alheio à localização física dos serviços consumidos, atendendo às transparências de acesso e de localização.


* **RNF11** A indisponibilidade temporária do broker não deve interromper o uso do aplicativo, que armazena os eventos localmente para envio posterior.



**Segurança, privacidade e conformidade**

* **RNF12** O acesso administrativo deve exigir autenticação por token e trafegar sobre canal cifrado.


* **RNF13** Credenciais e segredos devem residir em variáveis de ambiente, nunca no repositório de código.


* **RNF14** A coleta de dados deve ser precedida de consentimento explícito, informado e revogável, em conformidade com a Lei nº 13.709/2018.


* **RNF15** A identificação do visitante deve ocorrer por identificador aleatório de sessão, sem vinculação a dado pessoal.


* **RNF16** O painel público não deve exibir informação que permita a reidentificação de um visitante.



**Manutenibilidade e usabilidade**

* **RNF17** A cobertura de testes automatizados do back-end deve ser de no mínimo setenta por cento das linhas.


* **RNF18** A integração contínua deve impedir a incorporação de alterações com teste falhando.


* **RNF19** A interface deve atender a requisitos básicos de acessibilidade, com contraste adequado, rótulos para leitores de tela e suporte ao aumento do tamanho de fonte.


* **RNF20** Os dados brutos de telemetria devem ser retidos por noventa dias e os dados agregados por cinco anos.

## Regras de Negócio

* **RN01** Nenhum dado de telemetria é coletado antes do aceite do termo de consentimento pelo visitante.


* **RN02** O identificador de sessão é gerado localmente, de forma aleatória, e é descartado quando o visitante solicita a exclusão dos dados.


* **RN03** O registro de presença é válido apenas dentro da janela de horário definida para o evento.


* **RN04** O registro de presença por geolocalização exige que o dispositivo esteja a até cento e cinquenta metros do local do evento.


* **RN05** Cada sessão registra no máximo uma presença por evento.


* **RN06** O resultado do questionário de afinidade é orientativo e não produz qualquer efeito sobre processo seletivo.


* **RN07** A publicação de conteúdo no aplicativo depende de aprovação prévia da coordenação do curso.


* **RN08** Os dados abertos são divulgados somente em nível agregado, com no mínimo dez registros por grupo apresentado.