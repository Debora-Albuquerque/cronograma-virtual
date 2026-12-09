# 🗓️ Cronograma de Férias — Dezembro (Widget macOS)

<div align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Offline--First-10B981?style=for-the-badge" alt="Offline-First" />
</div>

<br />

Painel/widget pessoal minimalista inspirado na estética de **widgets do macOS**, desenvolvido em **arquivo único (`index.html`)** com HTML5, CSS3 e JavaScript puro para acompanhar estudos, desenvolvimento de SaaS, treinos e descanso durante o mês de dezembro.

---

## ✨ Funcionalidades

- **Visual macOS Widget:** superfícies translúcidas (`backdrop-filter`), sombras suaves, tipografia nativa SF Pro e alternância entre **Dark Mode** (padrão) e **Light Mode** salva no `localStorage`.
- **Cabeçalho Inteligente:** saudação dinâmica conforme o horário do dia (*Bom dia*, *Boa tarde*, *Boa noite*), data atual formatada em português, **Barra de Progresso Geral da Semana** e **Barra de Progresso do Dia Atual**.
- **Cronograma Semanal:** abas de **Segunda a Domingo** com detecção e destaque automático do dia atual, botão *Ir para hoje* e visão **Semana Completa**.
- **Tags Coloridas por Categoria:**
  - `CS50 Harvard` (Azul)
  - `SaaS Prato em Ordem` (Verde Esmeralda)
  - `Cursos Alura / DIO` (Roxo)
  - `Academia` (Laranja)
  - `Leitura & Descanso` (Teal / Ciano)
- **Gerenciamento de Tarefas:** formulário rápido para adicionar novas tarefas personalizadas, edição de tarefas, exclusão de itens extras e modal de confirmação para **Resetar Semana**.
- **Aba Metas de Dezembro:** checklist macro do mês com barra de progresso própria e persistência independente (preservada ao resetar a semana).
- **Offline-First & Persistência Local:** todo o estado (checkboxes diários e mensais, tarefas extras, aba selecionada e tema) é salvo automaticamente no `localStorage`, sem dependências externas.

---

## 🚀 Como usar

1. Clone ou baixe este repositório:
   ```bash
   git clone https://github.com/Debora-Albuquerque/cronograma_ferias.git
   ```
2. Abra o arquivo `index.html` diretamente no navegador.
3. *(Opcional no macOS)* Para usar como aplicativo/widget no Dock: abra `index.html` no **Safari** e selecione **Arquivo → Adicionar ao Dock**.

---

## 🌿 Fluxo Git utilizado

O projeto foi construído de forma incremental usando branches dedicadas por funcionalidade e merges na `main`:

- `main`: estrutura inicial do projeto (`index.html` e `README.md`)
- `feat/layout-e-tema`: layout estilo macOS Widget, cabeçalho dinâmico e alternância Dark/Light Mode
- `feat/cronograma-semanal`: abas dos dias da semana, visão Semana Completa, tags por categoria e `localStorage`
- `feat/gerenciamento-e-progresso`: barras de progresso, criação/edição/exclusão de tarefas e reset semanal com confirmação
- `feat/metas-dezembro`: aba dedicada com checklist macro de dezembro e barra de progresso própria

---

## 👩‍💻 Autora

Desenvolvido por **[Debora Albuquerque](https://github.com/Debora-Albuquerque)**.
