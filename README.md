# Contador React Estudo

Projeto de contador criado para estudo com Vite e TypeScript.

## Sobre

Este repositório contém uma aplicação simples que exibe um contador interativo na interface. A aplicação é construída com Vite, TypeScript e um modelo de front-end que demonstra importação de imagens, estilo CSS e manipulação DOM.

> Nota: apesar do nome do projeto, a implementação atual usa TypeScript e Vite com DOM direto, sem uma biblioteca de componentes React.

## Tecnologias

- Vite
- TypeScript
- HTML
- CSS

## Estrutura do projeto

- `index.html` - ponto de entrada da aplicação
- `src/main.ts` - inicialização da aplicação e renderização do layout
- `src/counter.ts` - lógica do contador e interação do botão
- `src/style.css` - estilos da página
- `src/assets/` - imagens e recursos usados pela interface
- `package.json` - dependências e scripts de execução
- `tsconfig.json` - configuração do TypeScript

## Scripts

No diretório `contador-react`, use os comandos abaixo:

- `npm install` - instala dependências
- `npm run dev` - inicia o servidor de desenvolvimento
- `npm run build` - gera os arquivos de produção
- `npm run preview` - visualiza a build de produção localmente

## Como executar

1. Abra um terminal no diretório `contador-react`
2. Rode `npm install`
3. Rode `npm run dev`
4. Acesse `http://localhost:5173` no navegador

## Observações

O contador incrementa o valor cada vez que o botão é clicado, atualizando o texto do botão dinamicamente.

Se quiser, você pode evoluir esse projeto adicionando React, componentes, estados e testes.

