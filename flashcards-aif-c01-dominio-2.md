# Flashcards AIF-C01: Domínio 2, Fundamentos de GenAI (24%)

Formato: `Pergunta :: Resposta` (importável no Anki ou Quizlet, ou para colar em notas).

Legenda das fontes:
- Sem marca: confirmado na documentação oficial da AWS lida nesta sessão.
- `[guia]`: o termo aparece no guia oficial da prova, mas a definição não foi lida em página da AWS.
- `[geral]`: definição de conhecimento geral. Confirmar na fonte oficial antes da prova.

Fontes:
- Guia do domínio: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01-domain2.html
- What is Generative AI?: https://aws.amazon.com/what-is/generative-ai/
- Embeddings: https://aws.amazon.com/what-is/embeddings-in-machine-learning/
- Bedrock: https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html
- Provisioned Throughput: https://docs.aws.amazon.com/bedrock/latest/userguide/prov-throughput.html
- AgentCore: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
- SageMaker JumpStart: https://docs.aws.amazon.com/sagemaker/latest/dg/studio-jumpstart.html
- AWS Quick: https://docs.aws.amazon.com/quicksuite/latest/userguide/what-is.html
- Kiro: https://kiro.dev/docs/
- Strands Agents: https://strandsagents.com/latest/

---

## Task 2.1: Conceitos básicos de GenAI

```
Qual a diferença entre ML discriminativo e modelo generativo? :: O discriminativo classifica dados (prevê um rótulo). O generativo aprende a distribuição dos dados e cria exemplos novos, que não estavam no treino.
O que é um modelo de difusão? :: Adiciona ruído a um dado, aos poucos, e depois aprende a remover o ruído para gerar um dado novo. Exemplo: Stable Diffusion.
O que é uma GAN? :: Duas redes competem: o gerador cria dados falsos e o discriminador tenta separar o falso do real.
O que é um VAE? :: Aprende uma representação compacta dos dados (espaço latente), com um encoder e um decoder.
Qual arquitetura é a base dos LLMs? :: Transformer, que usa self-attention para pesar a importância de cada parte da entrada.
O que é self-attention? :: Mecanismo que pondera a importância de cada elemento de uma sequência ao processar cada elemento.
O que é um FM (Foundation Model)? :: Modelo grande, pré-treinado com dados variados, reutilizável em várias tarefas e customizável.
Exemplos de FMs citados pela AWS? :: Amazon Nova, Claude (Anthropic), Stable Diffusion, BERT, GPT, Cohere e AI21 Jurassic.
O que é um LLM? :: FM focado em linguagem, baseado na arquitetura transformer.
O que é um modelo multimodal? :: Aceita ou gera mais de um tipo de dado. Exemplo: Nova Pro aceita texto, imagem e vídeo e gera texto.
Quais modelos Nova geram imagem e vídeo? :: Nova Canvas (imagem) e Nova Reel (vídeo).
O que é um embedding? :: Representação numérica (vetor) do significado de uma informação. Itens parecidos ficam com vetores próximos.
Por que embeddings são usados em RAG? :: Modelos de ML só entendem números. Os embeddings permitem medir a similaridade semântica entre a pergunta e os textos.
O que é um token? :: Unidade de texto que o modelo processa e pela qual é cobrado. [geral]
O que é chunking? :: Dividir documentos em pedaços menores para indexar e buscar. No Bedrock, os chunks viram embeddings num banco vetorial.
O que é prompt engineering? :: Otimizar o texto enviado ao LLM para obter as respostas desejadas.
Casos de uso de GenAI? :: Geração de imagem, vídeo e áudio, resumo, assistentes de IA, tradução, geração de código, agentes de atendimento, busca e recomendação. [guia]
Etapas do ciclo de vida do FM? :: Seleção de dados, seleção do modelo, pré-treinamento, fine-tuning, avaliação, deployment e feedback. [guia]
Como é calculado o custo de inferência no Bedrock (on-demand)? :: Por tokens de entrada e de saída. A página de preços lista valores por 1 milhão de tokens.
Como reduzir o custo por token? :: Usar um modelo menor ou prompts mais curtos. [geral]
O que é context engineering? :: Escolher e organizar o contexto que o modelo recebe: instruções, histórico, documentos recuperados e ferramentas. [guia] Detalhes: [geral]
O que é MCP? :: Model Context Protocol: padrão que conecta agentes a ferramentas e sistemas externos. [guia] Definição geral: [geral]
Conceitos de IA agêntica no guia? :: Padrões multiagente, MCP, comunicação entre agentes, gestão de memória, uso de ferramentas e orquestração de workflows. [guia]
O que é o Bedrock AgentCore? :: Plataforma para construir, implantar e operar agentes com segurança e em escala, com qualquer framework e qualquer FM.
O que faz o AgentCore Memory? :: Oferece memória de curto prazo (conversas com vários turnos) e de longo prazo (persiste entre sessões).
O que faz o AgentCore Gateway? :: Converte APIs e funções Lambda em ferramentas compatíveis com MCP e conecta servidores MCP existentes.
O que faz o AgentCore Identity? :: Gerencia identidade, acesso e autenticação dos agentes.
O que faz o AgentCore Runtime? :: Ambiente serverless para implantar e escalar agentes e ferramentas, com suporte a MCP e A2A.
```

---

## Task 2.2: Capacidades e limitações da GenAI

```
Vantagens da GenAI? :: Adaptabilidade, responsividade, capacidade de conversar e de gerar conteúdo. [guia]
Desvantagens da GenAI? :: Alucinações, falta de interpretabilidade, imprecisão e não determinismo. [guia]
O que é alucinação? :: Resposta que soa plausível, mas é falsa ou inventada. [geral]
Como reduzir alucinações segundo a AWS? :: Refinar o prompt, usar RAG para dar acesso a dados relevantes ou trocar de modelo.
O que é não determinismo? :: A mesma pergunta pode gerar respostas diferentes, pela natureza estocástica da geração.
Como reduzir a variação das respostas? :: Usar temperatura baixa. [geral]
Quando um modelo de ML tradicional pode ser melhor que um FM? :: Quando há restrições regulatórias, necessidade de explicabilidade ou limites operacionais. [guia]
Fatores para escolher um modelo de GenAI? :: Tipo de modelo, desempenho, capacidades, restrições, compliance, custo, latência e complexidade. [guia]
Métricas de negócio de GenAI? :: Desempenho entre domínios, ROI, eficiência, taxa de conversão, receita média por usuário, precisão e valor do tempo de vida do cliente. [guia]
ROUGE e BLEU são métricas de negócio? :: Não. São métricas técnicas de qualidade de texto.
```

---

## Task 2.3: Infraestrutura e serviços AWS para GenAI

```
Quais serviços de GenAI o guia cita? :: Amazon Bedrock, SageMaker AI, SageMaker JumpStart, Amazon Quick, Kiro, Strands Agents e Bedrock AgentCore. [guia]
O que é o Amazon Bedrock? :: Serviço totalmente gerenciado com acesso seguro a mais de 100 FMs de várias empresas (Amazon, Anthropic, DeepSeek, OpenAI, xAI e outras), para construir aplicações de GenAI.
O que é o SageMaker JumpStart? :: Oferece modelos pré-treinados, que você pode treinar e ajustar antes de implantar, além de templates de solução e notebooks de exemplo. No Studio, permite fine-tune, deploy e avaliação.
O que é o SageMaker AI? :: Plataforma para construir, treinar e implantar modelos de ML. [geral]
O que é o AWS Quick? :: Serviço com IA para automatizar tarefas, analisar dados, criar aplicações web e fazer pesquisas, por chat em linguagem natural. Totalmente gerenciado, sem infraestrutura nem especialista em ML.
Recursos do AWS Quick? :: Quick Sight (BI), Flows (automação para usuários de negócio), Automate (processos corporativos), Index (dados da organização), Research (pesquisa com relatório citado) e Apps.
O que é o Kiro? :: Ambiente de desenvolvimento com IA, que ajuda a ir do protótipo à produção. Funciona em IDE, CLI, Web e mobile.
O que é o Strands Agents? :: Toolkit open source para construir agentes de IA em produção, com ferramentas, memória e gestão de sessão. Suporta ferramentas MCP.
Qual a diferença entre Strands Agents e AgentCore? :: Strands é o framework para escrever o agente. O AgentCore é a infraestrutura para implantar e operar agentes em escala. Eles se complementam.
Qual serviço usar para acessar FMs por API, sem gerenciar infraestrutura? :: Amazon Bedrock.
Qual serviço permite a um usuário de negócio, sem código, automatizar tarefas por chat? :: AWS Quick.
Vantagens dos serviços de GenAI da AWS? :: Acessibilidade, menor barreira de entrada, eficiência, custo-benefício, rapidez para o mercado e atendimento aos objetivos de negócio. [guia]
Benefícios da infraestrutura AWS para GenAI? :: Segurança, compliance, responsabilidade e segurança de uso. [guia]
O que é Provisioned Throughput? :: Capacidade de processamento reservada para um modelo, com custo fixo cobrado por hora.
De que depende o preço do Provisioned Throughput? :: Do modelo, do número de Model Units (MUs) e do prazo de compromisso (sem compromisso, 1 mês ou 6 meses). Quanto maior o compromisso, maior o desconto.
Quando usar Provisioned Throughput? :: Carga alta e constante, com capacidade reservada. O on-demand serve para uso variável. [geral]
O que é obrigatório para usar um modelo customizado no Bedrock? :: Comprar Provisioned Throughput. O preço é igual ao do modelo base.
O Provisioned Throughput continua cobrando depois de parar de usar? :: Sim, até você excluí-lo.
Fatores de custo dos serviços de GenAI da AWS? :: Responsividade, disponibilidade, redundância, desempenho, cobertura regional, preço por token, provisioned throughput e modelos customizados. [guia]
```

---

## Pontos a reforçar

- Diferenciar os serviços pelo perfil de uso: Bedrock (FMs por API), JumpStart (modelos pré-treinados no SageMaker), Quick (usuário de negócio), Kiro (desenvolvedor), Strands (framework de agentes) e AgentCore (infraestrutura de agentes).
- Modelo customizado exige Provisioned Throughput.
- O custo de inferência on-demand é por tokens de entrada e de saída.
