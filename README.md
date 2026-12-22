# Agendamento para Barbearia — Vitrine de Portfólio

Sistema de agendamento e gestão para barbearia: o **cliente** marca horário, o **barbeiro** organiza a agenda, e a casa acompanha o **financeiro** e os **cursos** de formação.

> Vitrine de portfólio: este repositório apresenta o projeto e uma prévia demonstrativa com dados fictícios. O código-fonte completo do sistema não é publicado aqui.

## Prévia demonstrativa

Abra o `index.html` deste repositório ou a versão publicada no GitHub Pages:

- https://luckassouzahd.github.io/agendamento-barbearia-portfolio/

A prévia simula, no navegador, o agendamento do cliente, a agenda do barbeiro, o resumo financeiro e a inscrição em cursos, sem enviar dados a nenhum servidor.

## Módulos

- **Cliente** — escolha de serviço, barbeiro, dia e horário, com confirmação do agendamento.
- **Barbeiro** — agenda do dia, próximos clientes e conclusão de atendimentos.
- **Financeiro** — receitas por serviço, comissões e resumo do período.
- **Cursos** — turmas de formação e aperfeiçoamento, com inscrição.

## Stack

- **TypeScript**
- **React** (hooks)
- **TanStack React Query** para dados do servidor
- Actions tipadas cliente-servidor e schema no servidor

## Estrutura do projeto (sistema completo)

```text
src/
  components/   componentes de interface reutilizáveis
  pages/        telas: agendamento, agenda do barbeiro, financeiro, cursos
  hooks/        hooks de dados e de sessão
  lib/          utilitários e cliente de actions tipadas
server/
  actions/      actions tipadas cliente-servidor
  schema/       schema e validações do servidor
```

## Comandos de instalação e execução (sistema completo)

Pré-requisitos: Node.js 18+ e npm.

```bash
# instalar dependências
npm install

# ambiente de desenvolvimento
npm run dev

# checagem de tipos
npm run typecheck

# build de produção
npm run build

# pré-visualizar o build
npm run preview
```

## Autor

Lucas da Silva Souza — desenvolvedor fullstack.
Perfil: https://github.com/LuckasSouzahd
