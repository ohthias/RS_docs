# Tipagem

O RoboStage é escrito inteiramente em **TypeScript** com `strict` ligado. Os tipos vêm de três lugares:

- do **schema do banco**, inferidos pelo Drizzle;
- de cada **funcionalidade**, em `features/<funcionalidade>/types.ts` (ou `types/`), ao lado da regra que usam;
- da pasta **`types/`**, que desde a v2026.10 guarda só os tipos globais: `League`, `FllSeason`, `Season` e as declarações `*.d.ts`.

Esta página explica onde fica cada tipo e quais padrões o projeto segue.

## Configuração

Trecho relevante do [`tsconfig.json`](https://github.com/ohthias/roboStage/blob/main/tsconfig.json):

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "strict": true,
    "noEmit": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "allowJs": true,
    "paths": { "@/*": ["./*"] }
  }
}
```

| Opção | Efeito no projeto |
| --- | --- |
| `strict` | Ativa `strictNullChecks`, `noImplicitAny` e as demais checagens estritas. Valores possivelmente nulos precisam ser tratados. |
| `noEmit` | O TypeScript só **verifica**. Quem compila é o Next.js (Turbopack). |
| `resolveJsonModule` | Permite `import season from "@/data/leagues/fll/seasons/bioglow.json"` com tipo inferido. |
| `paths` (`@/*`) | Importações absolutas a partir da raiz: `@/db/schema`, `@/features/stagebook/lib/scope`. |
| `allowJs` | Aceita os scripts `.mjs` de `scripts/`. |

A checagem de tipos roda no `npm run build`. Um erro de tipo **quebra a build**.

## Tipos do banco (Drizzle)

As tabelas definidas em `db/schema/` já carregam os tipos das linhas. Cada arquivo exporta pares de tipos inferidos:

```ts
// db/schema/users.ts
export type UserRow = typeof users.$inferSelect;    // o que vem de um SELECT
export type NewUserRow = typeof users.$inferInsert; // o que um INSERT aceita
```

| Tipo | Uso |
| --- | --- |
| `XRow` (`$inferSelect`) | Resultado de consultas. As colunas `notNull()` são obrigatórias; as outras, `T \| null`. |
| `NewXRow` (`$inferInsert`) | Entrada de `db.insert()`. Colunas com `default` ficam opcionais. |

Exemplos no código: `UserRow`, `LeagueRow`, `UserLeagueInterestRow`, `MilestoneRow`.

### Colunas `jsonb` e textos com valores conhecidos

Por padrão, uma coluna `jsonb` é `unknown`. O projeto declara o formato com `$type<…>()`:

```ts
// db/schema/notifications.ts
data: jsonb("data").$type<Record<string, unknown>>(),

// db/schema/quickbrick.ts — texto no banco, união de literais no TypeScript
kind: text("kind").$type<DiagramKind>().notNull(),
```

> [!WARNING]
> `$type<T>()` só muda o **tipo**. O banco não valida o conteúdo. Dados `jsonb` vindos do cliente precisam passar por uma função de validação ou sanitização antes de gravar, como `sanitizeProject()` no Criador de Arenas (`features/quickbrick/arena-builder/lib/project.ts`).

### Enums do Postgres

Os enums de `db/schema/enums.ts` (`personaTypeEnum`, `leagueRelationEnum`, `teamRoleEnum`) e `testModeEnum` viram uniões de strings nos tipos inferidos. Por isso, `UserRow["personaType"]` é `"competidor" | "mentor_tecnico" | "entusiasta" | "organizador" | null`.

## A pasta `types/`

Desde a v2026.10, [`types/`](https://github.com/ohthias/roboStage/tree/main/types) guarda **só** o que é global:

| Arquivo | Conteúdo |
| --- | --- |
| `league.ts` | `League` (`"fll" \| "ftc" \| "obr"`), `FllSeason` e `Season`. |
| `web-serial.d.ts` | Declarações da **Web Serial API**, que o `lib.dom` do TypeScript ainda não traz. |
| `web-bluetooth-usb.d.ts` | Declarações de **Web Bluetooth** e **WebUSB**, usadas pelo Anatix com Pybricks. |

## Tipos das funcionalidades

Os formatos que **não** são linhas do banco (estados de editores, DTOs e configurações de ferramentas) ficam junto da funcionalidade:

| Arquivo | Conteúdo |
| --- | --- |
| `features/labtest/types.ts` | `FieldType` (`number`, `boolean`, `text`, `select`, `duration`), `ModeId`, `FieldDefinition`, `TestEntry`, `TestRecord`. |
| `features/labtest/anatix/types.ts` | Frames, métricas e sessões da telemetria. |
| `features/stagebook/types/labels.ts` | `LabelableKind`, `TagDTO`, `MilestoneDTO`, `ResourceLabels` e a lista `LABELABLE_KINDS`. |
| `features/stagebook/types/team-workspace.ts` | Resumos da página da equipe: `TeamBoardSummary`, `TeamLabTestSummary`, `TeamMemberSummary`… |
| `features/stagebook/types/preferences.ts` | `UserPreferences` e `DEFAULT_PREFERENCES`. |
| `features/stagebook/types/` (`journal.ts`, `legacy.ts`, `training.ts`, `pins.ts`, `folders.ts`) | Diário, Legado, treinos, fixados e pastas. |
| `features/thinklab/types.ts` | Elementos, estilos e estado do quadro do ThinkLab. |
| `features/empathy-map/types.ts`, `features/flashqa/types.ts`, `features/timers/types.ts`, `features/quickdoc/types.ts` | Estado de cada ferramenta. |
| `features/quickbrick/<ferramenta>/types.ts` | Estado de cada ferramenta do QuickBrick (Sharks Simulator, Matriz de Risco, Mapa de calor, Criador de Arenas…). |
| `features/quickscout/lib/types.ts` | Eventos, equipes, partidas e o `DataMode` (`live`, `fixtures`, `disabled`). |

> [!TIP]
> Tipos usados por **uma única funcionalidade** ficam nela. Quando duas funcionalidades passam a usar o mesmo tipo, ele sobe: para `types/`, se for realmente global, ou para o módulo compartilhado de onde vem a regra.

## Padrões usados no projeto

### Uniões discriminadas

O escopo do Stagebook é o exemplo central. O campo `type` decide quais outros campos existem:

```ts
// features/stagebook/lib/scope.ts
export type StagebookScope =
  | { type: "personal"; userId: string }
  | { type: "team"; teamId: string; userId: string; role: TeamRole };

export type TeamScope = Extract<StagebookScope, { type: "team" }>;
```

Depois de `if (scope.type === "team")`, o TypeScript sabe que `scope.teamId` e `scope.role` existem.

O resultado das Server Actions segue o mesmo padrão:

```ts
// lib/action-result.ts
export type ActionResult<T = void> =
  | { ok: true; data: T }
  | { ok: false; error: string };
```

### Catálogos com `as const` e `keyof typeof`

Listas fixas são escritas uma vez como valor, e o tipo é derivado delas. Assim o tipo nunca diverge do dado:

```ts
// features/leagues/shared/lib/routes.ts
export const FLL_SCORE_SEASONS = ["bioglow", "unearthed", "submerged", "masterpiece"] as const satisfies readonly FllSeason[];

export const COMPETITION_ROUTES = {
  "score/[season]": { leagues: FLL, params: { season: FLL_SCORE_SEASONS } },
  // ...
} as const satisfies Record<string, CompetitionRoute>;

export type CompetitionRoutePattern = keyof typeof COMPETITION_ROUTES; // "" | "docs" | "score/[season]" | …
```

### `satisfies`

Confere a forma de um objeto **sem perder** os tipos literais inferidos:

```ts
// features/leagues/shared/lib/navigation.ts
menus: [ /* ... */ ] satisfies NavMenuGroup[],
```

### Type guards

Valores que chegam de fora (cookie, banco, formulário) são estreitados com funções `value is T`:

```ts
// features/stagebook/lib/team-permissions.ts
export function isTeamRole(value: unknown): value is TeamRole {
  return typeof value === "string" && (TEAM_ROLES as readonly string[]).includes(value);
}
```

Outros exemplos: `isCompetitionKey()`, `isPersonaType()`, `isConfereAICompetition()` e `isCompeticao()`. Para chaves de objetos, os guards usam `Object.prototype.hasOwnProperty.call`, nunca `in`, que também aceita `constructor` e `toString`. Quando o valor é desconhecido, o padrão é **falhar fechado**: um cargo inválido vira `colaborador`, sem privilégios.

### `Record` com chave tipada

Matrizes e tabelas de configuração usam `Record<UniãoDeChaves, Valor>`. Se alguém adicionar um cargo novo a `TeamRole`, o compilador aponta todos os `Record<TeamRole, …>` incompletos.

```ts
const MATRIX: Record<TeamCapability, readonly TeamRole[]> = { /* ... */ };
```

## Entrada não confiável

O TypeScript não existe em tempo de execução. Tudo que vem do navegador (argumentos de Server Actions, corpo de requisições, `params`, cookies) deve ser tratado como `unknown` até ser validado.

Para argumentos de Server Actions, o projeto usa funções pequenas em [`features/stagebook/lib/validation.ts`](https://github.com/ohthias/roboStage/blob/main/features/stagebook/lib/validation.ts), que recebem `unknown` e devolvem o tipo certo ou lançam `ValidationError` com uma mensagem em português:

| Função | Devolve |
| --- | --- |
| `requireText(value, label, { minLength, maxLength })` | `string` limpa (espaços normalizados). |
| `optionalText(value, maxLength)` | `string \| null` |
| `requireOneOf(value, opções, label)` | Um dos literais permitidos. |
| `requireEmail(value)` | `string` |
| `requireUuid(value, label)` / `optionalUuid` | UUID validado. |
| `requireDate(value, label)` / `optionalDate` | `Date` |

Exemplo ilustrativo (as actions reais, como as de `features/quickbrick/notebook/`, seguem este formato):

```ts
export async function renameBoard(id: unknown, name: unknown) {
  return runAction(async () => {
    const boardId = requireUuid(id, "quadro");
    const title = requireText(name, "o nome do quadro", { maxLength: 80 });
    // ... escopo, permissão e gravação
  });
}
```

`runAction()` (`lib/action-result.ts`) converte `ValidationError` e `StagebookAuthError` em `{ ok: false, error }`. A mensagem chega ao usuário porque, em produção, o Next.js esconde a mensagem de erros lançados por Server Actions.

### Zod para dados importados e externos

Desde a v2026.10, o **Zod** (`zod`) valida dados maiores que chegam de fora: parâmetros e respostas da FIRST FTC Events API no QuickScout (`features/quickscout/lib/schemas.ts`), arquivos importados pela pessoa (planos da Estratégia da Aliança, sessões do Cycle Test, perfis do Na Mão) e o link de TeleOp do QuickScout.

```ts
// features/quickscout/lib/schemas.ts
export const seasonSchema = z.coerce.number().int().min(MIN_SEASON).max(MAX_SEASON);
```

Os schemas de parâmetros do visitante são estritos. Os de respostas da FIRST são tolerantes: campos ausentes viram `undefined`, campos extras são ignorados e um item com tipo errado é descartado sem derrubar a lista. Um `ZodError` vira `400 Parâmetros inválidos` na casca dos endpoints do QuickScout.

## Tipos de componentes e páginas

- **Props de página** recebem `params` e `searchParams` como `Promise` (veja [Arquitetura das rotas](rotas.md#segmentos-dinâmicos)).
- **Componentes cliente** declaram as props com um `type` ou `interface` local. Os dois estilos aparecem no código: funções com props tipadas e `React.FC<Props>`.
- **Ícones** em catálogos usam o tipo `LucideIcon` de `lucide-react`.
- **Server Components assíncronos** podem ser `async function` e retornar JSX diretamente.

## Boas práticas

- Derive tipos de valores (`as const`, `typeof`, `$inferSelect`) em vez de reescrevê-los à mão.
- Evite `any`. Para dados externos, use `unknown` e uma função de validação.
- Prefira uniões de literais (`"runs" | "custom"`) a `string` quando o conjunto é fechado.
- Não use `as` para "convencer" o compilador sobre dados vindos de fora. Valide.
- Ao adicionar uma coluna, atualize o schema primeiro: os tipos `Row` acompanham sozinhos.
