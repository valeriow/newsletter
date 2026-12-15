---
layout: post
title: "Radar IA — 15/12/2026, 18h"
date: 2026-12-15 18:00:00 -0300
categories: edicao
excerpt: "Google lança o agente Gemini para consumidores em quatro países; dois novos textos sobre a prova em Lean da hipótese de Riemann, atribuída a Alpöge e ao Claude, chegam ao arXiv; auditoria independente levanta a dúvida sobre predicados vacuamente verdadeiros; matemáticos confirmam a compilação, mas criticam a falta de um texto legível; dia sem lançamento open source verificado; dia sem novidade confirmada no setor público e nas empresas"
---

*Janela pesquisada: 13 a 15/12/2026 (7 dias no tema 5). Excluídos por já terem sido cobertos: GPT-6.3 Astra, DeepSeek V4.1-Flash-1214, o pacote abc da Anthropic, Ai2 MolmoWeb 2 (02/12) e as rodadas de financiamento do início de dezembro. A busca desta edição teve cobertura limitada: vários sites de notícias e o arXiv não puderam ser abertos diretamente, e boa parte do que segue vem de resultados de busca; os itens indicam quando algo não foi conferido na fonte primária.*

## Destaques do dia

1. **Google lança o agente Gemini para consumidores**: o agente passa a funcionar em uma aba própria do app, com Gmail e Calendar, e inicialmente só em EUA, Canadá, Austrália e Coreia do Sul. → 1.1
2. **Riemann em Lean ganha textos de análise no arXiv**: um artigo descreve a prova atribuída a Alpöge e ao Claude como recombinação de matemática anterior; falta ainda uma explicação legível por humanos. → 5.1
3. **Auditoria questiona um predicado trivial na prova em Lean**: um artigo independente examina se um predicado vacuamente verdadeiro invalida a verificação do núcleo; os resultados da auditoria não foram conferidos aqui. → 5.2
4. **Especialistas confirmam a compilação, mas divergem sobre a compreensão**: Sutherland, do MIT, e as organizações do Lean e do Mathlib confirmam; Granville e Radziwill criticam a clareza do texto. → 5.3
5. **Dia fraco para open source**: nenhum lançamento aberto novo foi confirmado em fonte primária nas últimas 48 horas. → 2
6. **Sem novidade confirmada no setor público e nas empresas**: a busca não achou fato novo e verificável no período. → 3, 4

## 1. Novidades de IA agêntica

### 1.1 Google lança o agente Gemini para consumidores em quatro mercados
**Fonte:** [Tempo.co](https://en.tempo.co/read/2125731/google-launches-gemini-agent-similar-to-openais-dots) (14/12) · [Remio](https://www.remio.ai/articles/google-begins-its-personal-gemini-agent-launch) (14/12) · [Basic Tutorials](https://basic-tutorials.com/news/gemini-agent-googles-ai-agent-launches-in-the-gemini-app-germany-will-have-to-wait/) (14/12)

Segundo veículos secundários, o Google começou a liberar em 14/12 um agente pessoal no app Gemini, gratuito, em uma aba "Agent", com acesso a Gmail e Calendar e capacidade de ligar para lojas e restaurantes para checar disponibilidade ou fazer pedidos. A liberação inicial cobre EUA, Canadá, Austrália e Coreia do Sul, com expansão prometida para o próximo ano. O movimento é lido como resposta a Meta e OpenAI no mercado de agentes de consumo. Cautelas: não foi aberto o anúncio oficial do Google, e a busca mostrou que o recurso "Tasks" já havia sido aberto a usuários gratuitos em 17/11 (9to5Google), sem esclarecimento sobre se o novo agente o substitui; os detalhes devem ser confirmados no blog do Google. A edição de 14/12 já registrava a chegada dos modelos da OpenAI ao agente Gemini; este item trata do lançamento ao consumidor.

## 2. Ferramentas e modelos open source

*Sem novidades verificadas nas últimas 24-48 horas. Os resultados de busca citam Qwen4-35B-A3B, Amazon Ergo e outros modelos abertos, mas com datas conflitantes entre os agregadores e sem confirmação em fonte primária (Hugging Face ou blog oficial); o MolmoWeb 2, da Ai2, é de 02/12 e fica fora da janela. Preferimos não incluí-los.*

## 3. IA aplicada no setor público

*Sem novidades verificadas nas últimas 24-48 horas. A busca em português devolveu apenas material de contexto (PBIA, Núcleo de IA do MGI, Serpro), sem fato novo datado de 13 a 15/12. O marco legal da IA (PL 2338) já foi tratado na edição de 13/12.*

## 4. IA aplicada em geral

*Sem novidades verificadas nas últimas 24-48 horas. Os agregadores de financiamento trazem apenas rodadas do início de dezembro, já cobertas ou fora da janela.*

## 5. Ciência e descobertas com IA

### 5.1 Hipótese de Riemann em Lean: artigo no arXiv descreve a prova atribuída a Alpöge e ao Claude como recombinação de matemática anterior
**Fonte:** [arXiv 2612.00887](https://arxiv.org/pdf/2612.00887) (12/2026) · [arXiv 2612.09198](https://arxiv.org/pdf/2612.09198) (12/2026) · [Wikipedia](https://en.wikipedia.org/wiki/Alp%C3%B6ge's_proof_of_the_Riemann_hypothesis)

Contexto: em 20/11, Levent Alpöge, da Anthropic, anunciou uma prova da hipótese de Riemann feita com o Claude e verificada em Lean; a edição de 14/12 já tratou da verificação independente. O desdobramento novo são dois textos no arXiv sobre a prova, um deles intitulado "Recombining earlier mathematics in an AI-assisted proof", que enquadra o resultado como recombinação de ideias já existentes (um marco inicial seria descendente do argumento de Stepanov). O que foi demonstrado: o enunciado em Lean é o `RiemannHypothesis` do Mathlib, e há reportagens que citam a hipótese generalizada para funções L de Dirichlet no escopo da liberação. O que segue em aberto: um texto matemático legível por humanos, que Alpöge diz estar preparando, e o reconhecimento formal do Clay Mathematics Institute, que não ocorreu. Afirma: Alpöge e a Anthropic; os artigos são preprints, e não foi possível abrir o conteúdo deles diretamente, então esta análise se baseia nos resultados da busca. Estado de verificação: prova verificada por máquina, com compilação independente reportada; sem revisão por pares do argumento. Papel da IA: resultado com orientação humana, em que o Claude produziu grande parte do código Lean.

### 5.2 Auditoria independente examina se um predicado trivialmente verdadeiro invalida a prova em Lean de Riemann
**Fonte:** [arXiv 2611.37492](https://arxiv.org/pdf/2611.37492) (11/2026) · [Wikipedia, sobre o manuscrito de J. L. Nielsen](https://en.wikipedia.org/wiki/Alp%C3%B6ge's_proof_of_the_Riemann_hypothesis) (12/2026)

Um artigo de auditoria independente pergunta se um predicado trivialmente verdadeiro invalida uma prova checada pelo núcleo do Lean, e um manuscrito de J. L. Nielsen, segundo o resumo da busca, sustenta que a prova seria inválida por testemunhas geométricas e de reticulado vacuamente verdadeiras na formalização. O ponto técnico é geral: o núcleo do Lean confere que a conclusão decorre das premissas, mas não que as premissas sejam significativas. O que isso mostra: é uma contestação, não uma refutação; não encontramos resposta do Lean FRO nem veredito dos autores, e não conseguimos abrir os textos para ler as conclusões da auditoria. A contestação conflita com as verificações que apontam o enunciado como idêntico ao do Mathlib, de modo que o caso permanece em disputa. Estado de verificação: preprints não revisados, com alegações opostas. Papel da IA: o objeto contestado é uma prova produzida com o Claude; a auditoria é feita por humanos com ferramentas.

### 5.3 Matemáticos confirmam a compilação do Lean, mas divergem sobre a compreensão da prova de Riemann
**Fonte:** [Scientific American](https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/) · [OfficeChai](https://officechai.com/ai/how-mathematicians-have-reacted-to-claimed-riemann-hypothesis-proof-by-anthropics-levent-alpoge/)

Os resultados da busca indicam que Andrew Sutherland, do MIT, compilou os 175.187 módulos da liberação, e que o Lean FRO e a Mathlib Initiative divulgaram uma declaração conjunta de confiança em 21/11. Sutherland disse que a chance de algo suspeito é "aproximadamente zero". Em contraponto, Andrew Granville e Maksym Radziwill criticaram a falta de clareza do documento e de compreensão humana da prova, e Alessandro Masullo divulgou um rascunho humano e incompleto de prova da versão generalizada. Os dois pontos ficam em aberto: a aceitação plena, por especialistas que leram e absorveram o argumento, e a conciliação com as objeções do item 5.2. As datas exatas dessas manifestações não foram conferidas; o item registra o estado atual do debate, sem novo veredito. Estado de verificação: verificação por máquina e declarações de especialistas; sem revisão por pares. Papel da IA: com orientação humana.
