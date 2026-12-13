# Competições

O RoboStage atende hoje três competições com páginas próprias, a **FIRST® LEGO® League**, a **FIRST® Tech Challenge** e a **OBR**, além da **FLL Future Edition** como edição dentro da FLL. Cada competição tem uma área pública em `/<competicao>` e libera recursos diferentes no Dashboard.

| Competição | Rota | Situação |
| --- | --- | --- |
| FIRST® LEGO® League Challenge | `/fll` | Disponível |
| FLL Future Edition | `/fll/future-edition` | Disponível |
| FIRST® Tech Challenge | `/ftc` | Disponível (temporada BIOBUZZ) |
| OBR — Olimpíada Brasileira de Robótica | `/obr` | Disponível |
| WRO | — | Em breve |

As páginas de cada liga, e as guardas que devolvem 404 quando uma página não existe para ela, vêm da lista única de rotas (veja [Arquitetura das rotas](rotas.md#rotas-de-competição)).

## Visão geral

| Recurso | FLL | Future Edition | FTC | OBR |
| --- | :---: | :---: | :---: | :---: |
| Pontuador | 4 temporadas | Partidas cronometradas | BIOBUZZ | OBR Resgate |
| Cronômetros | Robot Game, Sala de avaliação, Ajustável | Os da FLL | FTC Match, Pomodoro, MultiTimer, Ajustável | Round, Timer de palco, Pomodoro, Ajustável |
| Recall (perguntas e flashcards) | ✓ | Os da FLL | ✓ | ✓ (Resgate e Artística) |
| Checklist "Confia, mas confira!" | ✓ | Os da FLL | ✓ | ✓ |
| Documentos da temporada | ✓ | Os da FLL | ✓ | ✓ |
| QuickDoc | ✓ | Os da FLL | ✓ | ✓ |
| Rubricas de avaliação | ✓ | ✓ | Award Explorer | Rubrica de ensaio da Artística |
| Guias e trilhas | Challenge e Explore | — | — | Modalidade Teórica e .BUG |
| QuickBrick Studio | 6 ferramentas | — | 5 ferramentas | 7 ferramentas |
| Scouting | — | — | QuickScout | — |
| LabTest: runs | Round 2:30 e run completa | Partida por eventos | Em breve | Rodada de resgate |
| LabTest: CalibraBot | Motores, giroscópio, PID | Presets do kit CS & AI | Em breve | Presets OBR Resgate |
| Anatix (telemetria) | ✓ (Pybricks) | Em breve | Em breve | ✓ (Arduino) |
| Caderno do robô | ✓ | Em breve | Em breve | Em breve |

O que cada liga libera **no Dashboard** é definido em [`features/stagebook/lib/league-features.ts`](https://github.com/ohthias/roboStage/blob/main/features/stagebook/lib/league-features.ts) (detalhes [abaixo](#recursos-por-liga-no-dashboard)).

## FIRST® LEGO® League Challenge

A competição com mais ferramentas no RoboStage. As equipes constroem e programam um robô LEGO® para cumprir as missões da temporada num tapete, desenvolvem um Projeto de Inovação e são avaliadas também pelos Core Values.

### Temporadas

| Temporada | Período | Pontuador | Ferramentas sazonais do QuickBrick | Documentos |
| --- | --- | :---: | :---: | :---: |
| BIOGLOW | 2026/2027 | ✓ | ✓ | ✓ |
| UNEARTHED | 2025/2026 | ✓ | ✓ | ✓ |
| SUBMERGED | 2024/2025 | ✓ | ✓ | |
| MASTERPIECE | 2023/2024 | ✓ | | |

As missões de cada temporada ficam em `data/leagues/fll/seasons/<temporada>.json`, reunidas em `MISSIONS_CATALOG` (`lib/data/static-data.ts`) e servidas ao navegador por `/api/data/missions/[season]`. As listas de temporadas ficam em `FLL_SCORE_SEASONS` e `FLL_QUICKBRICK_SEASONS` (`features/leagues/shared/lib/routes.ts`) e em `NAVIGATION.fll.seasons`.

> [!TIP]
> Para uma temporada nova, crie o JSON, inclua em `MISSIONS_CATALOG` e em `SEASON_ORDER` (`scripts/generate-mission-images.mjs`) e rode `npm run data:mission-images`. Depois acrescente a temporada em `FllSeason` (`types/league.ts`) e nas listas de `routes.ts`.

### Páginas

| Página | Rota | O que oferece |
| --- | --- | --- |
| Home | `/fll` | Apresentação da competição e atalhos (`FLLHome`). |
| Pontuador | `/fll/score/[season]` | Calcula a pontuação do Robot Game com as regras de cada temporada, com `ScoreBar` fixa no rodapé e cartões `MissionScorer`. |
| Documentações | `/fll/docs` | Livro de regras e materiais oficiais por temporada (`data/docs/fll.json`). |
| QuickDoc | `/fll/docs/quickdoc` | Gerador de documentos da equipe (fichas, relatórios, atas, checklists), com PDF. |
| Anatix para FLL | `/fll/anatix` | Telemetria com Pybricks: exemplos, referência e downloads de `anatix.py`. |
| Guia de Missões | `/fll/docs/missions-guide` | Guia detalhado das missões da temporada. |
| Iniciantes da Challenge | `/fll/begins` | O que é o programa, como funciona a temporada, checklist inicial, vídeos e FAQ. |
| Iniciantes da Explore | `/fll/explore` | O mesmo, para a FLL Explore. |
| Rubrica | `/fll/rubric` | Avaliação interativa com pontuação, comentários e feedback. |
| Mapa de Empatia | `/fll/empathy-map` | Personas, notas adesivas e análise para o Projeto de Inovação. |
| Recall | `/fll/recall` | Perguntas de Core Values, Projeto de Inovação, Design do Robô e da temporada. |
| Partiu Mesa! | `/fll/partiu-mesa` | Monta uma sequência de missões, cronometra os lançamentos e analisa o desempenho. Gratuito e sem login. |
| Confia, mas confira! | `/fll/cheklist` | Checklists de treino, pré-campeonato e campeonato, com itens personalizados. |
| Timers | `/fll/timers` | **Robot Game** (`robot-game`, contagem oficial com alertas), **Sala de Avaliação** (`judging`) e **Ajustável** (`custom`). |

### QuickBrick Studio

| Ferramenta | Rota |
| --- | --- |
| Estratégias: desenho sobre o tapete | `/fll/quickbrick/estrategia` |
| Matriz SWOT das Missões | `/fll/quickbrick/matriz-swot/[season]` |
| Mapa de calor de missões, na proporção do tapete e com as zonas do Sharks Simulator | `/fll/quickbrick/heatmap` |
| Sharks Simulator: trajetórias com waypoints e missões no tapete | `/fll/quickbrick/sharks-simulator` |
| Matriz de Risco | `/fll/quickbrick/matriz-de-risco` |
| Matriz SWOT do robô | `/fll/quickbrick/matriz-swot` |
| Tabela de análise de missões | `/fll/quickbrick/tabela-de-missoes/[season]` |

### No LabTest

- **Runs** em dois modos: **Round 2:30**, que segue as regras de tempo da mesa, e **Run completa**. As missões e a pontuação vêm da temporada escolhida, e as duas somam a **inspeção de equipamentos** e os **discos de precisão** (`computeFllRunBreakdown`).
- Gráficos de análise das runs (`FllRunsCharts`) e análise missão a missão no Meu painel.
- **CalibraBot**: motores, giroscópio e PID.
- **Testes personalizados**, com campos definidos pela equipe.

Código: `features/labtest/lib/fll.ts`, `features/labtest/lib/fll-run-score.ts`, `features/labtest/lib/catalog.ts`, `features/labtest/components/fll/`.

## FLL Future Edition

Edição da FLL para a temporada **BIOGLOW™ (2026/27)**, apoiada em três pilares:

- **Kit**: LEGO® Education Computer Science & AI.
- **Hardware sem fio**.
- **Partidas em alianças cooperativas**.

Funciona de forma parecida com a FRC e a FTC: **não usa missões fixas no tapete** como a Challenge.

| Página | Rota | O que oferece |
| --- | --- | --- |
| Apresentação | `/fll/future-edition` | O que é a Future Edition e como ela difere da Challenge. |
| Pontuador | `/fll/future-edition/score` | Pontuação da partida, com contadores, interruptores e penalidades. |
| Rubrica | `/fll/future-edition/rubric` | Rubricas de avaliação da edição. |

### No LabTest

- **Partidas cronometradas** registradas como uma lista de **eventos com carimbo de tempo** ("aos 42,3 s o objetivo X passou a valer 2"). O placar de qualquer instante é recalculado a partir dos eventos. Isso permite desfazer o último toque, ver a pontuação ao longo da partida e analisar cada fase. A duração padrão é de 150 s, configurável por teste.
- **CalibraBot** com presets do kit CS & AI (motor duplo, motor simples, sensor de cor, controle e Coding Canvas). Os campos são medições anotadas pela equipe.

As regras de pontuação são as mesmas do pontuador (`features/scoring/hooks/useScoreCalculator.ts`). Código: `features/labtest/lib/future-edition.ts`, `features/labtest/lib/kit-ia.ts`, `features/scoring/future-edition/`. Dados: `data/leagues/fll/future-edition.json`.

## FIRST® Tech Challenge

Equipes constroem e programam robôs de alianças que disputam partidas num campo, com período autônomo e TeleOp. O RoboStage cobre a temporada **BIOBUZZ™ (2026/27)**. Os números da temporada (tempos, pontos, Ranking Points e faltas) ficam centralizados em `features/leagues/ftc/lib/biobuzz.ts`.

### Páginas

| Página | Rota | O que oferece |
| --- | --- | --- |
| Home | `/ftc` | Apresentação e atalhos (`FTCHome`). |
| Arena | `/ftc/arena` | Elementos de campo, `ArenaExplorer` interativo, fases da partida, tabela de pontos, Ranking Points, faltas e regras-chave. |
| Pontuador | `/ftc/score` | Regras da BIOBUZZ, objetivos e faltas por aliança, registro de execuções de treino e exportação CSV. |
| QuickScout | `/ftc/scouting` | Radar mundial de eventos, central da competição (`/ftc/scouting/[temporada]/event/[código]`), perfil da equipe (`/team/[número]`) e comparador (`/compare`). |
| Award Explorer | `/ftc/awards` | Prêmios da temporada com critérios oficiais, evidências, checklist e perguntas de entrevista, separando o que é oficial do que é sugestão do RoboStage. |
| Cycle Test | `/ftc/cycle-test` | Cronômetro de ciclos com sucessos e falhas por categoria, indicadores, comparação de sessões, modo bancada e exportação CSV/JSON. |
| Documentações | `/ftc/docs` | Documentos da temporada (`data/docs/ftc.json`). |
| Recall | `/ftc/recall` | Mecânica, programação, sensores e estratégia. |
| Confia, mas confira! | `/ftc/cheklist` | Checklist da FTC. |
| Timers | `/ftc/timers` | **FTC Match** (`match`: 0:30 de autônomo, 0:08 de transição e 2:00 de TeleOp, com avisos a 1:00 e 0:20), **Pomodoro**, **MultiTimer** (`multi`) e **Ajustável**. |

`/ftc/estrategia` (o antigo Strategy Builder) redireciona para a Estratégia da Aliança, e os planos antigos são convertidos.

### QuickScout

Os dados vêm da **FIRST FTC Events API**, só pelo servidor, com cache compartilhado no banco e limite de requisições. A integração com a FTCScout e as anotações manuais da v2026.9 foram removidas. Favoritos, a última equipe e uma cópia offline ficam no navegador, sem login. Os links do QuickScout abrem a Estratégia da Aliança com os parâmetros da partida.

Configuração em [Instalação e configuração](comecar/instalacao.md#2-variáveis-de-ambiente) e endpoints em [APIs](referencia/apis.md#quickscout).

### QuickBrick Studio

| Ferramenta | Rota |
| --- | --- |
| Na Mão: testa gamepads e monta o mapa de controles por piloto | `/ftc/quickbrick/gamepad` |
| Estratégia da Aliança: prancheta tática da arena BIOBUZZ | `/ftc/quickbrick/alliance-strategy` |
| DebugDeck: análise de logs do robô | `/ftc/quickbrick/debug-deck` |
| Matriz de Risco | `/ftc/quickbrick/matriz-de-risco` |
| Matriz SWOT | `/ftc/quickbrick/matriz-swot` |

## OBR — Olimpíada Brasileira de Robótica

A OBR tem três modalidades: **Prática**, **Teórica** e **Artística**. Na **Prática (Resgate)**, o robô segue uma linha por uma arena de ladrilhos com perigos e resgata vítimas numa sala. Desde a v2026.10, a **Teórica** e a **Artística** também têm páginas e ferramentas próprias.

### Páginas

| Página | Rota | O que oferece |
| --- | --- | --- |
| Home | `/obr` | Modalidades, números da olimpíada e atalhos (`OBRHome`). |
| Pontuador | `/obr/score` | Pontuação da rodada de Resgate. |
| Documentações | `/obr/docs` | Documentos e materiais de apoio (`data/docs/obr.json`, "Nacional 2026"), com atalho para a Prova Teórica. |
| Modalidade Teórica | `/obr/teorica` | Níveis 0 a 5 com duração, número de questões e fases, e como estudar. |
| Provas | `/obr/teorica/provas` | Acervo de provas oficiais por nível e ano. |
| Testes | `/obr/teorica/testes` | Questões autorais (não oficiais) nos modos **Treino** (correção na hora) e **Simulado** (relógio, mapa de questões, entrega automática). Histórico no navegador. |
| Seguidor de Linha (.BUG) | `/obr/resgate/seguidor-de-linha` | Capítulos e laboratórios sobre sensores, calibração, PWM, tração diferencial e controle Bang-Bang, P, PD e PID. |
| Desafios da Arena (.BUG) | `/obr/resgate/desafios` | Laboratórios de gap, interseções, obstáculos, lombada, rampa e gangorra, resgate, checkpoints e pontuação, com quiz. |
| Rubrica de ensaio da Artística | `/obr/artistica/rubric` | Simulação não oficial da entrevista: 4 recursos, critérios em quatro níveis, prontidão e cronômetro de 10 min. |
| Recall | `/obr/recall` | Mecânica e Estrutura, Sensores, Programação, Desafios da Pista, Resgate, Estratégia e o tema **Robótica Artística** (`?tema=robotica-artistica`). |
| Confia, mas confira! | `/obr/cheklist` | Checklists com configuração própria (`data/leagues/obr/confere-ai.json`). |
| Timers | `/obr/timers` | **Round de Competição** (`round`: 2 min de calibração + 5 min de round, tirando 1 min a cada desistência de checkpoint), **Timer de palco** da Artística (`artistica`: apresentação de 1:30 a 5:00, janela de 7 min e −3 pontos por reinício), **Pomodoro** e **Ajustável**. |

> [!NOTE]
> A biblioteca **Bastidores** (`/obr/bastidores`) saiu do site na v2026.10. O Anatix da OBR fica em `/anatix` (`/obr/anatix` redireciona).

### Pontuação do Resgate

As regras ficam em [`features/leagues/obr/score/lib/scoring.ts`](https://github.com/ohthias/roboStage/blob/main/features/leagues/obr/score/lib/scoring.ts). O mesmo módulo é usado pelo Pontuador e pelo LabTest, então os dois sempre dão o mesmo resultado.

| Elemento | Pontos |
| --- | --- |
| Interseção / beco sem saída | 10 cada |
| Gangorra | 20 cada |
| Obstáculo desviado | 20 cada |
| Ladrilho com gap, rampa ou lombada | 10 por ladrilho |
| Passagem | 0 |
| Ladrilho de partida | 5 |
| Checkpoint superado | 5, 3 ou 1 por ladrilho (1ª, 2ª ou 3ª tentativa); 0 depois |
| Chegada | 60, menos 5 por falha de progresso (mínimo 0) |

A soma acima é a **base**. Os resgates multiplicam a base: ×1,3 por vítima viva na área verde (até 2), ×1,3 por vítima morta na área vermelha (até 1), ×1,1 por vítima invertida e ×1,5 pelo Desafio Surpresa. O total é arredondado para cima. O tempo (até 300 s) é guardado para desempate e vale 300 s se o robô não chegou ou desistiu.

A conta usa aritmética inteira (multiplicadores em décimos), para evitar erros de ponto flutuante como 1,3 × 1,3.

> [!NOTE]
> Os valores acima são os do código atual e acompanham o manual da OBR usado como referência. Confira sempre o manual oficial da edição em que sua equipe compete.

### QuickBrick Studio

| Ferramenta | Rota | Modalidade |
| --- | --- | --- |
| Criador de Arenas | `/obr/quickbrick/criador-de-arenas` | Prática: percurso e sala de resgate em três áreas, paleta que já pinta, painel contextual, verificação clicável que aponta o problema no mapa e biblioteca local. |
| ReflectLab | `/obr/quickbrick/reflectlab` | Prática: sensores de refletância pela Web Serial (Uno, Nano, Mega, ESP32), calibração guiada, leitura ao vivo, gerador de firmware Arduino e modo demonstração. |
| Simulador de engrenagens | `/obr/quickbrick/simulador-de-engrenagens` | Engrenagens com perfil evolvente, simulação cinemática em 3D, assistente de relação e exportação STL. |
| Design de palcos | `/obr/quickbrick/design-de-palcos` | Artística: palco em 2D e 3D, com plataformas, painéis, rampas, cenografia, iluminação, pistas (inclusive do Criador de Arenas) e posições iniciais. |
| Criador de cenas e apresentações | `/obr/quickbrick/mapa-de-palco` | Artística: storyboard, coreografia com keyframes, timeline com a música, roteiro e cues, ensaio em 2D e 3D, detecção de colisões e verificação das regras de 2026. Apresentações antigas são migradas. |
| Matriz de Risco | `/obr/quickbrick/matriz-de-risco` | — |
| Matriz SWOT | `/obr/quickbrick/matriz-swot` | — |

As ferramentas de palco não abrem em telas estreitas: nelas, mostram um aviso para usar um computador.

### No LabTest

- **Rodadas de Resgate** com a mesma pontuação do Pontuador. Além do placar, guardam o que serve para treinar: tentativas de cada perigo (taxa de sucesso), onde aconteceu cada falha (mapa de calor sobre a arena) e a linha do tempo da sala de resgate.
- **CalibraBot** com presets próprios da OBR, como a leitura de cores (preto, branco, verde, prata, vermelho) e campos calculados automaticamente.
- **Anatix**: telemetria ao vivo do robô (Arduino) pelo navegador.

Código: `features/labtest/lib/obr.ts`, `features/labtest/lib/obr-presets.ts`, `features/leagues/obr/score/`, `features/labtest/components/obr/`.

## Recursos por liga no Dashboard

As ligas ficam na tabela `leagues`. O código reconhece cada liga por código e nome e associa a ela um **perfil** de recursos:

| Recurso | `fll` | `fll-future` | `ftc` | `obr` / `obr-resgate` | `generic` |
| --- | :---: | :---: | :---: | :---: | :---: |
| Testes de Runs | Completo | Completo | Em breve | Completo | Em breve |
| CalibraBot | Completo | Completo | Em breve | Completo | Completo |
| Testes personalizados | Completo | Completo | Completo | Completo | Completo |
| Anatix | Completo | Em breve | Em breve | Completo | Em breve |
| Caderno do robô | Completo | Em breve | Em breve | Em breve | Em breve |

Independentemente da liga, todos têm **Stagebook, Diário, ThinkLab, Kanban, Calendário, tags e metas**. A página `/dashboard/leagues` mostra só as ligas implementadas (FLL, FTC e OBR), com o perfil de cada uma e um banner do NECTA com notícias das suas ligas.

O perfil é descoberto pelo código e pelo nome da liga (`resolveProfileKey`). A FTC é testada antes da FLL, para que "FIRST Tech Challenge" não caia no perfil da FLL.

Ligas sem perfil conhecido caem em `generic`. Para liberar um recurso para uma liga, edite `PROFILES` em `league-features.ts`. Os níveis possíveis são `full`, `simple`, `paused` e `soon`.

## Adicionando uma competição

Veja o passo a passo em [Arquitetura das rotas](rotas.md#criando-uma-rota). Em resumo:

1. Registre em `COMPETICOES` e em `League` (`types/league.ts`), crie `features/leagues/<liga>/` e a home em `COMPETICOES_COMPONENTES`.
2. Crie `app/(public)/[competicao]/(<liga>)/layout.tsx` com `leagueOnlyLayout("<liga>")`.
3. Registre as páginas em `COMPETITION_ROUTES`, os menus em `NAVIGATION` e os cronômetros em `TIMER_MODES` e `TIMERS_BY_COMPETITION`.
4. Adicione os dados em `data/leagues/<liga>/` e `data/docs/<liga>.json`, a rota `/api/data/<liga>Docs` e as ferramentas do QuickBrick em `ferramentasPorCompeticao` (`features/quickbrick/shared/lib/ferramentas.data.tsx`).
5. Crie um perfil em `league-features.ts` e o logotipo em `CompetitionLogo`.
6. Rode `npm test` e documente aqui.
