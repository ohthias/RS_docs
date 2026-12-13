# APIs do RoboStage

Referência das APIs HTTP implementadas pelo RoboStage **v2026.10**. Os exemplos usam `https://www.robostage.com.br` como base:

```text
https://www.robostage.com.br/api
```

> [!NOTE]
> As operações da interface (LabTest, Stagebook, Kanban, equipes…) **não** têm API HTTP: elas usam Server Actions, em `features/<funcionalidade>/actions/`. As rotas abaixo existem só para dados públicos, integrações e webhooks.

## Convenções

- As respostas são JSON, salvo o webhook do Clerk, que responde `text/plain`.
- Erros seguem o formato:

  ```json
  {
    "error": "Mensagem para o cliente"
  }
  ```

  As rotas do QuickScout acrescentam `state` (veja [abaixo](#erros-do-quickscout)).

- As rotas protegidas exigem uma sessão válida do Clerk, enviada pelo cookie de autenticação. Não envie `userId` no corpo para escolher outro usuário.
- Erros inesperados retornam `500` e são registrados no servidor. Detalhes internos do banco e do sistema de arquivos não são expostos ao cliente.

## Resumo das rotas

| Método | Rota | Autenticação |
| --- | --- | --- |
| `GET` | [`/api/competitions`](https://github.com/ohthias/roboStage/blob/main/app/api/competitions/route.ts) | Clerk |
| `GET` | [`/api/data/missions`](https://github.com/ohthias/roboStage/blob/main/app/api/data/missions/route.ts) | Pública |
| `GET` | [`/api/data/missions/[season]`](https://github.com/ohthias/roboStage/blob/main/app/api/data/missions/%5Bseason%5D/route.ts) | Pública |
| `GET` | [`/api/data/missions/future-edition`](https://github.com/ohthias/roboStage/blob/main/app/api/data/missions/future-edition/route.ts) | Pública |
| `GET` | `/api/data/fllDocs`, `/api/data/ftcDocs`, `/api/data/obrDocs` | Pública |
| `GET` | [`/api/data/toolsAbout`](https://github.com/ohthias/roboStage/blob/main/app/api/data/toolsAbout/route.ts) | Pública |
| `GET` | `/api/quickscout/status` | Pública, com limite |
| `GET` | `/api/quickscout/events` | Pública, com limite |
| `GET` | `/api/quickscout/events/[season]/[eventCode]` | Pública, com limite |
| `GET` | `/api/quickscout/analytics/[season]/[eventCode]` | Pública, com limite |
| `GET` | `/api/quickscout/teams/[season]/[teamNumber]` | Pública, com limite |
| `GET` | `/api/quickscout/search` | Pública, com limite |
| `POST` | `/api/quickscout/refresh` | Pública, com limite próprio |
| `GET` | [`/api/legal/[slug]`](https://github.com/ohthias/roboStage/blob/main/app/api/legal/%5Bslug%5D/route.ts) | Pública |
| `POST` | [`/api/revalidate/news`](https://github.com/ohthias/roboStage/blob/main/app/api/revalidate/news/route.ts) | `Bearer` com `NEWS_REVALIDATE_SECRET` |
| `POST` | [`/api/webhooks/clerk`](https://github.com/ohthias/roboStage/blob/main/app/api/webhooks/clerk/route.ts) | Assinatura Svix |

> [!NOTE]
> **Proxy:** desde a v2026.10, `proxy.ts` exige sessão só nas rotas de `/api` fora de `PUBLIC_API_PREFIXES` (`/api/data`, `/api/legal`, `/api/quickscout`, `/api/revalidate`, `/api/webhooks`). Na prática, só `/api/competitions` exige login. Sem sessão, ela responde `401`; com onboarding pendente, `403` (`"Onboarding pendente"`).

## Competições do usuário

### `GET /api/competitions`

Lista as competições associadas ao usuário autenticado por meio de `user_league_interests`.

#### Query string

| Parâmetro | Obrigatório | Valores | Descrição |
| --- | --- | --- | --- |
| `relationType` | Não | `participante`, `interessado` | Filtra o tipo de relação com a competição. |

Exemplo:

```http
GET /api/competitions?relationType=participante
```

Resposta `200`:

```json
[
  {
    "id": "2f0c0a22-9d8e-4f8c-8e25-22ec0a08d2e8",
    "code": "FLL",
    "name": "FIRST LEGO League Challenge",
    "description": "Competição de robótica",
    "relationType": "participante",
    "teamName": "RoboStage",
    "season": "2026"
  }
]
```

Erros:

- `401` — usuário não autenticado.
- `400` — `relationType` inválido.
- `500` — falha ao consultar o banco.

## Dados das temporadas

Desde a v2026.10, os JSON de origem ficam em `data/` (fora do `public/`) e são **importados** no código. As rotas são geradas no build (`force-static`) e só mudam a cada deploy.

| Rota | Origem |
| --- | --- |
| `GET /api/data/missions` | `MISSIONS_CATALOG` (`lib/data/static-data.ts`), a partir de `data/leagues/fll/seasons/*.json` |
| `GET /api/data/missions/[season]` | Uma temporada do catálogo. Uma rota estática por temporada (`generateStaticParams`, `dynamicParams = false`): quem usa uma temporada não baixa todas. |
| `GET /api/data/missions/future-edition` | `data/leagues/fll/future-edition.json` |
| `GET /api/data/fllDocs` | `data/docs/fll.json` |
| `GET /api/data/ftcDocs` | `data/docs/ftc.json` |
| `GET /api/data/obrDocs` | `data/docs/obr.json` |
| `GET /api/data/toolsAbout` | `data/tools-about.json` |

Respostas:

- `200` — conteúdo JSON.
- `404` — em `/api/data/missions/[season]`, temporada desconhecida (`{ "error": "Temporada não encontrada." }`).

No navegador, prefira `lib/data/missions-client.ts`, que usa essas rotas e imports sob demanda.

## QuickScout

Endpoints internos do QuickScout (`/ftc/scouting`), com dados da **FIRST FTC Events API**. Não exigem login. Todos passam pela mesma casca (`quickscoutRoute`, em `features/quickscout/lib/server/http.ts`):

- **Limite por visitante:** `QUICKSCOUT_VISITOR_PER_MINUTE` leituras por minuto (padrão 90) e `QUICKSCOUT_REFRESH_PER_MINUTE` pedidos de atualização (padrão 6). Acima disso, `429` com `Retry-After`.
- **Validação com Zod:** temporada inteira dentro dos limites conhecidos; `eventCode` alfanumérico de 3 a 20 caracteres (convertido para maiúsculas); `teamNumber` de 1 a 99999; busca (`q`) de 2 a 60 caracteres.
- **Modo de dados:** `live` (FIRST, com cache no banco), `fixtures` (dados simulados, fora de produção ou com `?demo=1`) ou `disabled` (produção sem `FTC_API_PUBLIC_ENABLED=true`).
- **Cache HTTP:** só no modo `live`, com `Cache-Control: public, s-maxage=…, stale-while-revalidate=…`. Nos outros modos, `no-store`.
- **Cabeçalhos:** `X-Content-Type-Options: nosniff` e `Referrer-Policy: same-origin`. CORS não é proteção: os limites valem para qualquer origem.

| Rota | O que devolve | `s-maxage` |
| --- | --- | --- |
| `GET /api/quickscout/status` | `{ mode, upstream }`: o modo atual e o estado da integração, sem detalhes de credencial. | — |
| `GET /api/quickscout/events?season=` | Eventos da temporada (lista para o radar). Sem `season`, a temporada atual. | 300 s |
| `GET /api/quickscout/events/[season]/[eventCode]` | Dados oficiais de um evento: equipes, ranking, agenda, placares, alianças e premiações, com o estado da sincronização. | 15 a 60 s |
| `GET /api/quickscout/analytics/[season]/[eventCode]` | Indicadores calculados pelo QuickScout (OPR, DPR, CCWM…). | 30 s |
| `GET /api/quickscout/teams/[season]/[teamNumber]` | Perfil da equipe na temporada, com o histórico por evento. | 300 s |
| `GET /api/quickscout/search?season=&q=` | Eventos (nome, código, cidade, estado, país) e equipes (número ou nome). `partial: true` quando o índice de equipes não está completo. | 600 s |
| `POST /api/quickscout/refresh` | Pedido de atualização manual de um evento. Corpo: `{ "season": 2026, "eventCode": "BRSP" }` (até 512 bytes). Não força a FIRST: marca os dados como vencidos no máximo uma vez por `QUICKSCOUT_REFRESH_COOLDOWN_SEC`, para todos os visitantes, e devolve o evento. | — |

Exemplo:

```http
GET /api/quickscout/search?season=2026&q=robo
```

```json
{
  "season": 2026,
  "query": "robo",
  "events": [],
  "teams": [{ "kind": "team", "score": 120, "team": { "number": 12345, "name": "…", "city": "…", "country": "Brazil" } }],
  "partial": false,
  "sync": { "…": "…" }
}
```

### Erros do QuickScout

As mensagens são sanitizadas: nada do erro original chega ao visitante.

| Status | `state` | Quando |
| --- | --- | --- |
| `400` | `invalido` | Parâmetros ou corpo inválidos. |
| `404` | `nao_encontrado` | Evento ou equipe não existe na temporada. |
| `429` | `limite_atingido` | Muitas consultas seguidas (com `Retry-After`). |
| `503` | `desativado` ou o estado da FIRST | Integração desligada em produção, ou dados indisponíveis na FIRST sem cópia em cache. |
| `502`, `5xx` | estado da FIRST | Falha na FIRST FTC Events API. |
| `500` | `indisponivel` | Erro inesperado. |

## Documentos legais

### `GET /api/legal/[slug]`

Retorna o conteúdo Markdown de um documento em `content/legal`.

```http
GET /api/legal/privacy
GET /api/legal/terms
```

Resposta `200`:

```json
{
  "slug": "privacy",
  "content": "# Política de privacidade\n..."
}
```

O `slug` aceita somente letras, números e hífens (`^[a-z0-9-]+$`). Isso evita que o parâmetro seja usado para acessar arquivos fora do diretório legal.

Erros:

- `400` — slug inválido.
- `404` — documento não encontrado.

## Revalidação das notícias

### `POST /api/revalidate/news`

Chamado pelo editor do NECTA depois de salvar ou excluir uma notícia, para que o site mostre a mudança na hora.

```http
POST /api/revalidate/news
Authorization: Bearer <NEWS_REVALIDATE_SECRET>
Content-Type: application/json

{ "slug": "note_03_07_26" }
```

O corpo é opcional. O servidor compara o segredo em tempo constante, invalida a tag de cache `news` e revalida `/`, `/news`, as homes das competições, `/sitemap.xml` e, se houver `slug`, a página da notícia.

Resposta `200`:

```json
{ "ok": true, "slug": "note_03_07_26", "revalidatedAt": "2026-12-08T23:59:00.000Z" }
```

Erros:

- `401` — segredo ausente ou errado.
- `500` — `NEWS_REVALIDATE_SECRET` não configurado.

## Webhook do Clerk

### `POST /api/webhooks/clerk`

Endpoint consumido pelo Clerk para sincronizar usuários, organizações e membros no banco local. Não usa sessão de usuário.

O Clerk deve enviar os cabeçalhos Svix:

- `svix-id`
- `svix-timestamp`
- `svix-signature`

O servidor valida a assinatura com `CLERK_WEBHOOK_SECRET`. Sem os cabeçalhos, com assinatura inválida ou sem o segredo configurado, a requisição é rejeitada.

Eventos sincronizados:

- `user.created` (grava também `onboardingComplete: false` no `publicMetadata`)
- `user.updated`
- `user.deleted`
- `organization.updated`
- `organization.deleted`
- `organizationMembership.created`
- `organizationMembership.updated`
- `organizationMembership.deleted`

O cargo de cada membro é calculado por `mapClerkOrgRole` e `reconcileClerkOrgRole` (veja [Autenticação e permissões](../autenticacao.md#mapeamento-a-partir-do-clerk)).

Resposta:

- `200` com `ok` quando o evento é processado.
- `400` quando os cabeçalhos estão ausentes ou a assinatura é inválida.
- `500` quando `CLERK_WEBHOOK_SECRET` não está configurado.
- Falhas inesperadas de sincronização devem ser investigadas nos logs do servidor e tratadas pelo mecanismo de retry do provedor.

## Configuração local

Para usar as rotas que acessam o banco, o Clerk ou a FIRST, configure no ambiente:

```env
DATABASE_URL=postgresql://...
CLERK_SECRET_KEY=...
CLERK_WEBHOOK_SECRET=...
# Opcional: QuickScout ao vivo
FTC_API_USERNAME=...
FTC_API_TOKEN=...
```

Sem as credenciais da FIRST, o QuickScout usa dados simulados fora de produção. Nunca publique esses valores nem os envie em exemplos, commits ou respostas da API.
