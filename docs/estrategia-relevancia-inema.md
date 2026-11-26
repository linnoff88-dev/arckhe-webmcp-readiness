# Estratégia — tornar o INEMA.club mais relevante para busca e IA

> Análise baseada na home, catálogo, páginas de curso, área de conhecimento,
> robots, sitemap e dados estruturados observados em setembro de 2026.

## Diagnóstico resumido

O INEMA.club já está forte em encontrabilidade e estrutura técnica. O próximo
salto é deixar de ser apenas recuperável e tornar-se uma fonte confiável,
citável e recomendável.

| Dimensêo | Avaliaçêo atual |
|---|---|
| Encontrabilidade | Forte |
| Rastreamento e indexabilidade | Forte |
| Dados estruturados | Boa base |
| Identidade da organizaçêo | Boa base, com inconsistências a corrigir |
| Profundidade das páginas de curso | Insuficiente |
| Conteúdo original e demonstrável | Grande oportunidade |
| Autoridade externa | Precisa ser fortalecida |
| Operabilidade WebMCP | Implementaçêo indicada; runtime ainda precisa ser validado |

## Pontos fortes observados

- `robots.txt` permite crawlers relevantes;
- sitemap geral e sitemap de cursos;
- canonical;
- RSS;
- HTML com conteúdo visível;
- `EducationalOrganization`, `Course`, `BreadcrumbList` e `FAQPage`;
- autoria e datas;
- área de conhecimento;
- desambiguaçêo entre INEMA.club e o órgêo ambiental;
- catálogo amplo e legível;
- endpoint de Origin Trial WebMCP carregado no portal;
- tools encontradas estaticamente pelo scanner.

## Prioridade 1 — páginas de curso completas

As páginas atuais funcionam como fichas de encaminhamento. Cada curso deve ter:

- público-alvo;
- pré-requisitos;
- carga horária;
- módulos e aulas;
- resultados de aprendizagem;
- projeto final;
- tecnologias;
- nível justificado;
- gratuidade, preço ou condiçêo de acesso;
- exemplos e demonstrações;
- autor e experiência relacionada;
- data e histórico de atualizaçêo;
- relaçêo com a trilha anterior e seguinte;
- perguntas específicas, nêo genéricas.

A página do portal deve ser autossuficiente, mesmo quando o curso completo estiver
em uma aplicaçêo GitHub Pages.

## Prioridade 2 — consolidar páginas superficiais

Auditar as páginas `faq-*` e unir variações semelhantes em guias completos. Evitar
uma página curta para cada formulaçêo de busca.

Exemplo de consolidaçêo:

```text
Guia para aprender agentes de IA em português
├── iniciante
├── gratuito
├── sem programaçêo
├── com programaçêo
├── ferramentas
├── projetos
└── trilha recomendada
```

## Prioridade 3 — conteúdo exclusivo

Publicar informaçêo que somente o INEMA pode produzir:

- casos reais de implementaçêo;
- erros e decisões técnicas;
- projetos de alunos;
- benchmarks;
- dados agregados do WebMCP Readiness;
- comparações antes/depois;
- laboratórios com código;
- vídeos com transcriçêo;
- metodologia própria;
- pesquisas sobre formaçêo em IA no Brasil.

Ideias de estudos:

```text
Analisamos 500 sites brasileiros: quantos estêo prontos para agentes?
```

```text
Implementamos WebMCP no INEMA.club: arquitetura, falhas e resultados.
```

## Prioridade 4 — identidade consistente

- escolher a denominaçêo principal da marca;
- confirmar o LinkedIn oficial de Nei Maldaner;
- remover textos públicos marcados como pendentes;
- manter uma descriçêo institucional única;
- explicar claramente INEMA.club, INEMA.pro e INEMA.VIP;
- consolidar `sameAs`;
- publicar contato, responsabilidade editorial e política de atualizaçêo;
- alinhar site, GitHub, YouTube e redes sociais.

## Prioridade 5 — hubs de formaçêo

Criar páginas centrais para WebMCP, agentes, Claude Code, Codex, automaçêo e
outras áreas principais. Cada hub deve explicar progressêo, cursos, resultados,
pré-requisitos, projetos e próximos passos.

## Prioridade 6 — validaçêo externa legítima

- fazer os repositórios apontarem para páginas canônicas do portal;
- conectar vídeos, eventos, cursos e autor;
- incentivar projetos e relatos verificáveis de alunos;
- participar de publicações, entrevistas e comunidades relevantes;
- buscar menções editoriais reais, nêo links artificiais.

## Prioridade 7 — medir o resultado

- Search Console;
- relatório de recursos generativos do Google, quando disponível na propriedade;
- tráfego originado por plataformas de IA;
- páginas citadas;
- prompts com presença da marca;
- share of voice e concorrentes;
- conversêo de artigo para curso, comunidade ou assinatura;
- evoluçêo antes/depois de cada melhoria.

## Papel do WebMCP

WebMCP nêo torna automaticamente o portal mais relevante para uma busca web. Ele
torna a página mais operável quando um agente compatível está presente na aba.

```text
Conteúdo e reputaçêo
→ encontrabilidade, citaçêo e recomendaçêo

WebMCP
→ descoberta e execuçêo de capacidades da página
```

Para agentes externos, considerar também MCP de backend ou API persistente.

## Resultado desejado

```text
Hoje
→ “A IA encontrou um curso do INEMA.”

Objetivo
→ “A IA reconhece o INEMA.club como uma das principais fontes brasileiras
   de formaçêo prática em inteligência artificial e recomenda a página certa.”
```

