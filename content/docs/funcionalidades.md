# Funcionalidades

O RoboStage é um ecossistema de ferramentas para equipes de robótica da **FIRST® LEGO® League (FLL)**, da **FIRST® Tech Challenge (FTC)** e da **Olimpíada Brasileira de Robótica (OBR)**. Cada módulo resolve uma parte da temporada, e todos compartilham equipes, tags, metas e escopo.

Esta página descreve cada módulo do ponto de vista técnico: o que ele faz, onde está o código e quais dados ele usa. Desde a v2026.10, todo o código de um módulo fica em `features/<funcionalidade>/` (veja [Estrutura do projeto](comecar/estrutura.md)).

## Painel

**A página inicial do Dashboard é montada por tipo de conta.**

- **Competidor:** cards abertos atribuídos a você, execuções recentes, próxima competição, metas, sessão ao vivo e desempenho por teste.
- **Mentor:** o mesmo da equipe, mais presença no último treino, "Precisa de você" e um seletor de equipes quando não há equipe ativa.
- **Organizador:** os eventos do ShowLive.
- **Entusiasta:** atalhos e próximos passos.
- Todas as telas do painel usam `PageShell` e `PageHeader` da Stage UI. A barra lateral tem os grupos "/ Ferramentas" e "/ Organizar", fixados e troca de espaço em cartão.

| | |
| --- | --- |
| Rotas | `/dashboard` |
| Código | `features/home/dashboard/` (`lib/data.ts`, `competitor-view`, `mentor-view`, `organizer-view`, `enthusiast-view`), `features/stagebook/shell/` |

## Stagebook

**Espaço de organização e documentação da equipe.** A página pública se chama **Engrena** (`/engrena`); os links antigos `/stagebook` redirecionam.

- Documentos com capa, ícone, fonte por página, tabelas e blocos arrastáveis, num editor baseado em **Lexical**.
- Paleta de comandos (Ctrl/⌘+K), destaques, seções recolhíveis, equações em LaTeX (`katex`), emojis, sumário, linha do tempo, abas, colunas de 2 a 4 e títulos H4 a H6.
- **Blocos sincronizados**, usados em várias páginas, e **blocos inteligentes**: Ficha do robô, Checklist de competição, Estratégia de programação e Decisões.
- Menções (`@` ou `[[`) e backlinks, propriedades da página e exportação em PDF, HTML e Markdown.
- Embeds de cartões do Kanban, eventos, gráficos do LabTest, quadros do ThinkLab e fotos e diagramas do QuickBrick.
- **Histórico de versões** (as 5 mais recentes) e **lixeira** (7 dias).
- Pastas com cores, hierarquia, busca com caminho e modo grade/lista.
- Tags e metas compartilhadas com todas as ferramentas.
- Notificações e atualização periódica ("tempo real" por polling).

| | |
| --- | --- |
| Rotas | `/dashboard/documents`, `/dashboard/documents/trash`, `/dashboard/folders`, `/dashboard/labels` |
| Código | `features/stagebook/editor/`, `features/stagebook/documents/`, `features/stagebook/folders/`, `features/stagebook/lib/` |
| Tabelas | `documents`, `document_versions`, `synced_blocks`, `folders`, `tags`, `milestones`, `notifications` |

## Tags e metas

- **Tags** classificam; **metas** têm prazo, descrição e **critérios de conclusão**. A página traz um guia "Tag ou meta?", formulário único com prévia, selo de prazo e filtros.
- Qualquer membro marca um critério, inclusive pelo Diário. Só técnicos e mentores editam os critérios e concluem ou reabrem a meta.
- O progresso soma critérios e cards concluídos do Kanban.

**Rota:** `/dashboard/labels`. **Código:** `features/stagebook/components/labels/`, `features/stagebook/components/goals/`, `features/stagebook/actions/tags.ts`, `milestones.ts`. **Tabelas:** `tags`, `milestones` e as tabelas de vínculo `*_tags`.

## Equipes, treinos e escala

- Equipes com cargos, permissões e convites (organizações do Clerk). Página **Suas equipes** com o espaço pessoal e cada equipe.
- Abas da equipe: Geral, Kanban, LabTest, ThinkLab, Treinos, Metas, **Legado** e Membros. A aba Geral tem sessão em andamento, treino rápido, "Atribuído a você", agenda da semana e atividade recente.
- **Sessões de treino** (Treino, Simulado, Competição) com presença por check-in. Com uma sessão em andamento, as execuções do LabTest e as sessões do Anatix entram nela sozinhas. Ao encerrar, a sessão calcula um resumo. Sessões paradas há mais de 6 horas encerram sozinhas.
- **Escala de funções**: grade função × rodada, em rascunho até ser publicada. Catálogo de funções nas configurações da equipe.
- **Feed de atividade** da equipe.
- `/dashboard/team/[id]/abrir?to=…` ativa a equipe antes de abrir uma ferramenta.

| | |
| --- | --- |
| Rotas | `/dashboard/team`, `/dashboard/team/[id]`, `/dashboard/team/[id]/settings`, `/dashboard/team/[id]/treinos/[sessionId]` |
| Código | `features/stagebook/team/`, `features/stagebook/actions/` (`teams.ts`, `training.ts`, `roster.ts`), `features/stagebook/lib/training-core.ts` |
| Tabelas | `teams`, `team_members`, `training_sessions`, `training_session_attendees`, `team_duty_roles`, `session_duty_assignments`, `team_activity` |

## Diário

- Uma entrada por dia, no espaço pessoal ou da equipe. **Escrever hoje** abre a do dia ou cria a partir de um template.
- Seções de texto, checklist e itens por tipo. Salva sozinho, aceita Ctrl+S e não grava entradas vazias.
- Tags, metas e vínculos com páginas, testes, cadernos e quadros (até 30 por entrada).
- Na equipe, todos leem tudo, cada um edita só as suas entradas, e técnicos e mentores podem excluir qualquer uma.

| | |
| --- | --- |
| Rotas | `/dashboard/diario`, `/dashboard/diario/novo`, `/dashboard/diario/[id]` |
| Código | `features/stagebook/journal/`, `features/stagebook/actions/journal.ts`, `features/stagebook/lib/journal-queries.ts` |
| Tabelas | `journal_entries`, `journal_templates`, `journal_entry_tags`, `journal_entry_links` |

## Legado e transferência

- **Legado:** a história da equipe por temporada e por competição, com resumo, resultado, robô, prêmios, aprendizados, participantes e seções de documentação. Temporadas prontas para FLL, FTC e OBR. **Sincronizar** sugere os itens do período.
- **Transferir para equipe:** muda o dono de itens do espaço pessoal (LabTest, QuickBrick, Stagebook, ThinkLab e Pastas), sem cópia, até 50 por vez. Pastas levam subpastas e conteúdo; tags viram as da equipe; blocos sincronizados ganham cópia.

| | |
| --- | --- |
| Código | `features/stagebook/actions/legacy.ts`, `transfer.ts`, `features/stagebook/lib/legacy-core.ts`, `transfer-core.ts` |
| Tabelas | `team_legacy_chapters`, `team_legacy_items` |

## QuickBrick Studio

**Planejamento estratégico e preparação do robô.** Cada ferramenta tem sua pasta em `features/quickbrick/<ferramenta>/`, e as interfaces usam o kit ferramenta da Stage UI (`components/stage/tool/`).

| Ferramenta | Ligas | Pasta |
| --- | --- | --- |
| **Estratégia**: desenho sobre o tapete | FLL | `estrategia/` |
| **Mapa de calor**, na proporção do tapete e com as zonas das missões | FLL | `heatmap/` |
| **Sharks Simulator**: trajetórias com waypoints e missões no tapete | FLL | `sharks-simulator/` |
| **Tabela de missões** por temporada | FLL | `tabela-de-missoes/` |
| **Matriz SWOT** e **Matriz de Risco** | Todas | `swot/`, `matriz-risco/` |
| **Criador de Arenas**: três áreas, verificação clicável e biblioteca local | OBR | `arena-builder/` |
| **Design de palcos**: palco da Artística em 2D e 3D | OBR | `stage-design/` |
| **Criador de cenas e apresentações**: storyboard, keyframes, timeline com música, ensaio 2D/3D e regras da Artística 2026 | OBR | `stage-map/` |
| **Simulador de engrenagens**: perfil evolvente, simulação 3D e exportação STL | OBR | `gear-simulator/` |
| **ReflectLab**: sensores de refletância pela Web Serial e gerador de firmware Arduino | OBR | `reflectlab/` |
| **Na Mão**: teste de gamepads (Gamepad API) e ficha de controles em PNG | FTC | `gamepad/` |
| **Estratégia da Aliança**: prancheta tática BIOBUZZ, reprodução com conflitos e briefing | FTC | `alliance-strategy/` |
| **DebugDeck**: análise de logs do robô (logcat, CSV, JSON) no navegador | FTC | `debug-deck/` |
| **Caderno do robô**: versões com fotos, projetos 3D do BrickLink Studio 2.0 e diagramas | Todas | `notebook/` |

A biblioteca local (`LocalLibrary`, `ShortcutsDialog`, `StatusBar`, em `features/quickbrick/shared/`) guarda vários arquivos por ferramenta no navegador.

| | |
| --- | --- |
| Rotas | `/dashboard/quickbrick`, ferramentas públicas em `/[competicao]/quickbrick/…` |
| Tabelas | `quickbrick_notebooks`, `quickbrick_photos`, `quickbrick_diagrams`, `quickbrick_notebook_tags` |
| Arquivos | Cloudflare R2, com upload direto por URL pré-assinada |

## LabTest

**Treinos viram dados.**

- Testes de runs ligados à competição e à temporada; **CalibraBot** (motores, giroscópio e PID); testes personalizados.
- **Rounds e run completa da FLL**, com inspeção de equipamentos e discos de precisão; **rodadas da OBR Resgate**; partidas da **FLL Future Edition**.
- **Ciclo de vida:** concluir registra `completed_at`; um teste concluído só pode ser reaberto depois de 2 dias (`reopened_at`). A lista filtra por criação e conclusão.
- **Meu painel**, com blocos de gráficos e tabelas, análise da FLL missão a missão e os gráficos das runs (`FllRunsCharts`).
- Operador de cada execução nos testes de equipe, atalhos de teclado na exportação e formulários na Stage UI.

| | |
| --- | --- |
| Rotas | `/dashboard/labtest`, `/dashboard/labtest/new`, `/dashboard/labtest/[id]` (`/edit`, `/execute`, `/export`) |
| Código | `features/labtest/` (`actions/`, `components/`, `lib/`) |
| Tabelas | `tests` (`mode`: `runs`, `calibrabot`, `individual`, `custom`), `test_executions` |

## Anatix

**Telemetria ao vivo do robô no navegador.**

- **Arduino e outras placas** por cabo USB (Web Serial), com a biblioteca [Anatix_C](https://github.com/ohthias/Anatix_C).
- **LEGO com Pybricks** (SPIKE Prime, SPIKE Essential, Robot Inventor, Powered Up) por **Bluetooth** (Web Bluetooth) ou **cabo USB** (WebUSB), com a biblioteca `anatix.py`.
- Valores ao vivo de sensores, PID e motores; estados e eventos; laboratórios gravados (até 3 por espaço) com painel de blocos personalizável.

| | |
| --- | --- |
| Rotas | `/anatix` e `/fll/anatix` (públicas), `/dashboard/labtest/anatix`, `/dashboard/labtest/anatix/[id]` |
| Código | `features/labtest/anatix/` (`hooks/useAnatixSerial.ts`, `hooks/useAnatixPybricks.ts`), `types/web-serial.d.ts`, `types/web-bluetooth-usb.d.ts` |
| Tabelas | `anatix_labs`, `anatix_sessions`, `anatix_frames` |

> [!NOTE]
> Web Serial, Web Bluetooth e WebUSB estão disponíveis em navegadores baseados em Chromium (Chrome, Edge) no desktop.

## Kanban

- Quadros, colunas e cartões, com regras de coluna (inclusive **concluir tarefas automaticamente**).
- Tags, metas, prioridade e vários responsáveis por cartão. Diálogos da Stage UI, com tons de prioridade e cor de coluna acessível.
- Documentos e eventos vinculados, e histórico de atividades.

**Rotas:** `/dashboard/kanban`, `/dashboard/kanban/[boardId]`. **Código:** `features/stagebook/kanban/`. **Tabelas:** `boards`, `board_columns`, `board_cards` e as tabelas de vínculo.

## Calendário

- Visões Mês, Semana e Dia, agenda lateral e dia focável por teclado. A semana começa no domingo.
- Treinos, reuniões, competições e prazos, com ícone personalizado, tags, metas e documentos.
- Eventos de treino ou competição da equipe criam a sessão de treino (**Planejar / abrir**, **Iniciar sessão**).

**Rota:** `/dashboard/calendar`. **Código:** `features/stagebook/calendar/`. **Tabelas:** `calendar_events`, `calendar_event_documents`, `calendar_event_tags`.

## ThinkLab

**Projeto de Inovação.**

- Quadros para brainstorming, pesquisa e evidências, com modelos de Ishikawa, 5W2H, mapa de empatia e fluxogramas.
- Emojis, ícones, imagens e cartões de missões. Exportação em SVG.
- A lista tem busca e ordenação, e o editor usa o kit ferramenta.

**Rotas:** `/dashboard/thinklab` (editor em `app/(protected)/(thinklab)/`). **Código:** `features/thinklab/`. **Tabela:** `thinklab`.

## Mapa de Empatia

- Personas com fotos e informações, notas adesivas com cores e votação, análises heurísticas e exportação para Markdown e CSV.

**Rota:** `/fll/empathy-map`. **Código:** `features/empathy-map/`.

## Ferramentas das ligas

| Ferramenta | O que faz | Rota e código |
| --- | --- | --- |
| **QuickScout** | Scouting da FTC com a FIRST FTC Events API: radar mundial de eventos (`maplibre-gl`), central da competição, perfil da equipe, comparador, favoritos e cópia offline. | `/ftc/scouting`, `features/quickscout/` |
| **Award Explorer** | Prêmios da temporada BIOBUZZ com critérios oficiais, evidências, checklist e perguntas de entrevista. | `/ftc/awards`, `features/leagues/ftc/awards/` |
| **Cycle Test** | Cronometra ciclos do robô, com sucessos e falhas por categoria, modo bancada e exportação CSV/JSON. | `/ftc/cycle-test`, `features/leagues/ftc/cycle-test/` |
| **Arena BIOBUZZ** | Elementos de campo, `ArenaExplorer`, fases, pontos, RP e faltas. | `/ftc/arena`, `features/leagues/ftc/` |
| **QuickDoc** | Gerador de documentos da equipe (fichas de teste, relatórios de falha, atas, checklists), com logotipo, assinaturas e PDF com texto selecionável. | `/{liga}/docs/quickdoc`, `features/quickdoc/` |
| **Modalidade Teórica** | Níveis 0 a 5, acervo de provas e testes com modos Treino e Simulado. | `/obr/teorica`, `features/leagues/obr/teorica/` |
| **.BUG** | Jornadas do Resgate: Seguidor de Linha (sensores, calibração, PWM, Bang-Bang, P, PD, PID) e Desafios da Arena. | `/obr/resgate/*`, `features/leagues/obr/bug/` |
| **Rubrica de ensaio da Artística** | Simulação não oficial da entrevista, com critérios em quatro níveis e cronômetro. | `/obr/artistica/rubric`, `features/rubric/components/obr/` |
| **Pontuadores** | FLL por temporada (`ScoreBar` e `MissionScorer`), Future Edition, FTC e Resgate da OBR. | `/{liga}/score`, `features/scoring/`, `features/leagues/obr/score/` |
| **Timers** | Robot Game, Sala de Avaliação, FTC Match, MultiTimer, Round OBR, Timer de palco da Artística, Pomodoro e personalizado, todos com a mesma casca (`TimerShell`). | `/{liga}/timers`, `features/timers/` |
| **Recall** | Perguntas e flashcards da temporada, por liga e tema. | `/{liga}/recall`, `features/flashqa/` |
| **Confia, mas confira!** | Checklists de partida, treino e competição para FLL, FTC e OBR. | `/{liga}/cheklist`, `features/leagues/fll/confere-ai/` |
| **Rubricas da FLL** | Apoio às rubricas de avaliação. | `/fll/rubric`, `features/rubric/` |

## ShowLive

**Gestão de torneios: rodadas, salas, equipes, ranking e exibição de resultados.** O ShowLive é um app separado (`NEXT_PUBLIC_SHOWLIVE_URL`, padrão `https://showlive.robostage.com.br`) que usa a mesma conta do RoboStage.

Desde a v2026.10, a aba `/dashboard/showlive` não existe mais. O ShowLive abre pelo menu lateral (quando ligado em Configurações → Integrações), e os eventos do organizador aparecem na home do painel. A página pública fica em `/showlive`; `/universe` redireciona para ela.

**Código:** `features/showlive/lib/` (`url.ts`, `client.ts`).

## NECTA

**Notícias, Eventos, Comunidade, Tutoriais e Atualizações.** É o espaço de conteúdo do RoboStage, aberto à contribuição das equipes, com revisão antes de publicar. Notícias sem foto ganham uma capa estável gerada pela Stage UI.

As publicações são escritas num editor separado e lidas do Supabase pela chave pública. Só o conteúdo publicado chega ao site.

| | |
| --- | --- |
| Rotas | `/news`, `/news/[slug]` |
| Código | `features/institutional/lib/news.ts`, `features/institutional/components/` |
| API | `POST /api/revalidate/news` (atualiza o cache na hora) |

## Competições suportadas

| Competição | Situação |
| --- | --- |
| FIRST® LEGO® League Challenge e Explore | Disponível |
| FLL Future Edition | Disponível |
| FIRST® Tech Challenge (BIOBUZZ) | Disponível |
| OBR (Olimpíada Brasileira de Robótica) | Disponível |
| WRO | Em breve |

O catálogo fica em `features/leagues/shared/lib/competicoes.ts`, e os dados de cada temporada, em `data/leagues/` e `data/docs/`. O que cada competição oferece, página por página, está em [Competições](competicoes.md).
