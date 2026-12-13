# Banco de dados

O RoboStage usa **PostgreSQL** (hospedado no Neon) com **Drizzle ORM**. O schema é escrito em TypeScript e é a fonte de verdade. As migrações SQL são geradas a partir dele.

## Conexão

Arquivo: [`db/client.ts`](https://github.com/ohthias/roboStage/blob/main/db/client.ts)

```ts
import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";
import * as schema from "./schema";

const sql = neon(process.env.DATABASE_URL);
export const db = drizzle(sql, { schema });
```

Passar o `schema` habilita a API relacional:

```ts
const board = await db.query.boards.findFirst({
  where: eq(boards.id, boardId),
  with: { columns: true },
});
```

As relações ficam declaradas em `db/schema/relations.ts`.

## Princípios de modelagem

**Ids de usuário vêm do Clerk.** `users.id` é o texto `user_xxx` gerado pelo Clerk. Toda tabela referencia esse id diretamente, sem tabela de mapeamento. O webhook do Clerk mantém `users` em dia (veja [Autenticação](autenticacao.md)).

**Dono é escopo, autoria é outra coisa.** Recursos do Stagebook têm `user_id` **ou** `team_id`, e um `CHECK` exige exatamente um dos dois. Já `created_by` e `updated_by` registram apenas quem criou ou editou, nunca quem é o dono.

**Texto livre onde o domínio cresce.** Tipos de evento do calendário (`treino`, `reuniao`, `competicao`…) são `text`, e não um enum do banco. Assim, um tipo novo não exige migração. A aplicação valida os valores conhecidos. O mesmo vale para o tipo e o estado das sessões de treino.

**Catálogos são linhas, não colunas.** Novas ligas (FLL, FTC, OBR, WRO…) entram como linhas em `leagues`, sem alterar o schema.

**Vínculos em tabelas próprias.** Etiquetas, responsáveis e documentos ligados usam tabelas de relação (`board_card_tags`, `board_card_assignees`, `calendar_event_documents`…), o que garante exclusão em cascata pelo próprio banco.

## Tabelas por domínio

### Identidade e equipes

| Tabela | Arquivo | Descrição |
| --- | --- | --- |
| `users` | `users.ts` | Espelho do usuário do Clerk: e-mail, nome, avatar, `persona_type` e `onboarding_completed_at`. |
| `user_preferences` | `user-preferences.ts` | Uma linha por usuário: layout, barra lateral, aceitar convites, ShowLive no menu (`showlive_enabled`) e e-mails de novidades. Sem linha, valem os padrões. A preferência de desempenho (modo leve) **não** fica aqui: vale só para o navegador. |
| `teams` | `teams.ts` | Equipe, ligada a uma organização do Clerk (`clerk_org_id`), liga e temporada. |
| `team_members` | `teams.ts` | Pessoa ↔ equipe, com cargo (`team_role`). Par único por equipe. |
| `leagues` | `leagues.ts` | Catálogo de ligas e competições. |
| `user_league_interests` | `leagues.ts` | Ligas de cada usuário, como `participante` ou `interessado`. |
| `notifications` | `notifications.ts` | Notificações individuais. `data` (jsonb) aponta para o recurso de origem. |
| `user_pins` | `pins.ts` | Itens fixados na barra lateral (até 3 por espaço): testes, quadros, cadernos e páginas. |
| `team_activity` | `team-activity.ts` | Feed de atividade da equipe (testes, recordes, metas, diário, legado, transferências…). |

### Stagebook (documentos e organização)

| Tabela | Descrição |
| --- | --- |
| `folders` | Pastas com cor e hierarquia. |
| `documents` | As "Pages" do Stagebook. O nome da tabela foi mantido por compatibilidade. `deleted_at` marca as páginas na lixeira (restauráveis por 7 dias). |
| `document_versions` | Histórico de versões: as 5 mais recentes de cada página. |
| `synced_blocks` | Blocos sincronizados, usados em várias páginas do mesmo escopo. |
| `tags` | Catálogo de etiquetas **por escopo**: renomear ou recolorir não afeta outros espaços. |
| `document_tags`, `board_card_tags`, `calendar_event_tags`, `thinklab_tags`, `test_tags` | Etiquetas aplicadas a cada ferramenta. |
| `milestones` | Metas universais do escopo, usadas por cartões, páginas, eventos, ThinkLab, LabTest e Diário. Guardam descrição, prazo, `criteria` (jsonb com os critérios de conclusão), `completed_at` e `completed_by`. |

### Diário e Legado

| Tabela | Descrição |
| --- | --- |
| `journal_entries` | Entradas do Diário, uma por dia e autor, com seções de texto, checklist e itens por tipo. |
| `journal_templates` | Templates salvos do espaço. |
| `journal_entry_tags` | Tags das entradas. |
| `journal_entry_links` | Vínculos com páginas, testes, cadernos e quadros (até 30 por entrada). |
| `team_legacy_chapters` | Capítulos do Legado: temporadas (`kind = 'season'`) e competições (`'competition'`, filhas de uma temporada), com liga (`fll`, `obr`, `ftc` ou `outra`), datas, cor e seções. |
| `team_legacy_items` | Referências vivas dos capítulos a páginas, pastas, testes, cadernos, quadros, entradas do Diário, Kanbans, treinos e metas. |

### Treinos e escala

| Tabela | Descrição |
| --- | --- |
| `training_sessions` | Sessões de treino, simulado ou competição (`kind`), com estado (`planejada`, `em_andamento`, `encerrada`), evento do calendário, meta, rodadas, escala publicada e resumo calculado ao encerrar. |
| `training_session_attendees` | Presença por check-in. |
| `team_duty_roles` | Catálogo de funções da competição (cor, descrição, limite por rodada, arquivamento). |
| `session_duty_assignments` | Escala: pessoa × função × rodada. |

### Kanban e calendário

| Tabela | Descrição |
| --- | --- |
| `boards` | Quadro Kanban de um escopo. |
| `board_columns` | Colunas personalizáveis, com regras. |
| `board_cards` | Cartões. |
| `board_card_assignees` | Vários responsáveis por cartão. |
| `board_card_documents` | Cartão ↔ página. |
| `board_card_events` | Cartão ↔ evento do calendário. |
| `calendar_events` | Treinos, reuniões, competições e prazos. |
| `calendar_event_documents` | Evento ↔ páginas. |

### LabTest e Anatix

| Tabela | Descrição |
| --- | --- |
| `tests` | Um teste configurado. `mode` usa o enum `test_mode`: `runs`, `calibrabot`, `individual` ou `custom`. `completed_at` registra a conclusão e `reopened_at` a reabertura, permitida 2 dias depois de concluir. |
| `test_executions` | Cada execução (lançamento) de um teste, com o operador nos testes de equipe e a sessão de treino, se houver. O número da execução é único por teste. |
| `anatix_labs` | Laboratório de telemetria, até 3 por espaço. |
| `anatix_sessions` | Cada conexão aberta em um laboratório (`transport`: serial, Bluetooth ou USB). |
| `anatix_frames` | Frames recebidos do robô, gravados em lotes (`jsonb`). |

### QuickBrick Studio e ThinkLab

| Tabela | Descrição |
| --- | --- |
| `quickbrick_notebooks` | Caderno do robô (um robô ou projeto). |
| `quickbrick_photos` | Versões do robô: foto no R2, data e notas. |
| `quickbrick_diagrams` | Diagramas das ferramentas de estratégia (`jsonb`). |
| `quickbrick_notebook_tags` | Etiquetas dos cadernos. |
| `thinklab` | Quadros do ThinkLab. |

> [!NOTE]
> Arquivos do QuickBrick ficam no Cloudflare R2. O banco guarda apenas a **chave** do objeto.

### QuickScout

| Tabela | Descrição |
| --- | --- |
| `quickscout_cache` | Cache compartilhado das respostas da FIRST FTC Events API, por temporada, evento e recurso, com validade, contagem de respostas sem mudança, *lease* para evitar consultas duplicadas e pedido de atualização. |
| `quickscout_rate_limits` | Janelas de contagem dos limites de requisição (por visitante e à FIRST). |
| `quickscout_geocodes` | Coordenadas dos locais dos eventos, para o radar. |

## Enums

| Enum | Valores |
| --- | --- |
| `persona_type` | `competidor`, `mentor_tecnico`, `entusiasta`, `organizador` |
| `league_relation_type` | `participante`, `interessado` |
| `team_role` | `owner`, `mentor`, `competidor`, `colaborador` |
| `test_mode` | `runs`, `calibrabot`, `individual`, `custom` |

## Migrações

As migrações geradas ficam em [`drizzle/`](https://github.com/ohthias/roboStage/tree/main/drizzle), e o histórico, em `drizzle/meta/_journal.json`.

| Migração | Versão | Conteúdo |
| --- | --- | --- |
| `0000` a `0005` | até 2026.7 | Base, Anatix, QuickBrick, ligas e número de execução único. |
| `0006_document_history_trash` | 2026.8 | Histórico de versões e lixeira das páginas. |
| `0007_training_sessions_activity` | 2026.8 | Sessões de treino, escala e feed de atividade. |
| `0008_user_pins` | 2026.8 | Fixados na barra lateral. |
| `0009_calendar_event_icon`, `0009_showlive_pref`, `0009_synced_blocks` | 2026.9 | Ícone dos eventos, ShowLive no menu e blocos sincronizados. |
| `0010_journal`, `0011_journal_labels_goals` | 2026.9 | Diário, com tags e metas. |
| `0012_team_legacy`, `0013_team_legacy_obr_docs` | 2026.9 | Legado da equipe. |
| `0014_quickscout` | 2026.10 | Cache da FTC Events API, limites de requisição e geocodificação. |
| `0014_test_completion_lifecycle` | 2026.10 | `completed_at` e `reopened_at` em `tests`. Os testes já concluídos recebem a data da última atualização. |

### Alterando o schema

1. Edite o arquivo do domínio em `db/schema/`. Se for um arquivo novo, reexporte-o em `db/schema/index.ts`.
2. Gere a migração e revise o SQL produzido:

   ```bash
   npm run db:generate
   ```

3. Aplique em um banco de desenvolvimento:

   ```bash
   npm run db:migrate
   ```

4. Rode os testes, que usam o schema real:

   ```bash
   npm test
   ```

5. Inclua o schema **e** a migração no mesmo pull request.

> [!WARNING]
> `npm run db:push` aplica o schema direto, sem gerar migração. Use apenas em bancos descartáveis. Avalie sempre o impacto sobre dados existentes e nunca rode alterações destrutivas em produção sem autorização.

> [!IMPORTANT]
> O Drizzle Kit lê apenas `db/schema/index.ts`. Todo arquivo novo de schema precisa ser reexportado ali, senão as mudanças não entram no `db:generate`.

### Scripts manuais

`drizzle/manual/` guarda SQL equivalente às migrações (`anatix_labs.sql`, `anatix_transport.sql`, `board_cards_completion.sql`, `quickbrick_studio.sql`, `user_preferences.sql`, `journal.sql`, `team_legacy.sql`, `quickscout.sql` e outros), com `CREATE ... IF NOT EXISTS`. Eles servem para bancos que precisam ser ajustados à mão. Em geral, prefira `db:generate` + `db:migrate`, que mantêm o journal em dia.

## Testes com banco real

`tests/setup.ts` substitui `@/db/client` por um **PGlite**, um Postgres em memória com o schema do projeto. Cada arquivo de teste recebe uma instância nova, então dá para testar `CHECK`s, chaves estrangeiras e cascatas de verdade, sem banco externo.

## Boas práticas

- Nunca inclua dumps ou dados reais de usuários no repositório.
- Filtre sempre pelo escopo resolvido no servidor, nunca por um `userId` vindo do cliente.
- Prefira tabelas de relação a arrays de ids: o banco garante a integridade.
