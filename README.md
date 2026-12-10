# 🗓️ Cronograma Virtual (Widget macOS)

<div align="left">
  <a href="https://debora-albuquerque.github.io/cronograma-virtual/">
    <img src="https://img.shields.io/badge/Acessar%20ao%20vivo-0A84FF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Acessar ao vivo no GitHub Pages" />
  </a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Offline--First-10B981?style=for-the-badge" alt="Offline-First" />
</div>

<br />

Aplicação web minimalista de planejamento pessoal inspirada em **widgets do macOS**, construída em **arquivo único (`index.html`)** com HTML5, CSS3 e JavaScript puro.

> 💡 **Sobre o projeto:** Projeto pessoal desenvolvido pensando em trazer mais clareza e leveza para a **organização de rotina, construção de hábitos e acompanhamento de metas** durante o ano todo — com alternância rápida entre **Modo Férias** e rotina normal, sem distrações e com dados 100% privados no seu navegador.

---

## ✨ Funcionalidades

- **Visual macOS Widget:** superfícies translúcidas (`backdrop-filter`), sombras suaves, tipografia nativa SF Pro, favicon dedicado (`favicon.svg` + `apple-touch-icon.png`) e alternância entre **Dark Mode** (padrão) e **Light Mode**.
- **Toggle de Modo Férias:** ative ou desative o **Modo Férias** a qualquer momento direto no cabeçalho ou na barra de calendário, ajustando automaticamente o título e o status do cronograma.
- **Calendário Anual Real:** navegação por semanas de **Segunda a Domingo** (`‹` / `›`), seletor **Ir para data**, botão **Ir para hoje**, visão **Dia a Dia** e visão **Semana Completa**.
- **Cabeçalho Inteligente:** saudação dinâmica conforme o horário do dia (*Bom dia*, *Boa tarde*, *Boa noite*), data atual formatada em português, **Barra de Progresso Geral da Semana** e **Barra de Progresso do Dia Atual**.
- **Agenda por Data, Horário & Múltiplas Datas:** agendamento de tarefas/compromissos para qualquer data do ano com horário opcional, janela flutuante **`+ Mais datas`** (disponível tanto na criação quanto na edição, com dias da semana, atalhos *Seg–Sex*/*Todos*, datas extras específicas, repetição por 2, 4, 8 ou 12 semanas e resumo compacto em chips removíveis abaixo do formulário), edição, exclusão e modal de confirmação para **Resetar Semana**.
- **Personalize suas categorias:** janela flutuante estilo macOS (acessível em *Nova tarefa → Personalizar*) para criar categorias com paleta de 9 cores e remover qualquer categoria — inclusive as 5 iniciais (`Estudos`, `Trabalho & Projetos`, `Saúde & Treino`, `Pessoal & Compromissos`, `Lazer & Descanso`) — com opção para restaurar o padrão.
- **Metas Mensais (`Metas de <Mês>`):** checklist macro independente por mês (`YYYY-MM`), com navegação entre meses, barra de progresso própria e persistência preservada ao resetar semanas.
- **Pronto para começar (limpo + exemplo):** inicia apenas com 1 tarefa e 1 meta de exemplo demonstrando como usar o app, sem dados pessoais pré-carregados.
- **Offline-First & Privacidade:** todo o progresso é salvo localmente no `localStorage` do seu navegador, sem dependências externas nem envio de dados para servidores.

---

## 🚀 Como usar

### 🌐 Acesso online (GitHub Pages)
- Acesse diretamente no navegador: **[Acessar ao vivo](https://debora-albuquerque.github.io/cronograma-virtual/)**
- *(Opcional no macOS)* Abra o link no **Safari** e selecione **Arquivo → Adicionar ao Dock** para usar como aplicativo/widget nativo (e adicione aos *Itens de Início* para abrir automaticamente ao ligar o Mac).

### 💻 Uso local (offline)
1. Clone ou baixe este repositório:
   ```bash
   git clone https://github.com/Debora-Albuquerque/cronograma-virtual.git
   ```
2. Abra o arquivo `index.html` diretamente no navegador.

---

## 🌿 Fluxo Git utilizado

O projeto foi construído de forma incremental usando branches dedicadas por funcionalidade e merges na `main`:

- `main`: estrutura inicial do projeto (`index.html` e `README.md`)
- `feat/layout-e-tema`: layout estilo macOS Widget, cabeçalho dinâmico e alternância Dark/Light Mode
- `feat/cronograma-semanal`: abas dos dias da semana, visão Semana Completa, tags por categoria e `localStorage`
- `feat/gerenciamento-e-progresso`: barras de progresso, criação/edição/exclusão de tarefas e reset semanal com confirmação
- `feat/metas-dezembro`: aba dedicada de metas mensais e barra de progresso própria
- `feat/calendario-anual-e-titulo`: calendário anual com datas reais da semana e navegação de datas
- `feat/agenda-por-data-e-metas-mensais`: agenda persistida por semana/data com horário opcional, categorias personalizadas e metas independentes por mês
- `feat/rebrand-cronograma-virtual-e-modo-ferias`: nova identidade **Cronograma Virtual** e switch interativo de **Modo Férias**
- `feat/limpeza-dados-e-docs-cronograma-virtual`: remoção de dados pessoais preexistentes, exemplo único didático de uso e atualização completa da documentação
- `feat/multiplas-datas-nova-tarefa`: janela flutuante `+ Mais datas` (criação e edição), atalhos de dias da semana, repetição por múltiplas semanas e resumo compacto de datas no formulário

---

## 👩‍💻 Autora

Desenvolvido por **[Debora Albuquerque](https://github.com/Debora-Albuquerque)**.
