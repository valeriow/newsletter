---
layout: post
title: "Radar IA — 14/12/2026, 18h"
date: 2026-12-14 18:00:00 -0300
categories: edicao
excerpt: "DeepSeek atualiza o V4.1-Flash com chamadas de ferramenta em paralelo e pesos sob MIT; Google diz que modelos da OpenAI chegam em prévia ao agente Gemini; o pacote do abc na Anthropic segue só com enunciados; a prova em Lean da hipótese de Riemann atribuída a Alpöge passa por verificadores independentes; especialistas seguem divididos sobre a prova; Nature publica estrutura humano-IA-automação para eletrocatálise de CO2."
---

*Janela pesquisada: 12 a 14/12/2026 (7 dias no tema 5). Excluídos por já cobertos: GPT-6.3 Astra e suas restrições de cibersegurança, Amazon Ergo, Gemini Agent com modelos de terceiros (09/12), anúncios de abc, Schanuel e Riemann estendida da OpenAI, e o marco legal da IA parado na Câmara. Várias fontes primárias e agências ficaram fora do alcance da sessão; onde a fonte é secundária, o item diz isso.*

## Destaques do dia

1. **DeepSeek atualiza o V4.1-Flash para agentes**: a versão 1214 traz chamadas de ferramenta em paralelo e mais controle de computador, com pesos sob licença MIT. → 1.1, 2.1
2. **Modelos da OpenAI devem entrar em prévia no agente Gemini**: segundo a cobertura, o Google diz que a prévia chega na próxima semana, junto da família Gemini 4; o nome dos modelos não foi informado. → 1.2
3. **Pacote do abc na Anthropic continua só com enunciados**: as atualizações do Quanta até 13/12 dizem que os 41 arquivos em Lean têm `sorry` no lugar das provas. → 5.1
4. **Prova em Lean da hipótese de Riemann passa por verificadores independentes**: reconstruções e dois verificadores distintos aceitaram o arquivo, mas o que isso garante é só que o enunciado em Lean foi provado. → 5.2
5. **Matemáticos seguem divididos sobre a alegação de Riemann**: sem texto legível por humanos, parte dos especialistas suspende o juízo e há críticas duras à nota de quatro páginas. → 5.3
6. **Nature publica estrutura humano-IA-automação para eletrocatálise de CO2**: artigo de 11/12 sobre acelerar a pesquisa de catalisadores; ainda sem leitura crítica dos resultados nesta edição. → 5.4

## 1. Novidades de IA agêntica

### 1.1 DeepSeek V4.1-Flash-1214 acelera agentes com chamadas de ferramenta em paralelo e mais controle de computador
**Fonte:** [The Decoder](https://the-decoder.com/deepseeks-v4-1-flash-1214-update-speeds-up-agents-with-parallel-tool-calls-and-expanded-computer-control/) (14/12)

A atualização do modelo V4.1-Flash, identificada pela data 1214, permite que o modelo dispare várias chamadas de ferramenta ao mesmo tempo, em vez de uma por vez, e amplia as ações de controle de computador. Para quem monta agentes, isso reduz o número de idas e vindas entre modelo e ferramentas e, portanto, o tempo total de tarefas com várias consultas independentes. A cobertura se baseia no que a empresa descreve; não encontrei avaliação independente do ganho de velocidade nem de qualidade. Vale testar com cargas próprias antes de adotar.

### 1.2 Google diz que modelos da OpenAI chegam em prévia ao agente Gemini na próxima semana
**Fonte:** [Futurum](https://futurumgroup.com/insights/google-gemini-agent-goes-global-can-it-win-outside-workspace/) (09/12) · [DEV Community](https://dev.to/paullovelace/googles-gemini-agent-just-went-global-and-it-runs-claude-and-openai-too-2me3) (09/12)

Contexto: o lançamento global do agente Gemini com modelos da Anthropic foi coberto em 09/12; este item trata só do desdobramento. A cobertura diz que o Google afirma que modelos da OpenAI entrarão em prévia dentro do agente na semana seguinte, ao lado da família Gemini 4, mas as fontes divergem sobre quais modelos e quem fez o anúncio. É a parte menos firme da notícia e vem de imprensa secundária, não de comunicado do Google que eu tenha podido abrir. Se confirmado, o agente passa a ser uma camada neutra de modelos, o que muda a conversa de fornecedor único para orquestração entre fornecedores.

## 2. Ferramentas e modelos open source

### 2.1 DeepSeek publica os pesos do V4.1-Flash-1214 sob licença MIT
**Fonte:** [The Decoder](https://the-decoder.com/deepseeks-v4-1-flash-1214-update-speeds-up-agents-with-parallel-tool-calls-and-expanded-computer-control/) (14/12)

Segundo a cobertura, repositório e pesos da atualização saem sob MIT, uma das licenças mais permissivas, que autoriza uso comercial e modificação sem restrições relevantes. Isso a diferencia de lançamentos com licença própria, como o debate recente em torno do Amazon Ergo. Para pós-graduandos, é um modelo agêntico que pode ser rodado e ajustado localmente. Os detalhes de tamanho e arquitetura não aparecem nas fontes que consegui consultar e devem ser conferidos na página do modelo.

## 3. IA aplicada no setor público

*Sem novidades reais nas últimas 24-48 horas. As buscas não trouxeram fatos novos e verificáveis do setor público brasileiro ou internacional; o PL 2338 segue sem data de votação na Câmara, como já registrado na edição de 13/12.*

## 4. IA aplicada em geral

*Sem novidades reais nas últimas 24-48 horas. Os negócios achados nas buscas (DatologyAI, Databricks em negociação) são anteriores à janela ou já foram cobertos.*

## 5. Ciência e descobertas com IA

### 5.1 Conjectura abc: pacote da Anthropic segue com enunciados em Lean e `sorry` no lugar das provas
**Fonte:** [Quanta Magazine, atualizações](https://www.quantamagazine.org/updates/transformation/) (13/12) · [FourWeekMBA](https://fourweekmba.com/ai-anthropic-alpoge-claims-abc-proof-41-lean-files-0-proofs/) (13/12)

Contexto: Levent Alpöge, da Anthropic, anunciou em 07/12, com Claude, resultados que incluem a conjectura abc; este item trata do desdobramento. Segundo o resumo das atualizações do Quanta e um blog secundário, em 13/12 as provas ainda não tinham sido divulgadas: os 41 arquivos trazem só os enunciados, com `sorry` (marcador do Lean para "falta a prova") onde a demonstração deveria estar. Um relato também atribui a Andrew Sutherland, do MIT, a reconstrução dos arquivos do abc em 12/12, aprovando os enunciados; outras fontes ligam o trabalho dele à prova de Riemann, então essa atribuição está inconsistente e não deve ser tomada como fato. O que continua em aberto é tudo o que importa: sem as provas, a conjectura abc não está demonstrada. Estado: anúncio do autor, sem prova publicada nem revisão independente. Papel da IA: segundo o autor, central, com orientação humana.

### 5.2 Prova em Lean da hipótese de Riemann atribuída a Alpöge passa por verificadores independentes
**Fonte:** [arXiv 2611.39024](https://arxiv.org/pdf/2611.39024) · [Quanta Magazine, atualizações](https://www.quantamagazine.org/updates/transformation/) (últimas atualizações)

Contexto: o anúncio é de 20/11 e já foi muito comentado; o item trata da verificação. Segundo as fontes, o arquivo, de dezenas de milhões de linhas, foi reconstruído por equipes independentes, com resultado idêntico, e aceito por dois verificadores escritos separadamente (nanoda e con-leche), além da reexecução dos módulos no verificador do próprio Lean; um preprint reproduz a checagem em outra arquitetura. Isso é forte evidência de que o arquivo prova o enunciado escrito em Lean. O que continua em aberto é se esse enunciado é exatamente a hipótese de Riemann e se uma prova que ninguém consegue ler inspira confiança; comparações com a definição da biblioteca Mathlib foram reportadas, mas a aceitação pela comunidade e pelo Clay Institute não existe. Estado: verificação por máquina, sem revisão por pares. Papel da IA: geração da prova pelo Claude, com orientação humana.

### 5.3 Matemáticos seguem divididos sobre a prova de Riemann: sem texto legível, parte suspende o juízo
**Fonte:** [Quanta Magazine, atualizações](https://www.quantamagazine.org/updates/transformation/) · [MACCUS](https://maccus.fr/en/riemann-hypothesis-claude/)

O Quanta registra críticas na comunidade, e um relato diz que Maksym Radziwiłł, agradecido na nota de Alpöge, teria chamado a nota de quatro páginas de conter "afirmações sem sentido". Segundo os relatos, o autor não divulgou texto legível por humanos, porque as tentativas de gerá-lo resultaram em centenas de milhares de páginas. Por isso muitos teóricos dos números aguardam. Essas reações vêm de imprensa e blogs; não vi manifestações primárias dos especialistas. Estado: alegação aceita por verificadores, contestada em sua compreensibilidade, sem consenso. Papel da IA: resultado produzido pelo Claude, com orientação humana.

### 5.4 Nature publica estrutura humano-IA-automação para acelerar a pesquisa em eletrocatálise de CO2
**Fonte:** [Nature, assunto Inteligência Artificial](https://www.nature.com/subjects/artificial-intelligence) (11/12)

A listagem da Nature traz, em 11/12, o artigo "Accelerating CO2 electrocatalysis research through a human–AI–automation framework". Só pude ver o título, não o texto; não sei, portanto, que ganhos foram demonstrados, em quais catalisadores nem quanto do trabalho coube à IA. O formato (humanos, IA e laboratório automatizado) é o mesmo que preprints recentes mostram falhar na bancada, como o AISLE coberto em 10/12, o que pede cautela até a leitura do artigo. Estado: artigo em periódico revisado por pares, conteúdo não analisado aqui. Papel da IA: ferramenta em estrutura com humanos e automação, segundo o título.
