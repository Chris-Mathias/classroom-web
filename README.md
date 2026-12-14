# Classroom Web

Gerenciador de turmas no estilo de uma sala de aula virtual, feito com **Next.js** e
**Tailwind CSS**. Lista as turmas em cartões, permite criar novas turmas por um modal e excluir as
existentes, com os dados vindos de uma API REST.

Projeto da universidade (UNIJUÍ, 2024). A versão mobile do mesmo projeto está em
[classroom-mobile](https://github.com/Chris-Mathias/classroom-mobile), e a API, no
[repositório do back-end](https://github.com/ChristianGCa/classroom-backend).

## Funcionalidades

- Grade de turmas em cartões.
- Criação de turma por modal e exclusão de turmas.
- Barra lateral recolhível e barra de navegação, com animações (Framer Motion).
- Estado global com Context API.

## Tecnologias

Next.js, React, Tailwind CSS, Framer Motion e Font Awesome.

## Como executar

Requer Node.js 18 ou mais recente e a [API](https://github.com/ChristianGCa/classroom-backend)
rodando em `http://localhost:3000`.

```bash
npm install
npm run dev -- -p 3001
```

Abra `http://localhost:3001`.
