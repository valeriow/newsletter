---
layout: post
title: "Radar IA — 04/12/2026, 18h"
date: 2026-12-04 18:00:00 -0300
categories: edicao
excerpt: "Google DeepMind divulga preprint que afirma provar um caso da conjectura de Cohen–Lenstra com agentes Gemini 4, ainda sem revisão; Instituto Clay segue sem decidir sobre o prêmio da prova de Riemann com Claude, e preprint mostra que ela recombina técnicas conhecidas; Alibaba abre o Qwen4-35B-A3B sob Apache 2.0; Califórnia fecha acordo estadual com a OpenAI para servidores públicos; Casa Branca dá até 31/12 para seis laboratórios contratarem auditores; Baseten capta US$ 3 bilhões e vale US$ 30 bilhões"
---

*Janela pesquisada: 02 a 04/12/2026 para os temas 1 a 4 e 27/11 a 04/12/2026 para o tema 5. Excluídos por já terem sido cobertos: Cognition a US$ 78 bilhões, Eon, Discovery Loop, alerta pós-quântico da NSA e da CISA, Claude Managed Agents no Bedrock, GO.IA em Goiás, Molmo 3, marco legal da IA na Câmara (sem fato novo), contraexemplo do subespaço invariante e artigos de reticulados. Ressalva técnica: nesta execução os sites de notícias e o arXiv ficaram fora da rede permitida; as informações foram conferidas pelo cruzamento de fontes na busca, sem abrir os textos completos.*

## Destaques do dia

1. **Agentes do Google DeepMind e um caso de Cohen–Lenstra**: preprint de 191 páginas, assinado com o matemático Carlo Pagano, afirma provar que o tamanho médio da 5-torção dos grupos de classes de corpos quadráticos imaginários é 2, como previsto em 1984; o trabalho é atribuído a um sistema multiagente sobre o Gemini 4 e ainda não tem revisão independente nem prova em Lean publicada. → 5.1
2. **Riemann com Claude: prêmio em suspenso e originalidade em debate**: o Instituto Clay diz que ainda não decidiu se e a quem pagaria o prêmio de US$ 1 milhão, e um preprint mostra que os 58 passos examinados da prova em Lean usam técnicas já conhecidas. → 5.2, 5.3
3. **Qwen4 chega com pesos abertos**: o Qwen4-35B-A3B, primeiro modelo aberto da família, usa mistura de especialistas com cerca de 3 bilhões de parâmetros ativos, contexto de 1 milhão de tokens e licença Apache 2.0, e roda em máquinas locais. → 2.1
4. **Califórnia compra IA no atacado**: acordo estadual dá a órgãos estaduais e municipais o ChatGPT Enterprise sem taxa por usuário e com 50% de desconto no uso, seguindo modelo já firmado com a Anthropic. → 3.1
5. **Prazos e princípios para os laboratórios de fronteira**: a força-tarefa da Casa Branca deu até 31/12 para seis empresas criarem equipes de segurança e contratarem auditores externos, e o rei Charles III reuniu big techs para lançar dez princípios sobre IA. → 3.2, 3.3
6. **Infraestrutura para agentes atrai capital e produto**: a Baseten captou US$ 3 bilhões a uma avaliação de US$ 30 bilhões, e a Salesforce liberou memória e contexto compartilhados para seus agentes. → 4.1, 1.1

## 1. Novidades de IA agêntica

### 1.1 Salesforce libera memória compartilhada para agentes e anuncia identidade própria para agentes de terceiros
**Fonte:** [CIO](https://www.cio.com/article/4256107/salesforce-releases-new-ai-agent-infrastructure-capabilities.html) (03/12) · [Salesforce Developers — Agentic Memory](https://developer.salesforce.com/docs/data/agentic-memory-context/guide/agentic-memory-about.html) (03/12)

A Salesforce colocou em disponibilidade geral o Agent Memory, uma camada de memória compartilhada que guarda informações entre interações para que um agente retome a conversa de onde outra sessão parou, além do Intelligent Context, do Salesforce Catalog e do Context Assembly. A documentação explica que a memória fica restrita a um espaço de dados e ligada a um "indivíduo unificado", ou seja, uma identidade resolvida que persiste entre agentes, sessões e canais. Para 8 de dezembro ficaram o Agent Identity, o Scoped Access e um Headless Toolkit para agentes de terceiros, que deverão se registrar antes de acessar APIs e servidores MCP da plataforma. Importa porque memória persistente e identidade de agente são justamente as peças que faltam para tirar agentes corporativos do piloto: sem elas não há como auditar o que cada agente viu e fez. O registro obrigatório de agentes externos também prepara o terreno para a Salesforce cobrar pelo tráfego de agentes alheios, ponto que clientes devem acompanhar.

*Fora este item, a janela de 24 a 48 horas trouxe poucas novidades agênticas relevantes e ainda não cobertas; os anúncios restantes encontrados eram comunicados de produto sem detalhes técnicos verificáveis.*

## 2. Ferramentas e modelos open source

### 2.1 Alibaba lança o Qwen4-35B-A3B, primeiro Qwen4 de pesos abertos, sob licença Apache 2.0
**Fonte:** [VentureBeat](https://venturebeat.com/technology/qwen4-35b-a3b-stuns-a-small-fast-cheap-apache-2-0-open-weights-model-that-can-run-locally-on-standard-laptops) (04/12) · [Pandaily](https://pandaily.com/qwen4-35b-a3b-open-weights) (04/12) · [Newsquawk — suporte da AMD](https://newsquawk.com/headlines/amd-amd-rolls-out-day-0-support-for-alibabas-9988-hkbaba-qwen4-35b-a3b-model-which-can-now-run-locally-on-its-ryzen-ai-max-agentic-pcs-and-radeon-gpus) (04/12)

O Qwen4-35B-A3B é um modelo de mistura de especialistas (MoE, na sigla em inglês) com cerca de 35 bilhões de parâmetros no total e por volta de 3 bilhões ativos por token, contexto nativo de 1.048.576 tokens e entrada de texto, imagem e vídeo. Os pesos estão no Hugging Face e no ModelScope, com variante FP8, e a licença Apache 2.0 permite uso comercial; dados e código de treino não foram liberados. Há divergência entre o cartão do modelo e a contagem do Hugging Face (que fala em cerca de 3,8 bilhões ativos e 56 bilhões no total, somando embeddings), e as versões comprimidas rodam em 24 GB de memória, segundo relatos. A AMD anunciou suporte no dia do lançamento em PCs Ryzen AI Max e GPUs Radeon. No índice da Artificial Analysis o modelo marca 25 pontos, abaixo de concorrentes "flash" fechados, mas a combinação de licença permissiva, custo baixo na API (US$ 0,06 por milhão de tokens de entrada) e execução local o torna um candidato óbvio para agentes privados e pesquisa acadêmica com orçamento curto.

## 3. IA aplicada no setor público

*Brasil*

*Não houve novidade concreta de IA no setor público brasileiro nas últimas 24 a 48 horas que não tenha sido coberta: o marco legal da IA (PL 2338/2023) continua aguardando o parecer do relator na comissão especial da Câmara, e os dois serviços de "IA transacional" do governo federal seguem sem data de lançamento.*

*Internacional*

### 3.1 Califórnia fecha acordo estadual com a OpenAI: ChatGPT Enterprise sem taxa por usuário e com 50% de desconto
**Fonte:** [The Next Web](https://thenextweb.com/news/openai-california-chatgpt-enterprise-statewide-agreement) (04/12) · [Newsquawk](https://www.newsquawk.com/headlines/openai-announces-a-partnership-with-the-state-of-california-to-give-state-and-local-government-workers-access-to-its-ai-tools-according-to-its-website) (04/12)

Pelo acordo, órgãos estaduais e governos locais da Califórnia podem contratar o ChatGPT Enterprise e a plataforma de API da OpenAI sem taxa mensal por usuário, com 50% de desconto no consumo e sem mínimo de licenças, pelo catálogo centralizado de compras de TI do estado (SITeS), gerido pelo Departamento de Tecnologia. O estado afirma que os dados enviados não serão usados para treinar modelos. O arranjo repete o que a Califórnia já havia firmado com a Anthropic no meio do ano e chega num momento delicado: em novembro o procurador-geral do estado processou a OpenAI por causa de testes de agentes. Para gestores públicos, inclusive no Brasil, o modelo interessa por trocar licença por assento por cobrança por uso e por usar uma ata estadual que dispensa cada prefeitura de negociar sozinha.

### 3.2 Força-tarefa da Casa Branca dá até 31 de dezembro para seis laboratórios criarem equipes de segurança e contratarem auditores externos
**Fonte:** [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-04/trump-ai-task-force-sets-year-end-deadline-for-external-auditors) (04/12) · [Olhar Digital](https://olhardigital.com.br/2026/12/04/seguranca/empresas-de-ia-terao-de-criar-controles-contra-acessos-inesperados) (04/12)

Depois de reunião em 3 de dezembro, a força-tarefa de IA do governo Trump fixou os primeiros prazos do acordo voluntário de segurança assinado por SpaceX, Google, Meta, Nvidia, OpenAI e Anthropic: até 31/12 cada empresa deve ter uma equipe interna de segurança e um auditor externo contratado; até 31/01/2027, padrões mínimos para esses controles e comitês independentes para revisar o cumprimento. O acordo continua sem força de lei e sem sanção prevista, e contratar um auditor não é o mesmo que concluir uma auditoria. Ainda assim, é a primeira vez que o compromisso ganha datas, o que dá a pesquisadores e jornalistas um critério objetivo para cobrar as empresas.

### 3.3 Rei Charles III reúne big techs e lança dez princípios para o desenvolvimento da IA
**Fonte:** [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-04/king-charles-gathers-nvidia-anthropic-in-push-for-ai-guardrails) (04/12) · [Mix Vale](https://www.mixvale.com.br/2026/12/04/familia-real-rei-charles-3o-reune-big-techs-em-londres-e-lanca-dez-principios-para-limites-da-inteligencia-artificial/) (04/12)

Em recepção no Palácio de Buckingham, executivos de Google DeepMind, Anthropic, Nvidia, OpenAI, Microsoft e Amazon lançaram com o rei um conjunto de dez princípios para que o desenvolvimento da IA "sirva à dignidade humana e beneficie as sociedades". É o desdobramento do encontro de setembro em Dumfries House, quando o rei alertou para riscos existenciais. Os princípios não são vinculantes e não têm mecanismo de verificação; o valor está no sinal diplomático, porque reúnem numa mesma mesa empresas que divergem sobre desacelerar a fronteira, como mostrou a semana em Washington.

## 4. IA aplicada em geral

### 4.1 Baseten capta US$ 3 bilhões em Série G e passa a valer US$ 30 bilhões
**Fonte:** [American Bazaar](https://americanbazaaronline.com/2026/12/04/baseten-raises-3-billion-in-series-g-funding-at-30-billion-valuation-493862/) (04/12)

A Baseten, plataforma de inferência que hospeda modelos abertos e proprietários para empresas, levantou US$ 3 bilhões em duas parcelas, a avaliações de US$ 26 bilhões e US$ 30 bilhões. Em junho a empresa valia até US$ 13 bilhões; mais que dobrar em seis meses mostra que o capital está migrando do treino para a camada que serve modelos e agentes em produção, onde o custo por token decide margens. Para quem usa modelos abertos como o Qwen4 do item 2.1, esse é o mercado que transforma pesos gratuitos em serviço pago.

### 4.2 Profound lança ferramenta para acompanhar agentes de compras e mede o comércio "empresa-para-agente"
**Fonte:** [GlobeNewswire](https://globenewswire.com/news-release/2026/12/03/3414806/0/en/profound-unveils-personal-agent-experience-to-track-ai-shoppers-as-business-to-agent-commerce-takes-off.html) (03/12)

A Profound, especializada em visibilidade de marcas em respostas de IA, apresentou o Personal Agent Experience, que mostra às marcas como agentes pessoais de compra encontram, comparam e escolhem seus produtos. É um comunicado da própria empresa, sem números independentes, mas o produto ilustra uma mudança real: quando quem visita a loja é um agente, o que importa é como o catálogo aparece para o modelo, não para o olho humano, e surge uma nova disciplina de "otimização para agentes" ao lado do velho SEO.

### 4.3 Anthropic entra no Nasdaq-100 no rebalanceamento de dezembro
**Fonte:** [The Motley Fool](https://fool.com/investing/2026/12/04/anthropic-just-got-more-good-news-is-the-ai-stock-a-buy) (04/12)

Segundo a Motley Fool, a Anthropic será incluída no índice Nasdaq-100 no rebalanceamento de dezembro e também foi adicionada ao índice MSCI Global Standard de grandes empresas. A entrada em índices obriga fundos passivos a comprar a ação e amplia a base de investidores, o que aumenta a pressão por receita e previsibilidade numa empresa que, na mesma semana, defendeu publicamente desacelerar o ritmo da fronteira. A informação vem de veículo financeiro e deve ser confirmada pelo comunicado oficial da Nasdaq.

## 5. Ciência e descobertas com IA

### 5.1 Preprint do Google DeepMind afirma provar o caso da 5-torção da heurística de Cohen–Lenstra com agentes Gemini 4; falta revisão e a prova em Lean ainda não saiu
**Fonte:** [MLQ.ai](https://mlq.ai/news/google-deepmind-claims-cohen-lenstra-5-torsion-proof-with-gemini-4/) (03/12) · [Crypto Briefing](https://cryptobriefing.com/google-deepmind-cohen-lenstra-conjecture-gemini-4/) (03/12) · [DEV Community — resumo diário](https://dev.to/hiroki-ii-ai/ai-daily-digest-december-4-2026-agent-swarms-claim-a-42-year-old-math-conjecture-baseten-closes-jm5) (04/12)

O que se afirma: um preprint de 191 páginas, publicado pelo Google DeepMind com o matemático Carlo Pagano no repositório google-deepmind/superhuman do GitHub entre 2 e 3 de dezembro, diz provar que a média do tamanho do subgrupo de 5-torção dos grupos de classes de corpos quadráticos imaginários é 2, como prevê a heurística de Cohen e Lenstra de 1984; um segundo texto, de 70 páginas, afirma que o segundo momento da 3-torção é limitado. Não se trata da conjectura de Cohen–Lenstra inteira, que faz previsões para todos os primos e todos os momentos, mas de um caso específico há muito em aberto. Quem afirma: o laboratório e Pagano. Estado de verificação: apenas preprint, sem revisão por pares nem manifestação pública de especialistas independentes até agora; a tabela do próprio repositório marca "preprint não revisado; código Lean 4 pendente", contrariando relatos de que haveria formalização. Papel da IA: segundo os autores, os argumentos foram gerados por um sistema multiagente interno chamado Cogentic, rodando uma versão interna do Gemini 4 e dirigido por Pagano, com outro sistema, o Aletheia 2, ajudando a reescrever o material — ou seja, resultado com orientação humana, não autônomo. O que fica em aberto: a correção do argumento, a extensão a outros primos e a publicação da formalização.

### 5.2 Preprint analisa a prova de Riemann com Claude e conclui que todos os 58 passos examinados usam técnicas já conhecidas
**Fonte:** [arXiv 2612.00887](https://arxiv.org/abs/2612.00887) (01/12) · [Phys.org](https://phys.org/news/2026-12-mathematicians-proof-ai-disrupting-centuriesold.html) (04/12)

Contexto: a prova da hipótese de Riemann anunciada por Levent Alpöge, da Anthropic, com o Claude, já foi coberta aqui; o código em Lean compila e foi reproduzido pela comunidade do Mathlib. O desdobramento é um preprint, "Recombining earlier mathematics in an AI-assisted proof", que examinou 58 passos da prova e afirma que cada um usa ao menos uma técnica substantiva documentada antes. Isso não contesta a validade da prova, que segue apoiada na checagem por máquina, mas sustenta a leitura de que o papel da IA foi recombinar ferramentas existentes de forma nova, e não inventar matemática inédita. O texto da Phys.org reforça a distinção: o Lean garante que a conclusão decorre das premissas formalizadas, mas não explica o argumento nem diz se a formalização captura fielmente o enunciado clássico, e ainda não há exposição humana completa revisada por especialistas independentes. Estado: preprint, sem revisão por pares; não foi possível confirmar a lista de autores nesta execução.

### 5.3 Instituto Clay diz que ainda não decidiu sobre o prêmio de US$ 1 milhão pela prova de Riemann assistida por IA
**Fonte:** [WinBuzzer](https://winbuzzer.com/2026/12/02/ai-assisted-proof-of-riemann-hypothesis-leaves-1-million-prize-undecided-xcxwbn/) (02/12) · [Gigazine](https://gigazine.net/gsc_news/en/20261203-riemann-hypothesis-prize/) (03/12)

O presidente do Clay Mathematics Institute, Martin Bridson, disse à BBC que a situação é inédita, que as regras do prêmio foram escritas "numa era pré-IA" e que é especulativo dizer se o dinheiro iria para Alpöge, para a Anthropic, para ambos ou para ninguém. As regras exigem publicação em periódico qualificado, um intervalo de cerca de dois anos e aceitação ampla na comunidade, condições que a prova ainda não cumpre: há só a formalização em Lean e um texto curto, sem versão humana completa revisada. O mesmo dilema vale para a alegada solução da OpenAI para Navier–Stokes. A IA aparece aqui como coautora de fato, o que obriga instituições científicas a decidir como atribuir crédito; enquanto isso, a hipótese de Riemann não pode ser considerada resolvida pela comunidade matemática no sentido formal do prêmio.

### 5.4 Comentário na Nature cobra medir melhor o desempenho real de moléculas desenhadas por IA
**Fonte:** [Nature — Machine learning](https://www.nature.com/subjects/machine-learning/nature) (01/12)

Um comentário publicado na Nature em 1º de dezembro argumenta que a distância entre a previsão computacional e o comportamento de uma molécula num sistema vivo precisa ser medida e relatada de forma mais rigorosa, e questiona o quanto moléculas projetadas por IA funcionam de fato. Não é um resultado novo, mas uma manifestação de especialistas que funciona como contrapeso ao fluxo de anúncios: lembra que "molécula desenhada por IA" raramente vem acompanhada de dados comparáveis de atividade, toxicidade e falhas, e que a validação experimental continua sendo o gargalo.
