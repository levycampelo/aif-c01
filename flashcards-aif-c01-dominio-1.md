# Flashcards AIF-C01: Domínio 1, Fundamentos de AI e ML (20%)

Formato: `Pergunta :: Resposta` (importável no Anki ou Quizlet, ou para colar em notas).

Legenda das fontes:
- Sem marca: confirmado na documentação oficial da AWS lida nesta sessão.
- `[guia]`: o termo aparece no guia oficial da prova, mas a definição não foi lida em página da AWS.
- `[geral]`: definição de conhecimento geral. Confirmar na fonte oficial antes da prova.

Fontes:
- Guia do domínio: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01-domain1.html
- Deep learning: https://aws.amazon.com/what-is/deep-learning/
- Redes neurais: https://aws.amazon.com/what-is/neural-network/
- Supervisionado vs. não supervisionado: https://aws.amazon.com/compare/the-difference-between-machine-learning-supervised-and-unsupervised/
- Aprendizado por reforço: https://aws.amazon.com/what-is/reinforcement-learning/
- Machine learning: https://aws.amazon.com/what-is/machine-learning/
- MLOps: https://aws.amazon.com/what-is/mlops/
- SageMaker AI: https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html
- Deploy de modelos: https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html
- Batch transform: https://docs.aws.amazon.com/sagemaker/latest/dg/batch-transform.html
- Transcribe: https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html
- Polly: https://docs.aws.amazon.com/polly/latest/dg/what-is.html
- Translate: https://docs.aws.amazon.com/translate/latest/dg/what-is.html
- Comprehend: https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html
- Lex V2: https://docs.aws.amazon.com/lexv2/latest/dg/what-is.html
- ML Lens (Well-Architected): https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/machine-learning-lens.html

---

## Task 1.1: Conceitos e terminologia de IA

### Hierarquia e termos

```
Qual a relação entre ML, deep learning e GenAI? :: Deep learning é um subconjunto do ML. A GenAI leva as redes neurais ao próximo nível, produzindo saídas novas a partir dos padrões que detecta.
Qual a diferença entre ML/deep learning e GenAI? :: ML e deep learning focam em previsão e reconhecimento de padrões. A GenAI produz saídas novas, com base em arquitetura transformer.
O que é IA (AI)? :: Campo amplo de sistemas que realizam tarefas associadas à inteligência humana. [geral]
O que é visão computacional? :: Tecnologia que reconhece e descreve imagens com precisão e eficiência. Usa ML para identificar objetos, rostos, classificar, recomendar, monitorar e detectar.
O que é NLP? :: Processamento de linguagem natural: IA que entende e gera texto e fala. [geral]
O que é um LLM? :: Large Language Model: FM focado em linguagem.
O que é IA agêntica? :: IA que decide passos e usa ferramentas para cumprir um objetivo. [guia] Definição: [geral]
O que é treinamento e o que é inferência? :: Treinamento usa um algoritmo e dados de exemplo para criar o modelo. Inferência usa o modelo treinado para gerar previsões.
O que é bias (viés)? :: Distorção sistemática que prejudica resultados, por exemplo para certos grupos. [geral]
O que é fit (ajuste)? :: Quanto o modelo se adapta aos dados: overfitting decora o treino, underfitting é simples demais. [geral]
```

### Redes neurais e deep learning

```
O que é uma rede neural? :: Software inspirado no cérebro, feito de neurônios artificiais (nós) conectados.
Camadas básicas de uma rede neural? :: Camada de entrada (input), camadas ocultas (hidden) e camada de saída (output).
O que é uma deep neural network? :: Rede com várias camadas ocultas. Cada conexão entre nós tem um peso (weight).
O que uma deep neural network exige? :: Muito mais treinamento: milhões de exemplos, e não centenas ou milhares.
Benefícios do deep learning sobre o ML tradicional? :: Processa dados não estruturados, descobre relações ocultas, aprende com menos dados rotulados e lida com dados voláteis.
Por que o deep learning lida bem com texto? :: Entende que frases diferentes têm o mesmo significado, sem extração manual de features.
```

### Tipos de aprendizado

```
O que é aprendizado supervisionado? :: Treina o modelo com dados de entrada e saídas rotuladas, em geral rotuladas manualmente.
Exemplos de técnicas supervisionadas? :: Regressão logística, regressão linear, árvore de decisão e rede neural.
Regressão logística serve para quê? :: Prever uma categoria, binária (sim ou não) ou de várias classes. Exemplo: aprovado ou reprovado.
Regressão linear serve para quê? :: Prever um valor contínuo. Exemplo: preço de uma casa.
O que é uma árvore de decisão? :: Aplica uma estrutura if-else para prever um resultado. Exemplo: previsão de churn.
O que é aprendizado não supervisionado? :: O algoritmo recebe dados sem rótulos e identifica sozinho padrões e relações.
Exemplos de técnicas não supervisionadas? :: Clustering, regras de associação, densidade de probabilidade e redução de dimensionalidade.
O que é clustering? :: Agrupa entradas semelhantes. Exemplo: identificar tipos de tráfego de rede.
O que são regras de associação? :: Descobrem relações entre itens. Exemplo: café e leite são comprados juntos (market basket).
Para que serve a densidade de probabilidade? :: Detectar valores fora do normal. Exemplo: sensor de temperatura com leitura anormal.
O que é redução de dimensionalidade? :: Reduz o número de features de um dataset, simplificando o processamento.
O que é aprendizado por reforço (RL)? :: O agente aprende por tentativa e erro, com sinais de recompensa definidos por humanos, sem pares rotulados.
Quando o aprendizado por reforço é indicado? :: Ambientes complexos e que mudam, e cenários em que as ações têm consequências de longo prazo (recompensa atrasada). Exemplo: eficiência energética.
O que é uma policy no RL? :: A estratégia que o agente aprende para obter a maior recompensa acumulada.
Como diferenciar os três tipos de aprendizado? :: Supervisionado: dados rotulados. Não supervisionado: sem rótulos, acha padrões. Reforço: aprende com recompensas.
```

### Tipos de inferência

```
Quando usar real-time inference? :: Cargas interativas, com requisito de baixa latência.
Quando usar serverless inference? :: Cargas com períodos ociosos entre picos de tráfego e que toleram cold start. Sem gerenciar infraestrutura.
Quando usar asynchronous inference? :: Requisições com payload grande (até 1 GB) e processamento longo (até 1 hora), com latência quase em tempo real. As requisições ficam em fila.
Quando usar batch transform? :: Obter inferências de grandes datasets, sem precisar de um endpoint permanente.
Qual a diferença entre batch e real-time? :: Batch processa grandes volumes de uma vez, sem endpoint persistente. Real-time responde a cada requisição com baixa latência.
```

### Tipos de dados

```
Tipos de dados em modelos de IA? :: Rotulados e não rotulados, tabulares, séries temporais, imagem, texto, estruturados e não estruturados. [guia]
O que são dados estruturados? :: Dados organizados em formato fixo, como tabelas. [geral]
O que são dados não estruturados? :: Dados sem formato fixo, como texto, imagem e áudio. [geral]
O que são dados de série temporal? :: Dados ordenados no tempo, como vendas diárias. [geral]
```

---

## Task 1.2: Casos de uso práticos de IA

### Quando usar e quando não usar

```
Onde a IA/ML agrega valor? :: Apoiar decisões humanas, escalar soluções e automatizar. [guia]
Quando a IA/ML não é adequada? :: Quando o custo-benefício não compensa, ou quando se precisa de um resultado específico e determinado, e não de uma previsão. [guia]
Qual técnica usar para prever um valor numérico? :: Regressão.
Qual técnica usar para prever uma categoria? :: Classificação.
Qual técnica usar para agrupar itens semelhantes sem rótulos? :: Clustering.
Exemplos de aplicações reais de IA? :: Visão computacional, NLP, reconhecimento de fala, recomendação, detecção de fraude, previsão (forecasting), bases de conhecimento e IA agêntica. [guia]
Exemplos de ML por setor segundo a AWS? :: Manufatura (manutenção preditiva), saúde (diagnóstico), finanças (risco e fraude), varejo (estoque), mídia (recomendação) e visão computacional.
Quando preferir ML tradicional a um FM? :: Em casos com restrições regulatórias, necessidade de explicabilidade ou limites operacionais. [guia]
```

### Serviços gerenciados de IA

```
O que é o Amazon Transcribe? :: Serviço de reconhecimento automático de fala (ASR) que converte áudio em texto.
Modos de transcrição do Transcribe? :: Em tempo real (streaming) ou em lote (arquivos no S3).
Recursos do Transcribe? :: Customização de idioma, filtro de conteúdo, áudio multicanal, separação de falantes e redação de PII (com custo extra).
Como o Transcribe é cobrado? :: Por segundos de áudio transcrito, em incrementos de 1 segundo.
O que é o Amazon Polly? :: Serviço que converte texto em fala natural (text-to-speech).
Tipos de voz do Polly? :: Generative, long-form, neural e standard.
Casos de uso do Polly? :: Leitores de notícias, jogos, eLearning, acessibilidade para pessoas com deficiência visual e IoT.
Como o Polly é cobrado? :: Pelo texto sintetizado. A fala gerada pode ser guardada em cache e reproduzida sem custo adicional.
O que é o Amazon Translate? :: Serviço de tradução de texto com ML, sob demanda.
Casos de uso do Translate? :: Experiências multilíngues, traduzir comunicações (e-mail, chat) e conteúdo da empresa, e analisar texto em vários idiomas.
O que é o Amazon Comprehend? :: Serviço de NLP que extrai insights de documentos.
Insights do Comprehend? :: Entidades, frases-chave, PII, idioma, sentimento, sentimento direcionado e sintaxe.
Quais sentimentos o Comprehend detecta? :: Positivo, neutro, negativo ou misto.
O que é o Comprehend Custom? :: Cria modelos personalizados de classificação e de reconhecimento de entidades, com AutoML, sem expertise em ML.
O que é topic modeling no Comprehend? :: Agrupa documentos por tópicos, com base em palavras semelhantes.
O que é o Amazon Lex? :: Serviço para criar interfaces conversacionais (chatbots) de voz e texto. Usa ASR (fala em texto) e NLU (entende a intenção).
Casos de uso do Lex? :: Atendimento ao cliente, e-commerce, agendamentos, helpdesk de TI, serviços financeiros e RH.
Qual serviço usar para chatbot de voz e texto? :: Amazon Lex.
Qual serviço usar para converter áudio em texto? :: Amazon Transcribe.
Qual serviço usar para converter texto em fala? :: Amazon Polly.
Qual serviço usar para traduzir textos? :: Amazon Translate.
Qual serviço usar para analisar sentimento e entidades em textos? :: Amazon Comprehend.
Qual serviço analisa imagens e vídeos? :: Amazon Rekognition. [geral]
Qual serviço extrai texto e dados de documentos? :: Amazon Textract. [geral]
Qual serviço faz recomendações personalizadas? :: Amazon Personalize. [geral]
Como combinar Transcribe, Translate e Polly? :: Transcribe converte a fala em texto, Translate traduz o texto e Polly fala o texto traduzido.
O que é o Amazon SageMaker AI? :: Serviço de ML totalmente gerenciado para construir, treinar e implantar modelos em ambiente de produção.
Quando usar o SageMaker AI e não um serviço de IA pronto? :: Quando você precisa construir ou customizar o próprio modelo. Os serviços prontos resolvem tarefas comuns sem expertise em ML. [geral]
```

---

## Task 1.3: Ciclo de vida de AI/ML

### Pipeline, modelos e produção

```
Etapas típicas de um pipeline de ML? :: Coleta de dados, preparação, treinamento, avaliação, deployment e monitoramento. [geral]
O que são fontes de FMs? :: Modelos open source pré-treinados ou modelos customizados que você treina. [guia]
Como usar um modelo em produção? :: Por uma API gerenciada ou por uma API self-hosted. [guia]
Como implantar modelos com pouco ou nenhum código no SageMaker? :: Com o JumpStart no Studio, implantando modelos pré-treinados.
Como implantar o próprio modelo com mais controle? :: Com a classe ModelBuilder do SageMaker Python SDK.
Como gerenciar modelos em escala? :: Com CloudFormation e infraestrutura como código (IaC), mais ferramentas de CI/CD.
Como reduzir o custo de inferência no SageMaker? :: Com o SageMaker Neo (otimiza o modelo) e o autoscaling (ajusta os recursos ao tráfego).
Serviços da AWS por etapa do pipeline? :: Amazon Bedrock, Amazon Quick, Kiro e SageMaker AI. [guia]
```

### MLOps

```
O que é MLOps? :: Práticas para operar ML: experimentação, processos repetíveis, sistemas escaláveis, dívida técnica, prontidão para produção, monitoramento e retreinamento. [guia]
O que é o MLOps nível 0? :: Processo manual, conduzido por cientistas de dados. Retreina poucas vezes por ano, sem CI/CD para ML e sem monitoramento ativo.
O que é o MLOps nível 1? :: Pipeline de ML automatizado, com treinamento contínuo com dados novos e a mesma implementação em dev, pré-produção e produção.
O que é o MLOps nível 2? :: Muitos pipelines, com orquestrador de pipelines e model registry. Empresas que atualizam modelos em minutos e retreinam por hora ou por dia.
O que é um feature store? :: Repositório central que padroniza armazenamento, acesso e definição de features para treino e serving. (MLOps nível 1)
O que é um model registry? :: Registro para acompanhar vários modelos. (MLOps nível 2)
Por que monitorar e retreinar modelos? :: Os dados evoluem com o tempo, o que pode reduzir a precisão e o desempenho. A AWS destaca o monitoramento contínuo e o retreinamento com dados refinados.
Quais as três fases que se repetem no MLOps de nível 2? :: Construir o pipeline, implantar o pipeline e servir o pipeline como serviço de previsão.
```

### Métricas

```
O que é accuracy? :: Proporção de previsões corretas sobre o total. [geral]
O que é precision? :: Dos itens que o modelo previu como positivos, quantos realmente eram positivos. [geral]
O que é recall? :: Dos itens realmente positivos, quantos o modelo encontrou. [geral]
O que é o F1 score? :: Média harmônica de precision e recall. Equilibra as duas. [geral]
Quando priorizar precision? :: Quando o falso positivo é caro. Exemplo: marcar um e-mail legítimo como spam. [geral]
Quando priorizar recall? :: Quando o falso negativo é caro. Exemplo: não detectar uma fraude ou uma doença. [geral]
Métricas de negócio para avaliar modelos de ML? :: Custo por usuário, custo de desenvolvimento, feedback do cliente e ROI. [guia]
Métricas técnicas e métricas de negócio são a mesma coisa? :: Não. As técnicas medem o modelo (accuracy, F1). As de negócio medem o resultado para a empresa (ROI, custo, feedback).
```

---

## Pontos a reforçar

- Diferenciar os tipos de inferência: real-time (baixa latência), serverless (picos com ociosidade), assíncrona (payload grande e processamento longo) e batch (grandes datasets, sem endpoint).
- Mapear cada serviço ao seu uso: Transcribe (fala em texto), Polly (texto em fala), Translate (tradução), Comprehend (NLP e sentimento), Lex (chatbot), Rekognition (imagem), Textract (documentos), Personalize (recomendação).
- Supervisionado (rótulos) vs. não supervisionado (sem rótulos) vs. reforço (recompensa).
- Regressão (valor numérico) vs. classificação (categoria) vs. clustering (grupos sem rótulos).
- Precision, recall e F1 são métricas técnicas. ROI e custo por usuário são métricas de negócio.
