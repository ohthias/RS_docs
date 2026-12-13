# Catálogo de páginas e rotas

Referência das páginas da aplicação RoboStage na **v2026.10**, organizadas por área funcional, finalidade e nível de acesso.

O projeto utiliza o **Next.js App Router**. Diretórios entre parênteses, como `(public)`, `(products)`, `(fll)` e `(protected)`, representam grupos de rotas: organizam os arquivos internamente, mas não fazem parte da URL pública. Como as páginas das competições são registradas na lista única de rotas, uma página aberta na liga errada ou com parâmetro inválido responde **404** (veja [Arquitetura das rotas](../rotas.md)).

## Convenções de URL

| Parâmetro | Significado |
| --- | --- |
| `{competicao}` | `fll`, `ftc` ou `obr`. |
| `{season}` | Temporada. Na FLL: `bioglow`, `unearthed`, `submerged`, `masterpiece`. No QuickScout: o ano da temporada da FTC. |
| `{mode}` | Modo de cronômetro, que varia por liga. |
| `{eventCode}`, `{teamNumber}` | Código de evento e número de equipe da FTC. |
| `{id}`, `{documentId}`, `{boardId}`, `{folderId}`, `{diagramId}`, `{sessionId}` | Identificadores de recursos do painel. |
| `{slug}` | Identificador textual de uma página. |

> [!NOTE]
> **Acesso:** só `/dashboard` e o que fica abaixo dele exigem login. O resto do site é público. Rotas protegidas também dependem do espaço ativo (pessoal ou equipe).

## 1. Entrada e autenticação

| Rota | Acesso | Descrição |
| --- | --- | --- |
| `/` | Público | Página inicial, com hero, abas por perfil e cards das competições. |
| `/sign-in` | Público | Entrada na conta (logado, redireciona para o painel). |
| `/sign-up` | Público | Criação de uma conta. |
| `/onboarding` | Autenticado | Tipo de conta, ligas e preferências no primeiro acesso. Confere o banco e redireciona quando está completo. |

**Código-fonte:** [`app/(auth)`](https://github.com/ohthias/roboStage/tree/main/app/%28auth%29), [`app/onboarding`](https://github.com/ohthias/roboStage/tree/main/app/onboarding), `features/onboarding/`.

## 2. Páginas institucionais e de produto

| Rota | Descrição |
| --- | --- |
| `/about` | Apresentação do projeto. |
| `/sponsors` | Patrocinadores. |
| `/assets` | Identidade visual e materiais da marca. |
| `/changelog` | Histórico de alterações. |
| `/news`, `/news/{slug}` | NECTA: lista e página de uma notícia. |
| `/help` | Central de ajuda. |
| `/legal`, `/legal/{slug}` | Documentos legais. |
| `/licences` | Licenças e créditos de dependências. |
| `/roboticar` | Roboticar. |
| `/robostage-canopy` | Página especial do RoboStage Canopy. |
| `/every-stage-matters` | Every Stage Matters. |
| `/wro` | WRO (em breve). |
| `/anatix` | Anatix: versões Arduino (C) e Pybricks (Python). |
| `/engrena` | Página do Stagebook (antes `/stagebook`, que redireciona). |
| `/equipe` | Recursos de equipe. |
| `/labtest` | Página do LabTest. |
| `/showlive` | Página do ShowLive (antes `/universe`, que redireciona). |

**Código-fonte:** [`app/(public)`](https://github.com/ohthias/roboStage/tree/main/app/%28public%29), `features/institutional/`.

## 3. Comum às três competições

| Rota | Descrição |
| --- | --- |
| `/{competicao}` | Home da competição (`FLLHome`, `FTCHome`, `OBRHome`). |
| `/{competicao}/docs` | Documentos da liga. |
| `/{competicao}/docs/quickdoc` | QuickDoc. A URL canônica é `/fll/docs/quickdoc`. |
| `/{competicao}/score` | Pontuador. |
| `/{competicao}/recall` | Revisão com perguntas e flashcards. |
| `/{competicao}/cheklist` | Confia, mas confira! |
| `/{competicao}/timers` | Seleção de cronômetros. |
| `/{competicao}/timers/{mode}` | Cronômetro. FLL: `robot-game`, `judging`, `custom`. FTC: `match`, `pomodoro`, `multi`, `custom`. OBR: `round`, `artistica`, `pomodoro`, `custom`. |
| `/{competicao}/quickbrick` | Hub do QuickBrick Studio com as ferramentas da liga. |
| `/{competicao}/quickbrick/matriz-de-risco` | Matriz de risco. |
| `/{competicao}/quickbrick/matriz-swot` | Matriz SWOT. |

**Código-fonte:** [`app/(public)/[competicao]`](https://github.com/ohthias/roboStage/tree/main/app/%28public%29/%5Bcompeticao%5D).

## 4. FLL

| Rota | Descrição |
| --- | --- |
| `/fll/score/{season}` | Pontuador de uma temporada. |
| `/fll/docs/missions-guide` | Guia de missões. |
| `/fll/begins` | Guia de iniciantes da Challenge. |
| `/fll/explore` | Guia de iniciantes da Explore. |
| `/fll/rubric` | Rubricas de avaliação. |
| `/fll/empathy-map` | Mapa de empatia. |
| `/fll/partiu-mesa` | Partiu Mesa! |
| `/fll/anatix` | Anatix com Pybricks. |
| `/fll/future-edition` | Future Edition. |
| `/fll/future-edition/score` | Pontuador da Future Edition. |
| `/fll/future-edition/rubric` | Rubrica da Future Edition. |
| `/fll/quickbrick/estrategia` | Estratégia sobre o tapete. |
| `/fll/quickbrick/heatmap` | Mapa de calor. |
| `/fll/quickbrick/sharks-simulator` | Sharks Simulator. |
| `/fll/quickbrick/matriz-swot/{season}` | Matriz SWOT das missões (`bioglow`, `unearthed`, `submerged`). |
| `/fll/quickbrick/tabela-de-missoes/{season}` | Tabela de missões. A raiz redireciona para o hub. |

**Código-fonte:** `app/(public)/[competicao]/(fll)`, `features/leagues/fll/`, `features/scoring/`.

## 5. FTC

| Rota | Descrição |
| --- | --- |
| `/ftc/arena` | Arena BIOBUZZ. |
| `/ftc/awards` | Award Explorer. |
| `/ftc/cycle-test` | Cycle Test. |
| `/ftc/scouting` | QuickScout: radar de eventos e busca. |
| `/ftc/scouting/{season}/event/{eventCode}` | Central da competição. |
| `/ftc/scouting/{season}/team/{teamNumber}` | Perfil da equipe. |
| `/ftc/scouting/{season}/compare` | Comparador de equipes. |
| `/ftc/estrategia` | Redireciona para a Estratégia da Aliança. |
| `/ftc/quickbrick/gamepad` | Na Mão. |
| `/ftc/quickbrick/alliance-strategy` | Estratégia da Aliança. |
| `/ftc/quickbrick/debug-deck` | DebugDeck. |

As páginas do QuickScout com parâmetros ficam fora do sitemap (`noindex`). **Código-fonte:** `app/(public)/[competicao]/(ftc)`, `features/leagues/ftc/`, `features/quickscout/`.

## 6. OBR

| Rota | Descrição |
| --- | --- |
| `/obr/teorica` | Modalidade Teórica. |
| `/obr/teorica/provas` | Acervo de provas. |
| `/obr/teorica/testes` | Testes de conhecimento (Treino e Simulado). |
| `/obr/resgate/seguidor-de-linha` | .BUG — Seguidor de Linha. |
| `/obr/resgate/desafios` | .BUG — Desafios da Arena. |
| `/obr/artistica/rubric` | Rubrica de ensaio da entrevista da Artística. |
| `/obr/quickbrick/criador-de-arenas` | Criador de Arenas. |
| `/obr/quickbrick/design-de-palcos` | Design de palcos. |
| `/obr/quickbrick/mapa-de-palco` | Criador de cenas e apresentações. |
| `/obr/quickbrick/simulador-de-engrenagens` | Simulador de engrenagens. |
| `/obr/quickbrick/reflectlab` | ReflectLab. |

**Código-fonte:** `app/(public)/[competicao]/(obr)`, `features/leagues/obr/`.

## 7. Dashboard

O painel concentra as funcionalidades autenticadas. Todas as rotas usam o prefixo `/dashboard`.

| Rota | Descrição |
| --- | --- |
| `/dashboard` | Home por tipo de conta (competidor, mentor, organizador, entusiasta). |
| `/dashboard/documents` | Páginas do Stagebook. |
| `/dashboard/documents/{documentId}` | Editor de uma página. |
| `/dashboard/documents/trash` | Lixeira (7 dias). |
| `/dashboard/folders`, `/dashboard/folders/{folderId}` | Pastas. |
| `/dashboard/kanban`, `/dashboard/kanban/{boardId}` | Quadros Kanban. |
| `/dashboard/calendar` | Calendário (Mês, Semana, Dia). |
| `/dashboard/diario`, `/dashboard/diario/novo`, `/dashboard/diario/{id}` | Diário. |
| `/dashboard/labels` | Tags e metas. |
| `/dashboard/thinklab` | Lista de quadros do ThinkLab. |
| `/dashboard/thinklab/{id}` | Editor do quadro, em tela cheia (`(thinklab)`). |
| `/dashboard/quickbrick`, `/dashboard/quickbrick/{id}` | Cadernos do robô. |
| `/dashboard/quickbrick/{id}/diagramas/{diagramId}` | Diagrama de um caderno. |
| `/dashboard/leagues` | Ligas e recursos por liga. |
| `/dashboard/team` | Suas equipes. |
| `/dashboard/team/{id}` | Página da equipe (abas Geral, Kanban, LabTest, ThinkLab, Treinos, Metas, Legado, Membros). |
| `/dashboard/team/{id}/settings` | Configurações da equipe e catálogo de funções. |
| `/dashboard/team/{id}/treinos/{sessionId}` | Sessão de treino. |
| `/dashboard/settings` | Configurações: Conta, Acesso, Plataforma (Preferências, Desempenho, Integrações) e Seus dados. |

> [!NOTE]
> `/dashboard/showlive` foi removida na v2026.10: o ShowLive abre no próprio app. `/dashboard/projects` e `/dashboard/team/{id}/settings/advanced` não existem.

**Código-fonte:** [`app/(protected)/dashboard`](https://github.com/ohthias/roboStage/tree/main/app/%28protected%29/dashboard), `features/stagebook/`, `features/home/dashboard/`.

## 8. LabTest e Anatix no painel

| Rota | Descrição |
| --- | --- |
| `/dashboard/labtest` | Lista de testes, com filtros por criação e conclusão. |
| `/dashboard/labtest/new` | Criação de um teste. |
| `/dashboard/labtest/{id}` | Detalhes, histórico e Meu painel. |
| `/dashboard/labtest/{id}/edit` | Edição do teste. |
| `/dashboard/labtest/{id}/execute` | Registro de uma execução. |
| `/dashboard/labtest/{id}/export` | Exportação dos resultados, com atalhos de teclado. |
| `/dashboard/labtest/anatix` | Laboratórios Anatix (`?novo=pybricks` abre o formulário com LEGO/Pybricks). |
| `/dashboard/labtest/anatix/{id}` | Um laboratório, com painel de blocos. |

O LabTest não tem API HTTP: leitura e escrita passam por Server Actions (`features/labtest/actions/`).

## 9. Tratamento de erros e estados especiais

| Arquivo | Responsabilidade |
| --- | --- |
| [`app/error.tsx`](https://github.com/ohthias/roboStage/blob/main/app/error.tsx) | Erros recuperáveis durante a renderização. |
| [`app/not-found.tsx`](https://github.com/ohthias/roboStage/blob/main/app/not-found.tsx) | 404 do site, com atalhos para o início e as três ligas. |
| [`app/(public)/[competicao]/not-found.tsx`](https://github.com/ohthias/roboStage/blob/main/app/%28public%29/%5Bcompeticao%5D/not-found.tsx) | 404 dentro de uma competição. |
| [`app/(protected)/dashboard/not-found.tsx`](https://github.com/ohthias/roboStage/blob/main/app/%28protected%29/dashboard/not-found.tsx) | 404 do painel, com a barra lateral. |
| `app/(protected)/[...rest]/page.tsx` | Encaminha URLs protegidas desconhecidas para o 404 do painel. |

## Observações técnicas

- Os grupos de rotas do Next.js não aparecem no endereço público.
- Toda página de `/{competicao}` precisa estar em `COMPETITION_ROUTES` (`features/leagues/shared/lib/routes.ts`). O `tests/routes.test.ts` falha se esta lista e as pastas do `app/` divergirem.
- A existência de uma rota não garante acesso irrestrito: autenticação, autorização e validação são aplicadas no servidor.
- Mantenha esta página sincronizada com o registro de rotas.
