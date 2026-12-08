# Assistente de planejamento com IA

> Rascunho. O exemplo é fictício. Um agente testou as cinco instruções, elas foram ajustadas e testadas novamente. Faltam capturas e publicação. Não publique informações privadas nem este Planner original.

## Problema e diferencial

Objetivos amplos costumam ficar sem próximos passos, tempo reservado ou estratégia para imprevistos. O assistente reúne um Planner e cinco instruções reutilizáveis para esclarecer o resultado, planejar, encaixar na rotina, preparar alternativas e revisar. O diferencial é tratar capacidade e evidência como parte do planejamento, em vez de gerar uma lista genérica.

## Ferramentas e recursos

- **Notion:** páginas e bases de dados para organizar o objetivo e as ações; relação para conectar ações ao objetivo; instruções em habilidades para reaproveitar o método.
- **ChatGPT:** uso opcional — as mesmas instruções podem ser copiadas para uma conversa ou recurso de instruções disponível. Nenhuma integração, execução ou agendamento no ChatGPT foi configurado neste projeto até o momento.
- As instruções solicitam dados essenciais, explicitam hipóteses, evitam inventar progresso e pedem confirmação antes de editar.

## Estrutura do Planner

- **Objetivos:** Objetivo (título), Status (seleção), Critério de sucesso (texto), Prazo (texto).
- **Plano de ação:** Ação (título), Status (seleção), Período (texto), Evidência de conclusão (texto) e Objetivo (relação com Objetivos). Uma ação aponta para um objetivo; não há relação inversa configurada.
- **Rotina, obstáculos e acompanhamento:** seções da página principal. A revisão registra sessões, resultados, evidências e ajustes. Prazos são relativos, para não inventar uma data de início.

## Habilidades e instruções

1. **esclarecer-objetivo:** converte uma intenção em resultado verificável. Solicitar contexto, prazo e disponibilidade; formular critério de sucesso; sinalizar hipóteses e pedir confirmação antes de registrar.
2. **criar-plano-acao:** quebra o objetivo em ações. Ordenar entregas e dependências; distribuir pelo prazo; indicar evidência e status; confirmar mudanças.
3. **adaptar-rotina:** encaixa o plano na capacidade. Comparar estimativas com tempo disponível; propor blocos e versão mínima; reduzir escopo ou rever prazo se necessário.
4. **antecipar-obstaculos:** prepara alternativas. Identificar até três riscos plausíveis, sinais observáveis, respostas e gatilhos de revisão, sem presumir fatos pessoais.
5. **revisar-progresso:** usa dados do período. Comparar o realizado ao plano; calcular somente com denominador claro; propor ajustes e não marcar conclusão sem evidência.

As instruções completas estão na seção ao final deste documento.

## Demonstração fictícia: Python em 8 semanas

**Cenário:** pessoa iniciante, três sessões de 40 minutos por semana. Meta: construir um programa local que registre e liste tarefas; demonstrar seu funcionamento e explicar os conceitos principais. O início não foi definido.

- **Esclarecer:** resultado verificável = programa funcionando; prazo = oito semanas.
- **Planejar:** semanas 1–6 para ambiente e fundamentos; semana 7 para montar o programa; semana 8 para testar e demonstrar. O ritmo é uma hipótese a validar, não uma garantia.
- **Adaptar rotina:** segunda, quarta e sábado, 40 minutos; se faltar tempo, fazer 10 minutos sem contar como sessão completa.
- **Antecipar obstáculos:** sessão perdida → reagendar ou fazer a versão mínima; duas sessões perdidas → rever capacidade e escopo.
- **Revisar:** exemplo hipotético de entrada para testar: 2 de 3 sessões completas, ambiente preparado. Resposta esperada: registrar 2/3 sessões e a evidência informada, sem supor outras tarefas concluídas; planejar próxima etapa.

### Trechos das respostas do reteste

Teste realizado por um agente, aplicando cada habilidade independentemente após os ajustes, sem editar o Planner. Trechos resumidos das respostas:

- **Esclarecer:** “Objetivo provisório: criar e explicar esse programa em oito semanas.” Critério: registrar, reabrir, listar e explicar. Motivo e horários ficaram a definir; 16 horas podem ser apertadas.
- **Plano:** semana 1 ambiente; semanas 2–3 fundamentos; semana 4 arquivos; semanas 5–6 registro e listagem; semanas 7–8 testes e explicação. Status sugeridos não foram consultados; a escrita na base não foi testada.
- **Rotina:** segunda para estudar, quarta para praticar, sábado para aplicar; até 30 minutos de ação e 10 de revisão por bloco. Sem estimativas completas, a viabilidade não foi comprovada.
- **Obstáculos:** duas sessões perdidas na semana são um exemplo ajustável de gatilho para rever o plano; se o arquivo falhar, testar leitura e escrita separadamente.
- **Revisão:** “2/3 sessões completas”; ambiente preparado com programa simples executado. Terceira sessão e dificuldades desconhecidas; próximo passo: exercício simples de entrada e saída.

**Situação real do projeto:** o plano não foi executado; os dados de progresso são fictícios e as respostas de teste não comprovam a realização do objetivo.

## Como reproduzir e validar

1. Crie uma cópia de exemplo contendo apenas dados fictícios.
2. Acione cada habilidade com o cenário acima. Registre entrada, resposta real, avaliação de adequação e mudança nas instruções quando necessária.
3. Capture a estrutura do Planner e pelo menos uma resposta real, verificando que não há dados pessoais ou confidenciais.
4. Acrescente as imagens ao repositório e verifique que todos os caminhos funcionam. Não há imagens vinculadas neste rascunho.
5. Copie este conteúdo para `README.md` e publique em um repositório público na sua conta, com nome legível em minúsculas e sem acento. Envie o link do repositório, não de um arquivo.

## Limitações e próximos passos

As cinco instruções foram testadas, ajustadas e retestadas em uma sessão com agente. A escrita de ações na base não foi testada. Ainda faltam capturas, integração com ChatGPT se desejada e publicação. Valide o resultado para sua realidade antes da entrega.

## Instruções completas das habilidades

### esclarecer-objetivo

Use para esclarecer e registrar qualquer objetivo, definindo resultado, critério de sucesso, prazo e restrições.

#### Entradas

Resultado desejado, contexto, prazo, disponibilidade e restrições. Se faltar informação essencial, faça poucas perguntas; identifique hipóteses como tal.

#### Procedimento

1. Transforme a intenção em um objetivo concreto e verificável, sem prometer resultados.
2. Defina critério de sucesso, prazo, ponto de partida e motivo; diferencie resultado de atividade.
3. Verifique se o escopo é plausível para o tempo disponível e proponha uma versão menor se necessário.
4. Mostre um registro conciso para Objetivos e peça confirmação antes de editar o Planner.

Se perguntas não forem possíveis, assinale as lacunas como “a definir” e entregue uma proposta provisória.

#### Saída

Objetivo | critério verificável | prazo | contexto/limites | hipótese ou pergunta pendente.

#### Exemplo

Entrada: aprender Python em 8 semanas, 3 sessões de 40 minutos por semana. Saída possível: criar um programa local que registre e liste tarefas, explicando variáveis, condicionais, laços, funções e arquivos.

### criar-plano-acao

Use para transformar um objetivo confirmado em plano de ação com etapas, evidências e prazos compatíveis com a capacidade.

#### Entradas

Objetivo confirmado, critério de sucesso, prazo, nível atual e capacidade disponível. Solicite o que for indispensável; sinalize hipóteses.

#### Procedimento

1. Identifique entregas e dependências; divida o trabalho em ações pequenas com resultado observável.
2. Ordene as ações em etapas e estime esforço sem inventar datas ou recursos.
3. Distribua as etapas pelo prazo e confira se cabem na capacidade disponível.
4. Entregue linhas para Plano de ação com ação, semana ou prazo, status e objetivo associado. Confirme antes de alterar dados.

Distinga status sugerido de status consultado. Ao escrever na base, use as opções configuradas; nunca invente uma confirmação.

#### Saída

Tabela de ações | período | evidência de conclusão | status; inclua uma próxima ação imediata e riscos de capacidade.

#### Exemplo

Python: preparar ambiente, praticar fundamentos, criar e testar um programa simples de tarefas.

### adaptar-rotina

Use para adaptar um plano de ação à rotina e ao tempo disponível, com blocos e alternativas para dias difíceis.

#### Entradas

Plano, disponibilidade real, compromissos fixos, energia e preferências. Não presuma horários pessoais; pergunte o mínimo necessário.

#### Procedimento

1. Some o tempo disponível e compare-o às estimativas das ações.
2. Proponha blocos concretos e uma versão mínima para dias difíceis; deixe margem para imprevistos.
3. Se não couber, reduza o escopo ou renegocie o prazo em vez de pressupor mais tempo.
4. Entregue a rotina e confirme antes de registrá-la ou agendar eventos.

Se não houver plano ou estimativas suficientes, ofereça um modelo provisório e explique que a viabilidade ainda não foi comprovada.

#### Saída

Blocos semanais | duração | ação associada | alternativa mínima | conflito ou hipótese.

#### Exemplo

Três sessões de 40 minutos, em dias a combinar; alternativa de 10 minutos sem contabilizá-la como sessão completa.

### antecipar-obstaculos

Use para antecipar obstáculos de um objetivo e definir sinais, alternativas e gatilhos de revisão.

#### Entradas

Objetivo, plano e rotina; peça restrições conhecidas sem exigir dados sensíveis.

#### Procedimento

1. Identifique até três obstáculos plausíveis sem tratá-los como fatos sobre a pessoa.
2. Para cada um, descreva sinal observável, alternativa proporcional e condição para rever o plano.
3. Evite sugerir aumento automático de carga; proponha redução de escopo ou replanejamento.
4. Apresente uma tabela e confirme antes de registrá-la no Planner.

Apresente limiares de revisão como exemplos ajustáveis ao contexto, não como regras universais.

#### Saída

Obstáculo | sinal | alternativa | gatilho de revisão.

#### Exemplo

Sessão perdida → fazer 10 minutos ou reagendar; duas sessões perdidas → revisar a disponibilidade e escolher uma ação pequena.

### revisar-progresso

Use para revisar progresso de um objetivo com base nas ações e evidências, identificar pendências e ajustar o plano.

#### Entradas

Objetivo, ações e status, evidências, sessões feitas e dificuldades do período. Solicite dados ausentes em vez de inferir conclusões.

#### Procedimento

1. Compare o realizado ao plano, distinguindo ações concluídas, pendentes e dados desconhecidos.
2. Calcule proporções apenas quando o conjunto de referência estiver claro; apresente numerador e denominador.
3. Identifique o que funcionou, obstáculos e uma adaptação realista para a próxima semana.
4. Sugira próximas ações e peça confirmação antes de atualizar o Planner; não marque nada como concluído sem evidência.

Com dados incompletos, liste o que falta e faça uma revisão provisória apenas com evidências disponíveis, sem bloquear a análise.

#### Saída

Resumo | evidências | pendências | ajuste | próximo passo | data ou momento da próxima revisão.

#### Exemplo

Se houver 2 de 3 sessões completas e uma ação concluída, registre 2/3 sessões; ajuste a próxima semana sem presumir que o objetivo foi alcançado.

