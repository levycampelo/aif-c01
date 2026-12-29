# AIF-C01: Resumo final para memorização

AWS Certified AI Practitioner (AIF-C01). Resumo dos cinco domínios, com os conceitos mais cobrados e regras para decidir entre alternativas parecidas.

Legenda das fontes:
- Sem marca: confirmado na documentação oficial da AWS lida durante o estudo.
- `[guia]`: o termo aparece no guia oficial da prova, mas a definição não foi lida em página da AWS.
- `[geral]`: conhecimento geral. Confirmar na fonte oficial antes da prova.

Guia oficial: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html

Flashcards detalhados: `flashcards-aif-c01-dominio-1.md` a `flashcards-aif-c01-dominio-5.md`.

---

## 1. A prova em números

| Item | Valor |
|---|---|
| Questões | 65 (50 pontuadas + 15 não pontuadas) |
| Tempo | 90 minutos |
| Nota mínima | 700 de 1000 (escala 100 a 1000) |
| Tipos de questão | Múltipla escolha (1 correta, 3 distratores) e resposta múltipla (2 ou mais corretas entre 5 ou mais opções) |
| Penalidade por chute | Não há. Questão em branco conta como errada |
| Pontuação | Compensatória: basta passar na nota geral, sem mínimo por domínio |
| Validade | 3 anos |

| Domínio | Peso |
|---|---|
| D3. Aplicações de Foundation Models | **28%** |
| D2. Fundamentos de GenAI | 24% |
| D1. Fundamentos de AI e ML | 20% |
| D4. Responsible AI | 14% |
| D5. Segurança, compliance e governança | 14% |

Estratégia: D2 + D3 somam 52% da prova. Nunca deixe uma questão em branco.

---

## 2. Regras de ouro (decida rápido)

| Se a questão pede... | Resposta provável |
|---|---|
| Dados privados ou que mudam sempre, sem retreinar | **RAG** (Bedrock Knowledge Bases) |
| Especializar modelo com dados **rotulados** | **Fine-tuning** |
| Modelo menor, mais rápido e barato, com a qualidade de um grande | **Destilação** |
| Respostas mais naturais e alinhadas a preferências humanas | **RLHF** |
| Respostas factuais e consistentes | **Temperatura baixa** |
| Respostas criativas e variadas | **Temperatura alta** |
| Reutilizar, versionar e comparar prompts | **Bedrock Prompt Management** |
| Um segundo modelo avalia e justifica as notas | **LLM-as-a-judge** |
| Avaliar tom, estilo e marca | **Avaliação com humanos** |
| Capacidade reservada, custo fixo por hora | **Provisioned Throughput** |
| Usar um modelo customizado no Bedrock | Exige **Provisioned Throughput** |
| Bloquear conteúdo tóxico e mascarar PII em tempo de execução | **Bedrock Guardrails** |
| Documentar uso pretendido e risco do modelo | **SageMaker Model Cards** |
| Descobrir dados sensíveis no S3 | **Amazon Macie** |
| Tráfego privado entre a VPC e o serviço | **AWS PrivateLink** |
| Relatórios de conformidade da AWS para auditoria | **AWS Artifact** |
| Quem fez qual chamada de API | **AWS CloudTrail** |
| Conformidade da configuração dos recursos | **AWS Config** |
| Vulnerabilidades em EC2, ECR e Lambda | **Amazon Inspector** |
| Resultado exato e determinístico, não uma previsão | **Não usar IA/ML** (regras tradicionais) [guia] |

---

## 3. Domínio 3: Aplicações de Foundation Models (28%)

### 3.1 Design com FMs

**Parâmetros de inferência** (configuram a geração, não medem qualidade):

| Parâmetro | Valor baixo | Valor alto |
|---|---|---|
| Temperature | Previsível, determinístico | Variado, criativo |
| Top K | Poucos candidatos | Mais candidatos |
| Top P | Fatia menor da probabilidade | Fatia maior |

Outros: tamanho da resposta (mín. e máx. de tokens), penalties e stop sequences. Valores e faixas dependem do modelo.

**Escolha de FM:** custo, modalidade, latência, idiomas, tamanho, complexidade, customização, tamanho de entrada e saída e prompt caching. [guia]

**RAG:**
1. Documentos viram **chunks**.
2. Cada chunk vira um **embedding** (vetor) num banco vetorial.
3. A pergunta vira vetor e busca chunks parecidos.
4. Os chunks entram no prompt e o modelo responde.

Bancos vetoriais do guia: **OpenSearch Service, Aurora, Neptune, RDS for PostgreSQL**. Serviço de RAG pronto: **Bedrock Knowledge Bases**.

**Customização (menor para maior esforço e custo, regra geral de estudo):** prompt engineering, RAG, fine-tuning ou destilação, pré-treinamento.

**Agentes de IA:** recebem um objetivo, decidem os passos e usam ferramentas para cumpri-lo.

### 3.2 Prompt engineering

- **Componentes:** instrução, contexto, entrada e exemplos.
- **Zero-shot:** nenhum exemplo. **Single-shot:** um. **Few-shot (in-context learning):** alguns.
- **Chain-of-thought:** raciocínio passo a passo. [geral]
- **Prompt template:** modelo reutilizável com campos variáveis.
- **Negative prompt:** o que o modelo não deve fazer. [geral]
- **Riscos:** exposure, poisoning, hijacking, **jailbreaking** (burlar as regras de segurança).
- Os modelos **não lembram** conversas anteriores na API: inclua o histórico no prompt.
- Para reduzir alucinações: refinar o prompt, usar RAG ou trocar de modelo.
- **Bedrock Prompt Management:** variáveis, variantes (comparar) e versões (produção).

### 3.3 Treinamento e fine-tuning

| Técnica | Resumo |
|---|---|
| Pré-treinamento | Cria o FM do zero, dados em geral sem rótulos [geral] |
| Pré-treinamento contínuo | Amplia o conhecimento de domínio de um modelo existente [geral] |
| Fine-tuning supervisionado | Dados **rotulados** (entrada e saída), ajusta os parâmetros |
| Fine-tuning por reforço | Aprende com funções de recompensa, sem pares rotulados |
| Destilação | Teacher (grande) transfere conhecimento ao student (menor) |
| RLHF | Pessoas avaliam as respostas e o modelo aprende |
| Instruction tuning, transfer learning | Seguir instruções melhor, reaproveitar conhecimento [geral] |

Dados de fine-tuning: **curadoria, rotulagem correta, representatividade, governança e tamanho adequado.** Formato no Bedrock: `.jsonl`. Treino cobrado por **tokens processados** (tokens do corpus x épocas) mais armazenamento mensal.

### 3.4 Avaliação

| Abordagem | Quando |
|---|---|
| Automática (benchmark, dataset embutido ou seu) | Avaliar rápido uma tarefa |
| Com humanos | Qualidade subjetiva: tom, estilo, marca |
| LLM-as-a-judge | Em escala, com notas e justificativas |
| Avaliação de RAG | Recuperação e resposta, com **ground truth** |

**Métricas técnicas de texto:** ROUGE (resumos), BLEU (traduções), BERTScore (significado). [geral]

**Métricas embutidas do LLM-as-a-judge:** correctness, completeness, faithfulness, helpfulness, logical coherence, relevance, following instructions, professional style and tone, harmfulness, stereotyping, refusal.

**Métricas de negócio:** produtividade, engajamento, taxa de conclusão de tarefa, satisfação do usuário, custo por interação.

**Não confunda:**

| Categoria | Exemplos | Serve para |
|---|---|---|
| Parâmetros de inferência | Temperature, Top K, Top P | **Configurar** o modelo |
| Métricas técnicas | ROUGE, BLEU, BERTScore | **Medir** o texto |
| Métricas de negócio | Custo por interação, satisfação | **Medir** o resultado para a empresa |
| Abordagens | Humanos, LLM-as-a-judge, benchmark | **Escolher como** avaliar |

---

## 4. Domínio 2: Fundamentos de GenAI (24%)

### 2.1 Conceitos

- **ML discriminativo** classifica. **Modelo generativo** aprende a distribuição e cria dados novos.
- **Famílias:** difusão (ruído e remoção de ruído, ex.: Stable Diffusion), GAN (gerador contra discriminador), VAE (espaço latente), **transformer** (self-attention, base dos LLMs).
- **FM:** grande, pré-treinado, reutilizável e customizável. **LLM:** FM de linguagem.
- **Multimodal:** mais de um tipo de dado (Nova Pro: texto, imagem e vídeo como entrada; Canvas gera imagem; Reel gera vídeo).
- **Embedding:** vetor que representa significado. Itens parecidos ficam próximos.
- **Token:** unidade de texto cobrada. **Chunking:** dividir documentos. [geral]
- **Ciclo de vida do FM:** seleção de dados, seleção do modelo, pré-treinamento, fine-tuning, avaliação, deployment e feedback. [guia]
- **Preço por token:** cobrança por tokens de entrada e de saída (valores por 1 milhão de tokens).
- **Context engineering:** organizar o contexto que o modelo recebe. [guia]

### IA agêntica

- **MCP (Model Context Protocol):** conecta agentes a ferramentas e sistemas externos. [guia]
- **Bedrock AgentCore:** construir, implantar e operar agentes em escala, com qualquer framework e FM.
  - **Runtime:** ambiente serverless para agentes.
  - **Memory:** curto prazo (conversa) e longo prazo (entre sessões).
  - **Gateway:** transforma APIs e Lambda em ferramentas MCP.
  - **Identity:** identidade, acesso e autenticação dos agentes.

### 2.2 Capacidades e limitações

- **Vantagens:** adaptabilidade, responsividade, conversação, geração de conteúdo.
- **Desvantagens:** alucinação, falta de interpretabilidade, imprecisão, **não determinismo**.
- **Escolha do modelo:** tipo, desempenho, capacidades, restrições, compliance, custo, latência, complexidade.
- **Métricas de negócio:** ROI, eficiência, taxa de conversão, receita por usuário, precisão, valor do tempo de vida do cliente.

### 2.3 Serviços AWS para GenAI

| Serviço | Para quê |
|---|---|
| **Amazon Bedrock** | Acesso a mais de 100 FMs por API, totalmente gerenciado |
| **SageMaker AI** | Construir, treinar e implantar modelos de ML |
| **SageMaker JumpStart** | Modelos pré-treinados, templates e fine-tune dentro do SageMaker |
| **AWS Quick** | Usuário de negócio, sem código: automação, análise, pesquisa por chat |
| **Kiro** | Ambiente de desenvolvimento com IA (IDE, CLI, Web) |
| **Strands Agents** | Toolkit open source para escrever agentes |
| **Bedrock AgentCore** | Infraestrutura para operar agentes em escala |

Strands é o framework para escrever o agente. AgentCore é onde ele roda. Eles se complementam.

**Custos:**

| Opção | Como funciona |
|---|---|
| On-demand | Paga por tokens de entrada e de saída, sem compromisso |
| **Provisioned Throughput** | Capacidade reservada, cobrada **por hora** até ser excluída. Preço depende do modelo, das Model Units (MUs) e do prazo (sem compromisso, 1 ou 6 meses) |

Modelo customizado no Bedrock **exige** Provisioned Throughput.

---

## 5. Domínio 1: Fundamentos de AI e ML (20%)

### 1.1 Conceitos

- **Hierarquia:** IA contém ML, que contém deep learning, e a GenAI vai além ao gerar saídas novas.
- **Rede neural:** camadas de entrada, ocultas e saída. Deep learning tem várias camadas ocultas e exige milhões de exemplos.
- **Treinamento** cria o modelo. **Inferência** gera previsões.

**Tipos de aprendizado:**

| Tipo | Dados | Técnicas e exemplos |
|---|---|---|
| Supervisionado | Rotulados | Regressão linear (valor), regressão logística (categoria), árvore de decisão |
| Não supervisionado | Sem rótulos | Clustering, regras de associação, redução de dimensionalidade |
| Por reforço | Recompensas | Agente aprende por tentativa e erro. Bom para consequências de longo prazo |

**Técnica certa:** regressão (valor numérico), classificação (categoria), clustering (grupos sem rótulos).

**Tipos de inferência (SageMaker):**

| Tipo | Quando |
|---|---|
| Real-time | Interativo, baixa latência |
| Serverless | Picos com períodos ociosos, tolera cold start |
| Assíncrona | Payload grande (até 1 GB), processamento até 1 hora |
| Batch | Grandes datasets, sem endpoint permanente |

**Tipos de dados:** rotulados e não rotulados, tabulares, séries temporais, imagem, texto, estruturados e não estruturados. [guia]

### 1.2 Casos de uso e serviços

- **Quando usar IA/ML:** apoiar decisões, escalar, automatizar.
- **Quando não usar:** custo-benefício ruim, ou quando se precisa de um resultado específico e não de uma previsão. [guia]
- **ML tradicional em vez de FM:** restrições regulatórias, necessidade de explicabilidade, limites operacionais. [guia]

| Serviço | Função |
|---|---|
| **Transcribe** | Áudio em texto |
| **Polly** | Texto em fala |
| **Translate** | Tradução de texto |
| **Comprehend** | NLP: sentimento, entidades, frases-chave, PII, idioma |
| **Lex** | Chatbots de voz e texto |
| **Rekognition** | Imagens e vídeos [geral] |
| **Textract** | Texto e dados de documentos [geral] |
| **Personalize** | Recomendações personalizadas [geral] |
| **SageMaker AI** | Construir, treinar e implantar seus modelos |

Truque de memória: **T**ranscribe = **T**alk to text. **P**olly = **P**apagaio que fala. Translate = traduz. Comprehend = **compreende** o texto. Lex = **L**ife **EX**change, conversa (chatbot).

### 1.3 Ciclo de vida e MLOps

- **Modelo em produção:** API gerenciada ou self-hosted. [guia]
- **Implantar no SageMaker:** JumpStart (pouco código), ModelBuilder (controle), CloudFormation (escala).
- **MLOps:** nível 0 (manual), nível 1 (pipeline automatizado e treinamento contínuo, com feature store), nível 2 (vários pipelines, orquestrador e model registry).
- **Monitorar e retreinar:** os dados mudam e a precisão cai.
- **Métricas técnicas:** accuracy, precision, recall, F1. [geral] **Métricas de negócio:** ROI, custo por usuário, feedback do cliente.

---

## 6. Domínio 4: Responsible AI (14%)

### 4.1 IA responsável

- **Características:** bias, fairness, inclusividade, robustez, segurança, veracidade. [guia]
- **Bias:** desequilíbrio nos dados ou no comportamento do modelo entre grupos. Vem dos dados ou do algoritmo.
- **Dataset bom:** inclusivo, diverso, curado e balanceado. [guia]
- **Overfitting** (decora o treino) e **underfitting** (simples demais). Alta variância leva a overfitting e alto bias a underfitting. [geral]
- **Detectar bias:** qualidade dos rótulos, auditorias humanas, análise por subgrupos. [guia]
- **Riscos legais da GenAI:** propriedade intelectual, saídas enviesadas, perda de confiança, risco ao usuário, alucinações. [guia]
- **Escolha de modelo responsável:** considerar impacto ambiental e sustentabilidade. [guia]

**Bedrock Guardrails** (aplica salvaguardas em entradas e saídas):

| Filtro | Faz |
|---|---|
| Content filters | Bloqueia conteúdo nocivo (Hate, Insults, Sexual, Violence, Misconduct, Prompt Attack) |
| Denied topics | Bloqueia assuntos indesejados |
| Word filters | Bloqueia palavras ou frases (ex.: concorrentes) |
| Sensitive information | Bloqueia ou mascara PII |
| Contextual grounding | Detecta alucinações em RAG |
| Automated Reasoning | Valida respostas contra regras lógicas |

### 4.2 Transparência e explicabilidade

- **Explicável:** dá para entender por que o modelo decidiu. Importa para reguladores, auditoria e confiança.
- **SageMaker Model Cards:** documentam uso pretendido, **risco (desconhecido, baixo, médio, alto)**, treino, métricas e avaliação. Têm versões imutáveis.
- **SageMaker Clarify:** explica previsões (SHAP, PDP) e detecta viés. Não aceita novos clientes, mas segue para os existentes.
- **Bedrock Model Evaluations**, modelos open source, dados e licenciamento ajudam na transparência. [guia]
- **Design centrado no humano:** feedback do usuário e transparência nas decisões. [guia]

---

## 7. Domínio 5: Segurança, compliance e governança (14%)

### 5.1 Segurança de sistemas de IA

- **Responsabilidade compartilhada:** a AWS protege a nuvem. O cliente protege o que coloca nela.
- **IAM:** menor privilégio. FMs **não** têm controle de acesso aos dados, então aplique o menor privilégio antes de colocar o dado no contexto.
- **Criptografia** em repouso e em trânsito (TLS 1.2 exigido, 1.3 recomendado no Bedrock).
- **Macie:** descobre dados sensíveis (PII, financeiros, credenciais) no S3.
- **PrivateLink:** conexão privada da VPC ao serviço, sem internet pública.
- **AgentCore Identity:** identidade e acesso dos agentes.
- **Provedores de modelo não veem** seus prompts e respostas no Bedrock.
- **Nunca** coloque dado sensível em tags ou campos de texto livre.
- **Prompt injection:** entradas que manipulam o LLM. Mitigue com autorização e filtragem antes do LLM e com Guardrails.
- **Alucinação:** grounding com RAG, validação de saída, confidence scoring. [guia]
- **PII e dados que mudam:** use RAG ou agentes na inferência, e não no treino.
- **Rastreabilidade:** data lineage, catalogação de dados e Model Cards.

### 5.2 Governança e conformidade

| Serviço | Pergunta que responde |
|---|---|
| **CloudTrail** | **Quem** fez **qual ação** (chamadas de API), em qual recurso e quando |
| **AWS Config** | Como os recursos estão configurados e se estão em **conformidade** com as regras |
| **Amazon Inspector** | Há **vulnerabilidades** em EC2, imagens ECR e Lambda? |
| **AWS Artifact** | Onde baixo os **relatórios de conformidade** da AWS (ISO, PCI, SOC)? |
| **Trusted Advisor** | Quais **recomendações** de custo, desempenho e segurança? |

**Governança de dados:** ciclo de vida, logs, residência, monitoramento, observação e retenção. [guia]

**Generative AI Security Scoping Matrix:** framework da AWS que classifica aplicações de GenAI em escopos (1 a 5), com cinco disciplinas: **governança e conformidade, legal e privacidade, gestão de risco, controles e resiliência.** Dos escopos 1 e 2 (uso de aplicações de terceiros) aos 4 e 5 (fine-tuning e treino próprio), a responsabilidade do cliente aumenta. A descrição exata de cada escopo é conhecimento geral, e vale confirmar.

**GDPR e o modelo:** a única forma totalmente eficaz de remover um dado de um modelo é apagá-lo do treino e treinar uma nova versão.

---

## 8. Armadilhas comuns (erros do histórico de estudo)

1. **Configurar vs. medir:** Top K, Top P e temperature configuram. ROUGE, BLEU e BERTScore medem texto. Custo por interação e satisfação medem negócio.
2. **ROUGE e BLEU não são métricas de negócio.**
3. **Dataset de avaliação de RAG** precisa do **ground truth**.
4. **Prompt Management** é o recurso que versiona e compara prompts. "Variantes" é só um conceito interno dele.
5. **Tom e estilo da marca** pedem avaliação com humanos, e não ajuste de parâmetros.
6. **Temperatura "baixa"** para respostas factuais, e não um valor intermediário como 0.7.
7. **CloudTrail vs. Config:** CloudTrail registra ações. Config registra configuração e conformidade.
8. **Guardrails vs. Model Cards vs. Model Evaluations:** filtrar em tempo de execução, documentar o modelo, medir o desempenho.
9. **Modelo customizado no Bedrock** exige Provisioned Throughput.
10. **Dados privados que mudam:** RAG, e não fine-tuning semanal.

---

## 9. Mnemônicos e atalhos

- **Customização, do mais barato ao mais caro:** **P**rompt, **R**AG, **F**ine-tuning, **P**ré-treino. Pense em "**P**ra **R**esolver, **F**aça **P**rimeiro o simples".
- **Os três aprendizados:** **S**upervisionado = **S**abe a resposta (rótulos). **N**ão supervisionado = **N**ão há rótulos. **R**eforço = **R**ecompensa.
- **Shots:** zero (nenhum), single (um), few (alguns).
- **RAG em quatro verbos:** dividir, vetorizar, buscar, aumentar o prompt.
- **Inferência:** Real-time (rápido), Serverless (picos), Assíncrona (grande e lento), Batch (volume sem endpoint).
- **Auditoria AWS:** **Trail** = trilha de ações. **Config** = configuração. **Inspector** = inspeciona vulnerabilidades. **Artifact** = artefatos de conformidade. **Advisor** = aconselha.
- **Agentes:** Strands **escreve**, AgentCore **executa**, MCP **conecta**.

---

## 10. Lacunas a confirmar antes da prova

Itens marcados `[geral]` ou `[guia]` que não foram lidos em página oficial da AWS:

- Definição de ROUGE, BLEU e BERTScore.
- Chain-of-thought, negative prompt e pré-treinamento (e pré-treinamento contínuo).
- Token, chunking, alucinação e context engineering.
- Accuracy, precision, recall e F1.
- Rekognition, Textract e Personalize.
- Fairness, robustez e veracidade, e overfitting e underfitting.
- Data lineage e catalogação de dados.
- Descrição de cada escopo (1 a 5) do Scoping Matrix.

Também não houve prática (quiz ou simulado) nos Domínios 1, 2, 4 e 5.

## 11. Próximos passos

1. Rever os flashcards dos cinco domínios, em sessões curtas e diárias.
2. Responder os mini-quizzes pendentes dos Domínios 1 e 2 e fazer os dos Domínios 4 e 5.
3. Fazer o simulado completo com `#exam-simulator`: 65 questões em 90 minutos.
4. Usar `#question-breakdown` para treinar eliminação de alternativas.
5. Considerar marcar a prova quando passar nos simulados com folga, por exemplo acima de 800 de 1000 em mais de uma tentativa. Esse número é uma sugestão de estudo, e não uma regra da AWS.
