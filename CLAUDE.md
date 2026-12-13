# CLAUDE.md, G2 Portfolio

> **Spec viva.** Porta de entrada lida pelo agente toda sessão. Não duplica o [README.md](README.md), **aponta** pra ele. Atualize quando uma regra, comando, módulo ou armadilha mudar.
>
> **Última revisão:** 2026-12-13
> **Rodar, estrutura, SEO e deploy em detalhe:** [README.md](README.md)

---

## 1. O que é

Portfólio pessoal de **Gustavo Martins Gripaldi** (engenheiro de dados e dev full stack, Brasília), no ar em **<https://g2portfolio.grovicdata.com>** (GitHub Pages + CNAME). Objetivo: ranquear em primeiro para "Gustavo Martins Gripaldi" e converter recrutador (CV em PDF, contato, projetos com demo ao vivo). PT-BR (`/`) + EN (`/en`), tema claro e escuro.

## 2. Stack + Comandos

Angular 21 standalone + zoneless + signals, SSG (`outputMode: "static"`, 46 rotas), Tailwind CSS v4, Geist/Geist Mono. Node 22.18+ (scripts `.ts` com type stripping nativo).

```bash
npm start            # seo + ng serve (dev)
npm run seo          # gera public/sitemap.xml, llms.txt e llms-full.txt a partir dos dados
npm run build        # seo + ng build (prerender de todas as rotas)
npm run check        # valida cada URL do sitemap: 1 h1, canonical, description, hreflang, JSON-LD, imagens existentes
npm run build:pages  # build + copia dist pra docs/ (publicação)
npm run indexnow     # depois do deploy no ar: avisa Bing/Yandex (IndexNow) de todas as URLs do sitemap
```

## 3. Mapa de módulos

| Caminho | Responsabilidade |
| --- | --- |
| `src/app/data/content.ts` | Fonte única de textos: pessoa, SEO, UI (PT/EN), experiência, skills, formação (lista `EDUCATION`: pós FIAP e graduação IESB), certificados, G2 Boost |
| `src/app/data/projects.ts` | Catálogo de projetos (slug, textos PT/EN, stack, links, imagens, `publication` opcional: artigo científico com autores e DOI) |
| `src/app/pages/home.*` | Home: hero, card "Agora", G2 Boost, Grovic, projetos (filtro), experiência, sobre, formação, contato |
| `src/app/pages/project.*` | Página de cada projeto, JSON-LD (SoftwareApplication/SourceCode/WebApplication) |
| `src/app/shared/seo.ts` | Title, meta, OG, canonical, hreflang, JSON-LD `@graph` (Person, WebSite, Organization) |
| `src/app/shared/cover.ts`, `reveal.ts`, `icon.ts` | Imagem WebP 640/1280 com fallback, reveal-on-scroll, ícones SVG inline |
| `scripts/seo.ts`, `check.ts`, `pages.ts` | Sitemap + llms.txt, verificação de SEO, cópia pra `docs/` |
| `cv/` | Fonte do CV (HTML + JSON por idioma) e `build.py` |
| `public/` | CVs em PDF (PT/EN), OG, ícones, `img/projects/<slug>-{640,1280}.webp`, CNAME, robots |

## 4. Regras SEMPRE-ATIVAS

- **Conteúdo só em `content.ts` e `projects.ts`**, sem imports de runtime (o Node lê esses arquivos direto nos scripts).
- **Grovic Data: só links de site**, nunca GitHub (repos privados). Exceções autorizadas: ProntuSMART e Routify (repos públicos). G2Cord fica privado, sem link.
- **Cada projeto com demo vive no próprio repo** (`G:\1. Projetos\2.Projetos_Programação\<Projeto>`), publicado no GitHub Pages dele. Aqui só a ficha: textos, prints (`<slug>`, `<slug>-2..4`) e link do site. Ao publicar um projeto: atualizar a ficha e o "About" do repo no GitHub (descrição com o link, homepage, tópicos).
- **Sem travessão "—" em texto visível** (copy, alt, títulos, llms.txt, manifest, OG, metadados do PDF). Usar ":", ",", "." ou "·".
- **Sem pronome em texto na terceira pessoa** sobre o Gustavo (llms.txt etc.): usar o nome ou frase sem sujeito.
- **Links internos sempre com barra no fim** (`/projetos/x/`): o GitHub Pages responde `/projetos/x` com 301. O `TrailingSlashSerializer` (`src/app/shared/trailing-slash.ts`) faz isso no router e o `npm run check` falha se aparecer link sem barra.
- **Posicionamento = headline do LinkedIn** ("Data Engineer | AI Engineer | Snowflake | Python | Azure | MLOps", sempre em inglês): eyebrow do hero, títulos e descrições SEO seguem "dados e IA". Estágio de marketing (Formatech) fora de tudo.
- **Tema segue o navegador em toda visita** (`prefers-color-scheme`, inclusive troca ao vivo). O botão sobrepõe só na aba (`sessionStorage`); nunca voltar a salvar em `localStorage`, senão quem clicou uma vez fica preso no tema antigo.
- **Elemento de LCP sem animação de entrada** (lead do hero, resumo do projeto): opacidade 0 no início atrasa o LCP.
- **Toda rota pré-renderizada.** APIs do browser só em `afterNextRender` ou eventos.
- **Animação só `transform`/`opacity`**, respeitando `prefers-reduced-motion`; conteúdo visível sem JS (gate `.js` em `styles.css`).
- **Design = linguagem Valerium** (`G:\1. Projetos\6. Grovic Data\Valerium-Portal` é a referência): papel quente, acento `#003ADD`, eyebrow mono, cards "well", out-expo.
- **Antes de publicar:** `npm run build:pages` e `npm run check` verdes. `docs/` é saída de build: nunca editar à mão (por isso não existe pasta `Docs/`, colide no Windows).
- **`carreira/` nunca vai para o Git nem para `docs/`:** estudo de carreira com documentos pessoais (CPF, contratos, histórico). Está no `.gitignore`.
- **Docs vivas:** mudou comportamento, atualiza README e este arquivo no mesmo commit.

## 5. Segurança

- Site 100% estático, sem backend nem formulário. Contato por e-mail, WhatsApp (`wa.me` com mensagem pronta) e LinkedIn.
- JSON-LD montado em objeto e serializado com `<` escapado. Nada de `innerHTML` com texto de fora.
- Nenhum segredo neste repo. Conferir `.gitignore` antes de stage.

## 6. Common Hurdles (armadilhas conhecidas)

- **`cpSync` do Node 22 sai com código 127 em silêncio** no caminho com "Programação". `pages.ts` usa `fs/promises` `cp`.
- **EBUSY no `build:pages`:** algum shell ou servidor local com cwd dentro de `docs/`. Fechar antes.
- **Build na VM Linux do Cowork dá `Bus error`:** os binários nativos (lightningcss, Tailwind oxide, rollup) caem no mount do Windows e numa cópia local. Buildar no Windows ou num container Linux com `npm ci` próprio.
- **Python com caminho não-ASCII via argumento** chega corrompido. Rodar de dentro da pasta, com caminho relativo, ou caminho literal no próprio script.
- **Hidratação incremental foi rejeitada** aqui: quebra o scroll para âncora (`/#projetos`) vindo das páginas de projeto.
- **Lighthouse local:** o Kaspersky injeta um script bloqueante; usar `--blocked-url-patterns="*kaspersky-labs.com*"`.
- **Logo do portfólio = variante do selo "G²" do G2 Boost na paleta do site** (gradiente `#003ADD → #001C80`, "G" em papel). A fonte é `public/favicon.svg`; ícones PNG/ICO e o selo da OG são renderizados dela com Playwright (fundo sem cantos em apple-touch e maskable). O app G2 Boost mantém o laranja original. Na OG, trocar só a região do selo; ao detectar por cor, limitar a busca ao canto (o nome em tinta escura entra na detecção).
- **Prints de produto sem dados reais.** Os prints `prontusmart-2..5` saíram do app rodando localmente (backend com `mongomock-motor` + seed do repo + pacientes fictícios). Nunca usar print da produção com paciente real. A capa `prontusmart-interfaces` é a figura de interfaces do artigo do JHI (CC BY 4.0), recortada e com margem branca para 16:10.
- **CV (PT e EN) tem fonte editável em `cv/`** (`template.html` + `pt.json`/`en.json`, fonte Carlito igual ao original do LibreOffice). `cd cv && python -I build.py` gera `public/cv/gustavo-martins-gripaldi-cv.pdf` e `-cv-en.pdf` e checa cargo, ausência de "—", nº de páginas e links. A versão EN do site aponta para o CV em inglês (`cvPath(lang)`). Metadados via PyPDF2 copiando página a página (`clone_reader_document_root` quebra o PDF).
