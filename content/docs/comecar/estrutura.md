# Estrutura do projeto

O RoboStage é uma única aplicação Next.js (App Router). Desde a v2026.10, o código é organizado **por funcionalidade**: `app/` guarda só rotas, cada funcionalidade tem sua pasta em `features/` e a interface genérica fica na Stage UI, em `components/stage/`. As regras completas estão no `ARCHITECTURE.md` do repositório.

> [!IMPORTANT]
> As pastas `utils/`, `hooks/`, `app/context/`, `components/UI/` e `public/data/` (com os JSON das temporadas) não existem mais. O conteúdo delas foi para `features/`, `lib/`, `components/` e `data/`.

## Visão geral

```text
roboStage/
├── app/                 Só rotas, layouts e route handlers finos
├── components/
│   ├── stage/           Stage UI: única fonte de UI genérica
│   ├── layout/          Navbar, Footer, Header, Breadcrumbs, PageHero, Hero, NotFoundView
│   └── providers/       Toast, Confirm, Theme, Clerk (AppProviders)
├── features/            Uma pasta por funcionalidade
├── lib/                 Código transversal, sem regra de nenhuma funcionalidade
├── types/               Só tipos globais (*.d.ts e League/Season)
├── data/                JSON de origem (missões, documentos, checklists), fora do public
├── db/                  Cliente do banco, schema Drizzle e sincronização com o Clerk
├── drizzle/             Migrações SQL geradas (e as versões manuais em drizzle/manual/)
├── content/             Conteúdo em Markdown (documentos legais)
├── public/              Arquivos servidos como estão (imagens, áudio, marca, arquivos)
├── scripts/             Geração de imagens e manifesto, medição de desempenho
├── tests/               Testes automatizados (Vitest + PGlite)
├── proxy.ts             Proxy: login, onboarding e rotas públicas (Clerk)
├── next.config.ts       Redirecionamentos permanentes e NEXT_PUBLIC_APP_VERSION
└── drizzle.config.ts    Configuração do Drizzle Kit
```

## `app/` — só rotas

`app/` contém apenas `page.tsx`, `layout.tsx`, `route.ts`, `loading.tsx`, `error.tsx` e `not-found.tsx`. Componente, action, constante ou hook de uma rota vai para `features/<funcionalidade>/`.

O App Router usa **grupos de rotas** (pastas entre parênteses) para organizar arquivos sem alterar a URL.

| Pasta | Conteúdo |
| --- | --- |
| `app/(public)/` | Páginas abertas: home, institucionais (Sobre, Patrocinadores, Assets, Changelog, Notícias, Ajuda, Licenças, Legal…), Anatix e competições (`[competicao]`). |
| `app/(public)/(products)/` | Páginas de produto: Engrena (Stagebook), Equipe, LabTest e ShowLive. |
| `app/(public)/[competicao]/` | Rotas das ligas. Os grupos `(fll)`, `(ftc)` e `(obr)` guardam as páginas exclusivas de cada uma. |
| `app/(auth)/` | Entrada e cadastro (`/sign-in`, `/sign-up`, catch-all). |
| `app/(protected)/dashboard/` | Painel: documentos, pastas, Kanban, calendário, Diário, tags e metas, LabTest, QuickBrick, ThinkLab, equipe, ligas e configurações. |
| `app/(protected)/(thinklab)/` | Editor de quadros do ThinkLab, com layout próprio. |
| `app/(protected)/[...rest]` | Encaminha URLs desconhecidas da área protegida para o 404 do painel. |
| `app/onboarding/` | Escolha de perfil e ligas no primeiro acesso. |
| `app/api/` | Rotas HTTP — veja [APIs](../referencia/apis.md). |

As **Server Actions** ficam na funcionalidade, não na rota — por exemplo `features/stagebook/kanban/actions/` e `features/labtest/actions/`.

O catálogo completo de URLs está em [Páginas e rotas](../referencia/paginas.md), e a organização das rotas é explicada em [Arquitetura das rotas](../rotas.md).

## `features/` — funcionalidades

| Pasta | Conteúdo |
| --- | --- |
| `features/leagues/` | `fll/`, `ftc/` e `obr/` (home, docs, guias, Confia mas Confira, Partiu Mesa, Award Explorer, Cycle Test, Modalidade Teórica, .BUG, pontuador do Resgate…) e `shared/` (`routes.ts`, `route-guard.tsx`, `nav-model.ts`, `navigation.ts`, `competicoes.ts`, `CompetitionSections`, `DocsSearch`). |
| `features/scoring/` | Pontuador da FLL: `scores.ts`, `mission-scoring.ts`, `useScoreCalculator`, `FormMission` e `future-edition/`. |
| `features/quickbrick/<ferramenta>/` | Uma pasta por ferramenta (`arena-builder`, `estrategia`, `heatmap`, `notebook`, `swot`, `matriz-risco`, `sharks-simulator`, `tabela-de-missoes`, `alliance-strategy`, `gamepad`, `debug-deck`, `stage-design`, `stage-map`, `gear-simulator`, `reflectlab`) e `shared/`. |
| `features/labtest/` | Testes, execuções, gráficos, modos FLL/OBR e `anatix/`. |
| `features/stagebook/` | O espaço logado: `editor/`, `documents/`, `folders/`, `kanban/`, `journal/`, `calendar/`, `team/`, `leagues/`, `settings/`, `shell/`, `actions/`, `lib/` (escopo, permissões, transferência, legado…) e `types/`. |
| `features/quickscout/` | Scouting da FTC com a FIRST FTC Events API (`lib/server/` só no servidor). |
| `features/quickdoc/` | Gerador de documentos da equipe, com exportação em PDF. |
| `features/thinklab/`, `showlive/`, `timers/`, `flashqa/`, `empathy-map/`, `rubric/` | Ferramentas avulsas. |
| `features/institutional/` | Notícias (NECTA), Roboticar, páginas de produto, licenças e changelog. |
| `features/home/` | Home do site e `dashboard/` (home do painel por tipo de conta). |
| `features/onboarding/` | Fluxo de primeiro acesso. |

Dentro de uma funcionalidade (ou de uma subpasta, como `quickbrick/heatmap/`):

| Pasta ou arquivo | Conteúdo |
| --- | --- |
| `components/` | Componentes React. |
| `hooks/` | Hooks da funcionalidade. |
| `lib/` | Lógica sem JSX, storage e consultas. |
| `actions/` ou `actions.ts` | Server Actions (`"use server"`). |
| `types.ts` ou `types/` | Tipos da funcionalidade. |

Regras:

- Uma funcionalidade evita importar de dentro de outra. Se duas precisam da mesma peça, ela sobe: UI genérica vai para `components/stage/`, lógica sem regra de negócio vai para `lib/`.
- `stagebook/` é o espaço logado (dashboard). Ferramentas com página própria (LabTest, QuickBrick, ThinkLab, ShowLive) ficam na própria pasta, mesmo quando abertas pelo painel.

## `components/` — casca e Stage UI

| Pasta | Conteúdo |
| --- | --- |
| `components/stage/` | **Stage UI**: `core/` (botões, cards, formulários, modais, toasts, motion, `StageLink`, modo leve), `layout/` (`NavMenu`, `Navbar`, `Sidebar`, `Sections`, logotipos), `platform/` (`PageHeader`, `MissionScorer`, `Timer`, `Checklist`, `Dashboard`), `tool/` (`panel-kit`, `kit-classes`, `Tool`), `covers/`, `decor/` e `icons/` (`CompetitionLogo`). Documentação em `components/stage/README.md`. |
| `components/layout/` | `Navbar`, `Footer`, `Header`, `Breadcrumbs`, `PageHero`, `Hero`, `NotFoundView`. |
| `components/providers/` | `ToastContext`, `ConfirmProvider`, `ThemeController`, `ClerkProvider` e `AppProviders` (`index.tsx`), usados em `app/layout.tsx`. |

## `lib/` — transversal

| Arquivo | Conteúdo |
| --- | --- |
| `lib/data/static-data.ts` | Catálogo de missões, Future Edition e tools-about (`server-only`). |
| `lib/data/missions-client.ts` | O mesmo no navegador, via `/api/data/*` e imports sob demanda. |
| `lib/assets.ts` | `asset("/images/...")`, tipado pelo manifesto `lib/assets-manifest.ts` (gerado por `npm run data:assets`). |
| `lib/r2.ts` | Cliente do Cloudflare R2. |
| `lib/audio.ts`, `lib/format.ts`, `lib/action-result.ts` | Utilitários. |
| `lib/hooks/` | `use-mobile`, `useUndoable` e `useChangeNotifier`. |

## `db/` — banco de dados

| Arquivo | Responsabilidade |
| --- | --- |
| `db/client.ts` | Cria o cliente Drizzle sobre o driver HTTP do Neon. Exporta `db`. |
| `db/schema/` | Um arquivo por domínio (`users.ts`, `teams.ts`, `boards.ts`, `labtest.ts`, `journal.ts`, `legacy.ts`, `training.ts`, `quickscout.ts`…), reexportados por `index.ts`. |
| `db/schema/relations.ts` | Relações usadas por `db.query.<tabela>.findMany({ with })`. |
| `db/clerk-sync.ts` | Handler do webhook do Clerk: espelha usuários, equipes e membros no banco. |

Detalhes em [Banco de dados](../banco-de-dados.md).

## `data/` — dados estáticos

```text
data/
├── leagues/fll/seasons/<temporada>.json      Missões oficiais por temporada
├── leagues/fll/future-edition.json
├── leagues/fll/mission-guide/<temporada>.json
├── leagues/obr/confere-ai.json
├── docs/fll.json, ftc.json, obr.json         Documentos oficiais por liga
├── tools-about.json
└── confere-ai.json                           Checklist da FLL
```

Esses arquivos são sempre **importados** (`import x from "@/data/..."` ou `import()` sob demanda), nunca lidos por URL. As rotas `/api/data/*` continuam existindo para o navegador.

> [!TIP]
> **Temporada nova da FLL:** crie `data/leagues/fll/seasons/<temporada>.json`, inclua-a em `MISSIONS_CATALOG` (`lib/data/static-data.ts`) e em `SEASON_ORDER` (`scripts/generate-mission-images.mjs`) e rode `npm run data:mission-images`.

## `public/`

Arquivos servidos como estão: `images/`, `audio/`, `brand/`, `files/` e `data/quickscout/` (o mapa-múndi do radar). Para referenciar uma imagem no código, use `asset("/images/...")`. Depois de adicionar ou mover arquivos, rode `npm run data:assets`.

## Convenções

- **Importações** usam o alias `@/` para a raiz do projeto (`@/db/client`, `@/features/stagebook/lib/scope`).
- **Código só de servidor** importa `server-only` para falhar no build se for parar no navegador.
- **Chaves de competição** são validadas com `isCompetitionKey()` (ou `hasOwnProperty`), nunca com `chave in OBJETO`.
- **Links em páginas longas** usam `StageLink` (`@/components/stage/core/StageLink`), que não pré-carrega no modo leve.
- **Versão da plataforma** vem de `process.env.NEXT_PUBLIC_APP_VERSION`. Não importe `package.json` em componentes que vão para o navegador.
- **Nomes de tabelas** ficam em `snake_case` no banco e `camelCase` no TypeScript.
- **Textos de interface e mensagens de erro** são escritos em português.
- **Commits** seguem o padrão `tipo: descrição` (`feat`, `fix`, `docs`…) — veja [Contribuir](../contribuir.md).
