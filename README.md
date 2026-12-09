<h1 align="center">
  <img alt="Be The Hero" src="frontend/src/assets/índice.svg" width="250px" />
</h1>

<h4 align="center">🚀 Semana OmniStack 11.0 (Rocketseat)</h4>

<p align="center"><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"> <img src="https://img.shields.io/badge/React%20Native-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React Native"> <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo"></p>

<p align="center">
  <a href="#computer-projeto">Projeto</a> |
  <a href="#rocket-tecnologias">Tecnologias</a> |
  <a href="#information_source-como-usar">Como usar</a>
</p>

## :computer: Projeto

O **Be The Hero** conecta **ONGs** a pessoas dispostas a ajudar. A ONG cadastra um caso (*incident*) com o valor necessário, e os *heroes* entram em contato para contribuir.

- **Web (React):** área da ONG, com cadastro, login, cadastro e exclusão de casos.
- **Mobile (React Native):** área dos *heroes*, que veem a lista de casos de todas as ONGs, abrem os detalhes e entram em contato por e-mail ou WhatsApp.

<img src="frontend/src/assets/logon.PNG" alt="Login">
<img src="frontend/src/assets/incidents.PNG" alt="Casos da ONG">
<img src="frontend/src/assets/new-incident.PNG" alt="Novo caso">
<img src="frontend/src/assets/new-ong.PNG" alt="Cadastro de ONG">

<div>
  <img src="mobile/assets/incidents.PNG" alt="Lista de casos" width="300px">
  <img src="mobile/assets/details.PNG" alt="Detalhes" width="300px">
  <img src="mobile/assets/email.PNG" alt="E-mail" width="300px">
</div>

## :rocket: Tecnologias

| Parte | Stack |
| --- | --- |
| `backend` | Node.js, Express, Knex 3, SQLite |
| `frontend` | React, React Router, Axios, Vite |
| `mobile` | React Native, Expo SDK 58, React Navigation 7 |

## :information_source: Como usar

Precisa do [Git](https://git-scm.com) e do [Node.js](https://nodejs.org/) 20 ou superior.

```bash
git clone https://github.com/Miliotte/be_the_hero.git
cd be_the_hero
```

### API (backend)

```bash
cd backend
npm install
npx knex migrate:latest   # cria as tabelas
npm start                 # http://localhost:3333
```

### Web (frontend)

```bash
cd frontend
npm install
npm run dev               # http://localhost:3000
```

### Mobile

1. Em `mobile/src/services/api.js`, troque o IP do `baseURL` pelo IP da máquina que está rodando a API.
2. Rode:

```bash
cd mobile
npm install
npx expo start
```

3. Escaneie o QR Code com o app **Expo Go**.

---

Feito com :black_heart: por [Ricardo Miliotte](https://www.linkedin.com/in/ricardo-miliotte/)
