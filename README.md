# estudos/frontend/angular/01_rent_houses — Angular (tutorial)

> Projeto de estudo do tutorial do Angular (app "Homes"/aluguel de casas).

**Status:** `pausado` (tutorial concluído/parcial) · **Domínio/cliente:** pessoal / estudo (Angular) · **Herança:** submódulo de `estudos`

## O que é / Para que serve

Aplicação gerada pelo Angular CLI seguindo o tutorial oficial ("Your first Angular app / Homes"). Serve como referência de componentes, rotas e serviços básicos.

## Features e status

- [x] Projeto Angular CLI (`angular.json`, `src/`, TypeScript configurado)
- [x] Scripts padrão (`ng serve`, `ng build`, `ng test`)

## Stack

- Angular 19 (conforme `package.json`)
- TypeScript / RxJS / zone.js
- Node.js + npm (ou compatível)

## Como instalar e executar (Docker)

Este projeto não usa Docker.

```sh
npm install
npm start        # ou: ng serve
# abre http://localhost:4200/
```

Build: `npm run build`. Testes: `npm test` (Karma/Jasmine, padrão Angular CLI).

> Observação: existe `node_modules/` localmente em algumas máquinas, mas ele **não deve ser versionado** (já coberto por `.gitignore` padrão do Angular; confirme antes de commitar).

## Estrutura do repo

```text
01_rent_houses/
├── src/                 # código da aplicação Angular
├── public/
├── angular.json
├── package.json / package-lock.json
├── tsconfig*.json
└── README.md
```

## Pendências / próximos passos

- [ ] Atualizar dependências se for reativar o estudo.

## Links

- Repositório: https://github.com/budkee/angular
- Tutorial Angular: https://angular.dev/tutorials/first-app
