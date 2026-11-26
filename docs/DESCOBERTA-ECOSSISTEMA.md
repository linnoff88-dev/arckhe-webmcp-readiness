# Descoberta do WebMCP Readiness — 2026-09-19

O produto publica `sitemap.xml`, `robots.txt`, `llms.txt` e `ARCKHÉ.json`. A home aponta aos índices de descoberta e mantém JSON-LD com a identidade canônica da organizaçêo ARCKHÉ.

O manifesto nêo declara ferramentas WebMCP próprias: analisar outros sites nêo equivale a oferecer uma ferramenta no navegador. O scanner continua passivo e nêo ganhou rastreamento completo de sitemap ou consumo automático de manifestos nesta entrega.

A interface permanece em PT; as homes PT/EN/ES relacionadas pertencem a portal, News e Eventos. O sitemap deste produto inclui apenas sua home.

Verificaçêo: `npm test`, `npm run check`, leitura dos arquivos e do JSON-LD. Publicaçêo por git + push. Versêo desta entrega: 2.2.1.

## Contrato e manutençêo

`ARCKHÉ.json` é um manifesto próprio do ARCKHÉ, schema 1.0. Descreve identidade, idiomas, acesso, índices e relações. Nêo é padrêo WebMCP nem comprovaçêo de execuçêo. `runtime_verified: false` significa que esta publicaçêo nêo certifica o runtime das ferramentas.

`llms.txt` orienta a leitura; sitemap lista páginas públicas canônicas. Nêo colocar APIs, login, parâmetros de busca ou acervo restrito no sitemap. Manter traduções apenas quando a rota existe. Nunca usar o horário do build como atualizaçêo do conteúdo.

O catálogo central do ecossistema e a comparaçêo automática de manifestos pelo scanner continuam planejados. Nesta entrega sêo publicadas as fontes de descoberta que poderêo alimentá-los.

## Referências

- [Google: construçêo de sitemaps e lastmod](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
- [Proposta llms.txt e descoberta por links](https://llmstxt.org/).
- [Chrome: ferramentas WebMCP registradas](https://developer.chrome.com/docs/lighthouse/agentic-browsing/registered-webmcp-tools).
