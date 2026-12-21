<h1 align="center">
  <img alt="move.it" title="move.it" src="https://raw.githubusercontent.com/rocketseat-education/nlw-04-reactjs/main/.github/logo.png" />
</h1>

<p align="center">
  <a href="#-sobre-o-projeto">Sobre</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#-como-funciona">Como funciona</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#-tecnologias">Tecnologias</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#-como-executar">Como executar</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#-estrutura-do-projeto">Estrutura</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#-status-do-projeto">Status</a>
</p>

<p align="center">
  <img src="https://img.shields.io/static/v1?label=NLW&message=04&color=8257E5&labelColor=000000" alt="NLW 04" />
</p>

<br>

<p align="center">
  <img alt="move.it" src="https://raw.githubusercontent.com/rocketseat-education/nlw-04-reactjs/main/.github/moveit.png" width="100%">
</p>

## 💻 Sobre o projeto

O **move.it** é um app que une a técnica de Pomodoro com a realização de
exercícios físicos para quem passa muito tempo na frente do computador.

A cada ciclo de foco concluído, o app propõe um desafio rápido — alongamento
do corpo ou descanso para os olhos. Completar desafios rende XP, e acumular
XP faz o usuário subir de level, numa mecânica simples de gamificação para
criar o hábito de se movimentar durante o trabalho ou os estudos.

## 🎯 Como funciona

1. **Inicie um ciclo** de 25 minutos no cronômetro (Pomodoro).
2. Ao final do ciclo, um **desafio aleatório** é sorteado da lista em
   [`challenges.json`](challenges.json) (12 desafios: 9 de corpo e 3 de olhos),
   acompanhado de um som de notificação e, se você permitir, de uma
   notificação do navegador.
3. Marque o desafio como **"Completei"** para ganhar o XP dele, ou
   **"Falhei"** para descartá-lo sem ganhar XP.
4. Ao atingir o XP necessário, você **sobe de level** e um modal de parabéns
   é exibido.
5. O progresso (**level, XP atual e desafios completos**) é salvo em cookies
   do navegador e restaurado no servidor a cada acesso (SSR via
   `getServerSideProps`), então ele sobrevive ao recarregamento da página.

Não há backend, banco de dados nem autenticação: todo o estado vive no
navegador (Context API + cookies). O perfil exibido na tela é fixo no código
(nome e foto do GitHub em `src/components/Profile.tsx`).

## ✨ Tecnologias

- [Next.js 16](https://nextjs.org/) (Pages Router, SSR)
- [React 19](https://reactjs.org)
- [TypeScript 7](https://www.typescriptlang.org/)
- [js-cookie 3](https://github.com/js-cookie/js-cookie) — persistência do progresso
- CSS Modules para os estilos de cada componente

> O projeto nasceu em 2021 com Next.js 10, React 17 e TypeScript 4. As
> dependências foram atualizadas para as versões atuais compatíveis
> (Next.js 16 / React 19 / TypeScript 7), com ajustes mínimos de código
> (ex.: `createRoot` no lugar do antigo `ReactDOM.render`).

## 🔖 Layout

Você pode visualizar o layout original do projeto através
[desse link](https://www.figma.com/file/ge20pu3ofMOKoliUyKx1Nl/Move.it-1.0).
É necessário ter conta no [Figma](http://figma.com/) para acessá-lo.

## 🚀 Como executar

Pré-requisito: **Node.js 20.9 ou superior** (exigido pelo Next.js 16).

```bash
# Clone o repositório
git clone https://github.com/edsonjuniornarvaes/move-it.git
cd move-it

# Instale as dependências
npm install

# Inicie o servidor de desenvolvimento
npm run dev
```

Agora você pode acessar [`localhost:3000`](http://localhost:3000) do seu navegador.

### Scripts disponíveis

| Comando         | Descrição                                              |
| --------------- | ------------------------------------------------------ |
| `npm run dev`   | Servidor de desenvolvimento (hot reload)               |
| `npm run build` | Build de produção (inclui checagem de tipos)           |
| `npm run start` | Sobe o build de produção (rode o `build` antes)        |

## 🗂 Estrutura do projeto

```
move-it/
├── challenges.json          # Lista de desafios (tipo, descrição e XP)
├── public/                  # Ícones, favicon, logo e som de notificação
└── src/
    ├── components/          # ExperienceBar, Profile, CompletedChallenges,
    │                        # Countdown, ChallengeBox e LevelUpModal
    ├── contexts/            # ChallengesContext (XP/level/desafios) e
    │                        # CountdownContext (cronômetro de 25 min)
    ├── pages/               # _app, _document e a página inicial (index)
    └── styles/              # CSS global e CSS Modules por componente/página
```

> `src/App.tsx`, `src/index.tsx` e `public/index.html` são resquícios da
> primeira versão em Create React App e não são usados pelo Next.js, que
> entra por `src/pages/`. Eles foram mantidos apenas como registro da
> evolução do projeto durante a semana do evento.

## 📌 Status do projeto

Projeto de **estudo**, desenvolvido durante a **NLW #04 (Next Level Week)**
da [Rocketseat](https://rocketseat.com.br/), na trilha de React. Ele está
concluído no escopo do evento e não está em desenvolvimento ativo — o
repositório é mantido como portfólio/registro de aprendizado, com as
dependências atualizadas para continuar instalando e buildando nas versões
atuais do ecossistema.

---

Feito com ♥ durante a NLW #04 da Rocketseat 👋🏻
