# Arquitetura

O RoboStage é um **monólito Next.js** (App Router) implantado na Vercel. A mesma aplicação serve as páginas públicas, o Dashboard logado e as rotas de API. Os serviços externos são poucos e bem delimitados: Clerk (identidade), PostgreSQL no Neon (dados), Cloudflare R2 (arquivos grandes), Supabase (conteúdo do NECTA) e a FIRST FTC Events API (dados do QuickScout). O ShowLive é um app separado, com a mesma conta.

## Visão de camadas

```text
                    Navegador
                        │
              ┌─────────▼──────────┐
              │      proxy.ts      │   Clerk: sessão, rotas
              └─────────┬──────────┘   públicas, onboarding
                        │
  ┌─────────────────────▼──────────────────────┐
  │ app/      só rotas: page, layout, route    │
  └─────────────────────┬──────────────────────┘
                        │
  ┌─────────────────────▼──────────────────────┐
  │ features/<funcionalidade>/                 │
  │   components/  → interface                 │
  │   actions/     → Server Actions (gravam)   │
  │   lib/         → regras, escopo, consultas │
  ├────────────────────────────────────────────┤
  │ components/stage/  Stage UI   lib/  comum  │
  └─────────────────────┬──────────────────────┘
                        │
  ┌─────────────────────▼──────────────────────┐
  │ db/      Drizzle ORM  →  PostgreSQL (Neon) │
  └────────────────────────────────────────────┘
```

| Camada | Onde fica | Responsabilidade |
| --- | --- | --- |
| Proxy | `proxy.ts` | Exige sessão só em `/dashboard` e nas APIs privadas, e envia para o onboarding quando preciso. |
| Rotas | `app/**/page.tsx`, `layout.tsx` | Arquivos finos que montam a página com peças de `features/`. Os `layout.tsx` das ligas aplicam as guardas de rota. |
| Interface | `features/*/components/`, `components/stage/` | Server Components renderizam no servidor; componentes `"use client"` cuidam da interação. A Stage UI é a única fonte de UI genérica. |
| Mutação | `features/*/actions/` ou `actions.ts` | Server Actions: validam a entrada, conferem escopo e permissão e gravam no banco. |
| API | `app/api/**/route.ts` | Dados das temporadas, QuickScout, competições do usuário, documentos legais, revalidação e webhooks. |
| Domínio | `features/*/lib/` | Regras puras e reutilizáveis: pontuação, escopo, permissões, estatísticas. |
| Transversal | `lib/` | Código sem regra de negócio: dados estáticos, `asset()`, R2, formatação, hooks genéricos. |
| Persistência | `db/` | Schema Drizzle e cliente do banco. |

## Fluxo de uma ação

Exemplo: criar uma meta (milestone) no espaço de uma equipe.

1. O componente cliente chama uma Server Action. As de metas ficam em `features/stagebook/actions/milestones.ts`.
2. A action resolve o **escopo** com `resolveStagebookScope()` (`features/stagebook/lib/scope.ts`). O escopo diz se o usuário está no espaço pessoal ou de uma equipe, e com qual cargo.
3. A permissão é exigida com `requireCapability(scope, "milestone.manage")` (`features/stagebook/lib/permissions.ts`), que consulta a matriz de `team-permissions.ts`. No espaço pessoal o dono pode tudo.
4. A gravação usa `scopeOwnership(scope)` para preencher **exatamente um** entre `user_id` e `team_id`. Um `CHECK` no banco garante isso.
5. A action chama `revalidatePath(...)`, e os Server Components relêem os dados atualizados.

> [!IMPORTANT]
> As Server Actions são a barreira de segurança real. A interface consulta a mesma matriz de permissões apenas para esconder ou desabilitar controles.

## Escopos: pessoal e equipe

Quase tudo no Dashboard (páginas, pastas, Kanban, calendário, Diário, LabTest, QuickBrick, ThinkLab, tags e metas) pertence a um **escopo**:

- **Pessoal**: `user_id` preenchido e `team_id` nulo.
- **Equipe**: `team_id` preenchido e `user_id` nulo.

A equipe ativa fica no cookie `stagebook_team_id`. Se o cookie apontar para uma equipe da qual a pessoa não faz mais parte, o escopo volta silenciosamente para o pessoal, sem nunca conceder acesso indevido. Os detalhes estão em [Autenticação e permissões](autenticacao.md).

## Integrações

| Serviço | Uso | Onde |
| --- | --- | --- |
| **Clerk** | Login, sessões, organizações (equipes) e convites. Um webhook espelha usuários e membros no banco. | `proxy.ts`, `db/clerk-sync.ts`, `app/api/webhooks/clerk` |
| **Neon (PostgreSQL)** | Todos os dados da plataforma, via Drizzle sobre HTTP. | `db/client.ts` |
| **Cloudflare R2** | Fotos do robô e projetos `.io` do Studio 2.0 no QuickBrick. | `lib/r2.ts` |
| **Supabase** | Publicações do NECTA, lidas pela API REST com a chave pública. | `features/institutional/lib/news.ts` |
| **FIRST FTC Events API** | Eventos, equipes, partidas e rankings do QuickScout, só pelo servidor, com cache no banco e limite de requisições. | `features/quickscout/lib/server/`, `app/api/quickscout` |
| **ShowLive** | App de eventos em outro domínio, com a mesma conta do Clerk. O painel só leva até ele pelo menu lateral. | `features/showlive/lib/` |
| **Vercel** | Hospedagem, Analytics e Speed Insights. | `app/layout.tsx` |

### Uploads diretos para o R2

Arquivos grandes não passam pelas funções serverless, que têm limite de corpo. O fluxo é este:

1. O servidor gera uma **URL pré-assinada** para o objeto.
2. O navegador envia o arquivo direto para o R2.
3. O servidor confere o objeto com `HEAD` e grava apenas a **chave** no banco.

### Cache das notícias (NECTA)

As publicações são buscadas com a tag de cache `news` e revalidadas a cada 5 minutos. Quando algo é publicado, o editor do NECTA chama `POST /api/revalidate/news` com o segredo `NEWS_REVALIDATE_SECRET`, e o site atualiza na hora.

### QuickScout e a FTC Events API

As credenciais da FIRST ficam só no servidor (`features/quickscout/lib/server/config.ts`). As respostas são guardadas em cache no banco (tabelas da migração `0014_quickscout`), compartilhado entre todos os visitantes, e um limitador conta as requisições por minuto à FIRST e por visitante. Fora de produção, ou com `?demo=1`, o QuickScout usa dados simulados e identificados, sem rede. Favoritos, a última equipe e a cópia offline ficam no navegador, sem login.

## Stage UI e modo leve

A **Stage UI** (`components/stage/`) desenha o site inteiro: páginas das ligas, institucionais, ferramentas e o painel. Ela tem um **modo leve** para aparelhos com pouca potência:

- um script no `<head>` (`components/stage/core/perf-script.ts`) marca `<html data-perf="lite">` antes da primeira pintura, com até 2 GB de RAM, até 2 núcleos, até 4 GB com até 4 núcleos, economia de dados ligada ou rede 2g;
- onde o navegador não informa a memória (Safari, Firefox), o `PerfProbe` mede a fluidez uma vez por sessão e liga o modo leve abaixo de ~28 quadros por segundo;
- a pessoa pode escolher **Automático**, **Leve** ou **Completo** em Configurações → Preferências → Desempenho. A escolha vale só para aquele navegador.

No modo leve saem texturas, desfoques, filtros SVG, enfeites em laço, as animações do `Reveal`, `TiltCard`, `Magnetic` e `Parallax`, parte do confete, o vídeo de fundo e o pré-carregamento de links do `StageLink`. Conteúdo, layout e cores continuam iguais.

Para código novo: desligue efeitos caros com a variante `perf-lite:` no CSS ou com `useLowPower()` no JS, use `StageLink` em páginas longas e pause animações em laço fora da tela (`useInView({ once: false })` ou `usePauseOffscreen()`). Veja [Utilitários](referencia/utilitarios.md).

## "Tempo real"

O RoboStage não usa WebSockets. O componente `LiveRefresh` (`features/stagebook/components/live-refresh.tsx`) chama `router.refresh()` a cada 30 segundos, e só enquanto a aba está visível. Ele nunca empilha atualizações e faz uma atualização imediata quando a pessoa volta para a aba. O intervalo é conservador de propósito: um `refresh` re-renderiza a rota inteira, e intervalos curtos geram erros 429 no Clerk e no Neon.

## Dados das temporadas

Missões, documentos oficiais e catálogos que não variam por usuário ficam em JSON dentro de `data/`, fora do `public/`. O código importa esses arquivos diretamente: `lib/data/static-data.ts` no servidor e `lib/data/missions-client.ts` no navegador, que usa as rotas `/api/data/*` e imports sob demanda. Atualizar uma temporada não exige migração de banco.

## Testes

A suíte em `tests/` roda as Server Actions contra um **Postgres em memória** (PGlite) com o schema real e com o Clerk simulado. Assim é possível testar regras de escopo, permissão e integridade sem nenhum serviço externo.

O `tests/routes.test.ts` confere a lista única de rotas contra as pastas do `app/`, o sitemap e todo `href` escrito no código.

## Leia também

- [Arquitetura das rotas](rotas.md): lista única de rotas, guardas, 404 e acesso.
- [Tipagem](tipagem.md): tipos do banco, `types/` e validação de entrada.
- [Competições](competicoes.md): o que cada competição oferece.
