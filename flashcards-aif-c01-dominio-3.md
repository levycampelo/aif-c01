# Flashcards AIF-C01: Domínio 3, Aplicações de Foundation Models (28%)

Formato: `Pergunta :: Resposta` (importável no Anki ou Quizlet, ou para colar em notas).

Legenda das fontes:
- Sem marca: confirmado na documentação oficial da AWS lida nesta sessão.
- `[guia]`: o termo aparece no guia oficial da prova, mas a definição não foi lida em página da AWS.
- `[geral]`: definição de conhecimento geral. Confirmar na fonte oficial antes da prova.

Fontes:
- Guia do domínio: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01-domain3.html
- Parâmetros de inferência: https://docs.aws.amazon.com/bedrock/latest/userguide/inference-parameters.html
- Knowledge Bases: https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html
- Customização: https://docs.aws.amazon.com/bedrock/latest/userguide/custom-models.html
- Fine-tuning: https://docs.aws.amazon.com/bedrock/latest/userguide/custom-model-fine-tuning.html
- Preparação de dados: https://docs.aws.amazon.com/bedrock/latest/userguide/model-customization-prepare.html
- Prompt engineering: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-engineering-guidelines.html
- Prompt Management: https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-management.html
- Avaliação: https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html
- Métricas: https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-metrics.html
- RLHF: https://aws.amazon.com/what-is/reinforcement-learning-from-human-feedback/

---

## Task 3.1: Design de aplicações com FMs

### Parâmetros de inferência

```
O que faz a temperature? :: Controla a aleatoriedade das respostas. Baixa = previsível e determinística. Alta = variada e criativa.
Temperatura para respostas factuais e consistentes? :: Baixa (próxima de 0).
O que faz o Top K? :: Limita o número de candidatos mais prováveis para o próximo token. K baixo = menos candidatos.
O que faz o Top P? :: Considera os tokens mais prováveis até somar P% da probabilidade. P baixo = fatia menor.
Que parâmetros limitam o tamanho da resposta? :: Response length (mín. e máx. de tokens), penalties e stop sequences.
Os valores e faixas dos parâmetros são iguais em todos os modelos? :: Não. Dependem de cada modelo.
Os parâmetros de inferência medem a qualidade do modelo? :: Não. Eles configuram como o modelo gera a resposta.
Critérios para escolher um FM? :: Custo, modalidade, latência, suporte a idiomas, tamanho, complexidade, customização, tamanho de entrada e saída e prompt caching. [guia]
```

### RAG e agentes

```
O que é RAG? :: Retrieval Augmented Generation. O modelo consulta seus documentos e usa o contexto recuperado para gerar a resposta.
Como funciona o RAG? :: Documentos viram chunks, depois embeddings num banco vetorial. A pergunta vira vetor, os chunks parecidos são buscados e adicionados ao prompt.
Qual serviço da AWS oferece RAG pronto? :: Amazon Bedrock Knowledge Bases.
Bancos vetoriais citados no guia? :: Amazon OpenSearch Service, Aurora, Neptune e RDS for PostgreSQL.
Quando usar RAG? :: Dados privados ou que mudam com frequência, sem retreinar o modelo.
Qual a função de um agente de IA? :: Recebe um objetivo, decide os passos e usa ferramentas para cumpri-lo. Aplicações: atendimento e automação de tarefas. [guia]
```

### Customização de FMs

```
Do menor ao maior esforço e custo (regra geral de estudo)? :: Prompt engineering, RAG, fine-tuning ou destilação, pré-treinamento.
O que é pré-treinamento? :: Cria o FM do zero com grandes volumes de dados, em geral sem rótulos. [geral]
O que é pré-treinamento contínuo? :: Continua o pré-treinamento de um modelo existente para ampliar o conhecimento de um domínio. [geral]
O que é fine-tuning supervisionado? :: Treina o modelo com dados rotulados (pares entrada e saída) para uma tarefa específica. Os parâmetros do modelo são ajustados.
O que é fine-tuning por reforço? :: O modelo aprende por feedback de funções de recompensa, sem pares rotulados de entrada e saída.
O que é destilação? :: Transfere conhecimento de um modelo grande (teacher) para um menor (student), mais rápido e mais barato.
Como o Bedrock cobra o treinamento de modelos customizados? :: Por tokens processados (tokens do corpus x épocas) mais o armazenamento mensal do modelo.
```

---

## Task 3.2: Prompt engineering

```
O que é prompt engineering? :: Otimizar o texto enviado ao LLM para obter as respostas desejadas.
Componentes de um prompt? :: Instrução, contexto, entrada (input) e exemplos.
O que é zero-shot? :: Prompt sem nenhum exemplo.
O que é single-shot? :: Prompt com um exemplo.
O que é few-shot (in-context learning)? :: Prompt com alguns exemplos de entrada e saída para calibrar a resposta.
O que é um "shot"? :: Um par de entrada de exemplo e saída desejada.
O que é chain-of-thought? :: Pedir ao modelo que raciocine passo a passo antes de responder. [geral]
O que é um prompt template? :: Modelo reutilizável com campos variáveis, como {{Input}}, que pode incluir instruções, exemplos e contexto.
O que é um negative prompt? :: Instrução do que o modelo não deve fazer ou incluir. [geral]
Os modelos lembram das conversas anteriores na API? :: Não. É preciso incluir o histórico no prompt atual.
Como reduzir alucinações segundo a AWS? :: Refinar o prompt, usar RAG ou trocar de modelo.
Riscos de prompt engineering? :: Exposure, poisoning, hijacking e jailbreaking. [guia]
O que é jailbreaking? :: Tentar fazer o modelo ignorar as regras de segurança com um prompt malicioso. [geral]
Qual recurso do Bedrock cria, versiona e compara prompts? :: Amazon Bedrock Prompt Management.
O que são variáveis, variantes e versões no Prompt Management? :: Variáveis são placeholders no prompt. Variantes são configurações alternativas para comparar. Versões são cópias salvas durante a iteração, usadas em produção.
Como integrar um prompt do Prompt Management à aplicação? :: Especificando o prompt na inferência ou com um nó de prompt no Bedrock Flows.
```

---

## Task 3.3: Treinamento e fine-tuning

```
Qual a analogia entre pré-treinamento e fine-tuning? :: Pré-treinamento é a faculdade (conhecimento geral). Fine-tuning é a especialização numa tarefa. [geral]
Qual método usar com milhares de pares rotulados de pergunta e resposta? :: Fine-tuning supervisionado.
Qual método gera um modelo menor, mais rápido e mais barato, com a qualidade de um maior? :: Destilação.
O que é transfer learning? :: Reaproveita o que o modelo aprendeu numa tarefa para outra. [geral]
O que é instruction tuning? :: Treina o modelo com exemplos de instrução e resposta, para seguir comandos melhor. [geral]
O que é RLHF? :: Reinforcement Learning from Human Feedback. Pessoas avaliam e pontuam as respostas, e o modelo aprende, ficando mais natural, útil e preciso.
Benefícios do RLHF segundo a AWS? :: Maior precisão, melhor treinamento de parâmetros subjetivos e maior satisfação do usuário.
Boas características de um dataset de fine-tuning? :: Curadoria, rotulagem correta, representatividade, governança e tamanho adequado. [guia]
Formato dos dados de fine-tuning no Bedrock? :: Arquivos .jsonl, com prompt e completion em tarefas não conversacionais.
Existe dataset de validação? :: Sim, em alguns casos. O de treinamento é obrigatório.
```

---

## Task 3.4: Avaliação de FMs

```
Qual serviço avalia modelos e RAG no Bedrock? :: Amazon Bedrock Evaluations (Model Evaluation).
Abordagens de avaliação? :: Automática (dataset embutido ou seu), com humanos, LLM-as-a-judge e avaliação de RAG.
O que é LLM-as-a-judge? :: Um segundo LLM dá a nota e explica cada nota.
Quando usar avaliação com humanos? :: Qualidades subjetivas, como tom e estilo alinhados à marca.
Quem pode ser avaliador humano no Bedrock? :: Funcionários da empresa ou especialistas do setor.
O que o dataset de avaliação de RAG precisa incluir? :: Os prompts e o ground truth (textos e respostas esperadas).
Para que serve o ROUGE? :: Avaliar resumos, comparando com um resumo de referência. [geral]
Para que serve o BLEU? :: Avaliar traduções, comparando com traduções de referência. [geral]
Para que serve o BERTScore? :: Comparar o significado (semântica) do texto, usando embeddings. [geral]
Métricas embutidas do LLM-as-a-judge? :: Correctness, completeness, faithfulness, helpfulness, logical coherence, relevance, following instructions, professional style and tone, harmfulness, stereotyping e refusal.
O que mede a faithfulness? :: Se a resposta é fiel ao contexto, sem informação inventada.
O que mede a refusal? :: Se o modelo recusou responder ao prompt.
Pode-se criar métricas próprias no Bedrock? :: Sim, métricas customizadas.
Métricas de negócio de uma aplicação com FM? :: Produtividade, engajamento, taxa de conclusão de tarefa, satisfação do usuário e custo por interação. [guia]
Como não confundir configurar e medir? :: Parâmetros de inferência configuram o modelo. ROUGE, BLEU e BERTScore medem a qualidade do texto. Custo por interação e satisfação medem o negócio. Humanos, LLM-as-a-judge e benchmark são formas de avaliar.
```

---

## Pontos a reforçar (erros do histórico de estudo)

- Confundir configurar o modelo (Top K, Top P, temperature) com medir o modelo (ROUGE, BLEU, BERTScore, métricas de negócio).
- O dataset de avaliação de RAG precisa do ground truth.
- Métricas de negócio: satisfação, custo por interação e conclusão de tarefa. BLEU e ROUGE são métricas técnicas de texto.
- Recurso para versionar e comparar prompts: Bedrock Prompt Management, e não o conceito "variantes".
- Tom e estilo da marca pedem avaliação com humanos, e não ajuste de parâmetros.
