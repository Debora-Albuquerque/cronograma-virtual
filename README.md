# 🗓️ Cronograma & Agenda Anual (Widget macOS)

<div align="left">
  <a href="https://debora-albuquerque.github.io/cronograma_ferias/">
    <img src="https://img.shields.io/badge/Acessar%20ao%20vivo-0A84FF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Acessar ao vivo no GitHub Pages" />
  </a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Offline--First-10B981?style=for-the-badge" alt="Offline-First" />
</div>

<br />

Painel/agenda pessoal minimalista inspirado na estética de **widgets do macOS**, desenvolvido em **arquivo único (`index.html`)** com HTML5, CSS3 e JavaScript puro para uso durante o ano todo — acompanhando automaticamente a transição entre o período de férias (dezembro a 03/02) e o cronograma mensal (a partir de 04/02).

---

## ✨ Funcionalidades

- **Visual macOS Widget:** superfícies translúcidas (`backdrop-filter`), sombras suaves, tipografia nativa SF Pro e alternância entre **Dark Mode** (padrão) e **Light Mode** salva no `localStorage`.
- **Calendário Anual & Título Dinâmico:** exibe datas reais de **Segunda a Domingo** (incluindo semanas de virada de mês/ano, como dezembro → janeiro), navegação por semanas (`‹` / `›`), seletor *Ir para data* e mudança automática do título:
  - **01/12 a 03/02:** `Cronograma de Férias • <Mês>` (ex.: *Dezembro*, *Janeiro*, *Fevereiro*)
  - **A partir de 04/02:** `Cronograma Mensal • <Mês>` (ex.: *Fevereiro*, *Março*, ..., *Novembro*)
- **Cabeçalho Inteligente:** saudação dinâmica conforme o horário do dia (*Bom dia*, *Boa tarde*, *Boa noite*), data atual formatada em português, **Barra de Progresso Geral da Semana** e **Barra de Progresso do Dia Atual**.
- **Agenda por Data & Horário:** agendamento de tarefas/compromissos para qualquer data do ano com horário opcional, edição, exclusão, opção de carregar a rotina base em semanas mensais e reset isolado por semana.
- **Tags Coloridas & Categorias Personalizadas:** além das 7 categorias preexistentes (`CS50 Harvard`, `SaaS Prato em Ordem`, `Cursos Alura / DIO`, `Faculdade / ADS`, `Academia`, `Compromissos & Pessoal`, `Leitura & Descanso`), permite criar e remover categorias personalizadas com paleta de 9 cores adaptadas aos modos escuro e claro.
- **Metas Mensais Dinâmicas (`Metas de <Mês>`):** checklist macro independente por mês (`YYYY-MM`), com navegação entre meses, barra de progresso própria e persistência preservada ao resetar semanas.
- **Offline-First & Persistência Local:** todo o estado (semanas, datas, metas mensais, aba selecionada e tema) é salvo automaticamente no `localStorage`, sem dependências externas.

---

## 🚀 Como usar

### 🌐 Acesso online (GitHub Pages)
- Acesse diretamente pelo navegador: **[Acessar ao vivo](https://debora-albuquerque.github.io/cronograma_ferias/)**
- *(Opcional no macOS)* Abra o link no **Safari** e selecione **Arquivo → Adicionar ao Dock** para usar como aplicativo/widget nativo (e adicione aos *Itens de Início* para abrir ao ligar o Mac).

### 💻 Uso local (offline)
1. Clone ou baixe este repositório:
   ```bash
   git clone https://github.com/Debora-Albuquerque/cronograma_ferias.git
   ```
2. Abra o arquivo `index.html` diretamente no navegador.

---

## 🌿 Fluxo Git utilizado

O projeto foi construído de forma incremental usando branches dedicadas por funcionalidade e merges na `main`:

- `main`: estrutura inicial do projeto (`index.html` e `README.md`)
- `feat/layout-e-tema`: layout estilo macOS Widget, cabeçalho dinâmico e alternância Dark/Light Mode
- `feat/cronograma-semanal`: abas dos dias da semana, visão Semana Completa, tags por categoria e `localStorage`
- `feat/gerenciamento-e-progresso`: barras de progresso, criação/edição/exclusão de tarefas e reset semanal com confirmação
- `feat/metas-dezembro`: aba dedicada com checklist macro de dezembro e barra de progresso própria
- `feat/calendario-anual-e-titulo`: calendário anual com datas reais da semana, navegação de datas e transição automática de título (*Férias* até 03/02 → *Mensal* a partir de 04/02)
- `feat/agenda-por-data-e-metas-mensais`: agenda persistida por semana/data com horário opcional, categorias anuais e personalizadas (com paleta de cores) e metas mensais independentes por mês

---

## 👩‍💻 Autora

Desenvolvido por **[Debora Albuquerque](https://github.com/Debora-Albuquerque)**.
