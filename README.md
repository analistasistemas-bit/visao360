# Visão 360 - Avil

Sistema web para gestão e capacitação de lojas Avil, com foco em leitura guiada de conteúdo, acompanhamento de progresso e exportação de PDF.

## Stack atual
- React 19 + Vite 7
- Tailwind CSS 4
- InsForge SDK (`@insforge/sdk`) para autenticação e banco
- `jspdf` + `modern-screenshot` para exportação de PDF
- `vite-plugin-pwa` para experiência instalável/offline

## Funcionalidades principais
- Leitor de e-book com navegação por capítulos e progresso.
- Fluxo de autenticação com e-mail/senha e verificação OTP.
- Painel administrativo para gestão de dados de apoio.
- Exportação de PDF com estratégia robusta para evitar nome de arquivo em UUID.

## Estrutura de engenharia
Este projeto segue as diretrizes de `CLAUDE.md`:
- `tasks/todo.md`: roadmap ativo e status de desenvolvimento.
- `tasks/lessons.md`: lições aprendidas e regras preventivas.
- `docs/`: documentação técnica centralizada.

## Execução local
1. Instale dependências:
```bash
npm install
```
2. Configure o arquivo `.env` com as variáveis do InsForge.
3. Inicie o ambiente:
```bash
npm run dev
```

## Scripts
- `npm run dev`: ambiente de desenvolvimento.
- `npm run build`: build de produção.
- `npm run lint`: análise estática do código.
- `npm run preview`: preview local do build.

## Referências de documentação
- [`docs/README.md`](./docs/README.md): índice técnico.
- [`docs/architecture.md`](./docs/architecture.md): arquitetura e fluxo principal.
- [`docs/auth-system.md`](./docs/auth-system.md): autenticação e sessão.
- [`docs/pdf-export-guide.md`](./docs/pdf-export-guide.md): exportação de PDF.
