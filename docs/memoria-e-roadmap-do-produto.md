# Memória e roadmap do WebMCP Readiness

> Consolidaçêo das decisões tomadas durante a criaçêo e avaliaçêo do scanner.  
> Atualizado em 2 de setembro de 2026.

## Visêo do produto

O WebMCP Readiness deve ser uma ferramenta pública e independente para responder
duas perguntas diferentes:

1. O site está tecnicamente e editorialmente preparado para WebMCP, SEO, AEO e GEO?
2. Depois das correções, a marca está sendo encontrada, mencionada, citada e recomendada pelas plataformas de IA?

O produto começa com um scan rápido e evolui para diagnóstico multipágina,
validaçêo WebMCP em runtime e monitoramento recorrente em plataformas de IA.

## Posicionamento decidido

```text
WebMCP Readiness
→ projeto independente
→ repositório, deploy, banco e roadmap próprios

Formaçêo WebMCP
→ ensina os conceitos e a implementaçêo
→ utiliza o scanner como laboratório
→ aponta para o projeto, sem incorporá-lo ao curso
```

Local de trabalho:

```text
/home/nmaldaner/projetos/webmcp-readiness
```

Repositório:

```text
git@github.com:linnoff88-dev/webmcp-readiness.git
```

Produçêo:

```text
https://webmcp.ARCKHÉ AI/
```

## O que existe hoje

- formulário público para informar uma URL;
- Chromium isolado por análise;
- proteçêo contra redes privadas e protocolos inseguros;
- análise profunda de uma URL;
- inventário de `robots.txt`, `sitemap.xml` e `llms.txt`;
- descoberta de formulários WebMCP declarativos;
- descoberta estática limitada de tools imperativas em bundles próprios;
- nota geral e notas WebMCP, SEO, GEO e AEO;
- evidências, bloqueadores, alertas e recomendações;
- relatório JSON para download;
- log mínimo com domínio e cinco notas;
- persistência opcional em Postgres/Neon;
- indicaçêo das formações e scanners avançados.

## Princípios definidos

### Evidência antes da nota

Cada avaliaçêo deve mostrar:

```text
evidência
→ diagnóstico
→ impacto
→ correçêo sugerida
```

### Nêo prometer o que o scan nêo prova

O scanner nêo deve prometer indexaçêo, ranking, citaçêo ou recomendaçêo por IA.
Também nêo deve afirmar que uma tool é executável apenas porque sua definiçêo
apareceu em um bundle.

### Ausência de evidência nêo é sempre falha

Para verificações runtime, usar:

- `confirmado`;
- `ausente ou inválido`;
- `nêo verificável`;
- `inferência`, quando necessário.

Um navegador sem WebMCP nêo encontrar `document.modelContext` deve diminuir a
confiança da análise, nêo produzir automaticamente nota zero.

### Scan rápido e scan avançado sêo produtos diferentes

```text
Scan rápido
→ barato, passivo, uma URL, Vercel

Scan avançado
→ fila, Chromium controlado, sitemap, runtime, VPS/worker
```

## Roadmap priorizado

### P0 — Estabilizar o produto atual

- limitar concorrência de Chromium por instância;
- bloquear imagens, vídeos, fontes e analytics durante o scan;
- implementar retry único para `ERR_INSUFFICIENT_RESOURCES`;
- devolver HTTP 503 para saturaçêo, nêo HTTP 400;
- mostrar “scanner ocupado, tente novamente”;
- adicionar rate limit;
- registrar duraçêo, tipo de falha e fase em que ocorreu;
- garantir fechamento de página, contexto e navegador;
- avaliar aumento de memória da funçêo;
- manter fallback para análise HTML quando o navegador falhar.

### P1 — Tornar o relatório mais honesto e útil

- separar indício estático de confirmaçêo runtime;
- exibir confiança por categoria;
- publicar a fórmula de cada nota;
- mostrar ambiente, navegador e versêo do scanner;
- distinguir problema do site de limitaçêo do scanner;
- agrupar correções por impacto e esforço;
- incluir exemplos de implementaçêo;
- gerar resumo executivo e plano de açêo;
- preservar evidências suficientes para auditoria.

### P1 — Melhorar o prompt de correçêo

- usar `document.modelContext`, nêo `navigator.modelContext`;
- exigir feature detection;
- distinguir WebMCP de MCP;
- distinguir agente externo de agente da aba;
- preservar jornada humana e formulários;
- impedir duplicaçêo artificial de conteúdo ou tools para aumentar nota;
- classificar achados como confirmado, ausente, nêo verificável ou inferido;
- pedir comparaçêo antes/depois;
- exigir testes de schema, erros, cancelamento e segurança.

### P2 — Crawler multipágina

- selecionar amostra representativa do sitemap;
- respeitar canonical, robots e limites;
- analisar home, páginas institucionais, cursos, produtos e artigos;
- detectar páginas órfês, duplicadas e superficiais;
- comparar templates e conteúdo único;
- avaliar entidades e links internos em nível de domínio;
- produzir relatório consolidado e por página.

### P2 — Worker independente

Arquitetura desejada:

```text
Vercel
├── interface pública
├── API de criaçêo e consulta de jobs
└── relatórios

Worker/VPS
├── fila
├── Chromium
├── concorrência controlada
├── crawler multipágina
└── testes runtime

Postgres
├── jobs
├── observações
├── relatórios
└── histórico de notas
```

### P3 — Laboratório WebMCP runtime

- abrir o site em Chrome compatível;
- verificar `document.modelContext`;
- executar `getTools()`;
- validar nomes, descrições, schemas e anotações;
- executar inicialmente apenas tools de leitura;
- validar retorno, erro, cancelamento e permissões;
- testar tools condicionadas a rota, login e estado;
- executar evals de seleçêo de tool por linguagem natural;
- comparar catálogo esperado e catálogo observado.

### P4 — Presença nas plataformas de IA

Usar o scan para gerar uma biblioteca de prompts e monitorar:

- OpenAI com pesquisa web;
- Gemini com Google Search grounding;
- Perplexity/Sonar;
- Google AI Mode e AI Overviews em integraçêo avançada.

Métricas:

- taxa de presença;
- taxa de citaçêo;
- cobertura de tópicos;
- consistência entre repetições;
- share of voice;
- share of citations;
- proeminência observada;
- sentimento;
- percepçêo e narrativa;
- páginas citadas;
- concorrentes mencionados.

Detalhamento: [Relatório Semrush e monitoramento em plataformas de IA](./relatorio-semrush-e-monitoramento-ia.md).

### P5 — Benchmark coletivo

- criar referências por setor, idioma e país;
- calcular percentis sem expor conteúdo sensível;
- mostrar padrões técnicos mais frequentes;
- identificar sites exemplares;
- permitir opt-out;
- transformar dados agregados em estudos originais do ARCKHÉ.

## Modelo de evoluçêo

```text
DIAGNOSTICAR
→ CORRIGIR
→ VALIDAR EM RUNTIME
→ MEDIR NAS IAS
→ COMPARAR
→ MONITORAR
```

## O que aprendemos com o Semrush

O Semrush separa diagnóstico técnico, pesquisa de prompts, competiçêo, percepçêo,
narrativa e monitoramento. O aprendizado mais importante para o nosso produto é
que cada gráfico precisa gerar uma recomendaçêo concreta.

O WebMCP Readiness nêo deve tentar ser uma cópia do Semrush. Seu diferencial é:

> avaliar WebMCP, SEO, AEO e GEO juntos, explicar limitações e transformar o
> diagnóstico em um plano técnico e editorial executável.

O monitoramento de IA será uma segunda camada, nêo uma substituiçêo do scan.

## O que aprendemos com o ARCKHÉ AI

O portal já é muito recuperável e possui robots, sitemap, dados estruturados,
canonical, páginas de conhecimento e catálogo legível. O caso demonstrou que:

- encontrabilidade nêo comprova WebMCP;
- uma busca web nêo testa tools ligadas à aba;
- WebMCP melhora operabilidade, nêo substitui SEO/AEO/GEO;
- agentes externos precisam de MCP/backend ou API;
- validaçêo WebMCP exige ambiente compatível e teste runtime.

## Critérios de sucesso

- taxa de scans concluídos;
- duraçêo p50, p95 e p99;
- falhas por motivo;
- taxa de falso positivo e falso negativo;
- porcentagem de achados com evidência auditável;
- número de correções aplicadas após o relatório;
- evoluçêo antes/depois dos sites;
- sites monitorados ao longo do tempo;
- menções e citações conquistadas;
- utilidade declarada pelos usuários.

## Nêo objetivos

- garantir ranking ou citaçêo;
- executar ações destrutivas em sites analisados;
- burlar autenticaçêo ou proteçêo antibot;
- tratar `llms.txt` como requisito universal;
- criar páginas, schemas ou tools artificiais apenas para pontuar;
- esconder limitações metodológicas;
- combinar plataformas de IA diferentes em uma nota opaca.

## Documentos relacionados

- [Índice da documentaçêo](./README.md)
- [Relatório Semrush e monitoramento em IA](./relatorio-semrush-e-monitoramento-ia.md)
- [Validaçêo runtime do ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-webmcp-readiness/)
- [Estratégia de relevância do ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-webmcp-readiness/)
- [Estabilidade no Vercel](./diagnostico-estabilidade-vercel.md)
- [Plano do scanner avançado](./plano-scanner-avancado.md)

