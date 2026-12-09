# FreelaNinja CD

Projeto criado com `create-next-app`, ainda no estágio inicial: a página atual é a página padrão do template do Next.js, sem conteúdo próprio implementado.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)

## Demonstração

👉 [freelaninjacd.vercel.app](https://freelaninjacd.vercel.app)

## Status

🚧 **Em construção** — `app/page.tsx` ainda exibe o texto padrão "To get started, edit the page.tsx file". O conteúdo do projeto ainda não foi definido no código.

## Como rodar

```bash
# 1. Instale as dependências
npm install

# 2. Rode em desenvolvimento
npm run dev

# 3. Acesse
# http://localhost:3000
```

Outros comandos:

```bash
npm run build   # gera a versão de produção
npm run start   # serve o build de produção localmente
npm run lint    # roda o ESLint
```

## Stack

- **Next.js 16** (App Router) + **React 19** + **TypeScript**
- **Tailwind CSS 4**
- **Geist** — fonte do projeto

## Estrutura

```
app/
├── layout.tsx     # layout raiz (fontes Geist, metadados)
├── page.tsx       # página inicial (template padrão do Next.js)
└── globals.css    # estilos globais (Tailwind)
```
