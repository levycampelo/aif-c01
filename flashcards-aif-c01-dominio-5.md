# Flashcards AIF-C01: Domínio 5, Security, Compliance, and Governance for AI Solutions (14%)

Formato: `Pergunta :: Resposta` (importável no Anki ou Quizlet, ou para colar em notas).

Legenda das fontes:
- Sem marca: confirmado na documentação oficial da AWS lida nesta sessão.
- `[guia]`: o termo aparece no guia oficial da prova, mas a definição não foi lida em página da AWS.
- `[geral]`: definição de conhecimento geral. Confirmar na fonte oficial antes da prova.

Fontes:
- Guia do domínio: https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01-domain5.html
- Proteção de dados no Bedrock: https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html
- Bedrock Guardrails: https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html
- AgentCore: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html
- Macie: https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html
- PrivateLink: https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html
- Generative AI Security Scoping Matrix: https://aws.amazon.com/ai/generative-ai/security/scoping-matrix/
- CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
- AWS Config: https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html
- Amazon Inspector: https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html
- AWS Artifact: https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html
- Trusted Advisor: https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html
- Model Cards: https://docs.aws.amazon.com/sagemaker/latest/dg/model-cards.html

---

## Task 5.1: Proteção de sistemas de IA

### Serviços e recursos de segurança

```
Quais serviços e recursos protegem sistemas de IA (guia)? :: IAM (roles, políticas e permissões), criptografia, Amazon Macie, AWS PrivateLink, modelo de responsabilidade compartilhada, AgentCore Identity, Policy no AgentCore e Bedrock Guardrails. [guia]
Como funciona o modelo de responsabilidade compartilhada? :: A AWS protege a infraestrutura global da nuvem. O cliente mantém o controle do seu conteúdo e da configuração de segurança dos serviços que usa.
Recomendações de proteção de dados no Bedrock? :: Usar MFA, SSL/TLS (exige TLS 1.2, recomenda 1.3), registrar atividade com CloudTrail, usar soluções de criptografia da AWS e serviços como o Macie.
Dado sensível em tags ou campos de texto livre? :: Nunca. Esses campos podem aparecer em logs de cobrança e de diagnóstico.
Os provedores de modelo veem os prompts e as respostas dos clientes no Bedrock? :: Não. Os modelos rodam em contas de implantação operadas pelo serviço Bedrock, sem acesso dos provedores aos logs, prompts e respostas.
O que é o Amazon Macie? :: Serviço de segurança de dados que descobre dados sensíveis (com ML e pattern matching) e dá visibilidade aos riscos de segurança do Amazon S3.
O que o Macie detecta? :: PII, informações financeiras e credenciais, com identificadores gerenciados e identificadores customizados (regex).
O que o Macie gera? :: Findings, que podem apontar dados sensíveis em objetos do S3 ou problemas em buckets, como um bucket que ficou público.
Quando usar o Macie em IA? :: Para descobrir dados sensíveis no S3 antes de usá-los em treinamento ou RAG. [geral]
O que é o AWS PrivateLink? :: Conecta sua VPC a serviços de forma privada, como se estivessem na VPC, sem internet gateway, NAT, IP público, Direct Connect ou VPN.
Para que usar o PrivateLink com o Bedrock? :: Manter o tráfego entre a VPC e o Bedrock fora da internet pública.
O que é o AgentCore Identity? :: Gerencia identidade, acesso e autenticação dos agentes, compatível com provedores de identidade existentes.
Qual a função do IAM em IA? :: Controlar quem acessa modelos, dados e serviços, com o princípio do menor privilégio.
Por que o controle de acesso é crítico em GenAI? :: Os FMs não têm conceito de controle de acesso aos dados no modelo ou fornecidos na inferência. É preciso aplicar menor privilégio antes de adicionar o dado ao contexto.
Como autenticar e autorizar usuários de uma aplicação com GenAI? :: Com soluções de identidade, como Amazon Cognito ou IAM Identity Center, ajustando o acesso por função, atributos e comunidades de usuários.
```

### Ameaças, privacidade e alucinação

```
O que é prompt injection? :: Ataque que manipula as respostas do LLM com entradas criadas para esse fim, podendo levar a vazamento de dados ou acesso não autorizado. Equivale a uma injeção tradicional, como SQL.
Como mitigar prompt injection? :: Aplicar autorização refinada e filtragem de dados antes de chegar ao LLM, e usar o Bedrock Guardrails.
Riscos de segurança e privacidade em IA? :: Prompt injection, vazamento de dados, toxicidade, ameaças à aplicação e à infraestrutura. [guia]
Controles de segurança para IA? :: Criptografia em repouso e em trânsito, filtro e validação de saída e logs de auditoria das interações com IA. [guia]
Como detectar e reduzir alucinação? :: Grounding com RAG, validação de saída e confidence scoring. [guia]
Qual recurso do Guardrails detecta alucinação? :: Contextual grounding check e verificações de Automated Reasoning.
Como lidar com PII em modelos? :: Evitar PII no treinamento. Para dados como PII ou transacionais que mudam, adicioná-los na inferência por RAG ou agentes, e não no modelo.
O que é data lineage? :: Documenta a origem e o caminho dos dados. [guia] Definição: [geral]
O que é catalogação de dados? :: Inventariar e descrever os dados disponíveis. [geral]
Como os SageMaker Model Cards ajudam na rastreabilidade? :: Documentam treinamento, dados e avaliação, apoiando auditoria e governança.
Boas práticas de engenharia de dados segura? :: Avaliar a qualidade dos dados, tecnologias que preservam a privacidade, controle de acesso e integridade dos dados. [guia]
```

---

## Task 5.2: Governança e conformidade

### Serviços de governança

```
Quais serviços ajudam em governança e conformidade (guia)? :: AWS Config, Amazon Inspector, AWS Artifact, AWS CloudTrail e AWS Trusted Advisor. [guia]
O que é o AWS CloudTrail? :: Registra ações de usuários, roles e serviços (console, CLI, SDKs e APIs) como eventos, para auditoria, governança e conformidade.
Como o CloudTrail grava eventos? :: Por Event history (90 dias de eventos de gerenciamento), CloudTrail Lake e trails (entregues no S3).
O que o CloudTrail responde? :: Quem ou o quê fez qual ação, em qual recurso e quando.
O que é o AWS Config? :: Dá uma visão detalhada da configuração dos recursos da conta, de como se relacionam e de como mudaram ao longo do tempo.
Para que servem as regras do AWS Config? :: Avaliar se os recursos cumprem as condições definidas. Os que violam a regra são marcados como não conformes, com notificação.
Para que serve o histórico do Config na auditoria? :: Demonstrar conformidade com o histórico de configurações dos recursos.
Qual a diferença entre CloudTrail e Config? :: CloudTrail registra as ações (quem fez o quê). Config registra o estado e as mudanças de configuração dos recursos.
O que é o Amazon Inspector? :: Serviço de gerenciamento de vulnerabilidades que descobre workloads e faz varreduras contínuas por vulnerabilidades de software e exposição de rede.
O que o Inspector escaneia? :: Instâncias EC2, imagens de contêiner no ECR e funções Lambda.
O que é o AWS Artifact? :: Portal para baixar sob demanda documentos de segurança e conformidade da AWS (relatórios ISO, PCI, SOC e certificações) e para gerenciar acordos com a AWS.
O Artifact tem custo? :: Não. Documentos e acordos são gratuitos.
O que o Artifact comprova? :: A conformidade da infraestrutura AWS. O cliente continua responsável por documentar a conformidade da própria empresa.
O que é o AWS Trusted Advisor? :: Inspeciona o ambiente e recomenda ações para economizar, melhorar disponibilidade e desempenho, ou fechar lacunas de segurança.
Qual serviço fornece relatórios de conformidade para auditores? :: AWS Artifact.
Qual serviço registra chamadas de API para auditoria? :: AWS CloudTrail.
Qual serviço avalia a conformidade das configurações de recursos? :: AWS Config.
Qual serviço procura vulnerabilidades em EC2, ECR e Lambda? :: Amazon Inspector.
Qual serviço dá recomendações de custo, desempenho e segurança? :: AWS Trusted Advisor.
```

### Estratégias e frameworks

```
Estratégias de governança de dados? :: Ciclo de vida, logs, residência, monitoramento, observação e retenção dos dados. [guia]
Processos de governança? :: Políticas, cadência de revisão, estratégias de revisão, frameworks como o Generative AI Security Scoping Matrix, padrões de transparência e treinamento das equipes. [guia]
O que é o Generative AI Security Scoping Matrix? :: Framework da AWS que classifica aplicações de GenAI em escopos (1 a 5) e orienta governança e conformidade, aspectos legais e de privacidade, gestão de risco, controles e resiliência.
Quais as cinco disciplinas de segurança do Scoping Matrix? :: Governança e conformidade, legal e privacidade, gestão de risco, controles e resiliência.
O que muda do Escopo 1 ao 5? :: Do uso de aplicações de terceiros até construir e treinar o próprio modelo, o que aumenta a responsabilidade do cliente. Escopos 1 e 2 usam serviços de terceiros, 3 usa um modelo pré-treinado, 4 faz fine-tuning e 5 treina o próprio modelo. [geral]
O que priorizar nos Escopos 1 e 2? :: Cumprir os termos de serviço, licenciamento e soberania de dados. No Escopo 1, usar dados públicos e não proprietários, porque o provedor pode usar os dados enviados.
Como usar dados próprios sem fine-tuning no Escopo 3? :: Com RAG, Knowledge Bases e Agents.
O que fazer com o modelo treinado em dados sensíveis (Escopos 4 e 5)? :: Classificá-lo no nível mais alto de sensibilidade dos dados de treino e restringir a inferência a usuários autorizados nesse nível.
Qual o risco do direito ao esquecimento (GDPR) para modelos? :: A única forma totalmente eficaz de remover um dado do modelo é apagá-lo do conjunto de treino e treinar uma nova versão, o que pode ser caro.
O que a AWS recomenda para a resiliência de apps com GenAI? :: Timeouts adequados, backoff e retries, circuit breaker, alta disponibilidade em bancos vetoriais e checkpoints no treinamento.
```

---

## Pontos a reforçar

- CloudTrail (ações: quem fez o quê) vs. Config (configuração e conformidade dos recursos) vs. Inspector (vulnerabilidades) vs. Artifact (relatórios de conformidade) vs. Trusted Advisor (recomendações).
- Macie descobre dados sensíveis no S3. Guardrails filtra conteúdo e mascara PII em tempo de execução.
- PrivateLink mantém o tráfego fora da internet pública.
- Prompt injection é mitigado com autorização e filtragem de dados antes do LLM, mais Guardrails.
- Responsabilidade compartilhada: a AWS protege a nuvem, o cliente protege o que coloca nela.
