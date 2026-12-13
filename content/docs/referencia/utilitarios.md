# Utilitários e regras de negócio

Desde a v2026.10, a antiga pasta `utils/` não existe mais. As regras de negócio ficam na funcionalidade a que pertencem, em `features/<funcionalidade>/lib/`, e o que não tem regra de nenhuma funcionalidade fica em [`lib/`](https://github.com/ohthias/roboStage/tree/main/lib).

A organização mantém os cálculos e as regras separados da camada visual, para que páginas, Server Actions e testes usem a mesma fonte.

## 1. Visão geral dos módulos

| Diretório ou arquivo | Responsabilidade | Antes da v2026.10 |
| --- | --- | --- |
| `lib/` | Transversal: dados estáticos, `asset()`, R2, áudio, formatação, `ActionResult` e hooks genéricos. | `utils/data/`, `utils/audio.ts`, `utils/format-bytes.ts`, `utils/quickbrick/r2.ts` |
| `features/leagues/shared/lib/` | Catálogo, navegação, rotas, guardas e documentos das competições. | `utils/competitions/` |
| `features/leagues/fll/`, `ftc/`, `obr/` | Regras e dados de cada liga. | `utils/competitions/fll/`, `utils/competitions/obr/` |
| `features/scoring/lib/` | Pontuação da FLL. | `utils/scores.ts`, `utils/quickbrick/scoring.ts` |
| `features/labtest/lib/`, `features/labtest/anatix/lib/` | Catálogo, modos, estatísticas, pontuação das execuções e telemetria. | `utils/labtest/` |
| `features/stagebook/lib/` | Escopo, permissões, validação, ordenação, Diário, Legado, treinos, transferência. | `utils/stagebook/` |
| `features/quickbrick/<ferramenta>/lib/` | Lógica de cada ferramenta do QuickBrick. | `utils/quickbrick/`, `utils/heatmap/` |
| `features/quickscout/lib/` | QuickScout: validação, normalização, cálculos e cliente da FIRST. | — |
| `features/quickdoc/lib/` | Modelos e exportação em PDF do QuickDoc. | — |
| `features/thinklab/lib/` | Bibliotecas, modelos, renderização e exportação dos quadros. | `utils/thinklab/` |
| `features/empathy-map/lib/` | Análise e exportação do mapa de empatia. | `utils/EmpathyMap/` |
| `features/institutional/lib/` | Notícias, documentos legais, comunidade, releases, licenças e changelog. | `utils/institutional/` |
| `components/stage/` | Stage UI, incluindo o modo leve (`core/Perf.tsx`, `core/perf-script.ts`). | — |

## 2. Transversal (`lib/`)

| Arquivo | Responsabilidade |
| --- | --- |
| `data/static-data.ts` | **Servidor** (`server-only`). Importa os JSON de `data/` (`MISSIONS_CATALOG`, `FUTURE_EDITION_DATA`, `TOOLS_ABOUT`). Como são importados, entram no bundle do servidor no build, sem ler o disco a cada requisição. |
| `data/missions-client.ts` | **Navegador**. Ponto único para componentes cliente carregarem missões: `loadMissionCatalog()`, `loadSeasonMissions(season)`, `loadMissionSource()`. Usa `/api/data/missions/*` e imports sob demanda. |
| `assets.ts` | `asset("/images/...")`, tipado pelo manifesto `assets-manifest.ts` (gerado por `npm run data:assets`): um caminho que não existe em `public/` não compila. Também `PUBLIC_DIRS`, `missionThumb(season, id)` e `stagebookCover(id)`. |
| `r2.ts` | Cliente mínimo do Cloudflare R2 (`aws4fetch`). Assina URLs para upload direto e confere o objeto com `HEAD`. Só no servidor. |
| `audio.ts` | `playSound(type)`, `setSoundVolume(volume)` e `unlockAudio()`. Tipos: `start`, `warning`, `end`, `tick`, `go`, `cycle`, `fail`, `goal`. |
| `format.ts` | `formatBytes(bytes)`: B, KB, MB e GB (base 1024), no padrão pt-BR. |
| `action-result.ts` | `ActionResult<T>`, `runAction()` e `unwrapAction()`: erros esperados viram `{ ok: false, error }` com mensagem em português (veja [Tipagem](../tipagem.md#entrada-não-confiável)). |
| `hooks/` | `useIsMobile`, `useUndoable`, `useUndoShortcuts`, `useChangeNotifier` (veja [Contextos e hooks](hooks.md#2-hooks-genéricos-libhooks)). |

> [!IMPORTANT]
> Componentes cliente não devem importar os JSON das temporadas diretamente. Isso colocaria todas as temporadas no JavaScript da página. Use `loadSeasonMissions()`, que baixa só a temporada necessária.

## 3. Competições

Diretório: [`features/leagues/shared/lib/`](https://github.com/ohthias/roboStage/tree/main/features/leagues/shared/lib)

| Arquivo | Responsabilidade |
| --- | --- |
| `competicoes.ts` | Catálogo das competições suportadas (`fll`, `ftc`, `obr`). |
| `competicoes-map.ts` | Associa cada competição à sua home (`FLLHome`, `FTCHome`, `OBRHome`). |
| `routes.ts` | **Lista única das rotas**: `COMPETITION_ROUTES`, `isCompetitionKey()`, `isCompetitionRouteAllowed()`, `isKnownCompetitionPath()`, `publicSitemapPaths()`, `requiresAuth()`. Sem dependências de servidor nem de React, porque o proxy roda no edge. Veja [Arquitetura das rotas](../rotas.md#lista-única-de-rotas). |
| `route-guard.tsx` | `competitionRouteLayout(padrão)` e `leagueOnlyLayout(liga)`: layouts de servidor que respondem 404 quando a página não existe para a liga. |
| `navigation.ts` | `NAVIGATION`, `NAVIGATION_MAIN_LINKS` e `NAVIGATION_MAIN_MENUS`. |
| `nav-model.ts` | `buildNavModel(competicao)`: transforma a navegação numa lista de `link` e `group` que o desktop e o celular percorrem igual. Também `competitionOptions()`, `isActivePath()` e `isGroupActive()`. |
| `hero.ts` | `HERO_CONFIG`, a configuração visual das homes das ligas. |
| `league-branding.ts` | Cores e marcas das ligas. |
| `docs.ts` | Carrega e agrupa os documentos de cada liga (`readRawDocs(liga)`) e `isCompeticao()`. |
| `site.ts` | URL base do site (`SITE_URL`), usada no sitemap. |

## 4. FLL

| Diretório | Responsabilidade |
| --- | --- |
| `features/leagues/fll/confere-ai/` | Checklists do Confia, mas confira!: `createDefaultConfereAIState`, `mergeChecklistItems`, `calculateProgress`, `findNextPendingItem`, `getChecklistsForMode`, `getConfereAIState`, `setConfereAIState`, `resetConfereAIState` e `isConfereAICompetition`. O hook `useConfereAI` junta tudo. |
| `features/leagues/fll/mission-guide/lib/` | Tipos, normalização e funções auxiliares do Guia de Missões. |
| `features/leagues/fll/partiu-mesa/lib/` | Partiu Mesa: cálculos, normalização, armazenamento local, Markdown e PDF. O relógio usa o hook `useClockTick`. |
| `features/leagues/fll/guides/` | Guias de iniciantes (Challenge e Explore). |

### 4.1. Pontuação

Diretório: [`features/scoring/lib/`](https://github.com/ohthias/roboStage/tree/main/features/scoring/lib)

| Arquivo | Responsabilidade |
| --- | --- |
| `scores.ts` | Cálculos gerais de pontuação, detalhamento por missão e soma do resultado final. |
| `mission-scoring.ts` | Converte os JSON brutos de uma temporada num modelo consistente: tipos `switch` e `range`, missões e sub-missões, pré-requisitos, pontos obtidos e máximos, e atualização de uma missão sem modificar o original. Usado pelo pontuador e pela Tabela de missões. |

## 5. FTC

| Arquivo ou diretório | Responsabilidade |
| --- | --- |
| `features/leagues/ftc/lib/biobuzz.ts` | Números da temporada BIOBUZZ: `SEASON`, `MATCH_TIMING` (30 s de AUTO, 8 s de transição, 120 s de TeleOp), `POINTS`, `RANKING_POINTS`, `FIELD_COUNTS`, `STRATEGY_PHASES` e as funções de pontuação. |
| `features/leagues/ftc/lib/` (`score.ts`, `arena.ts`, `matchTimer.ts`, `strategy.ts`, `storage.ts`) | Pontuador, arena, timer de partida e armazenamento local. |
| `features/leagues/ftc/awards/` | Catálogo do Award Explorer. |
| `features/leagues/ftc/cycle-test/lib/` | Sessões do Cycle Test, com schema Zod para importação. |

### 5.1. QuickScout

Diretório: [`features/quickscout/lib/`](https://github.com/ohthias/roboStage/tree/main/features/quickscout/lib) (há um `README.md` em `features/quickscout/`)

| Arquivo | Responsabilidade |
| --- | --- |
| `schemas.ts` | Zod: parâmetros do visitante (estritos) e respostas da FIRST (tolerantes). |
| `normalize.ts` | Converte as respostas da FIRST para os tipos do QuickScout. |
| `calculations/` | `computeOpr()` (OPR/DPR por mínimos quadrados com regularização, `ridgeLeastSquares`), `computeEventAnalytics()`, `reliabilityFor()`, `rankPartners()`, `simulateSelection()`, `simulateMatchup()` e estatísticas (`mean`, `stdev`, `median`, `slope`). |
| `search.ts` | `searchEvents()` e `searchTeams()`. |
| `teleop-link.ts` | Link que abre a Estratégia da Aliança com os parâmetros da partida. |
| `server/config.ts` | Credenciais, limites (`limits()`) e modo (`dataMode()`: `live`, `fixtures` ou `disabled`). Só no servidor. |
| `server/first-client.ts` | Cliente da FIRST FTC Events API. |
| `server/cache.ts`, `server/sync.ts` | Cache compartilhado no banco, *lease* contra consultas duplicadas, `getEventBundle()`, `getTeamProfile()`, `requestRefresh()`. |
| `server/rate-limit.ts` | Contagem por visitante e à FIRST (`hit()`, `visitorKey()`). |
| `server/http.ts` | `quickscoutRoute()`: a casca dos endpoints, com limites, erros sanitizados e cabeçalhos (veja [APIs](apis.md#quickscout)). |
| `server/fixtures.ts`, `server/geocode.ts` | Dados simulados e geocodificação dos locais. |

## 6. OBR

| Arquivo ou diretório | Responsabilidade |
| --- | --- |
| [`features/leagues/obr/score/lib/scoring.ts`](https://github.com/ohthias/roboStage/blob/main/features/leagues/obr/score/lib/scoring.ts) | Regras de pontuação do Resgate: `HAZARD_DEFS`, `checkpointRate()`, multiplicadores de vítimas e `breakdown(round)`, que devolve base, multiplicador, total e tempo de desempate. |
| `features/leagues/obr/score/lib/types.ts` | `Round`, `Hazards` e `Checkpoint`. |
| `features/leagues/obr/score/lib/roundTimer.ts` | Estado do cronômetro do round: 2 min de calibração, 5 min de round e −1 min por desistência de checkpoint. |
| `features/leagues/obr/teorica/lib/` | Níveis, questões, modos Treino e Simulado e histórico da Modalidade Teórica. |
| `features/leagues/obr/bug/` | Jornadas .BUG: `seguidor-de-linha/`, `desafios/` e `shared/` (progresso salvo no navegador). |

O Pontuador (`features/leagues/obr/score/components/`) e o LabTest (`features/labtest/lib/obr.ts`) chamam **o mesmo** `breakdown()`, então os dois sempre dão o mesmo resultado. Mudanças de regra devem acontecer só em `scoring.ts`.

> [!TIP]
> `breakdown()` calcula em décimos inteiros (`13`, `11`, `15`) em vez de `1.3`, `1.1` e `1.5`, para evitar erros de ponto flutuante. Mantenha esse padrão ao adicionar multiplicadores.

## 7. LabTest

Diretório: [`features/labtest/lib/`](https://github.com/ohthias/roboStage/tree/main/features/labtest/lib)

| Arquivo | Responsabilidade |
| --- | --- |
| `catalog.ts` | Catálogo e campos dos testes e variante de run (FLL, Future Edition, OBR). |
| `fll.ts` | Regras e dados da FLL. |
| `fll-run-score.ts` | `computeFllRunBreakdown()` e `fllPrecisionPoints()`: missões, inspeção de equipamentos (`EL`) e discos de precisão (`PT`) do Round 2:30 e da Run completa. |
| `fll-analysis.ts` | Análise missão a missão: `missionMaxPoints()`, `missionsForTest()`, `fllEntryScore()`. |
| `execution-score.ts` | `scoreEntries()`: pontuação das execuções para os gráficos e os treinos. |
| `future-edition.ts` | Partidas da Future Edition registradas como eventos com carimbo de tempo. O placar é recalculado reproduzindo os eventos. |
| `obr.ts` | Rodada da OBR Resgate: usa `breakdown()` e guarda tentativas de perigos, falhas e a linha do tempo da sala. |
| `kit-ia.ts`, `obr-presets.ts` | Testes prontos do CalibraBot (kit LEGO CS & AI e OBR Resgate). |
| `calc.ts` | Campos calculados dos presets: calculados ao vivo no formulário e de novo no servidor. |
| `chart-data.ts`, `view-dashboard.ts` | Dados dos gráficos e dos blocos do Meu painel. |
| `list-filters.ts` | Filtros e ordenação da lista na URL: `parseListFilters()`, `applyListFilters()`, `listHref()`. |
| `mission-images.ts` | Gerado por `npm run data:mission-images`. **Não edite à mão.** |
| `modes.tsx` | Configurações dos modos de teste. |
| `stats.ts` | Métricas e estatísticas das execuções (`computeFieldStats`, que trata booleanos, números e durações de forma diferente). |

### 7.1. Anatix

Diretório: `features/labtest/anatix/lib/`

| Arquivo | Responsabilidade |
| --- | --- |
| `protocol.ts` | Decodifica o protocolo Anatix v1 (o mesmo no Arduino e no Pybricks). |
| `pybricks.ts` | Comunicação com hubs LEGO (Bluetooth e USB), início e parada do programa. |
| `store.ts` | Acumula os frames. |
| `analysis.ts` | Séries, mapas e estados (`ANX_STATE`, `ANX_EVENT`). |
| `dashboard.ts` | Blocos e layout do painel do laboratório (exportação e importação em `.json`). |

## 8. Stagebook: escopo, permissões e validação

Diretório: [`features/stagebook/lib/`](https://github.com/ohthias/roboStage/tree/main/features/stagebook/lib)

### 8.1. Escopo e permissões

| Arquivo | Responsabilidade |
| --- | --- |
| `scope.ts` | `requireAuthenticatedUser()`, `resolveStagebookScope()`, `requireStagebookAccess()`, `requireTeamAccess()`, `scopeOwnership()`, `scopeKey()` e o cookie `stagebook_team_id`. |
| `permissions.ts` | `scopeWhere()`, `creatorScopeWhere()`, `isOwnedByScope()`, `requireRole()`, `assertSameScope()`, `requireCapability()` e `requireTeamScope()`. |
| `team-permissions.ts` | Matriz única de capacidades por cargo (`roleCan()`, `isStaffRole()`, `isTeamRole()`). |
| `clerk-roles.ts`, `clerk-org-roles.ts` | `mapClerkOrgRole()` e `reconcileClerkOrgRole()`: cargo do RoboStage a partir do Clerk. |
| `team-membership-sync.ts` | `syncClerkMembershipsFor()`: memberships aceitas aparecem mesmo sem o webhook. |
| `persona.ts`, `persona-lock.ts` | Tipos de conta, `personaCanCreateTeam()` e a trava de 48 horas para trocar o tipo. |

**Regra de segurança:** não confie no identificador de um recurso recebido do cliente. As operações no servidor validam autenticação, escopo e permissão antes de consultar ou modificar dados.

### 8.2. Dados do espaço

| Arquivo | Responsabilidade |
| --- | --- |
| `validation.ts` | Limpa e valida textos, UUIDs e datas; usa `ValidationError` para entradas inválidas. |
| `position.ts` | Calcula posições para inserir itens sem reordenar a lista inteira. |
| `labels-core.ts`, `label-colors.ts` | Tags e metas universais. O adaptador de etiquetas tem o método opcional `canWrite`, usado pelo Diário. |
| `journal-queries.ts` | Leituras do Diário: `listJournalEntries()`, `getJournalEntry()`, `listJournalTemplates()`, `findMyJournalEntryOn()`. |
| `legacy-core.ts` | Legado: `getTeamLegacy()`, `legacyStats()`, `legacySuggestions()` (o que o **Sincronizar** sugere). |
| `transfer-core.ts` | `listTransferCandidates()` e `transferToTeam()`: muda o dono dos itens, com pastas, subpáginas, tags e blocos sincronizados. |
| `training-core.ts`, `training-queries.ts` | Sessões de treino, escala e encerramento automático depois de 6 horas (`SESSION_IDLE_AUTO_END_MS`). |
| `team-activity.ts`, `team-activity-verbs.ts` | Feed de atividade da equipe. |
| `notify-internal.ts` | `notifyUsers()`: notifica membros de dentro de actions já validadas. |
| `page-links.ts` | Menções, backlinks, blocos sincronizados usados e decisões de uma página. |
| `document-history.ts` | Histórico de versões (as 5 mais recentes). |
| `pins-core.ts` | Fixados da barra lateral. |
| `team-queries.ts` | Leituras da página da equipe. Recebem um `teamId` **já validado** por `requireStagebookAccess`. |
| `league-features.ts` | O que cada liga libera no Dashboard (veja [Competições](../competicoes.md#recursos-por-liga-no-dashboard)). |
| `user-leagues.ts` | Ligas que o usuário acompanha, ordenadas por código. |
| `usage.ts` | Consumo do usuário: quantos itens tem e quanto espaço ocupam. |
| `preferences-core.ts` | Leituras de preferências usadas pelo servidor, fora de arquivos `"use server"`. |

### 8.3. Server Actions compartilhadas

Diretório: `features/stagebook/actions/`

| Arquivo | Responsabilidade |
| --- | --- |
| `teams.ts` | Criação, listagem e troca de equipe. |
| `notifications.ts` | Criação, listagem e marcação de notificações. |
| `tags.ts`, `milestones.ts` | Tags e metas (critérios, conclusão e reabertura). |
| `journal.ts`, `legacy.ts`, `transfer.ts` | Diário, Legado e transferência. |
| `training.ts`, `roster.ts` | Sessões de treino e escala de funções. |
| `pins.ts`, `preferences.ts`, `account.ts`, `team-resources.ts` | Fixados, preferências, conta e recursos da equipe. |

## 9. QuickBrick Studio

### 9.1. Caderno do robô

`features/quickbrick/notebook/lib/notebook.ts` guarda os tipos e limites compartilhados por cliente e servidor: `NOTEBOOK_MAX_PHOTOS`, `PHOTO_MAX_BYTES`, `STUDIO_MAX_BYTES`, `PHOTO_TYPES`, `DIAGRAM_KINDS`. Os arquivos vão para o R2 por `lib/r2.ts`.

### 9.2. Mapa de calor

Diretório: `features/quickbrick/heatmap/lib/`

| Função | Responsabilidade |
| --- | --- |
| `renderHeatmap`, `renderTable`, `renderMissions` | Desenham a intensidade dos pontos, o tapete e as zonas das missões. |
| `computeStats` | Estatísticas dos dados. |
| `getLocalIntensity`, `findNearestPoint` | Consultas por posição. |
| `getMissions`, `loadMatMissions`, `missionHeat` | Zonas de missão da temporada e do Sharks Simulator. |
| `exportCanvasPNG`, `getCanvasDataURL` | Exportação do canvas. |

O hook `useHeatmap` (`features/quickbrick/heatmap/hooks/`) usa essa camada (veja [Contextos e hooks](hooks.md#6-quickbrick-studio)).

### 9.3. Criador de Arenas (OBR Prática)

Diretório: [`features/quickbrick/arena-builder/lib/`](https://github.com/ohthias/roboStage/tree/main/features/quickbrick/arena-builder/lib)

| Arquivo | Responsabilidade |
| --- | --- |
| `types.ts` | `Shape`, `Hazard`, `Rot` (0–3, em passos de 90°), `Tile`, `Board`, `Wall`. |
| `tiles.ts` | Ladrilhos de 30 cm, formatos, perigos e conexões. |
| `rescue.ts` | Geometria da sala de resgate: paredes, porta, cantos, vítimas. |
| `project.ts` | Colisões entre tablados e com a sala, posição livre para a sala e `sanitizeProject()` para dados vindos do cliente. |
| `analysis.ts` | `analyzePath()` e `analyzeRescue()`: conferências do percurso e linhas de pontuação. A verificação clicável aponta o problema no mapa. |
| `export.ts` | Exporta a arena em SVG e PNG, sem as camadas de interação. |

### 9.4. Criador de cenas e Design de palcos (OBR Artística)

| Diretório | Responsabilidade |
| --- | --- |
| `features/quickbrick/stage-map/lib/` | Criador de cenas: `model.ts` e `show-types.ts` (apresentação), `choreo.ts`, `interp.ts` e `kinematics.ts` (keyframes e movimento), `clock.ts` e `audio.ts` (timeline com a música), `collision.ts`, `rules.ts` e `evaluate.ts` (colisões e regras da Artística 2026), `stage.ts` (medidas do manual), `migrate.ts` (apresentações antigas) e `exports.ts`. |
| `features/quickbrick/stage-design/` | Design de palcos em 2D e 3D. |

### 9.5. Outras ferramentas

| Diretório | Responsabilidade |
| --- | --- |
| `features/quickbrick/gear-simulator/` | Perfil evolvente, montagem, simulação cinemática (React Three Fiber) e exportação STL. |
| `features/quickbrick/reflectlab/` | Web Serial, calibração, detecção de superfícies e gerador de firmware Arduino. |
| `features/quickbrick/alliance-strategy/` | Prancheta tática, conflitos na reprodução e conversão dos planos do antigo Strategy Builder (`lib/storage.ts`, com Zod). |
| `features/quickbrick/gamepad/` | Gamepad API, perfis por piloto (Zod) e diagnóstico. |
| `features/quickbrick/debug-deck/` | Leitura de logcat, CSV e JSON, regras de diagnóstico, telemetria e relatório com revisão de privacidade. |
| `features/quickbrick/shared/` | Biblioteca local (`LocalLibrary`, `ShortcutsDialog`, `StatusBar`) e `ferramentasPorCompeticao` (`lib/ferramentas.data.tsx`). |

## 10. QuickDoc

Diretório: `features/quickdoc/lib/`

| Arquivo | Responsabilidade |
| --- | --- |
| `templates/` | Modelos por área (`competicao`, `comunicacao`, `engenharia`, `gestao`, `pesquisa`), universais ou por liga. |
| `model.ts`, `values.ts`, `text.ts` | Modelo do documento e preenchimento. |
| `pdf.ts` | `renderPdf()` e `exportPdf()` com `jspdf` e `jspdf-autotable`: A4 ou A5, retrato ou paisagem, texto selecionável. |
| `logo.ts`, `storage.ts`, `search.ts` | Logotipo da equipe, armazenamento local e busca de modelos. |

## 11. ThinkLab

Diretório: [`features/thinklab/lib/`](https://github.com/ohthias/roboStage/tree/main/features/thinklab/lib)

| Arquivo | Responsabilidade |
| --- | --- |
| `templates.ts` | Modelos prontos (`DIAGRAM_TEMPLATES`): Ishikawa, 5W2H, mapa de empatia, fluxogramas. |
| `component-library.ts` | Blocos de fluxograma, arquitetura e dados (`COMPONENT_LIBRARY`). |
| `graphic-assets.ts` | Elementos gráficos prontos, como mockups de interface. |
| `icon-library.tsx` | Ícones Lucide inseríveis. O elemento guarda só a chave (`iconName`); `getIconSvgMarkup()` e `getIconDataUrl()` geram a imagem. |
| `emoji-library.ts` | Catálogo de emojis por categoria. |
| `mission-cards.ts` | Cartões de missões liberados pelas ligas do usuário. |
| `rough-renderer.ts` | Traço "à mão" com roughjs: setas, curvas de Bézier e formas especiais. |
| `smart-snapping.ts` | Guias de alinhamento ao arrastar elementos (`computeSmartSnapping()`). |
| `media-cache.ts` | Cache das imagens usadas pelo canvas. |
| `svg-exporter.ts` | Exporta o quadro em SVG e PNG (`exportToSvgString()`, `downloadSvg()`, `downloadPng()`). |
| `jsonb-exporter.ts` | Formato `jsonb` usado para salvar o quadro no Postgres e a validação desse formato. |

> [!NOTE]
> `utils/thinklab/utils.ts` (`cn()`) foi removido na v2026.10: ele importava `clsx`, que não está no `package.json`, e fazia o `next build` falhar em instalações limpas.

## 12. Mapa de empatia

Diretório: `features/empathy-map/lib/`

| Função | Responsabilidade |
| --- | --- |
| `generateHeuristicAnalysis` | Agrupa e interpreta notas de pensamentos, sentimentos, falas e ações. |
| `exportMapToMarkdown` | Gera uma representação legível em Markdown. |
| `exportMapToCSV` | Converte os dados para CSV. |
| `downloadFile` | Inicia o download de um arquivo no navegador. |

## 13. Conteúdo institucional

Diretório: [`features/institutional/lib/`](https://github.com/ohthias/roboStage/tree/main/features/institutional/lib)

| Arquivo | Responsabilidade |
| --- | --- |
| `news.ts` | Lista notícias e busca uma pelo `slug`, com a tag de cache `news` e `sanitizeNewsSlug()`. |
| `legal.ts` | Lista documentos legais e carrega documentos específicos. |
| `github.ts` | Consulta releases do GitHub. |
| `community.ts` | Canais da comunidade. |
| `changelog.ts` | Changelog da plataforma, para a página `/changelog`. |
| `licenses.ts`, `licenses.server.ts` | Licenças das dependências. |
| `roboticar.ts`, `every-stage-matters.ts` | Conteúdo dessas páginas. |

## 14. Stage UI: modo leve

Arquivos: `components/stage/core/perf-script.ts` e `components/stage/core/Perf.tsx`

| Função | Responsabilidade |
| --- | --- |
| Script do `<head>` (`perf-script.ts`) | Decide `<html data-perf="lite">` antes da primeira pintura: até 2 GB de RAM, até 2 núcleos, até 4 GB com até 4 núcleos, economia de dados ou rede 2g. Lê a escolha manual da chave `stage:perf`. |
| `PerfProbe` | Onde o navegador não informa a memória, mede a fluidez uma vez por sessão e liga o modo leve abaixo de ~28 quadros por segundo. |
| `detectLowPowerDevice()` | A detecção, sem efeitos. |
| `isLowPower()`, `useLowPower()` | Se a página está no modo leve. |
| `getPerfPreference()`, `setPerfPreference(pref)` | Preferência deste navegador: `auto`, `lite` ou `full`. |

No CSS, as variantes `perf-lite:` e `perf-full:` aplicam estilos só em um dos modos. Regras completas em `components/stage/README.md`, seção "Modo leve".

## 15. Onde colocar um utilitário novo

| Se a função… | Coloque em |
| --- | --- |
| implementa uma regra de uma liga (pontuação, tempo) | `features/leagues/<liga>/…/lib/` |
| é usada por uma única ferramenta | `features/<funcionalidade>/lib/` (ou `features/quickbrick/<ferramenta>/lib/`) |
| lê ou grava no banco com escopo e permissão | `features/<funcionalidade>/actions/` ou `features/stagebook/lib/` |
| não tem regra de nenhuma funcionalidade | `lib/` |
| é interface genérica | `components/stage/` |
| só roda no servidor | importe `server-only` no topo do arquivo |
| é usada por cliente **e** servidor | mantenha sem dependências de servidor (sem `db`, `cookies`, `fs`) |
| é um tipo global de verdade | `types/` (veja [Tipagem](../tipagem.md)) |

## 16. Boas práticas para novos utilitários

1. **Organize por funcionalidade:** mantenha a lógica na pasta da funcionalidade. Uma funcionalidade evita importar de dentro de outra; se duas precisam, a peça sobe para `lib/` ou `components/stage/`.
2. **Prefira funções puras** para cálculos que não dependem de estado ou efeitos colaterais.
3. **Valide dados externos:** use as funções de `validation.ts` ou um schema Zod antes de processar os dados.
4. **Preserve a segurança no servidor:** não dependa de verificações feitas só no cliente para autorizar operações.
5. **Evite mutações desnecessárias:** preserve os objetos de entrada quando a operação puder retornar uma nova estrutura.
6. **Pense no modo leve:** efeito caro novo precisa de `perf-lite:` ou `useLowPower()`.
7. **Atualize a documentação:** inclua novos módulos nesta página quando passarem a fazer parte da arquitetura compartilhada.

## 17. Documentação relacionada

- [Páginas e rotas](paginas.md) — catálogo das páginas e dos caminhos da aplicação.
- [Referência de APIs](apis.md) — endpoints HTTP.
- [Contextos React e hooks](hooks.md) — estado compartilhado e lógica reutilizável da interface.
- [Tipagem](../tipagem.md) — tipos, validação e padrões de TypeScript.
- [Competições](../competicoes.md) — o que cada competição oferece.
