<p align="center"><img src="./assets/banner.svg" alt="Node JWT Auth API — Reusable Auth Service" width="100%" /></p>

<div align="center">

# Node JWT Auth API

**Serviço standalone de autenticação JWT com Access Token, rotação de Refresh Token persistida em PostgreSQL, validação Zod e documentação Swagger.**

[![CI](https://github.com/JorgeBublitz/node-jwt-auth-api/actions/workflows/ci.yml/badge.svg)](https://github.com/JorgeBublitz/node-jwt-auth-api/actions/workflows/ci.yml)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?style=flat-square&logo=node.js&logoColor=white)](https://expressjs.com/)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=flat-square&logo=prisma&logoColor=white)](https://www.prisma.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Zod](https://img.shields.io/badge/Zod-4-3E67B1?style=flat-square&logo=zod&logoColor=white)](https://zod.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-3-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)

[Visão Geral](#visão-geral) · [Funcionalidades](#funcionalidades) · [Arquitetura](#arquitetura) · [Endpoints](#principais-endpoints) · [Segurança](#segurança--qualidade) · [Como Rodar](#como-rodar)

</div>

---

## Visão Geral

A **Node JWT Auth API** é uma API de autenticação pronta para produção desenvolvida com Node.js, Express 5, TypeScript, Prisma e PostgreSQL. Ela implementa o ciclo completo de identidade — registro, login, renovação com rotação de refresh token, logout com revogação e consulta do perfil autenticado — com foco em boas práticas de segurança HTTP e criptográfica.

## Funcionalidades

- **Cadastro e Login:** criação de conta com verificação de e-mail duplicado (`409`) e autenticação com emissão simultânea de `accessToken` (padrão `15m`) e `refreshToken` (padrão `7d`).
- **Rotação de Refresh Token:** a cada chamada em `POST /api/auth/refresh`, o refresh token anterior é validado, removido do PostgreSQL e substituído por um novo par de tokens com `jwtid` único (`crypto.randomUUID()`).
- **Revogação no Logout:** `POST /api/auth/logout` remove o refresh token persistido no banco de dados, encerrando a sessão.
- **Perfil Autenticado:** `GET /api/auth/me` retorna os dados do usuário validado pelo middleware JWT.
- **Swagger UI e Health Checks:** documentação interativa em `/api-docs` e monitoramento em `/health` e `/api/health`.

## Arquitetura

```mermaid
flowchart LR
    Client["Cliente Web / Mobile"] --> App["Express 5\nHelmet · RateLimit · CORS · no-store"]
    App --> Routes["Auth Routes (/api/auth)\nauthLimiter · validate (Zod) · authMiddleware"]
    Routes --> Ctrl["AuthController"]
    Ctrl --> Svc["AuthService\n(JwtUtil · HashUtil)"]
    Svc --> Prisma["Prisma ORM"]
    Prisma --> DB[("PostgreSQL\nusers · refresh_tokens")]
```

```text
node-jwt-auth-api/
├── .github/workflows/ci.yml      # Pipeline CI (Postgres 16, migrate diff, typecheck, lint, test, build)
├── prisma/
│   ├── schema.prisma             # Modelos User (users) e RefreshToken (refresh_tokens)
│   └── migrations/               # Migration inicial versionada
├── src/
│   ├── config/                   # env.ts (validação >= 32 chars nos segredos), prisma.ts, swagger.ts
│   ├── controllers/              # auth.controller.ts
│   ├── middlewares/              # auth.middleware.ts, validate.middleware.ts
│   ├── routes/                   # index.ts e auth.routes.ts
│   ├── services/                 # auth.service.ts (registro, login, rotação, logout)
│   ├── types/                    # jwt.types.ts
│   ├── utils/                    # app-error.ts, hash.util.ts, jwt.util.ts, validation.schemas.ts
│   ├── app.ts                    # Middlewares de segurança, Swagger e error handler global
│   └── server.ts                 # Servidor HTTP, graceful shutdown e listeners de processo
├── tests/                        # auth.test.ts (Vitest + Supertest)
├── Dockerfile
└── docker-compose.yml            # PostgreSQL 17 + API
```

## Principais Endpoints

| Método | Rota | Autenticação | Descrição |
| :--- | :--- | :---: | :--- |
| `GET` | `/health` e `/api/health` | Pública | Health check da API |
| `GET` | `/api-docs` | Pública | Documentação interativa Swagger UI |
| `POST` | `/api/auth/register` | Pública (rate limit estrito) | Cadastra usuário e retorna `{ accessToken, refreshToken }` |
| `POST` | `/api/auth/login` | Pública (rate limit estrito) | Autentica credenciais e retorna `{ accessToken, refreshToken }` |
| `POST` | `/api/auth/refresh` | Refresh Token (rate limit estrito) | Rotaciona o refresh token e emite novo par de tokens |
| `POST` | `/api/auth/logout` | Refresh Token no body | Revoga o refresh token no banco de dados |
| `GET` | `/api/auth/me` | Bearer JWT | Retorna dados do usuário autenticado |

## Segurança & Qualidade

- **Validação de Segredos no Startup:** `src/config/env.ts` exige `JWT_ACCESS_SECRET` e `JWT_REFRESH_SECRET` com no mínimo **32 caracteres**, falhando imediatamente caso não atendam ao requisito.
- **JWT `HS256` + `jwtid` Único:** assinaturas validadas exclusivamente com `algorithms: ['HS256']`, segredos distintos para access e refresh tokens e `jwtid: randomUUID()` para impedir colisão entre tokens emitidos no mesmo segundo.
- **Proteção contra Brute-Force e Enumeração:** rate limit global (`100 req / 15 min` em `/api`), rate limit estrito (`10 req / 1 min` em `/register`, `/login` e `/refresh`) e resposta genérica `"Credenciais inválidas"` no login.
- **Hardening HTTP:** `helmet()`, limite de payload de `100kb` (com tratamento explícito de `413` e `400`), `Cache-Control: no-store` em `/api`, CORS configurável via `CORS_ORIGIN` e senhas com `bcryptjs`.
- **Testes e CI:** suíte de testes de integração (`tests/auth.test.ts`) com Vitest + Supertest e pipeline no GitHub Actions com PostgreSQL 16, `prisma migrate diff`, `typecheck`, `lint`, `test` e `build`.

## Como Rodar

### Com Docker Compose (recomendado)

```bash
docker compose up --build
```

A API ficará disponível em `http://localhost:3000/api` e o Swagger UI em `http://localhost:3000/api-docs`.

### Execução Local

```bash
cp .env.example .env
# Defina DATABASE_URL e segredos JWT (>= 32 caracteres), ex.: openssl rand -hex 32

npm install
npm run prisma:generate
npm run prisma:deploy
npm run dev
```

### Scripts úteis

| Comando | Descrição |
| :--- | :--- |
| `npm run dev` | Inicia em desenvolvimento (`ts-node-dev`) |
| `npm test` | Executa a suíte de testes (`vitest run`) |
| `npm run typecheck` | Verifica tipos TypeScript (`tsc --noEmit`) |
| `npm run lint` | Executa ESLint |
| `npm run build` / `npm start` | Compila com `tsc` e executa `dist/server.js` |
| `npm run prisma:studio` | Abre o Prisma Studio |

---

Desenvolvido por Jorge Bublitz

