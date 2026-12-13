# Instalação e configuração

Este guia leva você de um clone vazio até o RoboStage rodando em `http://localhost:3000`, com banco de dados, autenticação e armazenamento configurados.

## Pré-requisitos

| Ferramenta | Observação |
| --- | --- |
| Node.js | Use uma versão LTS recente, compatível com Next.js 16. |
| npm | Vem com o Node.js. O projeto usa `package-lock.json`. |
| Git | Para clonar o repositório e abrir pull requests. |
| PostgreSQL | Recomendado: um projeto no [Neon](https://neon.tech). O cliente usa o driver serverless `@neondatabase/serverless`. |
| Conta no Clerk | Autenticação, organizações (equipes) e webhooks. |

## 1. Clonar e instalar

```bash
git clone https://github.com/ohthias/roboStage.git
cd roboStage
npm install
```

## 2. Variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto. Ele já está no `.gitignore`.

> [!CAUTION]
> Nunca envie `.env.local`, chaves ou secrets para o Git — nem em issues e pull requests.

```bash
# Banco de dados (obrigatória)
DATABASE_URL="postgresql://usuario:senha@host/banco?sslmode=require"

# Clerk (obrigatórias)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
CLERK_SECRET_KEY="sk_test_..."
CLERK_WEBHOOK_SECRET="whsec_..."

# Cloudflare R2 — arquivos do QuickBrick Studio (opcional em dev)
R2_ACCOUNT_ID=""
R2_ACCESS_KEY_ID=""
R2_SECRET_ACCESS_KEY=""
R2_BUCKET="quickbrick-projects"

# NECTA — publicações lidas do Supabase (opcional)
NEWS_SUPABASE_URL=""
NEWS_SUPABASE_ANON_KEY=""
NEWS_REVALIDATE_SECRET=""

# QuickScout — FIRST FTC Events API (opcional; sem elas, dados simulados fora de produção)
FTC_API_USERNAME=""
FTC_API_TOKEN=""
FTC_API_PUBLIC_ENABLED="false"

# ShowLive — endereço do app de eventos (opcional)
NEXT_PUBLIC_SHOWLIVE_URL="https://showlive.robostage.com.br"
```

| Variável | Obrigatória | Usada em | Para quê |
| --- | --- | --- | --- |
| `DATABASE_URL` | Sim | `db/client.ts`, `drizzle.config.ts` | Conexão com o PostgreSQL. Sem ela a aplicação e o Drizzle Kit não iniciam. |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Sim | `@clerk/nextjs` | Chave pública do Clerk. |
| `CLERK_SECRET_KEY` | Sim | `@clerk/nextjs` | Chave secreta do Clerk (servidor). |
| `CLERK_WEBHOOK_SECRET` | Para o webhook | `db/clerk-sync.ts` | Valida a assinatura Svix dos eventos do Clerk. |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY` | Para uploads | `lib/r2.ts` | Fotos do robô e projetos `.io` do Studio 2.0. |
| `R2_BUCKET` | Não | `lib/r2.ts` | Padrão: `quickbrick-projects`. |
| `NEWS_SUPABASE_URL`, `NEWS_SUPABASE_ANON_KEY` | Não | `features/institutional/lib/news.ts` | Leitura das publicações do NECTA. Sem elas, o site funciona sem notícias. |
| `NEWS_REVALIDATE_SECRET` | Não | `app/api/revalidate/news` | Autoriza o editor do NECTA a atualizar o cache das notícias. |
| `FTC_API_USERNAME`, `FTC_API_TOKEN` | Para o QuickScout ao vivo | `features/quickscout/lib/server/config.ts` | Credenciais da FIRST FTC Events API. Só o servidor lê. |
| `FTC_API_PUBLIC_ENABLED` | Não | idem | `"true"` liga as chamadas à FIRST em produção. Sem ela, produção não chama a API. |
| `QUICKSCOUT_*` | Não | idem | Limites e ajustes: `UPSTREAM_PER_MINUTE` (60), `VISITOR_PER_MINUTE` (90), `REFRESH_PER_MINUTE` (6), `REFRESH_COOLDOWN_SEC` (60), `TIMEOUT_MS` (8000), `MAX_RESPONSE_BYTES` (8 MiB), `MAX_CONCURRENT` (4), `RATE_SALT`, `GEOCODER` e `GEOCODER_USER_AGENT`. |
| `NEXT_PUBLIC_SHOWLIVE_URL` | Não | `features/showlive/lib/url.ts` | Endereço do ShowLive. Padrão: `https://showlive.robostage.com.br`. |

`NEXT_PUBLIC_APP_VERSION` não vai no `.env.local`: o `next.config.ts` preenche com a versão do `package.json`, para que os componentes mostrem a versão sem importar o arquivo inteiro.

> [!NOTE]
> Sem as variáveis do R2, só o upload de arquivos do QuickBrick Studio falha — com a mensagem "Armazenamento R2 não configurado". O restante da plataforma funciona normalmente.

> [!TIP]
> O QuickScout tem três modos. **live**: `FTC_API_PUBLIC_ENABLED=true` e credenciais presentes. **fixtures**: fora de produção (dev e preview) ou com `?demo=1`, com dados simulados e identificados como tal, sem rede. **disabled**: produção sem autorização, sem nenhuma chamada à FIRST. Em desenvolvimento, você não precisa de credenciais.

## 3. Banco de dados

O schema é definido com Drizzle em `db/schema/` e as migrações ficam em `drizzle/`. Com o `DATABASE_URL` configurado, aplique as migrações:

```bash
npm run db:migrate
```

Para inspecionar os dados, abra o Drizzle Studio:

```bash
npm run db:studio
```

As migrações vão de `0000` a `0014` (`0014_quickscout` e `0014_test_completion_lifecycle` são as da v2026.10). Para bancos que não usam o Drizzle Kit, há versões manuais equivalentes em `drizzle/manual/`.

Os detalhes de modelagem e o fluxo para criar novas migrações estão em [Banco de dados](../banco-de-dados.md).

> [!WARNING]
> Confirme para qual banco o `DATABASE_URL` aponta antes de rodar `db:migrate` ou `db:push`. Nunca aplique alterações destrutivas em produção sem autorização.

## 4. Clerk

1. Crie uma aplicação no painel do Clerk e copie as chaves para o `.env.local`.
2. Ative **Organizations** — cada equipe do RoboStage é uma organização do Clerk.
3. Em **Sessions → Customize session token**, adicione `{ "publicMetadata": "{{user.public_metadata}}" }`. O proxy lê o estado do onboarding a partir dele.
4. Em **Webhooks**, crie um endpoint apontando para `/api/webhooks/clerk` com os eventos `user.*`, `organization.updated`, `organization.deleted` e `organizationMembership.*`. Copie o *signing secret* para `CLERK_WEBHOOK_SECRET`.

> [!TIP]
> Em desenvolvimento local o webhook não alcança sua máquina sem um túnel público. Não tem problema: na primeira ação autenticada, `requireAuthenticatedUser()` cria a linha do usuário no banco se ela ainda não existir.

Veja [Autenticação e permissões](../autenticacao.md) para o fluxo completo.

## 5. Rodar

```bash
npm run dev
```

O servidor sobe com Turbopack em `http://localhost:3000`.

## Scripts disponíveis

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Ambiente de desenvolvimento (Next.js + Turbopack). |
| `npm run build` | Build de produção. Rode antes de abrir um pull request. |
| `npm run start` | Serve a build de produção. |
| `npm test` | Suíte de testes (Vitest + PGlite, sem banco externo). |
| `npm run db:generate` | Gera uma migração a partir das mudanças no schema. |
| `npm run db:migrate` | Aplica as migrações pendentes. |
| `npm run db:push` | Sincroniza o schema direto no banco (sem migração). |
| `npm run db:studio` | Abre o Drizzle Studio. |
| `npm run data:mission-images` | Regenera as imagens das missões após editar `data/leagues/fll/seasons/*.json`. |
| `npm run data:assets` | Regenera `lib/assets-manifest.ts`, que tipa `asset("/images/...")`, depois de mexer em `public/`. |
| `npm run perf:first-load` | Mede o JavaScript de primeira carga das páginas (build local). |
| `npm run perf:lighthouse` | Roda o Lighthouse e mostra a mediana das métricas. |

## Testes

```bash
npm test
```

Os testes ficam em `tests/` (e alguns ao lado do código, em `features/`) e rodam contra um **Postgres em memória** (PGlite) com o schema real do projeto. O Clerk é simulado em `tests/setup.ts`, então nenhuma chave ou banco externo é necessário.

O `tests/routes.test.ts` também confere a lista única de rotas contra as pastas do `app/`, o sitemap e todo `href` escrito no código. Página nova sem registro faz o teste falhar (veja [Arquitetura das rotas](../rotas.md)).

## Problemas comuns

**`DATABASE_URL não foi encontrada`** — o Drizzle Kit lê `.env.local`. Confira se o arquivo está na raiz e se a variável está escrita exatamente assim.

**`violates foreign key constraint ... users`** — o usuário do Clerk ainda não existe na tabela `users`. Isso é resolvido automaticamente na primeira ação autenticada; se persistir, verifique o webhook do Clerk.

**`401 Não autenticado` em chamadas `fetch`** — rotas protegidas de API e Server Actions respondem `401` em JSON (em vez de redirecionar) quando não há sessão. Faça login antes de testar.

**`403 Onboarding pendente`** — a conta ainda não concluiu o onboarding. Termine em `/onboarding` ou confira o session token do Clerk (passo 3 da seção do Clerk).

**`Module not found: clsx`** em instalação limpa — vinha de `features/thinklab/lib/utils.ts`, removido na v2026.10. Atualize o repositório.
