# Autenticação e permissões

A identidade é gerenciada pelo **Clerk**. A autorização acontece em três pontos:

1. O **proxy** (`proxy.ts`) decide quem precisa de login, e o layout de `(protected)` confere o onboarding no banco.
2. O **escopo** decide de quem é cada dado (pessoal ou de equipe).
3. Os **cargos de equipe** decidem o que cada pessoa pode fazer dentro de uma equipe.

## Proxy

Arquivo: [`proxy.ts`](https://github.com/ohthias/roboStage/blob/main/proxy.ts)

Toda requisição passa pelo `clerkMiddleware`, exceto arquivos estáticos e `_next`. Quem precisa de login vem de `requiresAuth()`, na [lista única de rotas](rotas.md#lista-única-de-rotas).

| Situação | Resposta |
| --- | --- |
| Logado abrindo `/sign-in` ou `/sign-up` | Redireciona para `/dashboard` (ou `/onboarding`, se pendente). |
| Rota que não exige login | Segue normalmente. Se a página não existir, responde 404. |
| Sem sessão, navegação (`GET`/`HEAD`) | Redireciona para `/sign-in?redirect_url=<rota original>`. |
| Sem sessão, em `/api/*` ou método diferente de `GET` | `401` com `{ "error": "Não autenticado" }`. |
| Sessão com `onboardingComplete === false`, navegação | Redireciona para `/onboarding`. |
| Sessão com `onboardingComplete === false`, API ou `POST` | `403` com `{ "error": "Onboarding pendente" }`. |

> [!NOTE]
> Por que `401` em vez de redirecionar? Um redirecionamento `307` preserva o método. Um `POST` de Server Action seria reenviado para `/sign-in`, que é uma página, e o resultado seria `405`. O JSON `401` deixa o cliente tratar o erro.

O proxy lê a flag do session token. Para isso, o Clerk precisa de **Sessions → Customize session token** com `{ "publicMetadata": "{{user.public_metadata}}" }`. O bloqueio só acontece quando a flag existe **e** é `false` (gravada pelo webhook `user.created`). Se o claim não vier no token, a requisição segue, para evitar um loop de redirecionamento.

### O que exige login

O site é **público por padrão**. Só exigem sessão:

- `/dashboard` e tudo abaixo dele (`PROTECTED_PREFIXES`);
- as rotas de `/api` fora de `PUBLIC_API_PREFIXES`: `/api/data`, `/api/legal`, `/api/quickscout`, `/api/revalidate` (protegida pelo segredo `NEWS_REVALIDATE_SECRET`) e `/api/webhooks` (protegida pela assinatura do Clerk).

> [!NOTE]
> Até a v2026.9, o proxy mantinha uma lista própria de rotas públicas (`publicRoutePatterns`) e mandava todo o resto para o `/sign-in`, inclusive endereços que não existiam. A lista saiu: rota pública nova não precisa mais ser liberada no proxy.

### Onboarding

O `app/(protected)/layout.tsx` chama `requireOnboardingComplete()` (`features/onboarding/lib/status.ts`), que confere **no banco** se nome, tipo de conta, ligas e preferências estão preenchidos e, se faltar algo, manda para `/onboarding`. A consulta é memorizada por requisição, porque layouts e páginas rodam em paralelo. A própria página `/onboarding` confere o banco e redireciona para o painel quando está tudo completo, sem loop.

### Tipo de conta

O tipo de conta (competidor, mentor, organizador ou entusiasta) pode ser trocado livremente nas primeiras **48 horas** depois de criar a conta. Depois disso, a troca é pedida à equipe do RoboStage. A regra fica em `features/stagebook/lib/persona-lock.ts` e é validada no servidor.

## Sincronização com o banco

O Clerk é a fonte da identidade, mas o banco precisa de uma linha em `users` para as chaves estrangeiras. O `id` é o **mesmo** id do Clerk (`user_xxx`), sem tabela de mapeamento.

O webhook `POST /api/webhooks/clerk`, tratado por [`db/clerk-sync.ts`](https://github.com/ohthias/roboStage/blob/main/db/clerk-sync.ts), mantém o banco em dia:

| Evento | Efeito |
| --- | --- |
| `user.created`, `user.updated` | Cria ou atualiza a linha em `users`. |
| `user.deleted` | Remove o usuário. |
| `organization.updated`, `organization.deleted` | Atualiza ou remove a equipe (`teams.clerk_org_id`). |
| `organizationMembership.created/updated/deleted` | Mantém `team_members` e o cargo de cada pessoa. |

A assinatura é verificada com Svix e `CLERK_WEBHOOK_SECRET`.

Se o webhook ainda não tiver rodado (comum em desenvolvimento local), `requireAuthenticatedUser()` cria o usuário no banco na primeira ação autenticada. Isso evita erros de chave estrangeira.

## Escopos

Arquivo: [`features/stagebook/lib/scope.ts`](https://github.com/ohthias/roboStage/blob/main/features/stagebook/lib/scope.ts)

Os recursos do Stagebook nunca pertencem a um `userId` solto. Eles pertencem a um **escopo**:

```ts
type StagebookScope =
  | { type: "personal"; userId: string }
  | { type: "team"; teamId: string; userId: string; role: TeamRole };
```

| Função | Uso |
| --- | --- |
| `requireAuthenticatedUser()` | Exige sessão e garante que o usuário existe no banco. Retorna o `userId`. |
| `resolveStagebookScope()` | Lê a equipe ativa do cookie `stagebook_team_id`. Sem cookie, ou sem vínculo com a equipe, retorna o escopo pessoal. |
| `requireStagebookAccess(teamId)` | Resolve um `teamId` explícito e **lança erro** se a pessoa não for membro. |
| `requireTeamAccess(teamId)` | Igual ao anterior, mas exige um escopo de equipe e valida o UUID. |
| `scopeOwnership(scope)` | Retorna o par `{ userId, teamId }` para gravar em `INSERT`s. |

No banco, cada tabela com dono tem um `CHECK` que exige que **exatamente um** entre `user_id` e `team_id` esteja preenchido.

> [!IMPORTANT]
> Ao ligar dois recursos (por exemplo, um cartão do Kanban a uma página), use `assertSameScope(a, b)`. Recursos de escopos diferentes nunca podem ser relacionados.

## Cargos de equipe

Arquivo: [`features/stagebook/lib/team-permissions.ts`](https://github.com/ohthias/roboStage/blob/main/features/stagebook/lib/team-permissions.ts)

| Cargo | Valor | Descrição |
| --- | --- | --- |
| Técnico | `owner` | Administra a equipe, os membros e as metas. Único que exclui a equipe. |
| Mentor | `mentor` | Administra a equipe, os membros e as metas. |
| Competidor | `competidor` | Acesso a todos os recursos da equipe. |
| Colaborador | `colaborador` | Acesso a todos os recursos da equipe. |

### Matriz de capacidades

| Capacidade | Técnico | Mentor | Competidor | Colaborador |
| --- | :---: | :---: | :---: | :---: |
| `tool.create`: criar e editar Kanbans, ThinkLabs e LabTests | ✓ | ✓ | ✓ | ✓ |
| `tool.delete.any`: excluir recursos criados por outras pessoas | ✓ | ✓ | | |
| `milestone.manage`: criar, editar e excluir metas e seus critérios, concluir e reabrir | ✓ | ✓ | | |
| `team.edit`: nome, foto, temporada e dados da equipe | ✓ | ✓ | | |
| `team.members.manage`: convidar, remover e trocar cargos | ✓ | ✓ | | |
| `team.delete`: excluir a equipe | ✓ | | | |
| `session.run`: criar, iniciar e encerrar sessões de treino; marcar presença | ✓ | ✓ | ✓ | ✓ |
| `session.delete.any`: excluir sessões criadas por outras pessoas | ✓ | ✓ | | |
| `roster.manage`: montar e publicar a escala de competições e editar o catálogo de funções | ✓ | ✓ | | |

Regras adicionais:

- Só um Técnico concede ou retira o cargo de Técnico, e a equipe sempre mantém pelo menos um.
- Membros excluem apenas o que eles mesmos criaram.
- Qualquer membro marca um critério de uma meta; só técnicos e mentores editam os critérios e concluem a meta.
- Em sessões de **treino**, qualquer membro monta a escala; em sessões de **competição**, só quem tem `roster.manage`.
- No **Diário**, todos os membros leem as entradas, cada um edita só as suas, e técnicos e mentores podem excluir qualquer uma.
- No **espaço pessoal**, o dono pode tudo.

Nas Server Actions, a barreira é aplicada com `requireCapability(scope, capacidade)`, em `features/stagebook/lib/permissions.ts`. Se a capacidade for negada, o erro traz uma mensagem pronta para a interface, como "Só técnicos e mentores podem criar e editar os marcos da equipe.".

A interface usa `roleCan(role, capacidade)` apenas para esconder ou desabilitar botões. Quem garante a regra é o servidor.

### Mapeamento a partir do Clerk

| Clerk | RoboStage |
| --- | --- |
| `publicMetadata.stagebookRole` (`tecnico`, `mentor`, `competidor`, `colaborador`) | O cargo escolhido no convite. **Tem prioridade** sobre o papel da Organização. |
| `org:admin` (ou papel personalizado com `admin`/`owner`) sem metadata | `owner` (Técnico) |
| `org:member` sem metadata | `colaborador` |

O mapeamento fica em `features/stagebook/lib/clerk-roles.ts` (`mapClerkOrgRole`), usado pelo webhook e pela sincronização. Em `organizationMembership.updated`, `reconcileClerkOrgRole` mantém o cargo do banco quando ele é compatível com o do Clerk (admin = técnico ou mentor; member = demais), para que um mentor não vire técnico nem um competidor vire colaborador por causa do `org:admin`/`org:member`.

Quem aceita um convite aparece na equipe mesmo que o webhook não tenha chegado: `syncClerkMembershipsFor` (`features/stagebook/lib/team-membership-sync.ts`) sincroniza as memberships ao abrir **Suas equipes** ou a página da equipe.

## Conta e segurança

As configurações da conta (`/dashboard/settings`) usam a API do Clerk para e-mails (adicionar, verificar por código, escolher o principal), senha (trocar, criar ou redefinir por código), sessões ativas e verificação em duas etapas com app autenticador. As ações sensíveis pedem confirmação de identidade num diálogo do RoboStage, e os erros do Clerk aparecem traduzidos.

## Na API

As rotas protegidas usam a sessão do Clerk enviada pelo cookie. Nunca envie `userId` no corpo para escolher outro usuário: o servidor sempre usa o usuário autenticado. Veja [APIs](referencia/apis.md).
