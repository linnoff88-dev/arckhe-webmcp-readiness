# WebMCP Readiness

Scanner passivo que abre um site pÃºblico em Chromium descartÃ¡vel e entrega um diagnÃ³stico rÃ¡pido de WebMCP, SEO, GEO e AEO, acompanhado de evidÃªncias, correÃ§Ãµes priorizadas e caminhos de aprofundamento.

## Posicionamento

O WebMCP Readiness Ã© um **projeto independente** do ecossistema INEMA. Ele tem
repositÃ³rio, implantaÃ§Ã£o, banco, documentaÃ§Ã£o e ciclo de evoluÃ§Ã£o prÃ³prios.

A FormaÃ§Ã£o WebMCP pode utilizÃ¡-lo como laboratÃ³rio e indicar seus relatÃ³rios,
mas o scanner nÃ£o faz parte do cÃ³digo ou do ciclo de publicaÃ§Ã£o dos cursos.
Essa separaÃ§Ã£o permite corrigir, testar e publicar o produto sem depender de uma
nova versÃ£o da formaÃ§Ã£o.

## O que analisa

- **WebMCP:** ferramentas declarativas e imperativas, descoberta estÃ¡tica limitada
  em scripts prÃ³prios, schemas, mutaÃ§Ãµes, confirmaÃ§Ã£o humana, cancelamento,
  fallback, Origin Trial, `Origin-Agent-Cluster` e permissÃµes;
- **SEO:** indexabilidade, title, description, canonical, headings, imagens, links, Open Graph e JSON-LD;
- **GEO:** identidade da entidade, conteÃºdo substancial, autoria, atualizaÃ§Ã£o, evidÃªncias e descoberta pÃºblica;
- **AEO:** perguntas reais, respostas diretas, definiÃ§Ãµes, listas, tabelas e conteÃºdo extraÃ­vel;
- **arquivos pÃºblicos:** `robots.txt`, `sitemap.xml` e `llms.txt`.

O scan aprofunda apenas a URL informada. O sitemap Ã© inventariado, mas suas
pÃ¡ginas nÃ£o sÃ£o rastreadas nesta modalidade. O scanner nÃ£o executa ferramentas
WebMCP. Ferramentas encontradas em bundles sÃ£o marcadas como descoberta estÃ¡tica:
isso comprova que hÃ¡ uma definiÃ§Ã£o legÃ­vel, nÃ£o que ela esteja registrada ou
executÃ¡vel no navegador de todo visitante. O scanner nÃ£o promete indexaÃ§Ã£o,
ranking ou citaÃ§Ã£o por IA.

## RelatÃ³rio

O schema v2 inclui:

- nota geral e quatro notas independentes;
- evidÃªncias aprovadas, alertas e bloqueadores;
- atÃ© 12 correÃ§Ãµes priorizadas;
- cursos recomendados no INEMA.CLUB e INEMA PRO;
- prÃ³ximos scanners avanÃ§ados, identificados como planejados nas fases Builder, Integrator, Agent Developer e Expert;
- exportaÃ§Ã£o integral em JSON.

## DocumentaÃ§Ã£o e roadmap

As pesquisas, decisÃµes e propostas de evoluÃ§Ã£o estÃ£o organizadas na
[base de conhecimento do projeto](./docs/README.md). Ela inclui:

- memÃ³ria e roadmap consolidado;
- estudo do Semrush AI Visibility;
- proposta de monitoramento em plataformas de IA;
- validaÃ§Ã£o runtime WebMCP;
- estratÃ©gia de relevÃ¢ncia do INEMA.club;
- diagnÃ³stico de estabilidade no Vercel;
- plano do scanner avanÃ§ado e prompts reutilizÃ¡veis.

## Log mÃ­nimo de anÃ¡lises

Cada anÃ¡lise concluÃ­da escreve uma linha JSON nos logs da funÃ§Ã£o da Vercel, contendo
somente a origem normalizada do site, a nota geral e as quatro notas por dimensÃ£o:

```json
{"site":"https://exemplo.com","scores":{"geral":73,"webmcp":62,"seo":82,"geo":70,"aeo":76}}
```

Caminho, parÃ¢metros da URL, endereÃ§o IP, tÃ­tulo e conteÃºdo do relatÃ³rio nÃ£o sÃ£o
registrados. AnÃ¡lises que terminam com erro tambÃ©m nÃ£o entram no log. A retenÃ§Ã£o e a
consulta seguem as configuraÃ§Ãµes de logs do projeto na Vercel.

## HistÃ³rico persistente em Postgres

Quando `DATABASE_URL` estÃ¡ configurada, cada anÃ¡lise concluÃ­da tambÃ©m Ã© gravada na
tabela `scan_results`. O banco armazena somente:

- origem normalizada do site;
- nota geral;
- notas WebMCP, SEO, GEO e AEO;
- data da anÃ¡lise.

Para configurar com Neon Postgres:

1. No projeto da Vercel, abra **Storage** e instale a integraÃ§Ã£o **Neon**.
2. Crie ou conecte um banco. A integraÃ§Ã£o adicionarÃ¡ `DATABASE_URL` ao projeto.
3. Execute o conteÃºdo de `db/schema.sql` uma vez no editor SQL do Neon.
4. FaÃ§a um novo deploy para disponibilizar a variÃ¡vel Ã  funÃ§Ã£o.

Se o banco estiver indisponÃ­vel, o relatÃ³rio continua sendo entregue ao usuÃ¡rio e a
falha Ã© registrada no log operacional sem expor a conexÃ£o.

## Executar na Vercel

1. Importe este repositÃ³rio na Vercel, sem selecionar um framework.
2. Mantenha o diretÃ³rio raiz como `./`.
3. Publique. A pÃ¡gina estÃ¡tica e a funÃ§Ã£o `/api/readiness` sÃ£o detectadas automaticamente.

TambÃ©m Ã© possÃ­vel usar a CLI:

```bash
npm install
npx vercel dev
npx vercel deploy --prod
```

## SeguranÃ§a

URLs com credenciais, protocolos diferentes de HTTP/HTTPS e endereÃ§os privados sÃ£o bloqueados. Redirecionamentos dos arquivos pÃºblicos sÃ£o revalidados, as respostas tÃªm limite de tamanho e cada anÃ¡lise usa um novo contexto de navegador.

Projeto independente do ecossistema INEMA, utilizado como laboratÃ³rio pela
[FormaÃ§Ã£o WebMCP](https://inematds.github.io/webmcp-1-formacao/).

## Descoberta entre sistemas

Ver [docs/DESCOBERTA-ECOSSISTEMA.md](docs/DESCOBERTA-ECOSSISTEMA.md).

## AtualizaÃ§Ã£o 2.2.2

A descoberta estÃ¡tica preserva as quatro annotations do snapshot de 17/09/2026. Hints continuam sendo indÃ­cios, sem execuÃ§Ã£o ou prova de seguranÃ§a. O [plano avanÃ§ado](docs/plano-scanner-avancado.md#aceite-por-tarefa--atualizaÃ§Ã£o-de-24092026) inclui critÃ©rios de aceite por tarefa e comparaÃ§Ã£o com resultado final verificÃ¡vel.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe