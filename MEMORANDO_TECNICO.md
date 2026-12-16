# Memorando Técnico

## Contexto

Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes.

Essas mensagens tratam de temas como:

- matrícula;
- documentos;
- pagamentos;
- calendário acadêmico;
- revisão de notas;
- acesso ao ambiente virtual;
- solicitações administrativas.

Atualmente, a equipe de atendimento lê as mensagens, identifica o assunto, encaminha cada solicitação para o setor responsável e, em alguns casos, prepara uma resposta inicial.

Para reduzir o tempo de atendimento, a instituição está considerando utilizar inteligência artificial nas seguintes atividades:

- classificar mensagens por assunto;
- identificar a prioridade da solicitação;
- encaminhar a mensagem ao setor responsável;
- produzir um rascunho de resposta;
- enviar automaticamente respostas consideradas simples;
- apoiar decisões sobre revisão de nota, concessão de benefício financeiro ou aplicação de medidas acadêmicas.

As mensagens podem conter:

- dados pessoais;
- informações financeiras;
- notas;
- documentos;
- informações relacionadas à vida acadêmica dos estudantes.
- A direção da instituição solicitou uma análise técnica antes de autorizar qualquer desenvolvimento.

## Rascunho de solução atual

Um formulário estruturado no seguinte modelo:

- Assunto;
- Mensagem;
- Anexos (se necessários).

O tópico **Assunto** englobaria uma lista de opções, com os assuntos mais abordados para atendimento.

### Benefícios

- **Classificar mensagens por assunto**

A própria classificação já seria indicada pelo usuário. Além disso, a opção estaria associada a um assunto geral. Desse modo, seria possível saber sobre o que a mensagem se trata.

Na seção **Assuntos**, seria possível, ainda, selecionar uma opção *Outro* para abordar assuntos que não estão claramente inseridos dentro dos tópicos acima. Nesse caso, o aluno inseriria manualmente o assunto que seria tratado na mensagem, e ela seria enviada para o atendimento humano, para que eles possam identificar e classificar a mensagem.

- **Identificar a prioridade da solicitação**

Dentro das opções de assunto, já estariam associados os seus *Níveis de Prioridade* para cada tipo de assunto. Por exemplo, a opção "Dúvidas sobre calendário acadêmico" possui um nível de prioridade associado a ele, sendo ele menos urgente que "Problemas no pagamento".

Cada opção recebe uma classificação, baseada na escala de urgência GUT (Gravidade, Urgência e Tendência).

No caso da seleção ser *Outro*, a classificação seria atribuída pelo próprio atendimento.

- **Encaminhar a mensagem ao setor responsável**

As opções, ainda, estariam associadas a um setor específico. Por exemplo, a opção "Problemas no pagamento" estaria asssociado ao setor financeiro.

No caso da seleção ser *Outro*, o setor seria atribuído pelo próprio atendimento.

- **Algoritmo de Resolução**

As opções também estariam associadas às funcionalidades. E cada uma dessas funcionalidades está classificado quanto ao sistema de resolução de problemas da seguinte forma:

1. Uso Integral de IA;
2. Uso como apoio de IA;
3. Algoritmos Determinísticos;
4. Revisão unicamente Humana.

## Funcionalidades

| Nº | Funcionalidade | Descrição da Funcionalidade | Algoritmo de Resolução | Descrição da Solução | Setor Relacionado |
| --- | --- | --- | --- | --- | --- |
| 1 | **Classificar mensagens por assunto** | Classifica o assunto das mensagens enviadas pelo usuário | Algoritmo Determinístico | No formulário é selecionada a opção *Assunto* pelo usuário. | Não atribuído |
| 2 | **Identificar a prioridade da solicitação** | Atribui *níveis de prioridade* às mensagens enviadas pelo usuário | Algoritmo Determinístico | Para cada opção em *Assunto*, existe um atributo *Nível de urgência*. | Não atribuído |
| 3 | **Envio de respostas automáticas** | Responde automaticamente mensagens de complexidade baixa e respostas simples | Algoritmo Determinístico | Através de sistemas de **chatbot automático** simples. | Atendimento |
| 4 | **Produzir rascunhos de respostas** | Escreve automaticamente um rascunho de resposta para a mensagem enviada pelo usuário | Uso Integral de IA | Quando o escopo do **chatbot automático** não cobrir a mensagem enviada, o sistema repassa para uma **LLM** para que ela possa gerar uma resposta automática dentro de um escopo mais abrangente. | Atendimento |
| 5 | **Encaminhar mensagem ao setor** | Envia a mensagem para o setor mais adequado para a resolução do problema. | Uso como apoio de IA | Para cada opção em *Assunto*, é atribuído um setor responsável pela solicitação. O sistema encaminha para o atendimento revisar e fazer o repasse quando o escopo de resolução da **LLM** no atendimento é ultrapassado | Atendimento |
| 6 | **Apoio em revisão de nota** | Estrutura o pedido de revisão repassado pelo atendimento, e repassa para revisão por um ser humano. | Uso como apoio de IA | A **LLM** é instruída a receber a mensagem do aluno, e estruturá-la em blocos para que o setor revise com mais clareza o pedido. | Coordenação |
| 7 | **Revisão de Documentos para a Concessão de Benefícios** | Revisa a documentação com IA e repassa a revisão para o setor de Assistência Estudantil. | Uso como apoio de IA | A **LLM** recebe os docmentos devidamente anonimizados, faz uma análise dos requisitos fundamentais, e repassa ela para a revisão do setor. | Assistência Estudantil |
| 8 | **Aplicação de Medidas Acadêmicas** | Revisa medidas disciplinares e acadêmicas aplicadas aos alunos da instituição. | Revisão unicamente Humana | A mensagem é repassada para o setor de coordenação, que revisará o pedido e tomará as medidas acadêmicas cabíveis para cada situação. | Coordenação |

## Desenvolvimento

### Prompt Protótipo

Para o desenvolvimento do protótipo teste, utilizaremos a **Funcionalidade nº 4: *Produzir rascunhos de respostas***.

Essa tarefa foi escolhida pois, além de ser resolvido completamente através de **LLMs**, é possível testar o contexto, definir escopo de atuação, capacidades e limitações. Desse modo, é possível definir um prompt completo e estruturado em uma tarefa que atuará em uma tarefa de baixo risco.

- **Prompt Protótipo:**

  - *Contexto:*
  - *Tarefa:*
  - *Restrições:*
  - *Formato de resposta:*
  - *Mdoelos de respostas esperadas:*
  - *Modelos de respostas não esperadas:*
