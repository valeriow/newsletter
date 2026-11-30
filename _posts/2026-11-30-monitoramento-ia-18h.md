---
layout: post
title: "Radar IA — 30/11/2026, 18h"
date: 2026-11-30 18:00:00 -0300
categories: edicao
excerpt: "Dia fraco nos temas 1 a 4, sem anúncio verificado nas últimas 48 horas; plataforma Left to Solve diz ter resolvido 2.616 problemas abertos com agentes de IA, mas sem fonte primária localizada; rastreador de problemas de Erdős tem contagens contestadas; desdobramentos de Riemann e Navier–Stokes já cobertos nas edições anteriores"
---

*Janela pesquisada: 28 a 30/11/2026 para os temas 1 a 4 e 24 a 30/11/2026 para o tema 5. Nos temas 1 a 4 não encontramos fonte primária datada das últimas 48 horas; as notícias vistas sem data, só em agregadores ou com data antiga ficaram de fora (detalhes em cada tema). Excluídos por já terem sido cobertos: a certificação Lean da prova de Riemann, o preprint sobre Navier–Stokes e a prova atribuída ao GPT-6.2 Astra sobre o palpite de Erdős de 1987. Ressalva técnica: nesta execução alguns sites (sebastianraschka.com e explainx.ai) não puderam ser abertos, por isso os itens do tema 5 se apoiam em fontes secundárias, e isso aparece em cada item.*

## Destaques do dia

1. **Dia fraco nos temas 1 a 4**: as buscas de agentes, open source, setor público e IA em empresas não acharam anúncio datado das últimas 48 horas com fonte primária, e nada foi preenchido com conteúdo fraco.
2. **Plataforma Left to Solve diz ter resolvido 2.616 problemas abertos com agentes de IA**: a maior parte é de tarefas rotineiras ou de bases de sequências numéricas, e não localizamos artigo nem repositório primário com esse nome. → 5.1
3. **Alegação de prova em Lean de uma questão de Erdős e Graham, de 1979, aparece só em fontes secundárias**: ainda não há artigo lido nem checagem por especialistas. → 5.1
4. **Rastreador de problemas de Erdős conta 339 resolvidos, mas os totais virais são contestados**: contagens que saltam de 909 para mais de 1.300 em poucas horas não são comparáveis entre si. → 5.2
5. **Parte dos problemas "resolvidos" por IA pode ser de baixa visibilidade, não de dificuldade**: a informação vem de um resumo de busca que citou um estudo do DeepMind, cuja fonte não localizamos. → 5.1, 5.2
6. **Riemann, Navier–Stokes e o GPT-6.2 Astra sem desdobramento novo nesta janela**: as verificações já aparecem nas edições de 23 a 29/11 e não foram repetidas.

## 1. Novidades de IA agêntica

*Nenhuma novidade verificada nas últimas 24 a 48 horas. As buscas trouxeram menções a um sistema de três agentes da Anthropic para revisar e aprovar pull requests (sem data e só em um agregador), a parceria da Anthropic com a Accenture (sem data localizada) e o agente "dots", da OpenAI (a página aponta data incompatível com novembro). Nenhum desses itens foi publicado: falta fonte primária com data confirmada.*

## 2. Ferramentas e modelos open source

*Nenhum lançamento verificado nas últimas 48 horas. Os resultados encontrados sobre Ollama, vLLM, llama.cpp e modelos como Muse Spark Open e MiMo-V2.5 não tinham data confirmável dentro da janela; as páginas de releases oficiais (GitHub do vLLM, do llama.cpp e do Ollama) devem ser conferidas antes de qualquer cobertura. Não incluímos esses itens.*

## 3. IA aplicada no setor público

*Nenhuma novidade verificada nas últimas 48 horas no Brasil ou no exterior. Ficaram de fora dois itens: a Portaria MGI nº 3.485/2026, de abril, que já é notícia antiga, e uma portaria da Receita Federal que institui política interna de IA, cuja data de publicação não apareceu na busca. Vale consultar o Diário Oficial da União para confirmar a data antes de tratá-la como novidade.*

## 4. IA aplicada em geral

*Nenhuma novidade verificada nas últimas 48 horas. Algumas notícias sobre alianças e rodadas de investimento apareceram sem data (por exemplo, parcerias da Anthropic com Accenture e KPMG com a Microsoft, e uma rodada da Factory), por isso não entraram. Quando houver fonte primária com data dentro da janela, o tema volta a ser publicado.*

## 5. Ciência e descobertas com IA

### 5.1 Plataforma Left to Solve afirma ter resolvido 2.616 problemas abertos com agentes de IA; resultados ainda sem checagem independente
**Fonte:** [WorldAttention](https://worldattention.com/stories/left-to-solve-ai-mathematical-problem-solving-initiative-november-2026-204117947d) (29/11) · [ExplainX](https://explainx.ai/blog/left-to-solve-ai-agents-open-math-lean-erdos-november-2026) (29/11, não aberto nesta execução)

Segundo os dois textos, uma iniciativa chamada Left to Solve teria colocado cerca de 300 agentes de IA para tentar resolver 2.616 problemas matemáticos em aberto, em três dias, com provas em Lean. A maior parte seria de tarefas rotineiras ou de problemas derivados da base OEIS, de sequências de números, e algumas provas responderiam a versões mal enunciadas dos problemas. Um dos resultados citados seria uma resposta, em Lean, a uma pergunta de Erdős e Graham de 1979 sobre colorações do plano, descrita como possivelmente a primeira prova desse tipo. O que foi demonstrado, se confirmado, é uma quantidade grande de resoluções formalizadas, mas a importância de cada uma varia muito, e não sabemos quais são centrais. Quem afirma é a própria iniciativa, por meio de textos de divulgação; não localizamos repositório, artigo ou página oficial com esse nome, e a busca encontrou outras plataformas parecidas, como EinsteinArena e Prove2Me, mas nenhuma com esse nome. Estado de verificação: anúncio sem revisão por pares e sem checagem independente. Papel da IA: resolução autônoma pelos agentes, com validação pela verificação formal do Lean, que, como lembra a própria literatura, aceita declarações fechadas com `sorry` e por isso não basta sozinha. Em aberto: quais provas estão de fato completas e quais enunciados foram formalizados corretamente.

### 5.2 Rastreador de problemas de Erdős mostra 339 resolvidos, mas as contagens virais estão contestadas
**Fonte:** [Erdős Problem a Day](https://erdosproblemaday.com/) (status de 26/11, consultado na busca)

O rastreador comunitário dos problemas de Erdős registrava, em 26/11, 339 problemas provados, 144 refutados, 104 resolvidos de outras formas e 616 em aberto, com 323 soluções verificadas por máquina, sobre um total de 1.221 problemas. A soma das categorias dá 1.203, e não 1.221, o que indica que a contagem exata precisa ser conferida no próprio site. Há também um registro de que o problema #625 foi marcado como resolvido em Lean em 16/11. As contagens virais, que saltaram de 909 para mais de 1.300 em poucas horas, não são comparáveis entre si, porque misturam problemas difíceis com problemas de baixa visibilidade e resultados já conhecidos na literatura. Quem mantém a base são voluntários e a comunidade, não um órgão oficial. Estado de verificação: a parte formal (Lean) é verificada por máquina, mas a relevância de cada resultado depende de revisão matemática humana, que é o que está faltando para a maioria. Papel da IA: em vários casos, a IA gerou a prova, em outros apenas ajudou a encontrar a estratégia ou a formalizar. Em aberto: quantos desses resultados são novos de fato e não a redescoberta de algo já publicado.
