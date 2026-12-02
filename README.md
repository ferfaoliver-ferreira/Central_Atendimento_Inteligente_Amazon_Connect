# Atendimento de saúde com Amazon Connect

Documentação ilustrada de um protótipo de atendimento telefônico para ajudar clientes a localizar médicos de uma rede fictícia por região e especialidade no estado de São Paulo.

> **Status do projeto:** em andamento. O projeto ainda não foi finalizado. A consulta ao diretório por Lambda, as regras da fila preferencial, a análise de sentimentos e os testes ponta a ponta ainda precisam ser concluídos e validados.

> **Aviso:** a base de conhecimento armazenada no S3 foi criada com dados fictícios para demonstração: nomes, endereços, CEPs e telefones não representam profissionais ou uma rede credenciada real. Não use esses dados para atendimento ou contato.

## Demonstração do frontend

O projeto também conta com uma interface web demonstrativa para apresentar a experiência de atendimento e a busca na rede fictícia:

- [Abrir o frontend do projeto](https://projeto-amcon-plan.vercel.app/)

A interface é um protótipo visual. A disponibilidade do site não comprova, por si só, integração em tempo real com Amazon Connect, Lex, Lambda ou dados de produção.

## Como funciona a experiência

1. O cliente inicia uma chamada no Amazon Connect.
2. O fluxo recebe a solicitação e conversa com o bot Lex.
3. O bot identifica a região de São Paulo e a especialidade desejadas.
4. A consulta ao diretório retorna opções de médicos daquela combinação.
5. O fluxo pode informar os dados ou encaminhar o cliente para uma fila de atendimento humano.

As capturas registram telas de configuração do bot, do fluxo do Connect, de filas e do S3. Identificadores de conta, nomes de recursos e dados de usuário foram ocultados nas imagens destinadas a este repositório. As capturas documentam etapas de configuração; valide a integração em execução na sua conta AWS.
## IA com foco em um atendimento mais humanizado

O objetivo do projeto é usar IA para tornar o atendimento mais simples e acolhedor, sem deixar de oferecer acesso a uma pessoa quando a situação pedir conversa ou apoio humano.

### Conversa por voz, sem depender de digitação

Com um bot Amazon Lex ligado ao fluxo de voz do Amazon Connect, o cliente pode dizer naturalmente o que precisa — por exemplo, “quero encontrar um cardiologista na zona sul” — em vez de navegar por menus numéricos ou digitar em uma central tradicional. O bot pode confirmar o que entendeu, perguntar a informação que estiver faltando e encaminhar a solicitação ao fluxo. O Connect também permite configurar a voz e os prompts usados na conversa. [Integração de um bot Lex ao Connect](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-lex.html) · [Bloco de entrada do cliente](https://docs.aws.amazon.com/connect/latest/adminguide/get-customer-input.html)

### Intenções com palavras do dia a dia

As intenções foram pensadas a partir de frases que clientes podem usar na rotina, como “quero um médico do coração”, “cardio” ou “preciso de um pediatra”. Enunciados variados, exemplos incompletos, aliases e valores de slots ajudam o Lex a relacionar essas formas de falar à mesma intenção e a coletar região e especialidade. Isso melhora a cobertura, mas não garante reconhecimento perfeito: por isso, o bot deve pedir esclarecimento quando houver dúvida, oferecer uma nova tentativa e manter um caminho de fallback ou atendimento humano. [Boas práticas para enunciados de exemplo do Lex](https://docs.aws.amazon.com/lexv2/latest/dg/sample-utterances.html)

### Atendimento preferencial e encaminhamento humano

A fila **Preferencial** é uma decisão de desenho voltada a oferecer atenção diferenciada a clientes que atendam aos critérios definidos pelo serviço. A prioridade e as regras de encaminhamento precisam ser configuradas de forma explícita e testadas no fluxo. Pedidos complexos ou que demandem acolhimento podem seguir para um atendente humano, enquanto a automação ajuda a resolver buscas simples pela rede. [Prioridade e roteamento de filas no Connect](https://docs.aws.amazon.com/connect/latest/adminguide/concepts-routing-profiles-priority.html)

### Sentimentos e melhoria contínua da equipe

O Amazon Connect oferece análise conversacional que pode transcrever interações e analisar sentimento e temas da conversa. Os resultados podem ajudar a equipe a observar sinais de experiência positiva ou negativa, localizar contatos que merecem revisão e identificar oportunidades de treinamento ou ajustes no fluxo. Sentimento negativo pode indicar frustração; a classificação é um sinal para análise, não uma leitura infalível das emoções da pessoa. Relatórios e tendências também podem orientar melhorias de métricas e de operação.

Para habilitar isso, configure a análise conversacional no recurso de gravação e análise do fluxo e verifique os idiomas e recursos disponíveis para a instância. Essa parte ainda está no planejamento deste projeto. A análise pode apoiar a revisão de contenção no autoatendimento, transferências, tempo de espera e satisfação; não garante, sozinha, redução de carga ou melhora de métricas. [Análise conversacional do Connect](https://docs.aws.amazon.com/connect/latest/adminguide/contact-lens.html) · [Configurar análise e sentimento no fluxo](https://docs.aws.amazon.com/connect/latest/adminguide/set-recording-behavior.html)

## Outros diferenciais do Amazon Connect

Além dos recursos de IA descritos acima, o Amazon Connect oferece capacidades que podem ampliar o atendimento conforme a operação precisar. Elas dependem de configuração e integração; nem todas fazem parte da implementação atual deste protótipo.

- **Atendimento por vários canais:** voz, chat, e-mail e tarefas podem compartilhar recursos de filas, roteamento e gerenciamento. Quando o atendimento muda de canal ou de agente, o histórico pode ajudar a evitar que o cliente precise repetir tudo. [Recursos omnichannel](https://aws.amazon.com/products/connect/customer/features/)
- **Roteamento por fila, horário e habilidade:** perfis de roteamento podem direcionar cada contato a filas e agentes adequados, considerando regras do fluxo, disponibilidade e habilidades configuradas. Isso permite combinar autoatendimento, fila preferencial e atendimento humano. [Como funciona o roteamento](https://docs.aws.amazon.com/connect/latest/adminguide/about-routing.html)
- **Integração com dados e sistemas:** blocos de fluxo podem chamar AWS Lambda e outros recursos para consultar diretórios ou conectar etapas de atendimento a sistemas da organização. Neste projeto, a proposta é consultar o arquivo JSON fictício no S3 por região e especialidade.
- **Tarefas e acompanhamentos:** contatos que precisam de retorno podem ser registrados, atribuídos, priorizados e acompanhados como tarefas, ajudando a equipe a não perder ações pendentes. [Tarefas no Amazon Connect](https://docs.aws.amazon.com/connect/latest/adminguide/tasks.html)
- **Painéis e gestão da operação:** métricas em tempo real e históricas ajudam a acompanhar filas, volume de contatos, tempo de espera, desempenho e tendências. Esses dados podem orientar ajustes no fluxo, no treinamento e no planejamento da equipe. [Analytics e otimização](https://aws.amazon.com/products/connect/customer/analytics/)

Para este fluxo, os ganhos mais relevantes são combinar a busca por voz com uma consulta ao diretório, encaminhar cada caso à fila adequada e usar os dados das conversas para orientar melhorias. São capacidades da plataforma; o resultado depende da implementação, dos testes e do acompanhamento contínuo.

## Passo a passo

### 1. Preparar a base de conhecimento

**A base de conhecimento do S3 foi criada com dados fictícios.** O diretório tem 20 especialidades, seis regiões e cinco médicos fictícios por combinação, totalizando 600 registros. O JSON contém os catálogos de regiões e especialidades, aliases para reconhecimento e a lista de médicos. O CSV oferece a mesma lista em formato tabular.

- [JSON estruturado](data/base_conhecimento_medicos_sp.json)
- [CSV de médicos](data/medicos_rede_ficticia_sp.csv)

### 2. Configurar o bot no Amazon Lex

Crie ou abra o bot e configure as intenções necessárias para identificar a região, a especialidade, a busca na rede e a solicitação de atendimento humano. Adicione enunciados de exemplo com nomes completos, abreviações e variações que clientes possam usar. Configure slots/valores para normalizar as respostas antes de consultar o diretório.

![Configuração geral do bot Lex.](docs/images/01-lex-configuracao-geral.jpg)

*Figura 1 — Visão de configuração do bot Lex e recursos associados ao projeto.*

![Lista de intenções do bot.](docs/images/02-lex-intencoes-do-bot.jpg)

*Figura 2 — Intenções configuradas para organizar os tipos de solicitação reconhecidos pelo bot.*

![Detalhes de configuração de uma intenção.](docs/images/03-lex-configuracao-de-intencao.jpg)

*Figura 3 — Edição de uma intenção e seus enunciados de exemplo.*

![Aliases do bot conversacional.](docs/images/04-lex-aliases-de-valores.jpg)

*Figura 4 — Aliases e versões do bot; nomes próprios foram ocultados.*

### 3. Cadastrar regiões e especialidades

Use os mesmos identificadores normalizados no Lex, na Lambda e no JSON. As regiões presentes na base são `centro`, `oeste`, `sul`, `norte`, `leste` e `abc_grande_sp`. “Nutrição esportiva” aparece como frase de exemplo e está associada à especialidade Nutrição.

![Enunciados de busca por região.](docs/images/05-lex-regioes-sao-paulo.png)

*Figura 5 — Exemplos de fala para localizar as regiões de São Paulo.*

![Especialidades médicas, primeira parte.](docs/images/06-lex-especialidades-parte-1.png)

*Figura 6 — Primeira parte da lista de especialidades configuradas na intenção de busca.*

![Especialidades médicas, segunda parte.](docs/images/07-lex-especialidades-parte-2.png)

*Figura 7 — Continuação da lista de especialidades disponíveis para reconhecimento.*

![Especialidades médicas, terceira parte.](docs/images/08-lex-especialidades-parte-3.png)

*Figura 8 — Mais exemplos de especialidades e termos equivalentes usados na intenção.*

![Especialidades médicas, quarta parte.](docs/images/09-lex-especialidades-parte-4.png)

*Figura 9 — Parte final da relação de especialidades e seus enunciados.*

![Intenções e enunciados no Lex.](docs/images/10-lex-intencoes-e-enunciados.jpg)

*Figura 10 — Visão das intenções e exemplos de enunciados cadastrados.*

![Criação de uma intenção no Lex.](docs/images/11-lex-criacao-de-intencao.jpg)

*Figura 11 — Formulário para adicionar uma intenção ao bot.*

![Configuração de slots da intenção.](docs/images/12-lex-configuracao-de-slots.jpg)

*Figura 12 — Campos de configuração usados para coletar e validar informações da conversa.*

![Visão geral do bot Lex.](docs/images/13-lex-visao-geral-do-bot.jpg)

*Figura 13 — Visão geral do bot e de seus recursos configurados.*

### 4. Montar o fluxo de contato no Amazon Connect

No designer de fluxos, conecte a entrada da chamada à saudação, à coleta das informações e às decisões para busca ou atendimento humano. Trate caminhos de sucesso e erro, configure mensagens de retorno e encaminhe a chamada para a fila apropriada quando necessário.

<img width="1901" height="918" alt="Captura de tela 2026-11-01 211323" src="https://github.com/user-attachments/assets/fec355eb-2bd3-487c-8a5c-3efdc3f6dc57" />



*Figura 14 — Visão do fluxo de entrada, com blocos de voz, coleta de informações, consulta e transferência.*

### 5. Configurar horários e filas de atendimento

Configure o horário de funcionamento e as filas de atendimento. Associe as filas às opções de roteamento e revise o destino de transferência e o tratamento para fila sem agentes disponíveis. A fila **Preferencial** faz parte da proposta humanizada; defina os critérios de elegibilidade e a prioridade operacional antes de ativá-la. Os nomes e as descrições específicos das filas foram ocultados nas imagens.

![Horário de funcionamento do Connect.](docs/images/15-connect-configuracao-de-fila.jpg)

*Figura 15 — Horário de funcionamento e agenda da operação; o ARN foi ocultado.*

![Fila básica no Connect.](docs/images/16-connect-fila-basica.jpg)

*Figura 16 — Lista de filas do Connect, com o nome e a descrição da fila ocultados.*

![Filas configuradas no Connect.](docs/images/17-connect-lista-de-filas.jpg)

*Figura 17 — Visão das filas de atendimento; nomes e descrições específicos foram ocultados.*

![Filas de atendimento no Connect.](docs/images/18-connect-filas-preferenciais.jpg)

*Figura 18 — Filas básica e preferencial; dados de usuário foram ocultados.*

### 6. Criar o bucket e enviar a base fictícia ao Amazon S3

Crie um bucket privado na região AWS escolhida para o ambiente. A base de conhecimento usada neste exemplo é fictícia; envie o JSON e, se necessário, o CSV. Restrinja a leitura à função de integração que consulta os objetos.

![Configuração inicial do bucket S3.](docs/images/21-s3-criacao-de-bucket.png)

*Figura 19 — Criação de bucket S3; o nome específico foi substituído por um exemplo.*

![Bloqueio de acesso público do bucket.](docs/images/22-s3-bloqueio-acesso-publico.png)

*Figura 20 — Configurações de bloqueio de acesso público para manter o bucket privado.*

![Versionamento e tags do bucket.](docs/images/23-s3-versionamento-e-tags.png)

*Figura 21 — Opções de versionamento e tags durante a criação do bucket.*

![Criptografia e Object Lock.](docs/images/24-s3-criptografia-object-lock.png)

*Figura 22 — Opções de criptografia e bloqueio de objetos do S3.*

![Conteúdo do bucket S3.](docs/images/25-s3-conteudo-do-bucket.png)

*Figura 23 — Visualização do bucket demonstrativo; o nome foi ocultado. A captura foi feita antes do envio do arquivo.*

![Upload da base fictícia ao S3.](docs/images/19-s3-upload-da-base.png)

*Figura 24 — Upload bem-sucedido do JSON fictício. O nome do bucket foi substituído por um exemplo.*

### 7. Associar o bot ao Connect e integrar a consulta

Associe o bot publicado ao fluxo e confira se os IDs de região e especialidade correspondem aos do JSON. Para buscar os registros de forma determinística, implemente uma função AWS Lambda que receba esses IDs, leia o objeto JSON no S3, filtre os médicos pela combinação e devolva os campos necessários ao Connect. Conceda `s3:GetObject` somente ao objeto usado.

O fluxo mostrado inclui um bloco de função AWS Lambda, mas a captura indica que a função ainda não estava selecionada no bloco. A integração descrita aqui é o próximo passo de implementação, não uma afirmação de que a consulta já esteja operacional.

### 8. Validar o atendimento

Percorra cada ramo do fluxo: busca por região e especialidade, ausência de resultados, erro, fallback e transferência para atendimento humano. Teste as seis regiões, especialidades, diferentes maneiras cotidianas de pedir ajuda e as regras da fila Preferencial. Como próximo passo, configure e valide a análise conversacional/sentimento e acompanhe indicadores como resolução no autoatendimento, transferências, tempo de espera e satisfação.

![Intenção de atendimento humano.](docs/images/20-lex-intencao-de-atendimento.png)

*Figura 25 — Intenção de atendimento humano e exemplos de enunciados.*

### 9. Refinar a conversa e testar as intenções no Lex

As capturas seguintes mostram a edição de prompts, mensagens e etapas da conversa. Revise a ordem das perguntas, a confirmação dos dados reconhecidos e as respostas para sucesso, ausência de resultados e erro. Use o simulador para repetir frases em linguagem natural; os testes ilustram o comportamento no console e não substituem testes de ponta a ponta com uma chamada real.

![Configuração da intenção de busca no Lex.](docs/images/27-lex-configuracao-intencao.png)

*Figura 26 — Campos da intenção de busca, com slots e respostas associados.*

![Fluxo da conversa no Lex.](docs/images/28-lex-fluxo-conversa.png)

*Figura 27 — Etapas da conversa e condições configuradas para a intenção.*

![Prompts e respostas do bot.](docs/images/29-lex-prompts-e-respostas.png)

*Figura 28 — Mensagens usadas para coletar e confirmar informações durante a interação.*

![Editor da intenção no Lex.](docs/images/30-lex-editor-intencao.png)

*Figura 29 — Edição visual da intenção e seus parâmetros.*

![Teste de busca de médicos no Lex.](docs/images/31-lex-teste-busca-medicos.png)

*Figura 30 — Simulação de uma solicitação de busca no painel de teste.*

![Teste da intenção de busca de médicos.](docs/images/32-lex-teste-intencao-medicos.png)

*Figura 31 — Resultado de uma execução de teste da intenção.*

![Configuração complementar da intenção no Lex.](docs/images/33-lex-configuracao-intencao.png)

*Figura 32 — Parâmetros e respostas complementares da intenção.*

![Resultado de teste do bot.](docs/images/34-lex-resultado-teste.png)

*Figura 33 — Retorno apresentado pelo simulador após uma frase de teste.*

![Conversa de teste no Lex.](docs/images/35-lex-teste-conversa.png)

*Figura 34 — Histórico da conversa simulada e validação dos dados coletados.*

### 10. Revisar a base JSON e o objeto no S3

As telas abaixo registram uma inspeção do arquivo JSON e do objeto armazenado no S3. Mantenha os identificadores de região e especialidade consistentes entre base e bot. O conteúdo mostrado é demonstrativo e fictício.

![Estrutura da base JSON de médicos.](docs/images/36-json-base-medicos.png)

*Figura 35 — Estrutura do arquivo JSON usada como diretório de demonstração.*

![Registros de médicos no arquivo JSON.](docs/images/37-json-registros-medicos.png)

*Figura 36 — Trecho dos registros fictícios e seus campos.*

![Upload do JSON para o S3.](docs/images/38-json-upload-s3.png)

*Figura 37 — Envio do arquivo de base ao armazenamento S3.*

![Objeto da base no S3.](docs/images/39-s3-objeto-base.png)

*Figura 38 — Objeto JSON visível no bucket de demonstração.*

### 11. Atualizar o fluxo e conferir as configurações do Connect

As capturas registram versões do fluxo de atendimento, configurações de contato e roteamento, filas, horários e perfil de agente. Use-as como referência visual; nomes e detalhes podem variar por conta e região. A presença de configurações no console não comprova, isoladamente, que o fluxo foi publicado ou testado com sucesso.

![Fluxo atualizado do Connect.](docs/images/40-connect-fluxo-atendimento-atualizado.png)

*Figura 39 — Fluxo atualizado com blocos de atendimento e ramificações.*

![Visão geral do fluxo no Connect.](docs/images/41-connect-fluxo-atendimento-visao-geral.png)

*Figura 40 — Visão ampliada do desenho do fluxo.*

![Métricas de contatos no Connect.](docs/images/42-connect-metricas-contatos.png)

*Figura 41 — Painel de métricas de contatos disponível no console.*

![Configuração de contato no Connect.](docs/images/43-connect-configuracao-contato.png)

*Figura 42 — Parâmetros de configuração de contato e experiência do cliente.*

![Regras de roteamento no Connect.](docs/images/44-connect-regras-roteamento.png)

*Figura 43 — Regras de roteamento consultadas para direcionar contatos.*

![Configuração de fila no Connect.](docs/images/45-connect-configuracao-fila.png)

*Figura 44 — Opções de fila e tratamento de contatos.*

![Configurações complementares de contato.](docs/images/46-connect-configuracao-contato.png)

*Figura 45 — Parâmetros adicionais da experiência de contato.*

![Análise de contatos no Connect.](docs/images/47-connect-analise-contatos.png)

*Figura 46 — Área de análise e acompanhamento dos contatos.*

![Lista de contatos no Connect.](docs/images/48-connect-contatos.png)

*Figura 47 — Lista de contatos registrada no ambiente demonstrativo.*

![Histórico de contatos.](docs/images/49-connect-historico-contatos.png)

*Figura 48 — Histórico consultável de contatos.*

![Configuração do fluxo de voz.](docs/images/50-connect-fluxo-voz-config.png)

*Figura 49 — Configurações do fluxo de voz e seus blocos.*

![Associação do Lex ao fluxo de voz.](docs/images/51-connect-fluxo-voz-lex.png)

*Figura 50 — Etapa de integração do bot Lex ao fluxo.*

![Configuração de voz no Connect.](docs/images/52-connect-config-voz.png)

*Figura 51 — Opções de voz e prompts da experiência telefônica.*

![Configuração de fila para transferência.](docs/images/53-connect-config-fila-transferencia.png)

*Figura 52 — Destino de fila configurado para encaminhamento.*

![Filas configuradas no Connect.](docs/images/54-connect-filas-configuradas.png)

*Figura 53 — Visão das filas criadas no ambiente.*

![Perfil de roteamento.](docs/images/55-connect-perfil-roteamento.png)

*Figura 54 — Perfil de roteamento e associação com filas.*

![Regras do perfil de roteamento.](docs/images/56-connect-perfil-roteamento-regras.png)

*Figura 55 — Regras e prioridades aplicadas ao perfil.*

![Filas vinculadas ao perfil de roteamento.](docs/images/57-connect-perfil-roteamento-filas.png)

*Figura 56 — Filas vinculadas ao perfil de roteamento.*

![Horário de operação no Connect.](docs/images/58-connect-horario-operacao.png)

*Figura 57 — Horário de funcionamento configurado para a operação.*

![Configurações de roteamento.](docs/images/59-connect-configuracoes-roteamento.png)

*Figura 58 — Opções gerais usadas no roteamento de contatos.*

![Horário associado ao roteamento.](docs/images/60-connect-horario-roteamento.png)

*Figura 59 — Associação de horário e regras de roteamento.*

![Perfil de agente no Connect.](docs/images/61-connect-perfil-agente.png)

*Figura 60 — Perfil de agente e parâmetros associados.*

![Histórico adicional de contatos.](docs/images/62-connect-historico-contatos.png)

*Figura 61 — Consulta de histórico no console do Connect.*

![Agentes e equipes.](docs/images/63-connect-agentes-equipes.png)

*Figura 62 — Visão de agentes e equipes no ambiente.*

![Gerenciamento de agentes.](docs/images/64-connect-agentes-gerenciamento.png)

*Figura 63 — Área de gerenciamento dos agentes.*

![Detalhes do perfil do agente.](docs/images/65-connect-perfil-agente-detalhes.png)

*Figura 64 — Detalhes do perfil e das permissões do agente.*

![Métricas de desempenho no Connect.](docs/images/66-connect-metricas-desempenho.png)

*Figura 65 — Painel de desempenho operacional.*

![Desempenho da equipe.](docs/images/67-connect-metricas-desempenho-equipe.png)

*Figura 66 — Indicadores de desempenho apresentados por equipe.*

![Desempenho do agente.](docs/images/68-connect-metricas-desempenho-agente.png)

*Figura 67 — Indicadores de desempenho apresentados por agente.*

![Lista de filas de atendimento.](docs/images/69-connect-lista-filas.png)

*Figura 68 — Lista de filas disponíveis no Connect.*

### 12. Tratar fallback e apresentar o frontend

Teste entradas que não correspondem a uma intenção, valores inválidos e solicitações que precisem de apoio humano. A tela abaixo mostra uma validação de fallback no Lex. As últimas capturas apresentam os arquivos do protótipo web e sua página inicial; a versão publicada está disponível no link de demonstração no início deste README.

![Teste de fallback e erros no Lex.](docs/images/70-lex-teste-fallback-e-erros.png)

*Figura 69 — Simulação de entradas não reconhecidas e retorno de fallback.*

![Arquivos do protótipo frontend.](docs/images/71-prototipo-frontend-arquivos.png)

*Figura 70 — Arquivos da aplicação web demonstrativa.*

![Página inicial do frontend.](docs/images/72-prototipo-frontend-home.png)

*Figura 71 — Tela inicial da interface web de atendimento.*

### 13. Exemplo de registro de atendimento

A imagem final é um exemplo de relatório ou registro de atendimento. Use dados fictícios e remova informações pessoais antes de compartilhar capturas. O documento ilustrado não comprova integração automática nem deve ser preenchido com dados reais de pacientes neste repositório.

![Exemplo de relatório de atendimento.](docs/images/73-exemplo-relatorio-atendimento.png)

*Figura 72 — Exemplo de formulário/registro de atendimento para demonstração, com dados fictícios.*
## Estrutura do repositório

```text
.
├── README.md
├── data/
│   ├── base_conhecimento_medicos_sp.json
│   └── medicos_rede_ficticia_sp.csv
└── docs/
    └── images/
        ├── 01-...jpg
        └── ...
```

## Observações

- O Amazon S3 armazena os arquivos; a lógica de filtragem precisa ser feita por uma integração, por exemplo uma função Lambda.
- A Knowledge Base do Amazon Connect/Bedrock é voltada à recuperação de conteúdo e respostas generativas. Para localizar registros estruturados de forma determinística, use uma consulta apropriada aos campos normalizados.
- As telas podem variar conforme a versão do console AWS e a região da conta.
- Antes de qualquer uso real, substitua os dados fictícios por informações autorizadas e confirme credenciamento, contatos e endereços com a fonte oficial.





