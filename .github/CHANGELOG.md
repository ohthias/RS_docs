# Changelog

Todas as mudanças relevantes do **RoboStage Docs** são registradas neste arquivo.

O projeto acompanha o versionamento do RoboStage, **`YYYY.N`**:

- `YYYY` é o ano da atualização;
- `N` é a ordem da atualização naquele ano.

Uma versão da documentação descreve a versão de mesmo número da plataforma. Por exemplo, a `2026.7` documenta o RoboStage `2026.7`.

---

## Não lançado

---

## 2026.10 — 2026-12-12

Documenta o RoboStage **2026.10**, que reorganizou o código por funcionalidade e levou a Stage UI ao site inteiro. Inclui também o que chegou nas versões 2026.8 e 2026.9 da plataforma.

### Adicionado

- Página **Arquitetura das rotas**: lista única de rotas (`features/leagues/shared/lib/routes.ts`), guardas de servidor (`competitionRouteLayout`, `leagueOnlyLayout`), 404 de verdade, páginas de erro, redirecionamentos e passo a passo para criar rotas.
- Página **Tipagem**: configuração do TypeScript, tipos do Drizzle, tipos por funcionalidade, `types/` só global, padrões e validação de entrada (incluindo Zod).
- Página **Competições**: FLL, Future Edition, **FTC** (BIOBUZZ, QuickScout, Award Explorer, Cycle Test) e OBR (Modalidade Teórica, .BUG, Artística), com recursos por liga.
- **Funcionalidades:** painel por tipo de conta, Diário, Tags e metas, Legado e transferência, treinos e escala, ferramentas novas do QuickBrick, QuickScout, QuickDoc e ShowLive fora do painel.
- **Banco de dados:** tabelas de histórico e lixeira, blocos sincronizados, Diário, Legado, treinos, fixados, atividade e QuickScout, e a lista de migrações até `0014`.
- **APIs:** endpoints do QuickScout, `ftcDocs`, `obrDocs` e `POST /api/revalidate/news`.
- **Instalação:** variáveis do QuickScout (`FTC_API_*`, `QUICKSCOUT_*`), `NEXT_PUBLIC_SHOWLIVE_URL`, `npm run data:assets` e o session token do Clerk.
- **Arquitetura:** Stage UI e modo leve, integração com a FIRST FTC Events API.

### Alterado

- Todos os caminhos de arquivo seguem a nova organização: `features/<funcionalidade>/`, `lib/`, `components/stage/`, `components/layout/`, `components/providers/` e `data/`. As referências a `utils/`, `hooks/`, `app/context/`, `components/UI/` e `public/data/` saíram.
- **Autenticação:** o proxy exige login só em `/dashboard` e nas APIs privadas; onboarding conferido no banco; cargos do Clerk com prioridade para o convite; trava de 48 h do tipo de conta; novas capacidades `session.run`, `session.delete.any` e `roster.manage`.
- **Páginas e rotas** reescrita a partir das 106 páginas da 2026.10.
- **Contextos e hooks** e **Utilitários** reescritas para os novos módulos.
- Versão do site: `v2026.10`.

### Corrigido

- **APIs** documentava `GET`/`POST /api/labtest`, que não existe: o LabTest usa Server Actions.
- **APIs** dizia que as rotas `/api/data/*` exigiam sessão. Elas são públicas.
- **Páginas e rotas** listava `/dashboard/projects`, `/dashboard/team/{id}/settings/advanced` e `/dashboard/labtest/analytics`, que não existem.
- Links internos da Visão geral e de Contextos e hooks que usavam nomes de arquivos antigos.

---

## 2026.7 — 2026-11-01

Primeira versão do **docs.robostage.com.br**, que substitui a documentação em Docsify da pasta `docs/` do repositório principal.

### Site

- Site estático em Next.js 16 (`output: "export"`), Tailwind CSS 4 e daisyUI, com os tokens visuais do robostage.com.br.
- Barra lateral numerada, índice "Nesta página" com a seção visível destacada e navegação Anterior / Próximo.
- Busca por páginas e seções (`Ctrl/⌘ K` ou `/`), com índice gerado no build.
- Realce de sintaxe (Shiki) com botão de copiar e tema claro e escuro.
- Callouts no formato do GitHub (`> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`).
- Link "Editar no GitHub" em todas as páginas.
- `sitemap.xml`, `robots.txt` e página 404.
- Verificador de links internos e âncoras (`npm run check:links`).

### Conteúdo

- **Novas páginas**, escritas a partir do código da `2026.7`: Instalação e configuração, Estrutura do projeto, Arquitetura, Autenticação e permissões, Banco de dados, Funcionalidades e Contribuir.
- **Migradas** da documentação anterior: Visão geral, Páginas e rotas, APIs, Contextos e hooks, Utilitários.
- Links antigos (`API.md`, `development/setup.md`…) passam a apontar para as novas URLs.

### Corrigido

- Duas âncoras quebradas em Utilitários, que apontavam para seções de Contextos e hooks com o nome errado.
