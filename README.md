# Caderno BCB — Roadmap Concurso Banco Central 2026/2027

Página HTML simples e autocontida com um **roadmap de estudos de 14 semanas** para o concurso do Banco Central do Brasil (Editais nº 1/2026 e nº 2/2026, banca FGV), com provas previstas para **11 de abril de 2027**.

**Página publicada:** https://juuh42dias.github.io/bacen-roadmap/

![Prévia da página](preview.png)

## O que tem na página

- **Resumo do concurso** — 150 vagas (100 Auditor + 50 Técnico), salários iniciais, taxa, datas e a régua de corte da objetiva (15 acertos em Gerais + 30 pontos em Específicas).
- **Seletor de trilha** — 4 perfis de Auditor (Supervisão, Política Econômica, Inteligência de Dados e Segurança Cibernética) e Técnico. Ao trocar de trilha, mudam:
  - o peso de cada disciplina (questões e pontos, com barras);
  - as regras de eliminação e a quantidade de discursivas corrigidas;
  - as etapas seguintes (títulos, sindicância e PROCAP no Auditor; sindicância no Técnico);
  - o ciclo semanal de 15h e a coluna de específicas do roadmap.
- **Roadmap de 14 semanas** (4 jan – 11 abr 2027) em 3 fases — Alicerce, Aprofundamento e Reta final — com foco em Gerais, Específicas e um entregável por semana. As semanas podem ser marcadas como concluídas e o progresso fica salvo no próprio navegador.
- **Ciclo semanal** — 15h/semana divididas entre Gerais, Específicas, Discursiva/Redação e revisão.
- **Método em cinco regras**, **calendário** com as datas dos editais e **o dia da prova** (horários e portões).
- **Fontes** — links para os editais no DOU e na FGV.

## Trilhas e pesos da objetiva

A objetiva vale 90 pontos nos dois cargos: 30 de Conhecimentos Gerais + 60 de Conhecimentos Específicos.

| Trilha | Vagas | Conhecimentos específicos (pesos) |
| --- | ---: | --- |
| Auditor · Supervisão do SFN | 37 | Direito adm./comercial/empresarial/penal 20 · Finanças 16 · Contabilidade de IFs 12 · Supervisão do SFN e SPB 12 |
| Auditor · Política Econômica | 10 | Macroeconomia 20 · Estatística e Econometria 20 · Microeconomia 10 · Finanças 10 |
| Auditor · Inteligência de Dados | 38 | Fundamentos/BD 10 · Probabilidade e estatística 10 · Engenharia de dados 8 · ML/IA 8 · Programação 6 · BI 6 · Governança/privacidade 6 · Inteligência de decisão 6 |
| Auditor · Segurança Cibernética | 15 | 6 disciplinas de 8 pontos + 2 disciplinas de 6 pontos |
| Técnico · Suporte Técnico Administrativo | 50 | Direito Constitucional e Administrativo 12 · Gestão Pública, de Pessoas, Logística, Orçamentária e Segurança Institucional: 9,6 cada |

**Gerais do Auditor (30 pts):** Língua Portuguesa 10 · Língua Inglesa 8 · Raciocínio Lógico Matemático 6 · Legislação e Ética 6.  
**Gerais do Técnico (30 pts):** Língua Portuguesa 10 · Raciocínio Lógico Matemático 6 · Letramento em Tecnologia 10 · Cidadania 4 (cada questão específica vale 1,2 ponto).

## Fontes

- **Edital nº 1/2026 — Auditor (FGV):** https://conhecimento.fgv.br/sites/default/files/concursos/edital-auditor_bcn-2026.pdf
- **Edital nº 2/2026 — Técnico (FGV):** https://conhecimento.fgv.br/sites/default/files/concursos/edital-tecnico_bcn-2026.pdf
- **Página oficial do concurso (FGV):** https://conhecimento.fgv.br/concursos/bcb26
- **DOU de 28/12/2026, Edição 243, Seção 3:** [Edital nº 1/2026 (Auditor)](https://www.in.gov.br/en/web/dou/-/edital-n-1/2026-de-24-de-dezembro-de-2026-752803951) · [Edital nº 2/2026 (Técnico)](https://www.in.gov.br/en/web/dou/-/edital-n-2/2026-24-de-dezembro-de-2026-752812729)

## Como atualizar

O site é um único arquivo: [`index.html`](index.html), com CSS e JavaScript embutidos (sem build, sem dependências). Basta abri-lo no navegador.

- Os dados das trilhas, semanas e entregas ficam no início do `<script>`, no final do arquivo (`WEEKS`, `FASES`, `ENTREGAS`, `GERAIS_AUDITOR`, `GERAIS_TECNICO`, `TRACKS`).
- A versão pré-renderizada no HTML garante leitura mesmo sem JavaScript; a troca de trilha, a contagem regressiva e o progresso usam JS.
- As fontes (Fraunces, IBM Plex Sans e IBM Plex Mono) vêm do Google Fonts; sem internet, o navegador usa as fontes de reserva do sistema.

## Observações

- Dados conferidos nos editais publicados no DOU em **28/12/2026**. Regras e datas podem mudar por retificação — confira sempre os editais e comunicados oficiais.
- A **divisão em 14 semanas, a carga de 15h semanais, o ciclo por disciplina e a ordem dos tópicos** são uma proposta de estudo independente, não um cronograma oficial do BCB ou da FGV.
- Página independente, sem vínculo com o Banco Central do Brasil ou com a FGV.
