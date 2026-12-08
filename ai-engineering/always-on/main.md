## O que é é Always-on?

Para compreendermos o funcionamento dos agentes Always-on, é importante entender como evoluíram os modelos de interação entre humanos e sistemas de inteligência artificial generativa.

Essa evolução pode ser representada por três estágios: Chatbots, Coding Agents e Always-on Agents. Cada estágio introduz novas capacidades e modifica a relação entre o usuário e a inteligência artificial.

### 1. Chatbot

Inicialmente o primeiro modelo de interação apresentado foi o `Chatbot`

![chatbot-img.png](chatbot-img.png)

Em sua forma mais básica, esse modelo consiste em uma interface de perguntas e respostas, na qual o usuário fornece uma entrada (prompt) e o modelo de linguagem (LLM) gera uma resposta.

Trata-se de um modelo essencialmente reativo, baseado no paradigma de request-response. A iniciativa parte sempre do usuário, e o sistema permanece inativo enquanto não recebe uma nova solicitação.

Ao encerrar a interação, o sistema deixa de executar atividades relacionadas àquela solicitação, mesmo que o histórico da conversa permaneça armazenado.

Nesse estágio, a inteligência artificial possui capacidade de responder, mas não necessariamente de agir de forma independente.

### Coding Agent

Com a evolução dos modelos de linguagem e sua integração com ferramentas externas, surgiram os agentes de IA especializados em desenvolvimento de software, conhecidos como Coding Agents.

![coding-agent.png](coding-agent.png)

Nesse estágio, somos apresentados ao conceito de Agentic Loop, um ciclo iterativo no qual o agente é capaz de interpretar objetivos, planejar ações, utilizar ferramentas, observar os resultados e ajustar sua estratégia até alcançar o resultado esperado.

A arquitetura passa a incorporar elementos como gerenciamento de contexto, memória, tools, skills, MCPs e mecanismos de execução e validação.

Diferentemente de um chatbot convencional, um Coding Agent não se limita a gerar uma resposta. Ele pode explorar um repositório, modificar arquivos, executar comandos, realizar testes e corrigir problemas de maneira iterativa.

Entretanto, apesar do aumento significativo da autonomia durante a execução, nesse modelo de interação ainda é o usuário quem normalmente dispara o evento responsável por iniciar o ciclo agêntico.

Ou seja, o agente possui autonomia para executar uma tarefa, mas ainda depende de um estímulo externo para iniciá-la.

### Always-on Agent

Por fim o always-on agent
![always-on-img.png](always-on-img.png)

> *<mark>"Um agente de IA que roda em background, mantendo sempre a mesma conversa e a mesma memória, inicia de forma automática seja por um evento, mudança ou horário programado, você fecha a ferramenta e ela continua"</mark>*

Aqui a cadeia de iteração é invertida, não e necessário mais que o usuário envie o comando para o agente agora a execução e disparada por um horário programado, evento ou alguma mudança. Aqui o próprio agente, sugere mudanças, propõem soluções ou executa a alteração sem a necessidade da interação como é o caso do [Coding Agent](#coding-agent). 

Os pre-requisito para que isso funcione o primeiro é o trigger, ou seja um evento para iniciar o agente sem que o usuário interaja. o segundo é o Daemon, que é o programa que executa em segundo plano, ouvindo o evento. Sem Daemon, o trigger dispara e nada executa.

![no-daemon-img.png](no-daemon-img.png)

Com Daemon

![trigger-daemon-img.png](trigger-daemon-img.png)

> Trigger pode ser um: evento, script, cronjob, Heartbeat, etc...
## Principais ferramentas

O ecossistema atual de ferramentas já contempla soluções que incorporam o paradigma _always-on_, permitindo a execução contínua e autônoma de tarefas. Essas soluções abrangem tanto ferramentas de código aberto quanto plataformas comerciais, dentre as quais se destacam:


### Open Source

- **OpenClaw**: assistente de IA autônomo que pode ser executado em infraestrutura própria, permitindo automatizar tarefas, monitorar eventos, executar comandos e interagir com serviços externos. Possui suporte a tarefas agendadas e integração com plataformas como WhatsApp, Telegram, Discord e Slack.
- **Hermes Agent**: agente de IA desenvolvido pela Nous Research, com foco em autonomia, memória persistente e aprendizado contínuo. Seu diferencial está na capacidade de adquirir, aprimorar e reutilizar habilidades a partir de experiências anteriores, além de executar tarefas recorrentes.
- **OpenBot**: plataforma modular desenvolvida pela CopilotKit, voltada à criação e integração de agentes de IA que atuam como colaboradores digitais. Permite integrar diferentes modelos, ferramentas e agentes em um ambiente compartilhado, com suporte a infraestrutura própria, governança, permissões e auditoria. Seu código-base é aberto, embora alguns componentes possuam licenciamento separado

### Hosted (Plataformas comerciais)

- Grok Bot (xAI): plataforma que permite criar múltiplos agentes de IA para atuar como colaboradores digitais. Os agentes podem executar projetos, automatizar fluxos de trabalho, manter contexto, realizar tarefas agendadas e reagir a eventos externos. Possuem infraestrutura computacional persistente na nuvem e integração com ferramentas como Slack, Notion e Google Drive.

- Muse (Meta): agente pessoal de IA que acompanha objetivos, elabora planos de ação, monitora o progresso e executa tarefas de forma proativa. Possui ambiente computacional próprio, memória persistente e integração com serviços externos, incluindo o WhatsApp.

- Dots (OpenAI): agentes pessoais integrados ao ecossistema do ChatGPT, capazes de trabalhar continuamente, realizar pesquisas, acompanhar projetos, executar tarefas e interagir com aplicações conectadas, como Slack e Microsoft Teams. Possuem infraestrutura computacional própria e preservam o contexto entre interações.

- Claude Duet (Anthropic): agente proativo voltado à produtividade pessoal e profissional, capaz de acompanhar compromissos, identificar prioridades, monitorar aplicações conectadas e antecipar necessidades do usuário. Atualmente, encontra-se em fase de _research preview_, com acesso restrito aos Estados Unidos, mediante lista de espera para assinantes elegíveis.

## Anatomia

Uma vez compreendido o conceito de _Always-on_, torna-se necessário entender a arquitetura que sustenta esse modelo de agente. Apesar das diferenças de implementação entre as ferramentas apresentadas anteriormente, é possível identificar componentes fundamentais que permitem sua atuação contínua, autônoma, contextualizada e proativa.

Diferentemente de um chatbot convencional, um agente _always-on_ não se limita ao modelo de linguagem (LLM). Ele é composto por uma estrutura que define sua identidade, preserva sua memória, disponibiliza ferramentas, gerencia sua execução e estabelece mecanismos para interagir continuamente com o ambiente.

Podemos organizar essa anatomia em seis componentes principais:

### **1. Identidade (Identity)**

A identidade é responsável por definir quem é o agente, qual é seu papel, quais são suas responsabilidades e como ele deve se comportar. Funciona como uma definição persistente de sua persona, estabelecendo aspectos como nome, cargo, personalidade, tom de comunicação, objetivos, princípios e regras de atuação.

Em ferramentas como OpenClaw e Hermes Agent, essas informações podem ser armazenadas em arquivos Markdown, como `SOUL.md` e `IDENTITY.md`, utilizados na composição do contexto do modelo de linguagem.

Essa estrutura permite que o agente mantenha uma identidade consistente ao longo do tempo, independentemente das tarefas executadas ou das interações realizadas.

### **2. Conversa Principal (Main Session)**

Diferentemente dos agentes convencionais, que geralmente operam em sessões independentes e com objetivos pontuais, os agentes _always-on_ são projetados para manter uma interação contínua com o usuário, frequentemente centralizada em uma conversa principal.

Essa abordagem estabelece uma relação de continuidade, na qual o agente acompanha decisões, atividades, objetivos e mudanças ao longo do tempo, sem que o usuário precise reconstruir todo o contexto a cada nova interação.

Durante muito tempo, esse modelo apresentou desafios técnicos relacionados aos limites da janela de contexto, ao crescimento do histórico de conversas, à perda de informações durante a compactação e ao custo computacional.

Entretanto, a evolução de técnicas como _context compaction_, _prompt caching_, recuperação seletiva de informações e o desenvolvimento de _agent harnesses_ mais sofisticados tornou essa abordagem mais viável, permitindo a manutenção de sessões persistentes sem necessariamente carregar todo o histórico a cada inferência.

### **3. Memória (Memory)**

A memória é um dos componentes mais importantes de um agente _always-on_. Diferentemente do histórico da conversa, ela representa uma camada de conhecimento persistente, armazenada e gerenciada de maneira independente da janela de contexto do modelo.

Esses sistemas possuem mecanismos de armazenamento, recuperação, atualização e consolidação de informações relevantes sobre o usuário, seus projetos, preferências, rotinas, decisões e experiências anteriores.

Dessa forma, mesmo quando uma conversa é compactada ou uma nova sessão de execução é iniciada, o agente consegue recuperar informações relevantes para a atividade que está desempenhando.

A memória permite que o agente construa progressivamente conhecimento sobre seu ambiente de atuação, tornando suas interações cada vez mais contextualizadas e personalizadas, sem depender exclusivamente da capacidade da janela de contexto do LLM.

### **4. Heartbeat**

O _Heartbeat_ é um mecanismo de ativação periódica que permite ao agente verificar, em intervalos predefinidos, se existe alguma atividade que exige sua atenção.

Durante essas verificações, o agente pode consultar tarefas pendentes, acompanhar projetos, verificar notificações, identificar mudanças no ambiente, monitorar serviços externos e determinar se alguma ação precisa ser executada.

Diferentemente de um agendamento tradicional, no qual uma ação específica é previamente definida, o _Heartbeat_ pode permitir que o próprio agente interprete o contexto e decida se existe uma necessidade de atuação.

Esse mecanismo é um dos principais responsáveis pela característica proativa dos agentes _always-on_, permitindo que eles iniciem atividades sem depender de uma solicitação explícita do usuário.

Isso não significa que o modelo de linguagem esteja em execução ininterruptamente, mas que existe uma infraestrutura continuamente disponível para ativá-lo quando necessário.

### **5. Subagentes (Subagents)**

Os _subagents_ são agentes auxiliares utilizados para delegar, distribuir e paralelizar atividades, permitindo que o agente principal desempenhe tarefas mais complexas sem comprometer sua capacidade de interação com o usuário.

Cada subagente pode operar em uma sessão independente, com sua própria janela de contexto, ferramentas, instruções e responsabilidades específicas. Ao concluir sua atividade, os resultados são retornados ao agente principal, que fica responsável por consolidar as informações e dar continuidade ao fluxo de trabalho.

Essa abordagem permite, por exemplo, que um agente principal delegue simultaneamente atividades de pesquisa, análise de código, investigação de problemas e elaboração de documentação.

Além de favorecer o paralelismo, a utilização de subagentes contribui para a otimização do contexto, evitando que informações intermediárias e detalhes operacionais sobrecarreguem a conversa principal.

Nesse modelo, o agente principal assume também o papel de orquestrador, coordenando atividades, distribuindo responsabilidades e acompanhando os resultados das execuções.

### **6. Aprovação e Autonomia (Approval & Autonomy)**

Diferentemente das sessões convencionais de agentes, nas quais o usuário geralmente acompanha a execução das atividades e pode aprovar individualmente cada ação ou habilitar mecanismos de _bypass_ de permissões, os agentes _always-on_ precisam operar com um nível maior de autonomia.

Como esses agentes podem executar atividades mesmo na ausência do usuário, torna-se inviável depender de aprovações manuais para todas as operações realizadas.

Para viabilizar esse modelo, são estabelecidos mecanismos de autorização persistente, permissões granulares e políticas que determinam quais ações podem ser executadas autonomamente e quais exigem intervenção humana.

Por exemplo, um agente pode possuir autonomia para consultar informações, realizar pesquisas, monitorar sistemas e elaborar documentos, enquanto ações mais sensíveis, como enviar mensagens, realizar transações financeiras, excluir informações ou modificar ambientes de produção, podem exigir aprovação explícita.

O desafio, portanto, está em estabelecer um equilíbrio entre autonomia e governança. O objetivo não é eliminar a necessidade de aprovação humana, mas substituir a supervisão constante por um modelo de **autonomia delegada**, no qual o agente conhece os limites de sua atuação e identifica quando deve solicitar autorização.

Essa característica é fundamental para que agentes _always-on_ possam atuar como colaboradores digitais persistentes, e não apenas como ferramentas executadas sob supervisão direta.


## Exemplos de uso

### Automação do ciclo de desenvolvimento

![exemplo-01-img.png](exemplo-01-img.png)

A cada cinco horas, uma automação consulta as issues do repositório e aciona um agente especializado em triagem (_Issue Triage_), responsável por analisar, classificar e identificar demandas elegíveis para implementação.

Após a aprovação, a demanda é encaminhada ao _Maestro_, que delega sua implementação ao _Code Implementer_. Esse agente realiza as alterações necessárias, executa os testes e cria um Pull Request.

Paralelamente, o _PR Watcher_ monitora o Pull Request, acompanhando revisões, resultados de CI/CD e solicitações de alteração. Caso sejam identificadas pendências, o _Code Implementer_ pode ser acionado novamente. Quando todos os critérios de qualidade e aprovação forem atendidos, o código torna-se elegível para integração.

### Monitoramento continuo e resolução de incidentes (SRE)

![exemplo-02-img.png](exemplo-02-img.png)

Ao receber um alerta de uma ferramenta de observabilidade, o _SRE Maestro_ aciona um agente especializado em investigação de incidentes (_Incident Investigator_), responsável por analisar logs, métricas, traces e alterações recentes no ambiente.

O resultado da investigação é encaminhado ao _Remediation Planner_, que elabora um plano de resolução considerando os possíveis impactos e riscos das alterações.

Após a aprovação humana, o _Remediation Agent_ executa as ações autorizadas. O _Health Watcher_ acompanha o comportamento da aplicação após a intervenção, verificando se o problema foi efetivamente resolvido ou se uma nova investigação é necessária.

Esse cenário possui aplicações práticas já documentadas pela Dynatrace, que oferece mecanismos de detecção de anomalias, análise de causa raiz, fluxos agênticos e automação de remediação


## Referencias

[Always-on agents](https://bvdnet.nl/en/ai-dictionary/always-on-agents)
[Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)
[Alerting and notifications](https://docs.dynatrace.com/docs/shortlink/alerting-and-notifications)
[Always-On Agents: What Breaks When Nobody Is in the Session](https://jyoung.dev/blog/always-on-agents/)
