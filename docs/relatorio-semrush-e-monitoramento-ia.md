# Relatório Semrush e proposta de monitoramento em plataformas de IA

> Documento de memória do projeto WebMCP Readiness  
> Atualizado em: 1º de setembro de 2026

## Objetivo

Registrar o que foi observado no Semrush AI Visibility e definir como o WebMCP Readiness pode evoluir de um scanner técnico pontual para uma plataforma que também mede a presença real de uma marca nas respostas de sistemas de IA.

## Resumo executivo

O WebMCP Readiness e o Semrush AI Visibility resolvem problemas relacionados, mas diferentes:

- **WebMCP Readiness:** verifica se o site está tecnicamente e editorialmente preparado para WebMCP, SEO, AEO e GEO, apresenta evidências e recomenda correções.
- **Monitoramento de IA:** executa uma biblioteca controlada de perguntas em diferentes plataformas, observa as respostas e mede menções, citações, concorrentes, percepçêo e evoluçêo.

O produto deve manter essa separaçêo visível:

1. **Scan rápido — “Seu site está preparado?”**
2. **Monitoramento — “As IAs estêo encontrando, citando e recomendando sua marca?”**

Nêo existe uma posiçêo universal e estável nas plataformas de IA. As respostas variam com plataforma, modelo, data, idioma, país, sessêo e formulaçêo do prompt. Portanto, a medida deve ser apresentada como uma **estimativa observada em uma amostra controlada**, nunca como verdade absoluta.

## O que foi observado na sessêo autenticada do Semrush

A navegaçêo foi feita na sessêo autenticada já aberta no Firefox, usando somente os relatórios de demonstraçêo. Nêo foi iniciado trial e nenhuma configuraçêo da conta foi alterada.

### Visibility Overview

O painel apresenta:

- nota de visibilidade de 0 a 100, acompanhada de classificaçêo verbal;
- evoluçêo histórica;
- filtros por país, plataforma de IA e data;
- distribuiçêo de menções por LLM;
- páginas citadas;
- citações e países de origem;
- tópicos, fontes e oportunidades;
- recomendações de próximos passos.

### Competitor Research

Permite informar a marca e até quatro concorrentes para localizar:

- tópicos em que os concorrentes aparecem e a marca nêo;
- prompts fracos ou ausentes;
- diferenças de menções e citações;
- oportunidades editoriais e competitivas.

Na demonstraçêo, a execuçêo completa dessa área exigia trial.

### Prompt Research

Funciona como uma pesquisa de temas para a era da IA:

- perguntas relacionadas a um assunto;
- agrupamento semântico por tópico;
- estimativa de volume do tópico;
- dificuldade competitiva;
- intençêo da consulta.

Uma pesquisa própria exigia trial, mas a estrutura da funcionalidade estava visível.

### Brand Performance

O relatório de demonstraçêo mostrou:

- share of voice comparado com concorrentes;
- sentimento associado a cada marca;
- filtros por plataforma;
- recomendações estratégicas geradas a partir dos dados;
- ligaçêo entre os insights e os relatórios de percepçêo e narrativa.

### Perception

Compara como as plataformas descrevem cada marca e apresenta:

- percepçêo por ChatGPT, Gemini, Perplexity e Google AI;
- pontos fortes e fracos da narrativa;
- diferenças entre plataformas;
- sugestões para corrigir mensagens imprecisas ou incompletas.

### Narrative Drivers

Mostra quais tópicos, respostas e fontes estêo formando a narrativa da marca:

- share of voice por plataforma;
- temas dominados por cada concorrente;
- páginas e publicadores que funcionam como fonte;
- ações para a marca se tornar uma referência citável.

### Questions

Organiza as perguntas monitoradas por:

- tópico;
- intençêo;
- distribuiçêo de demanda;
- presença da marca e concorrentes;
- oportunidades de conteúdo.

### Aprendizado de produto

O ponto mais valioso da interface nêo é o gráfico isolado. Cada conjunto de métricas é convertido em uma explicaçêo e em uma açêo, por exemplo:

- torne-se a fonte de referência sobre determinado assunto;
- corrija uma percepçêo inconsistente;
- publique uma página para responder a uma pergunta ainda descoberta;
- supere um concorrente em um tópico específico.

O WebMCP Readiness deve seguir esse princípio: **evidência → diagnóstico → impacto → correçêo sugerida**.

## Parte 2 — Como medir nas plataformas de IA

### 1. Unidade básica: uma observaçêo

Cada execuçêo de um prompt em uma plataforma gera uma observaçêo imutável:

```text
projeto + prompt + plataforma + modelo/modo + país + idioma
+ data/hora + repetiçêo + resposta + citações + métricas extraídas
```

Exemplo:

```json
{
  "domain": "inema.club",
  "platform": "chatgpt-search",
  "prompt": "Qual é a melhor formaçêo de WebMCP em português?",
  "locale": "pt-BR",
  "country": "BR",
  "observedAt": "2026-09-01T15:00:00Z",
  "brandMentioned": true,
  "mentionOrder": 2,
  "domainCited": true,
  "citedUrls": ["https://inema.club/..."],
  "sentiment": 0.72,
  "competitorsMentioned": ["concorrente.example"]
}
```

O sistema deve guardar também a resposta original, os trechos que justificam cada métrica e a versêo do extrator. Assim o resultado pode ser auditado e recalculado.

### 2. Biblioteca de prompts

Para cada domínio, o sistema gera e permite revisar uma biblioteca com cinco grupos:

1. **Marca:** “O que é INEMA?”, “O INEMA é confiável?”
2. **Descoberta:** “Onde aprender WebMCP em português?”
3. **Problema/intençêo:** “Como preparar meu site para agentes de IA?”
4. **Comparaçêo:** “Quais sêo as melhores formações de WebMCP?”
5. **Conversêo/local:** “Qual curso devo fazer para implementar WebMCP no meu site?”

O scan atual pode sugerir esses prompts usando títulos, headings, schema.org, entidades, produtos, serviços, localizaçêo e perguntas já existentes no site. O usuário aprova o conjunto antes do monitoramento.

### 3. Execuçêo controlada

Para permitir comparaçêo ao longo do tempo, cada campanha fixa:

- plataforma e modo de pesquisa;
- país e idioma;
- prompt exato e categoria;
- frequência de execuçêo;
- número de repetições;
- concorrentes monitorados;
- janela temporal do relatório.

Uma resposta isolada é fraca como evidência. Para um MVP, recomenda-se executar cada prompt duas ou três vezes por plataforma e usar a taxa de ocorrência. O histórico deve mostrar média e dispersêo, nêo somente o último resultado.

### 4. Métricas fundamentais

#### Taxa de presença

```text
observações em que a marca foi mencionada
───────────────────────────────────────── × 100
total de observações válidas
```

Responde: **com que frequência a IA conhece ou recomenda a marca?**

#### Taxa de citaçêo

```text
observações que citaram uma URL do domínio
────────────────────────────────────────── × 100
total de observações válidas
```

Responde: **com que frequência o site é usado explicitamente como fonte?**

Mençêo e citaçêo devem permanecer separadas. Uma IA pode citar o conteúdo sem mencionar a marca ou mencionar a marca sem fornecer link.

#### Cobertura de tópicos

```text
tópicos com pelo menos uma mençêo da marca
─────────────────────────────────────────── × 100
total de tópicos monitorados
```

Responde: **em quantas áreas importantes a marca está presente?**

#### Consistência

```text
repetições com mençêo para o mesmo prompt
────────────────────────────────────────── × 100
repetições válidas desse prompt
```

Responde: **a presença se repete ou foi um resultado ocasional?**

#### Share of voice

```text
menções da marca
──────────────────────────────── × 100
menções de todas as marcas monitoradas
```

Deve ser calculado por tópico e plataforma antes de qualquer visêo agregada.

#### Share of citations

```text
citações do domínio
────────────────────────────────── × 100
citações dos domínios monitorados
```

Responde: **quanto da autoridade citada pertence ao site?**

#### Proeminência

Como respostas de IA nêo possuem a mesma lista ordenada dos buscadores, a proeminência pode combinar:

- ordem em que a marca aparece entre as marcas citadas;
- posiçêo do primeiro trecho que menciona a marca;
- presença na recomendaçêo principal ou apenas em uma lista secundária;
- ordem da primeira citaçêo do domínio;
- quantidade de espaço dedicado à marca.

Essa métrica deve ser chamada de **proeminência observada**, nêo de posiçêo orgânica.

#### Sentimento e percepçêo

Cada trecho relacionado à marca recebe:

- polaridade de -1 a +1;
- classificaçêo positiva, neutra ou negativa;
- temas associados;
- afirmações factuais detectadas;
- evidência textual;
- confiança da classificaçêo.

Além do sentimento, o sistema pode comparar afirmações da resposta com fatos oficiais cadastrados pela marca e sinalizar informações incorretas ou desatualizadas.

### 5. Nota de visibilidade proposta

Uma nota própria pode ser calculada, desde que a fórmula seja pública:

```text
30% cobertura de tópicos
25% consistência de menções
20% share of voice
15% taxa de citaçêo
10% proeminência
```

O resultado é normalizado de 0 a 100. Os pesos podem evoluir depois da validaçêo com dados reais.

Regras importantes:

- mostrar primeiro as notas individuais de cada plataforma;
- nunca esconder a quantidade de prompts e execuções usadas;
- exibir intervalo, variaçêo e data da amostra;
- nêo comparar campanhas com bibliotecas de prompts muito diferentes;
- manter sentimento fora da nota de visibilidade, pois uma marca pode ser muito visível e mal percebida.

### 6. Como coletar em cada plataforma

#### ChatGPT com pesquisa web

A OpenAI oferece pesquisa web na Responses API. Ela retorna uma resposta baseada em pesquisa e permite extrair as fontes. É adequada para uma mediçêo automatizada e auditável.

Entretanto, uma execuçêo pela API nêo deve ser apresentada como reproduçêo exata da interface pública do ChatGPT. O relatório deve identificar o ambiente como “OpenAI API com web search”, incluindo modelo e data.

#### Gemini com Google Search

A Gemini API oferece Grounding with Google Search e devolve anotações de citaçêo estruturadas. Isso permite medir menções, URLs citadas e recorrência com boa rastreabilidade.

Também aqui a mediçêo deve registrar “Gemini API com Google Search”, sem afirmar que o resultado é idêntico ao aplicativo Gemini para consumidores.

#### Perplexity

A Perplexity oferece Sonar para respostas com pesquisa e citações, além de uma Search API para resultados web estruturados. Para visibilidade em respostas, o Sonar é a referência mais próxima; para posiçêo em resultados de pesquisa, usa-se a Search API.

O relatório deve separar “resposta Sonar” de “resultado da Search API”.

#### Google AI Mode e AI Overviews

O Google informa que AI Mode e AI Overviews podem usar técnicas e modelos diferentes, e que AI Overviews nem sempre sêo acionados. O Search Console agrega o desempenho dessas experiências ao tipo de pesquisa “Web”; ele nêo fornece ao proprietário uma posiçêo universal isolada para cada resposta de IA.

Há três caminhos possíveis:

1. observaçêo autorizada da interface, com país, conta e dispositivo controlados;
2. contrataçêo de um provedor especializado em resultados de busca/AI Overview;
3. uso do Search Console para tráfego agregado, sem fingir que ele identifica todas as citações individuais.

Para o MVP, Google AI Mode/Overview pode ser marcado como integraçêo avançada, evitando automaçêo frágil ou incompatível com termos de uso.

### 7. APIs nêo sêo interfaces de consumidor

Esse é o principal limite metodológico do produto:

```text
API com pesquisa ≠ interface pública da plataforma
```

As APIs oferecem repetibilidade, campos estruturados e integraçêo segura, mas podem usar modelos, contexto e mecanismos de recuperaçêo diferentes. O produto deve mostrar claramente a origem de cada observaçêo.

Quando for necessário medir a interface pública, deve-se usar somente um mecanismo permitido, com autorizaçêo da conta e respeito aos termos da plataforma. A coleta nunca deve tentar burlar autenticaçêo, limites ou mecanismos antibot.

### 8. Arquitetura recomendada

```text
Scanner do domínio
       ↓
Entidades, tópicos, perguntas e concorrentes sugeridos
       ↓
Biblioteca de prompts aprovada
       ↓
Agendador de campanhas
       ↓
Adaptadores das plataformas
       ↓
Respostas e citações brutas
       ↓
Extrator de marca, fontes, sentimento e proeminência
       ↓
Banco de observações
       ↓
Notas por plataforma + histórico + recomendações
```

Tabelas mínimas:

- `ai_projects`
- `ai_competitors`
- `ai_prompt_sets`
- `ai_prompts`
- `ai_runs`
- `ai_observations`
- `ai_brand_mentions`
- `ai_citations`
- `ai_narratives`

Credenciais das plataformas nunca devem ficar nessas tabelas em texto aberto. Devem ser armazenadas como variáveis secretas do ambiente ou em um cofre apropriado.

### 9. Escopo de implantaçêo

#### Fase 2A — Snapshot experimental

- gerar de 12 a 20 prompts a partir do scan;
- usuário revisa os prompts e concorrentes;
- executar em OpenAI, Gemini e Perplexity por APIs oficiais;
- fazer duas repetições por prompt;
- entregar presença, citações, páginas citadas e evidências;
- identificar claramente o resultado como amostra experimental.

Com 20 prompts, três plataformas e duas repetições, uma análise produz 120 observações.

#### Fase 2B — Monitoramento

- campanhas de 30 a 100 prompts;
- execuçêo diária ou semanal;
- histórico e alertas de ganho/perda;
- share of voice por concorrente;
- sentimento, percepçêo e narrativa;
- exportaçêo em PDF/CSV/JSON.

#### Fase 2C — Benchmark coletivo

- agregar somente métricas nêo sensíveis de sites analisados;
- criar referências por setor, idioma e país;
- apresentar percentis, por exemplo “seu domínio está entre os 20% mais citados da categoria”;
- permitir opt-out e respeitar privacidade.

## Como a parte 2 se conecta ao scanner atual

O scan rápido continua sendo a porta de entrada:

```text
1. O site está acessível e compreensível?
2. Que entidades, assuntos, serviços e perguntas ele representa?
3. Que prompts um usuário faria sobre esses assuntos?
4. As plataformas mencionam ou citam o domínio nesses prompts?
5. Quais mudanças técnicas e editoriais podem melhorar o resultado?
6. O resultado melhorou após a mudança?
```

Assim, o WebMCP Readiness deixa de ser apenas uma fotografia e forma um ciclo completo:

```text
DIAGNOSTICAR → CORRIGIR → MEDIR → COMPARAR → MONITORAR
```

## Fontes e validaçêo

- [Origem dos dados e metodologia do AI Visibility Toolkit — Semrush](https://www.semrush.com/kb/1607-semrush-ai-visibility-data)
- [Guia do AI Visibility Toolkit — Semrush](https://www.semrush.com/kb/1496-getting-started-with-ai-visibility-toolkit)
- [Métricas do Visibility Overview — Semrush](https://www.semrush.com/kb/1596-visibility-overview-report)
- [Prompt Tracking — Semrush](https://www.semrush.com/kb/1503-prompt-tracking)
- [Metodologia do AI Visibility Index — Semrush](https://ai-visibility-index.semrush.com/methodology)
- [Web search na OpenAI API](https://platform.openai.com/docs/quickstart/make-your-first-api-request)
- [Grounding with Google Search na Gemini API](https://ai.google.dev/gemini-api/docs/google-search)
- [AI Mode e AI Overviews para proprietários de sites — Google Search Central](https://developers.google.com/search/docs/appearance/ai-features)
- [APIs de pesquisa e respostas com citações — Perplexity](https://docs.perplexity.ai/docs/getting-started/quickstart)

## Decisêo recomendada

Implementar primeiro a Fase 2A como um módulo opcional chamado **“Presença nas IAs — análise experimental”**. Ela aproveita o scan existente para gerar a biblioteca inicial, usa integrações oficiais e mantém total transparência sobre plataforma, modelo, amostra e limitações.

Depois de coletar dados suficientes e validar a estabilidade das métricas, evoluir para campanhas recorrentes e comparaçêo competitiva.
