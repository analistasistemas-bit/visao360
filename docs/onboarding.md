# Guia de Onboarding

Este guia foi desenhado para colocar desenvolvedores (humanos ou IAs) no controle total do código em tempo recorde.

## 🏆 Principal-Level Guide (TL;DR)

**Core Insight:** O app é um "Leitor Gerador". Ele consome um dataset estático (`EBOOK_DATA` em `App.jsx`) e permite que o usuário interaja marcando tarefas que persistem no `localStorage`. A inteligência do app não está na lógica de dados complexa, mas na **fidelidade visual e experiência de exportação**.

### Diagrama de Fluxo Principal (Mermaid)

```mermaid
graph LR
    DATA[EBOOK_DATA] --> UI[App Layout]
    UI --> INTERACT[Checklists]
    INTERACT --> LOCAL[LocalStorage]
    UI --> PDF[modern-screenshot V3]
    PDF --> DL[Robust Download Trigger]
```

### Design Trade-offs
- **Client-Side First:** Toda a lógica de progresso é mantida no cliente para velocidade instantânea. O Auth do InsForge é a única ponte externa real.
- **Componentes Híbridos:** Existem componentes pequenos especializados (ex: `UserProfile`) e componentes grandes (`App.jsx`, `EbookReader.jsx`) em plano de modularização.

---

## 🚀 Zero-to-Hero Path

### Parte I: Fundamentos
- **Framework:** React 19. Familiarize-se com Hooks (`useState`, `useEffect`, `useRef`).
- **Estilo:** Tailwind CSS 4. Os estilos globais estão em `src/index.css`.
- **Auth:** InsForge. Veja `src/lib/insforge.js`, `src/contexts/AuthContext.js` e `src/contexts/AuthProvider.jsx`.

### Parte II: Configuração Dev
1. Clone o repositório.
2. Instale dependências: `npm install`.
3. Configure o `.env` (chaves InsForge).
4. Rode: `npm run dev`.

### Parte III: Navegando no Código
- Quer mudar o conteúdo do livro? Comece no array `EBOOK_DATA` em `App.jsx` e no conteúdo renderizado em `src/components/EbookReader.jsx`.
- Quer ajustar o Login? Edite `src/components/Login.jsx`.
- Problemas no PDF? O culpado quase sempre é `src/utils/pdfExport.js`.

### Glossário Essencial
- **V3 Robust Edition:** Nossa versão estável de exportação de PDF.
- **Modo Task:** A visão de Plano de Ação interativo.
- **Hard Reload:** `CMD + Shift + R`. Essencial quando o PDF mantiver nomes antigos (UUID).
