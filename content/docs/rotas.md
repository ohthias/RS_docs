# Arquitetura das rotas

O RoboStage usa o **App Router** do Next.js. Cada pasta dentro de `app/` vira um segmento da URL, e arquivos com nomes reservados (`page.tsx`, `layout.tsx`, `route.ts`…) dizem o que aquele segmento faz. Esta página explica como as rotas estão organizadas, de onde vem a lista de rotas, quem decide o acesso a cada uma e como uma rota nova deve ser criada.

Para a lista completa de URLs, veja [Páginas e rotas](referencia/paginas.md).

> [!IMPORTANT]
> Desde a v2026.10, `app/` guarda **só** rotas: `page.tsx`, `layout.tsx`, `route.ts`, `loading.tsx`, `error.tsx` e `not-found.tsx`. Componentes, actions, constantes e hooks de uma rota ficam em `features/<funcionalidade>/`.

## Arquivos especiais

| Arquivo | Papel | Exemplos no projeto |
| --- | --- | --- |
| `page.tsx` | Torna o segmento acessível como página. | 106 páginas em `app/` |
| `layout.tsx` | Envolve as páginas filhas e persiste entre navegações. Nas ligas, também aplica a **guarda de rota**. | `app/layout.tsx`, `dashboard/layout.tsx`, `[competicao]/layout.tsx`, `quickbrick/heatmap/layout.tsx` |
| `loading.tsx` | Esqueleto exibido enquanto o Server Component carrega (Suspense). | `documents/[documentId]/loading.tsx`, `quickbrick/[id]/loading.tsx`, `onboarding/loading.tsx` |
| `not-found.tsx` | Resposta para `notFound()`. | `app/not-found.tsx`, `[competicao]/not-found.tsx`, `dashboard/not-found.tsx` |
| `error.tsx` | Fronteira de erro do cliente. | `app/error.tsx` |
| `route.ts` | Route Handler HTTP (API). | `app/api/**/route.ts` |
| `sitemap.ts`, `robots.ts` | Arquivos gerados para buscadores. | `app/sitemap.ts`, `app/robots.ts` |

## Grupos de rotas

Pastas entre parênteses agrupam arquivos **sem aparecer na URL**. O projeto usa grupos para separar áreas com layouts e regras de acesso diferentes:

```text
app/
├── layout.tsx                  Raiz: AppProviders, fonte, tema, script do modo leve, Analytics
├── (public)/                   Site aberto
│   ├── page.tsx                → /
│   ├── about/, news/, help/…   → /about, /news, /help…
│   ├── (products)/             → /engrena, /equipe, /labtest, /showlive
│   └── [competicao]/           → /fll, /ftc, /obr
│       ├── (fll)/              Páginas só da FLL (leagueOnlyLayout("fll"))
│       ├── (ftc)/              Páginas só da FTC (leagueOnlyLayout("ftc"))
│       └── (obr)/              Páginas só da OBR (leagueOnlyLayout("obr"))
├── (auth)/                     → /sign-in, /sign-up (componentes do Clerk)
├── (protected)/                layout.tsx: requireOnboardingComplete()
│   ├── dashboard/              → /dashboard/* (painel, com barra lateral)
│   ├── (thinklab)/dashboard/thinklab/[id]
│   │                           → editor do ThinkLab, com layout próprio
│   └── [...rest]               → URLs desconhecidas caem no 404 do painel
├── onboarding/                 → /onboarding
└── api/                        → /api/*
```

> [!NOTE]
> Repare em `(protected)/(thinklab)/dashboard/thinklab/[id]`. A URL é a mesma de uma página do Dashboard (`/dashboard/thinklab/<id>`), mas, como o arquivo fica fora de `(protected)/dashboard/`, o editor **não herda** o `dashboard/layout.tsx`. Ele usa a tela inteira, sem a barra lateral.

Os nomes `(public)` e `(protected)` são organizacionais: **quem exige login é o `proxy.ts`**, a partir da lista única de rotas (veja [abaixo](#quem-decide-o-acesso)). O `(protected)/layout.tsx` só confere no banco se o onboarding está completo.

## Segmentos dinâmicos

| Segmento | Tipo | Onde | O que recebe |
| --- | --- | --- | --- |
| `[competicao]` | Dinâmico | `(public)/[competicao]` | `fll`, `ftc` ou `obr` |
| `[season]` | Dinâmico | `score/[season]`, `matriz-swot/[season]`, `tabela-de-missoes/[season]` | FLL: `bioglow`, `unearthed`, `submerged`, `masterpiece` (a última só no pontuador) |
| `[season]`, `[eventCode]`, `[teamNumber]` | Dinâmico | `(ftc)/scouting/[season]/…` | Temporada, código do evento e número da equipe da FTC (a página valida) |
| `[mode]` | Dinâmico | `timers/[mode]` | Por liga: FLL `robot-game`, `judging`, `custom`; FTC `match`, `pomodoro`, `multi`, `custom`; OBR `round`, `artistica`, `pomodoro`, `custom` |
| `[id]`, `[boardId]`, `[documentId]`, `[folderId]`, `[diagramId]`, `[sessionId]` | Dinâmico | Dashboard | UUID do recurso |
| `[slug]` | Dinâmico | `news/[slug]`, `legal/[slug]` | Texto da URL |
| `[[...sign-in]]` | Catch-all opcional | `(auth)/sign-in` | Subpáginas internas do Clerk |
| `[...rest]` | Catch-all | `(protected)/[...rest]` | Qualquer caminho protegido que não existe |

Nas versões atuais do Next.js, `params` é uma **Promise**:

```tsx
export default async function Page({
  params,
}: {
  params: Promise<{ competicao: string }>;
}) {
  const { competicao } = await params;
  // ...
}
```

## Lista única de rotas

Desde a v2026.10, [`features/leagues/shared/lib/routes.ts`](https://github.com/ohthias/roboStage/blob/main/features/leagues/shared/lib/routes.ts) é a **fonte única** das rotas públicas. Dela saem o `app/sitemap.ts`, o `proxy.ts` (quem precisa de login) e as guardas de rota das competições. O arquivo não tem dependências de servidor nem de React, porque o `proxy.ts` roda no edge.

| Export | Conteúdo |
| --- | --- |
| `SITE_PAGES` | Páginas institucionais e de produto (entram no sitemap). |
| `COMPETITION_ROUTES` | Todas as páginas de `app/(public)/[competicao]`, relativas a `/{competicao}`, com as ligas em que existem (`leagues`), as regras dos segmentos dinâmicos (`params`), `noindex` e `sitemapLeagues`. |
| `COMPETITION_PAGES` | As mesmas páginas já expandidas por liga, só as indexáveis. |
| `FLL_SCORE_SEASONS`, `FLL_QUICKBRICK_SEASONS` | Temporadas com pontuador e com ferramentas sazonais. |
| `TIMER_MODES` | Modos de timer por liga. Espelha `TIMERS_BY_COMPETITION` (`features/timers/lib/config.ts`), que tem ícones e não pode ir para o edge. |
| `isCompetitionKey(valor)` | `true` só para `fll`, `ftc` e `obr`. |
| `isCompetitionRouteAllowed(liga, padrão, params)` | Se a página existe para a liga com aqueles parâmetros. |
| `isKnownCompetitionPath(caminho)` | Se um caminho concreto (`/fll/score/bioglow`) existe. Usado para checar links internos. |
| `publicSitemapPaths()` | Todas as URLs estáticas públicas. |
| `PROTECTED_PREFIXES`, `PUBLIC_API_PREFIXES` | Áreas que exigem login (`/dashboard`) e APIs abertas. |
| `requiresAuth(caminho)` | Se a rota exige sessão. `isPublicPath()` é o inverso, mantido por compatibilidade. |

Um trecho do registro:

```ts
export const COMPETITION_ROUTES = {
  "": { leagues: ALL },
  "docs/quickdoc": { leagues: ALL, sitemapLeagues: FLL }, // URL canônica na FLL
  "timers/[mode]": { leagues: ALL, params: { mode: (c) => TIMER_MODES[c] } },
  "score/[season]": { leagues: FLL, params: { season: FLL_SCORE_SEASONS } },
  estrategia: { leagues: FTC, noindex: true }, // redireciona
  "scouting/[season]/team/[teamNumber]": { leagues: FTC, params: { season: "any", teamNumber: "any" }, noindex: true },
  "quickbrick/heatmap": { leagues: FLL },
  "quickbrick/reflectlab": { leagues: OBR },
  // ...
} as const satisfies Record<string, CompetitionRoute>;
```

As regras de `params` podem ser uma lista fechada, uma função por liga ou `"any"`, quando a própria página valida o valor.

> [!CAUTION]
> Para validar uma chave de competição, use `isCompetitionKey()` (ou `Object.prototype.hasOwnProperty.call`), nunca `chave in OBJETO` nem `OBJETO[chave]`. `"constructor" in {}` é `true`: até a v2026.9, `/constructor` e `/toString` passavam pela guarda e quebravam a página com erro 500.

O teste `tests/routes.test.ts` confere o registro contra as pastas do `app/` e falha quando há página sem registro, registro sem página, rota restrita sem guarda, URL do sitemap sem página ou `href` escrito no código que leva a lugar nenhum.

## Rotas de competição

Todas as competições compartilham a mesma árvore em `app/(public)/[competicao]/`. Três camadas garantem que só URLs válidas respondam, e com **status 404 de verdade** quando não existem.

**1. O layout valida a competição.** `[competicao]/layout.tsx` usa `isCompetitionKey()` e chama `notFound()` para qualquer valor desconhecido. Assim `/fllx`, `/vex` e `/constructor` caem no 404.

**2. A home é escolhida por mapa.** `[competicao]/page.tsx` busca o componente da home em `COMPETICOES_COMPONENTES` (`features/leagues/shared/lib/competicoes-map.ts`): `FLLHome`, `FTCHome` ou `OBRHome`.

**3. Guardas de servidor nos layouts.** As páginas que não existem em todas as ligas, ou que têm parâmetro com lista fechada, ganham um `layout.tsx` com a guarda de `features/leagues/shared/lib/route-guard.tsx`:

```ts
// app/(public)/[competicao]/quickbrick/heatmap/layout.tsx
import { competitionRouteLayout } from "@/features/leagues/shared/lib/route-guard";
export default competitionRouteLayout("quickbrick/heatmap");
```

As pastas `(fll)`, `(ftc)` e `(obr)` já têm `leagueOnlyLayout("<liga>")` no próprio `layout.tsx`.

> [!NOTE]
> A guarda fica no **layout**, e não na página, porque boa parte das páginas é `"use client"` e não consegue responder 404 antes de renderizar. Sem ela, `/obr/quickbrick/heatmap` ou `/fll/score/xyz` abriam com status 200 e o conteúdo errado (o *soft 404* corrigido na v2026.10).

| Página | FLL | FTC | OBR | Onde fica a guarda |
| --- | :---: | :---: | :---: | --- |
| `begins`, `explore`, `anatix`, `empathy-map`, `rubric`, `partiu-mesa`, `future-edition/*` | ✓ | | | `(fll)/layout.tsx` |
| `docs/missions-guide` | ✓ | | | `docs/missions-guide/layout.tsx` |
| `arena`, `awards`, `cycle-test`, `scouting/*`, `estrategia` (redireciona) | | ✓ | | `(ftc)/layout.tsx` |
| `teorica/*`, `artistica/rubric`, `resgate/seguidor-de-linha`, `resgate/desafios` | | | ✓ | `(obr)/layout.tsx` |
| `docs`, `docs/quickdoc`, `cheklist`, `recall`, `timers`, `score`, `quickbrick` | ✓ | ✓ | ✓ | — |
| `timers/[mode]` | ✓ | ✓ | ✓ | Modos de `TIMER_MODES` |
| `score/[season]` | ✓ | | | Temporadas de `FLL_SCORE_SEASONS` |
| `quickbrick/estrategia`, `heatmap`, `sharks-simulator`, `tabela-de-missoes/*` | ✓ | | | Layout de cada pasta |
| `quickbrick/matriz-swot`, `matriz-de-risco` | ✓ | ✓ | ✓ | `matriz-swot/[season]` só na FLL |
| `quickbrick/criador-de-arenas`, `design-de-palcos`, `mapa-de-palco`, `simulador-de-engrenagens`, `reflectlab` | | | ✓ | Layout de cada pasta |
| `quickbrick/gamepad`, `debug-deck`, `alliance-strategy` | | ✓ | | Layout de cada pasta |

O que cada competição oferece está descrito em [Competições](competicoes.md).

### Menus e temporadas

A navegação das competições vem de `NAVIGATION` (`features/leagues/shared/lib/navigation.ts`), com menus, atalhos e temporadas da FLL. Desde a v2026.10, `features/leagues/shared/lib/nav-model.ts` transforma isso numa lista ordenada de entradas (`link` ou `group`), e a Navbar do desktop e o `Sheet` do celular percorrem a mesma lista (`buildNavModel(competicao)`). Os modos de cronômetro vêm de `TIMERS_BY_COMPETITION` (`features/timers/lib/config.ts`).

O sitemap **não** usa mais os menus: ele sai de `publicSitemapPaths()`. A versão anterior publicava URLs de menu que davam 404.

## Área logada (`/dashboard`)

`(protected)/dashboard/layout.tsx` monta a moldura do Dashboard: barra lateral (`features/stagebook/shell/components/nav-links.tsx`), seletor de espaço, notificações, preferências e a barra do topo (espaço / seção). Cada ferramenta segue o mesmo padrão:

```text
app/(protected)/dashboard/kanban/
├── page.tsx              Lista (Server Component: lê do banco)
└── [boardId]/
    ├── page.tsx          Detalhe
    └── loading.tsx       Esqueleto

features/stagebook/kanban/
├── actions/              Server Actions: criar, renomear, excluir, cartões, colunas…
├── components/           Interface do board
└── lib/                  Consultas e regras
```

- **Leitura:** a `page.tsx` é um Server Component assíncrono que resolve o escopo e consulta o banco direto, sem passar por API.
- **Escrita:** os componentes cliente chamam Server Actions da funcionalidade (`"use server"`), que validam, conferem permissão, gravam e chamam `revalidatePath()`.
- **Carregamento:** `loading.tsx` mostra um esqueleto nas rotas mais pesadas (documentos, lixeira, pastas, Kanban, QuickBrick, ligas e o editor do ThinkLab).

As actions compartilhadas entre ferramentas ficam em `features/stagebook/actions/` (tags, metas, notificações, equipes, preferências, treinos, Diário, Legado, transferência…).

> [!NOTE]
> A aba `/dashboard/showlive` saiu na v2026.10. O ShowLive abre no próprio app, pelo menu lateral, e os eventos do organizador aparecem na home do painel.

## Rotas de API

| Rota | Método | Acesso | Observação |
| --- | --- | --- | --- |
| `/api/competitions` | `GET` | Sessão | Ligas do usuário. |
| `/api/data/missions` | `GET` | Pública | Catálogo de missões de todas as temporadas. |
| `/api/data/missions/[season]` | `GET` | Pública | Uma temporada. Estática: `force-static` + `generateStaticParams`. |
| `/api/data/missions/future-edition` | `GET` | Pública | Missões da Future Edition. |
| `/api/data/fllDocs`, `/api/data/ftcDocs`, `/api/data/obrDocs`, `/api/data/toolsAbout` | `GET` | Pública | Documentos e textos das ferramentas. |
| `/api/quickscout/*` | `GET`, `POST` | Pública, com limite por visitante | Dados da FIRST FTC Events API para o QuickScout. |
| `/api/legal/[slug]` | `GET` | Pública | Termos e privacidade em Markdown. |
| `/api/revalidate/news` | `POST` | Segredo `Bearer` | Atualiza o cache do NECTA. |
| `/api/webhooks/clerk` | `POST` | Assinatura Svix | Sincroniza usuários e equipes. |

> [!TIP]
> Prefira **Server Actions** para mutações feitas pela própria interface. Crie um Route Handler só quando algo externo precisa chamar a URL: webhook, outro site, `fetch` público. Detalhes de cada endpoint em [APIs](referencia/apis.md).

## Quem decide o acesso

O [`proxy.ts`](https://github.com/ohthias/roboStage/blob/main/proxy.ts) importa `requiresAuth()` da lista única de rotas:

1. Logado e abrindo `/sign-in` ou `/sign-up`: vai para `/dashboard` (ou `/onboarding`, se pendente).
2. Se `requiresAuth(caminho)` é `false`, a requisição segue. Só `/dashboard` e as APIs fora de `PUBLIC_API_PREFIXES` (`/api/data`, `/api/legal`, `/api/quickscout`, `/api/revalidate`, `/api/webhooks`) exigem sessão.
3. Sem sessão: navegação `GET`/`HEAD` vai para `/sign-in?redirect_url=…`; chamadas de API e `POST` recebem `401` em JSON.
4. Com sessão, mas onboarding pendente (`onboardingComplete === false` no token): navegação vai para `/onboarding`; APIs e `POST` recebem `403` (`"Onboarding pendente"`).

> [!NOTE]
> Até a v2026.9, o proxy tinha uma lista própria de rotas **públicas** e mandava qualquer outra URL para o `/sign-in`, inclusive endereços digitados errado. Agora o site é público por padrão, e o que não existe responde 404.

O `matcher` ignora `_next` e arquivos estáticos por extensão, e sempre inclui `/api`.

A autorização **fina** (de quem é o dado e o que cada cargo pode fazer) acontece nas Server Actions e nas páginas, pelo escopo. Veja [Autenticação e permissões](autenticacao.md).

## Páginas de erro

| Arquivo | Quando aparece |
| --- | --- |
| `app/not-found.tsx` | Qualquer URL do site que não existe. |
| `app/(public)/[competicao]/not-found.tsx` | Dentro de uma competição, com o layout dela. |
| `app/(protected)/dashboard/not-found.tsx` | Dentro do painel, mantendo a barra lateral. `(protected)/[...rest]` encaminha URLs desconhecidas para ele. |

As três usam `components/layout/NotFoundView.tsx`, com atalhos para o início e para as três ligas.

## Redirecionamentos

Os endereços antigos ficam em `next.config.ts` (`redirects()`), todos permanentes:

| De | Para |
| --- | --- |
| `/stagebook`, `/stagebook/*` | `/engrena` |
| `/docs/quickdoc` | `/fll/docs/quickdoc` |
| `/obr/anatix` | `/anatix` |
| `/universe`, `/universe/*` | `/showlive` |

Também redirecionam, pela própria página: `/ftc/estrategia` → `/ftc/quickbrick/alliance-strategy` e `/fll/quickbrick/tabela-de-missoes` → hub do QuickBrick. Essas rotas ficam com `noindex: true` no registro.

## Metadados e SEO

- `app/layout.tsx` define `metadataBase`, o título padrão (`%s | RoboStage`), Open Graph e `alternates.canonical: "./"`, para que cada página seja canônica de si mesma.
- As páginas exportam `metadata` ou `generateMetadata`. As de competição geram o título a partir de `params`.
- `app/sitemap.ts` junta `publicSitemapPaths()`, documentos legais e notícias do NECTA. Ele é regerado a cada 5 minutos (`revalidate = 300`) e na hora em que o NECTA publica. URLs que davam 404 e redirecionamentos não entram mais, e o QuickDoc tem uma só URL canônica.

## Criando uma rota

**Página pública institucional**

1. Crie `app/(public)/<nome>/page.tsx` com `metadata`, e os componentes em `features/institutional/` (ou na funcionalidade certa).
2. Adicione o caminho em `SITE_PAGES` (`features/leagues/shared/lib/routes.ts`). O sitemap e o proxy passam a conhecer a página sozinhos.
3. Rode `npm test`: o teste de rotas confere se a página existe.

**Página de uma competição**

1. Registre o caminho em `COMPETITION_ROUTES`, com as ligas que o aceitam e as regras dos parâmetros. Use `noindex: true` para redirecionamentos e parâmetros livres.
2. Crie a página em `app/(public)/[competicao]/`. Se ela for de uma liga só, coloque em `(fll)/`, `(ftc)/` ou `(obr)/`; se não existir em todas as ligas ou tiver parâmetro com lista fechada, adicione `export default competitionRouteLayout("<padrão>")` num `layout.tsx` da pasta.
3. Adicione o link em `NAVIGATION`, se fizer sentido.
4. Rode `npm test`.

**Ferramenta no Dashboard**

1. Crie `app/(protected)/dashboard/<ferramenta>/page.tsx` e a pasta da funcionalidade em `features/`, com `actions/`, `components/` e `lib/`.
2. Nas actions, resolva o escopo e confira a permissão antes de gravar (veja [Arquitetura](arquitetura.md#fluxo-de-uma-ação)).
3. Use `PageShell` e `PageHeader` da Stage UI no cabeçalho, adicione `loading.tsx` se a página fizer consultas pesadas e o link em `features/stagebook/shell/components/nav-links.tsx`.

**Competição nova**

1. Registre em `COMPETICOES` (`features/leagues/shared/lib/competicoes.ts`), crie a pasta `features/leagues/<liga>/` e a home em `COMPETICOES_COMPONENTES`.
2. Crie o grupo `app/(public)/[competicao]/(<liga>)/` com `leagueOnlyLayout("<liga>")`.
3. Defina os menus em `NAVIGATION`, as páginas em `COMPETITION_ROUTES` e os timers em `TIMER_MODES` e `TIMERS_BY_COMPETITION`.
4. Acrescente a liga em `League` (`types/league.ts`). O proxy não precisa mudar: o site é público por padrão.
