# Directives & Rules for Projeto Integrador 1 (Técnico Integrado em Informática - Turma Info 25)

1. **Alignment with PPC:**
   - Always align course materials with the official PPC syllabus for Técnico Integrado em Informática (Ano 2 / 40h).
   - Target Audience: High school technical informatics students (Turma Info 25).

2. **The 4 Pedagogical Pillars:**
   - Pillar 1: Project Management Fundamentals & Scientific Method.
   - Pillar 2: Visual Modeling & Planning Tools (WBS, Gantt, Kanban, Wireframes, draw.io).
   - Pillar 3: Code Control & Versioning (Git, GitHub, GitHub Pages).
   - Pillar 4: Production Checkpoints & Scientific Paper (SBC/IFSC Format) + Event Submission.

3. **Modeling & Diagrams:**
   - Official tool: **draw.io** (diagrams.net). Formats: `.drawio.png` / `.svg` in `docs/arquitetura.drawio.png`.
   - Experimental learning approach: Living artifacts that are actively referenced throughout development.

4. **Knowledge Base:**
   - Consult and update guidelines in `base-de-conhecimento/` as the single source of truth for pedagogical design, templates, and dashboard data schemas.

5. **LaTeX Compilation:**
   - Use `tectonic` for compiling `.tex` syllabus documents (`plano_de_ensino.tex`).

6. **Permanência e Intocabilidade do Painel Central de Notas & Avaliações:**
   - O **Painel Central de Notas & Avaliações** (aba `tab-notas`, botão de navegação `Notas & Avaliações` na `tabs-nav`, botão `#pi1-btn-notas-top` no cabeçalho e atalho dentro do `Painel Docente`) é uma funcionalidade nuclear e **permanente**.
   - É terminantemente proibido remover, omitir ou desvincular o painel de notas em futuras refatorações de `2026-2/index.html`, `2026-2/pi1-live.js` ou scripts de automação.
   - As chamadas `renderNotasTab()`, `filtrarTabelaNotas()` e a exportação em `window.PI1` devem ser preservadas em todos os ciclos de renderização e sincronização.


7. **Notas privadas e grade modular (09/12/2026, igual ao PI-II):**
   - O `GET` público do Apps Script devolve `avaliacoes: []`. As notas só saem por `POST` autenticado (`whoami` e `listarAvaliacoes`, via `lerAvaliacoesUsuario_`): docentes veem todas; estudante ativo vê só o próprio projeto.
   - A nota final tem 5 blocos com pesos que somam 100 (`PESOS_GRADE_PADRAO` no `Code.gs`, ajustáveis pelo botão **Pesos**): N1 Projeto & Objetivos (nota da avaliação `objetivos`), N2 Resumo das Atividades (rubrica de 5 critérios 0–2), N3 Documentação do Projeto (rubrica de 7 critérios 0–2: link /read/, documento no template SBC, título e autores, objetivos, pequena descrição, repositório no GitHub, trabalhos relacionados na ficha ou no Overleaf. O paper SBC não foi explicado em aula em 2026-2: cobra-se só o documento criado e minimamente preenchido, sem BibTeX nem seções do artigo; Roteiros 3–5 não entram), N4 Pontualidade, N5 Participação.
   - N2–N5 ficam nos `criterios` da avaliação `objetivos` (`<bloco>_nota`, `_status`, `_obs`; rubricas em `resumo_criterios` e `documentacao_criterios`). Todo salvamento faz merge dos critérios existentes para não apagar outros blocos.
   - Depois de alterar o `Code.gs`, colar no editor do Apps Script e publicar nova versão (Implantar → Gerenciar implantações → lápis → Nova versão).
   - Fechamento 2026-2 (14/12/2026): o Resumo das atividades (N2) e o link do Overleaf (N3) são entregues na ficha do projeto, nos campos "Link do Resumo das Atividades" (coluna AA, `COL.resumo`) e "Link do Overleaf". Os dois aceitam qualquer link http(s); o /read/ é só recomendado. Em 2026-2 o artigo também vale em Google Docs (no campo do Overleaf): nesse caso o critério "template SBC" do N3 fica sem nota e sai da conta. O critério "cabeçalho" do N3 exige só o título (autores, filiação e orientador são recomendados, não obrigatórios), porque o professor não acompanhou presencialmente toda a produção em 2026-2. Prazo das pendências: 16/12/2026. Os botões Diagrama e Pitch estão ocultos no card (`MOSTRAR_DIAGRAMA_PITCH = false` no `index.html`) e os campos ficam escondidos na ficha, preservando os valores.
   - O card do Roteiro 3 (draw.io, WBS e Kanban) na aba Roteiros está desabilitado (classe `roteiro-card-desabilitado`, em cinza e sem links ativos): o conteúdo não foi trabalhado em 2026-2 e não entra na avaliação. O GitHub continua cobrado (repositório e link na ficha), porque a turma já viu o assunto em outras unidades.
