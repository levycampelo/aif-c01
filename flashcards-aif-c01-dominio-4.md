# Flashcards AIF-C01: Domínio 4, Guidelines for Responsible AI (14%)

Formato: `Pergunta :: Resposta` (importável no Anki ou Quizlet, ou para colar em notas).

Legenda das fontes:
- Sem marca: confirmado na documentação oficial da AWS lida nesta sessão.
- `[guia]`: o termo aparece no guia oficial da prova, mas a definição não foi lida em página da AWS.
- `[geral]`: definição de conhecimento geral. Confirmar na fonte oficial antes da prova.

Fontes:
- Guia do domínio: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01-domain4.html
- Bedrock Guardrails: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html
- SageMaker Model Cards: https://docs.aws.amazon.com/sagemaker/latest/dg/model-cards.html
- Viés nos dados (SageMaker Clarify): https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-detect-data-bias.html
- Explicabilidade (SageMaker Clarify): https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-model-explainability.html
- Responsible AI (AWS): https://aws.amazon.com/ai/responsible-ai/
- Bedrock Evaluations: https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html

---

## Task 4.1: Desenvolvimento de sistemas de IA responsáveis

### Características e ferramentas

```
Quais as características de uma IA responsável? :: Bias, fairness (justiça), inclusividade, robustez, segurança e veracidade. [guia]
O que é bias (viés)? :: Desequilíbrio nos dados de treino ou no comportamento de previsão do modelo entre grupos, como faixa etária ou renda. Pode vir dos dados ou do algoritmo.
Exemplo de bias nos dados? :: Um modelo treinado principalmente com dados de pessoas de meia-idade pode ser menos preciso para pessoas mais jovens e mais velhas.
O que são fairness (justiça) e inclusividade? :: O modelo trata grupos de forma equilibrada e considera a diversidade dos usuários. [geral]
O que é robustez? :: O modelo se mantém confiável diante de entradas inesperadas ou variações. [geral]
O que é veracidade (veracity)? :: As respostas do modelo são verdadeiras e confiáveis. [geral]
Qual ferramenta da AWS aplica salvaguardas de IA responsável em GenAI? :: Amazon Bedrock Guardrails.
O que é o Amazon Bedrock Guardrails? :: Salvaguardas configuráveis para construir aplicações de GenAI seguras. Detecta e filtra conteúdo indesejado e protege informações sensíveis, nas entradas do usuário e nas respostas do modelo.
Filtros do Bedrock Guardrails? :: Filtros de conteúdo, tópicos negados, filtros de palavras, filtros de informações sensíveis, verificações de contextual grounding e verificações de Automated Reasoning.
O que fazem os filtros de conteúdo? :: Detectam e filtram conteúdo nocivo, em texto ou imagem, nas categorias Hate, Insults, Sexual, Violence, Misconduct e Prompt Attack. A força é configurável por categoria.
O que fazem os tópicos negados (denied topics)? :: Bloqueiam assuntos indesejados para a aplicação, nas perguntas ou nas respostas.
O que fazem os filtros de palavras? :: Bloqueiam palavras ou frases personalizadas, como palavrões e nomes de concorrentes.
O que fazem os filtros de informações sensíveis? :: Bloqueiam ou mascaram PII (SSN, data de nascimento, endereço) nas entradas e saídas. Aceitam regex personalizada.
O que faz o contextual grounding check? :: Detecta alucinações: respostas não fundamentadas na fonte ou irrelevantes para a pergunta. Útil em aplicações de RAG.
O que fazem as verificações de Automated Reasoning? :: Validam a precisão das respostas do modelo contra regras lógicas, detectando alucinações e sugerindo correções.
Os Guardrails funcionam com qualquer FM? :: Sim, oferecem controles consistentes entre FMs. Também podem ser usados sem invocar o modelo, pela API ApplyGuardrail.
Um guardrail avalia só a pergunta do usuário? :: Avalia as entradas (prompts) e as respostas do modelo.
```

### Modelos, riscos e dados

```
Boas práticas ao escolher um modelo, do ponto de vista responsável? :: Considerar o impacto ambiental e a sustentabilidade. [guia]
Riscos legais da GenAI? :: Reivindicações de violação de propriedade intelectual, saídas enviesadas, perda de confiança do cliente, risco ao usuário final e alucinações. [guia]
Características de um bom dataset? :: Inclusivo, diverso, de fontes curadas e balanceado. [guia]
Por que o dataset de treino importa para o bias? :: Dados sem representação suficiente de grupos, ou com rótulos enviesados, levam o modelo a reproduzir ou agravar o viés.
Quando o bias pode ser medido? :: Antes do treino (nos dados brutos), depois do treino e durante o monitoramento após o deployment.
O que é uma métrica de pré-treinamento do SageMaker Clarify? :: Mede o viés nos dados brutos, antes do treino. Não depende das saídas do modelo.
Efeitos de bias e variância? :: Efeitos sobre grupos demográficos, imprecisão, overfitting e underfitting. [guia]
O que é overfitting? :: O modelo decora os dados de treino e generaliza mal para dados novos. [geral]
O que é underfitting? :: O modelo é simples demais e erra até nos dados de treino. [geral]
Alto bias costuma levar a quê? :: Underfitting (o modelo simplifica demais). [geral]
Alta variância costuma levar a quê? :: Overfitting (o modelo é sensível demais aos dados de treino). [geral]
Como detectar e monitorar bias, confiança e veracidade? :: Analisar a qualidade dos rótulos, auditorias humanas e análise por subgrupos. [guia]
```

---

## Task 4.2: Modelos transparentes e explicáveis

```
O que é um modelo explicável? :: Permite entender por que chegou a um resultado. O não explicável funciona como caixa-preta. [geral]
Por que a explicabilidade importa? :: Consumidores e reguladores precisam confiar nas previsões para aceitar as decisões. Também ajuda em auditoria, confiança, apoio à decisão humana e depuração do modelo.
Que perguntas a explicabilidade responde? :: Por que o modelo previu um resultado, como ele faz previsões, por que errou e quais features mais o influenciam.
O que é o SageMaker Clarify? :: Ferramenta que ajuda a explicar as previsões de modelos de ML e a detectar viés. Usa atribuição de features com SHAP. Não aceita novos clientes, mas segue para os existentes.
O que são SageMaker Model Cards? :: Documentam em um só lugar detalhes críticos do modelo, para governança e relatórios: uso pretendido, risco, treinamento, métricas, avaliação e recomendações.
O que um Model Card registra? :: Visão geral, usos pretendidos, classificação de risco, detalhes do negócio, treinamento, avaliação e informações adicionais, como considerações éticas.
Para que servem os Model Cards? :: Orientar o uso do modelo, apoiar auditorias e comunicar como o modelo apoia os objetivos de negócio.
Qual a classificação de risco de um Model Card? :: Desconhecido, baixo, médio ou alto.
Os Model Cards têm histórico de versões? :: Sim. Edições (exceto atualização do status de aprovação) geram novas versões, formando um registro imutável.
Como os Model Cards se integram a outras ferramentas? :: Integram-se ao SageMaker Model Registry e aceitam relatórios do SageMaker Clarify e do Model Monitor.
Ferramentas para identificar modelos transparentes e explicáveis? :: SageMaker Model Cards, Bedrock Model Evaluations, modelos open source, dados e licenciamento. [guia]
Qual o trade-off entre segurança e transparência? :: Medir interpretabilidade e desempenho. [guia]
Princípios de design centrado no humano para IA explicável? :: Mecanismos de feedback do usuário e transparência nas decisões da IA. [guia]
Qual ferramenta documenta o uso pretendido e o risco de um modelo? :: SageMaker Model Cards.
Qual ferramenta bloqueia conteúdo tóxico e mascara PII em um chatbot? :: Amazon Bedrock Guardrails.
```

---

## Pontos a reforçar

- Guardrails (filtrar e proteger em tempo de execução) vs. Model Cards (documentar o modelo) vs. Model Evaluations (medir o desempenho).
- Bias vem dos dados ou do algoritmo. Dados diversos, balanceados e curados reduzem o risco.
- Contextual grounding check detecta alucinações em aplicações de RAG.
- Model Cards têm classificação de risco (desconhecido, baixo, médio, alto) e versões imutáveis.
