# Contextos React e hooks

Esta página documenta os contextos React e hooks reutilizáveis do RoboStage **v2026.10**, responsáveis por compartilhar estado, encapsular operações e centralizar cálculos usados pela interface.

Desde a v2026.10 não há mais as pastas `hooks/` e `app/context/`. Os providers globais ficam em `components/providers/`, os hooks genéricos em `lib/hooks/`, os da Stage UI em `components/stage/` e os de cada funcionalidade em `features/<funcionalidade>/hooks/`.

As regras de negócio compartilhadas estão em [Utilitários e regras de negócio](utilitarios.md).

## 1. Providers globais

**Arquivo:** [`components/providers/index.tsx`](https://github.com/ohthias/roboStage/blob/main/components/providers/index.tsx)

`AppProviders` monta, na ordem certa, `ClerkProvider` → `ToastProvider` → `ConfirmProvider`, e é usado uma única vez em `app/layout.tsx`.

| Provider | Hook | Arquivo |
| --- | --- | --- |
| `ClerkProvider` | — | `components/providers/ClerkProvider.tsx` (localização em português) |
| `ToastProvider` | `useToast()` | `components/providers/ToastContext.tsx` |
| `ConfirmProvider` | `useConfirm()` | Reexportado da Stage UI (`components/stage/core/Modals.tsx`) |
| `ThemeController` | — | `components/providers/ThemeController.tsx` |

### Notificações (`useToast`)

Desde a v2026.9, os avisos são desenhados pela Stage UI. `useToast()` mantém a API antiga como ponte, para não mudar as chamadas existentes:

| Operação | Descrição |
| --- | --- |
| `addToast(message, type?, duration?)` | Mostra um aviso. `type`: `info` (padrão), `success`, `warning` ou `error`. |
| `removeToast(id)` | Remove um aviso. |
| `clearToasts()` | Remove todos. |

O hook deve ser usado dentro de um `ToastProvider`; caso contrário, lança um erro.

### Confirmação (`useConfirm`)

Confirmação por Promise, sem refs nem estado local:

```tsx
const confirm = useConfirm();

async function onDelete() {
  const ok = await confirm({ title: "Excluir o quadro?", intent: "danger" });
  if (ok) await deleteBoard(id);
}
```

## 2. Hooks genéricos (`lib/hooks/`)

| Hook | Responsabilidade |
| --- | --- |
| `useIsMobile()` | `true` em telas estreitas (`use-mobile.ts`). |
| `useUndoable(initial, limit = 100)` | Valor com histórico de desfazer/refazer. Devolve `value`, `ref` (sempre o valor mais recente), `live` (muda sem criar ponto no histórico), `commit`, `checkpoint`, `undo`, `redo`, `canUndo` e `canRedo`. |
| `useUndoShortcuts(undo, redo)` | Atalhos Ctrl/⌘+Z, Ctrl/⌘+Shift+Z e Ctrl/⌘+Y, ignorando campos de texto. |
| `useChangeNotifier(value, onChange?)` | Chama `onChange` quando o valor muda, sem disparar na primeira renderização. |

Os editores do QuickBrick (Criador de Arenas, Estratégia da Aliança, Design de palcos…) usam `useUndoable` com `useUndoShortcuts`.

## 3. Hooks da Stage UI

| Hook ou função | Arquivo | Responsabilidade |
| --- | --- | --- |
| `useLowPower()` | `components/stage/core/Perf.tsx` | `true` no **modo leve** (`<html data-perf="lite">`). Reativo: acompanha a troca de preferência. `false` no servidor. |
| `isLowPower()` | idem | O mesmo, sem React. |
| `getPerfPreference()`, `setPerfPreference(pref)` | idem | Lê e grava a preferência deste navegador (`"auto"`, `"lite"` ou `"full"`, na chave `stage:perf` do `localStorage`). |
| `useInView(options)` | `components/stage/core/Motion.tsx` | Observa se o elemento está na tela. Com `once: false`, acompanha a entrada e a saída. |
| `usePauseOffscreen(enabled?)` | idem | Pausa animações em laço quando o elemento sai da tela. |

Use `useLowPower()` para desligar efeitos caros no JS (filtros, medição na rolagem, animações em laço). No CSS, use a variante `perf-lite:`.

## 4. Pontuação

**Arquivo:** [`features/scoring/hooks/useScoreCalculator.ts`](https://github.com/ohthias/roboStage/blob/main/features/scoring/hooks/useScoreCalculator.ts)

`useScoreCalculator(data)` mantém os valores das missões e das penalidades e calcula:

- a pontuação individual de cada missão;
- a soma das missões;
- a faixa de penalidade aplicável;
- a pontuação final.

O hook usa `useMemo` para não recalcular quando os dados não mudam. O LabTest da Future Edition usa as mesmas regras.

## 5. LabTest e Anatix

| Hook | Arquivo | Responsabilidade |
| --- | --- | --- |
| `useCreateTest()` | `features/labtest/hooks/useCreateTest.ts` | Estado do formulário de criação de teste (modos, missões, CalibraBot, parâmetros personalizados). |
| `useFutureEditionData()` | `features/labtest/hooks/useFutureEditionData.ts` | Carrega as missões da Future Edition. |
| `useHotkey(key, handler, { mod, enabled })`, `useModKey()`, `modKeyLabel()` | `features/labtest/hooks/useHotkey.ts` | Atalhos de teclado (usados na exportação). |
| `useAnatixSerial()` | `features/labtest/anatix/hooks/useAnatixSerial.ts` | Conexão Web Serial com Arduino e leitura dos frames. |
| `useAnatixPybricks()` | `features/labtest/anatix/hooks/useAnatixPybricks.ts` | Conexão com hubs LEGO por Web Bluetooth ou WebUSB, início e parada do programa. |

> [!NOTE]
> Os hooks `useTests`, `useTest`, `useSaveEntries` e `useMissionCatalog` (`hooks/useLabTests.ts`) não existem mais. A leitura acontece nos Server Components e a escrita em Server Actions (`features/labtest/actions/`). Para as missões no navegador, use `lib/data/missions-client.ts`.

## 6. QuickBrick Studio

| Hook | Arquivo | Responsabilidade |
| --- | --- | --- |
| `useHeatmap(initial?)` | `features/quickbrick/heatmap/hooks/useHeatmap.ts` | Pontos, configurações e histórico do mapa de calor. |
| `useGamepads()` | `features/quickbrick/gamepad/hooks/useGamepads.ts` | Leitura dos controles pela Gamepad API (Na Mão). |
| `usePlayback()` | `features/quickbrick/alliance-strategy/hooks/usePlayback.ts` | Reprodução das trajetórias da Estratégia da Aliança. |
| `useLogProcessor()` | `features/quickbrick/debug-deck/hooks/useLogProcessor.ts` | Processamento dos logs do DebugDeck no navegador. |
| `useGearProject()` | `features/quickbrick/gear-simulator/hooks/useGearProject.ts` | Projeto do Simulador de engrenagens. |
| `useSerialConnection()`, `useSensorReadings()`, `useSensorCalibration()`, `useSurfaceDetection()`, `useReflectLabConfig()`, `useDemoSource()` | `features/quickbrick/reflectlab/hooks/` | Conexão, leitura, calibração e detecção de superfícies do ReflectLab. |

`useHeatmap` expõe:

| Operação | Descrição |
| --- | --- |
| `addPoint(x, y)` | Adiciona um ponto às coordenadas informadas. |
| `removeNearest(x, y)` | Remove o ponto mais próximo. |
| `deleteById(id)` | Remove um ponto pelo identificador. |
| `clear()` | Limpa os pontos. |
| `undo()` | Desfaz a alteração anterior. |
| `setMode(mode)` | Atualiza o modo de operação. |
| `setSeason(season)` | Define a temporada. |
| `setConfig(patch)` | Atualiza as configurações a partir de um conjunto parcial de alterações. |

## 7. Outros

| Hook | Arquivo | Responsabilidade |
| --- | --- | --- |
| `useFlashQA()` | `features/flashqa/hooks/useFlashQA.ts` | Estado do Recall (tema, cartas, progresso). |
| `useMultiTimer()` | `features/timers/hooks/useMultiTimer.ts` | Cronômetros e grupos do MultiTimer. |
| `useWakeLock()` | `features/timers/hooks/useWakeLock.ts` | Mantém a tela acesa durante um cronômetro. |
| `useEnsureActiveOrganization()` | `features/stagebook/hooks/use-ensure-active-org.ts` | Mantém a organização ativa do Clerk igual à equipe do cookie `stagebook_team_id`. |

## 8. Organização do código

| Diretório | Responsabilidade |
| --- | --- |
| [`components/providers/`](https://github.com/ohthias/roboStage/tree/main/components/providers) | Providers globais (`AppProviders`). |
| [`components/stage/`](https://github.com/ohthias/roboStage/tree/main/components/stage) | Stage UI, incluindo modo leve e motion. |
| [`lib/hooks/`](https://github.com/ohthias/roboStage/tree/main/lib/hooks) | Hooks genéricos, sem regra de nenhuma funcionalidade. |
| [`features/`](https://github.com/ohthias/roboStage/tree/main/features) | Hooks de cada funcionalidade, em `hooks/`. |

## 9. Documentação relacionada

- [Páginas e rotas](paginas.md) — catálogo de páginas e caminhos da aplicação.
- [Referência de APIs](apis.md) — endpoints HTTP.
- [Utilitários e regras de negócio](utilitarios.md) — funções compartilhadas e lógica de domínio.
