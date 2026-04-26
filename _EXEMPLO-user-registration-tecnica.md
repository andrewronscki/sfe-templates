# Spec Técnica – Cadastro de Usuário

> Exemplo **preenchido** e agnóstico de padrão arquitetural.
> Mostra como mapear a funcional para qualquer arquitetura (MVC, DDD, hexagonal, serverless…).

**Spec funcional relacionada**: [`./_EXEMPLO-user-registration-funcional.md`](./_EXEMPLO-user-registration-funcional.md)

---

## 1. Visão arquitetural

```
Visitante
  └─▶ POST /auth/register (Controller / Route handler)
       └─▶ RegisterUserService
            ├─▶ UserModel.create(...)        ← aplica RN-01..RN-04, RN-08
            ├─▶ UserRepository.save(user)    ← persiste
            ├─▶ VerificationTokenRepository.save(token)
            └─▶ EmailSender.sendVerification(user, token)   ← RN-06

Usuário clica no link
  └─▶ GET /auth/verify?token=...
       └─▶ VerifyEmailService
            ├─▶ VerificationTokenRepository.findValid(token)  ← RN-06
            ├─▶ UserRepository.markActive(userId)
            └─▶ VerificationTokenRepository.invalidate(token)
```

> Traduza os nomes para o padrão do seu projeto:
> • DDD: `UserAggregate` + `RegisterUserUseCase` + `IUserRepository`
> • MVC clássico: `UsersController` + `UserService` + `UserRepository`
> • Hexagonal: `RegisterUserCommand` + portas/adapters
> • Serverless: função `register-user` + DynamoDB client

## 2. Contrato da API

### Cadastro

- **Tipo**: REST
- **Endpoint**: `POST /auth/register`
- **Autenticação**: pública

#### Request

```json
{
  "name": "Maria Silva",
  "email": "maria@exemplo.com",
  "password": "senha123"
}
```

| Campo | Tipo | Obrigatório | Validação | RN |
|-------|------|-------------|-----------|----|
| `name` | string | sim | 2–80 chars | RN-04 |
| `email` | string | sim | formato email | RN-01 |
| `password` | string | sim | ≥8, letra+número | RN-03 |

#### Response 201

```json
{
  "id": "a3b1c2...-uuid",
  "status": "PENDING_VERIFICATION"
}
```

#### Erros

| Status | Código |
|--------|--------|
| 400 | `INVALID_EMAIL`, `WEAK_PASSWORD`, `INVALID_NAME` |
| 409 | `EMAIL_ALREADY_EXISTS` |

### Verificação de email

- **Endpoint**: `GET /auth/verify?token=<t>`
- **Autenticação**: pública

#### Response 200

```json
{ "status": "ACTIVE" }
```

#### Erros

| Status | Código |
|--------|--------|
| 400 | `TOKEN_EXPIRED`, `TOKEN_INVALID` |

## 3. Modelo de dados

### Entidade `User`

| Campo | Tipo | Restrições | Observação |
|-------|------|------------|------------|
| `id` | UUID | PK | Gerado ao criar |
| `name` | string(80) | NOT NULL | RN-04 |
| `email` | string(120) | UNIQUE, NOT NULL | Normalizado em lowercase (RN-02) |
| `passwordHash` | string | NOT NULL | bcrypt cost 12 (RN-08) |
| `status` | enum | default `PENDING_VERIFICATION` | `PENDING_VERIFICATION` \| `ACTIVE` \| `BLOCKED` |
| `createdAt` | datetime | NOT NULL | |
| `updatedAt` | datetime | NOT NULL | |

### Entidade `VerificationToken`

| Campo | Tipo | Restrições |
|-------|------|------------|
| `token` | string(64) | PK, random |
| `userId` | UUID | FK → User |
| `expiresAt` | datetime | NOT NULL (24h a partir de `createdAt`) |
| `usedAt` | datetime | nullable |

### Invariantes no modelo

- RN-01: `email` precisa ser válido antes de persistir.
- RN-02: `email` é armazenado em lowercase.
- RN-03: senha em claro nunca persiste; só o `passwordHash`.
- RN-05: novo usuário **nasce** com `PENDING_VERIFICATION`.

## 4. Lógica de aplicação

### `RegisterUserService`

**Dependências**: `UserRepository`, `VerificationTokenRepository`, `PasswordHasher`, `EmailSender`, `Clock`.

```
entrada: { name, email, password }

1. normalizar email (lowercase, trim)
2. validar name, email (RN-01, RN-04)
3. validar password (RN-03)
4. exists = userRepo.findByEmail(email)
   se exists → EmailAlreadyExistsError (RN-02)
5. passwordHash = hasher.hash(password)                      (RN-08)
6. user = User.new({ name, email, passwordHash, status: PENDING_VERIFICATION })
7. userRepo.save(user)
8. token = generateRandom(32 bytes, hex)
   verificationTokenRepo.save({
     token,
     userId: user.id,
     expiresAt: clock.now() + 24h                            (RN-06)
   })
9. emailSender.sendVerification(user.email, token)
10. retornar { id: user.id, status: user.status }
```

### `VerifyEmailService`

```
entrada: token

1. record = verificationTokenRepo.findByToken(token)
   se null → TokenInvalidError
   se record.usedAt → TokenInvalidError
   se record.expiresAt < now → TokenExpiredError
2. userRepo.updateStatus(record.userId, ACTIVE)
3. verificationTokenRepo.markUsed(token, now)
4. retornar { status: ACTIVE }
```

## 5. Persistência

- **Tecnologia do projeto**: (SQL/Postgres, NoSQL/Mongo, DynamoDB…) — adaptar.
- **Tabelas/coleções**: `users`, `verification_tokens`.

### Índices

- `users(email)` **único** (para RN-02 e consulta no login)
- `verification_tokens(token)` PK
- `verification_tokens(expiresAt)` — limpar expirados via job

### Migração

- Script de criação das duas tabelas.
- (Opcional) job diário para deletar `verification_tokens` com `expiresAt < now - 7d`.

## 6. Eventos (se aplicável)

| Evento | Payload | Consumidor |
|--------|---------|------------|
| `user.registered` | `{ userId, email }` | (futuro) onboarding, analytics |
| `user.activated` | `{ userId }` | (futuro) desbloquear features sensíveis |

> Se a arquitetura não usa eventos, ignorar — basta chamada direta.

## 7. Integrações externas

### Provedor de email

- **Serviço**: (ex.: SendGrid / SES / SMTP interno)
- **Auth**: API key em variável de ambiente
- **Retry**: 3 tentativas com backoff exponencial
- **Fallback**: se falhar, persistir job em fila `email.retry` para reprocessar
- **Template**: `verification-email` (assunto, corpo HTML/texto, link `https://<app>/auth/verify?token=<t>`)

## 8. Segurança

- **Senha**: bcrypt cost ≥ 12 (ou argon2id conforme padrão do projeto).
- **Token de verificação**: 32 bytes aleatórios criptograficamente seguros (`crypto.randomBytes`).
- **Rate limit**: 5 cadastros / IP / 10 min (proteção contra bots). Implementar no gateway/middleware.
- **Logs**: nunca logar senha nem token completo; mascarar email (`m***@exemplo.com`) se for política do projeto.
- **LGPD/GDPR**: registrar consentimento explícito (checkbox "aceito os termos") — pode ser campo no payload.

## 9. Observabilidade

- **Logs**:
  - `info` – `user.registered` com `userId` (sem email claro)
  - `warn` – `user.register.email_exists` com `emailHash` (para detectar enumeração)
  - `error` – falha de envio de email
- **Métricas**:
  - `users.registered.total` (contador)
  - `users.verification.latency_seconds` (histograma de tempo entre cadastro e clique no link)
  - `users.register.errors{code}` (por código de erro)

## 10. Testes

| Tipo | Casos |
|------|-------|
| Unit | `User.new` valida RN-01..RN-04; `PasswordHasher` gera hash diferente a cada chamada |
| Unit (service) | Cadastro feliz; `EMAIL_ALREADY_EXISTS`; token expirado; mock do EmailSender |
| Integração | `UserRepository.findByEmail` case-insensitive; índice único dispara erro |
| E2E | `POST /auth/register` — happy + 4 cenários de erro; `GET /auth/verify` — happy + expirado |

## 11. Riscos técnicos

- **Enumeração de emails**: retornar sempre 2xx mesmo quando email existe? → Decisão: **não**, retornar 409 explícito (melhor UX). Mitigar com rate limit (§8).
- **Falha parcial**: usuário salvo, email não enviado → job de retry + permitir re-solicitar verificação.
- **Condição de corrida no email único**: dois cadastros simultâneos com mesmo email → confiar no índice único do banco (erro tratado como `EMAIL_ALREADY_EXISTS`).
- **Token previsível**: usar CSPRNG, nunca `Math.random`.

## 12. Decisões de design (ADR resumido)

| Decisão | Alternativa | Motivo |
|---------|-------------|--------|
| Status `PENDING_VERIFICATION` vs bloquear login | Bloquear login até verificar | UX — deixa explorar produto, só restringe ações sensíveis |
| bcrypt vs argon2 | argon2 (mais moderno) | Manter consistência com resto do projeto (substituir se não houver) |
| Token 32 bytes hex vs JWT | JWT com expiração | Mais simples, revogável (basta marcar usado) |
| Retorno 409 em email existente | 200 genérico | Melhor UX; aceitar trade-off de enumeração mitigado com rate limit |
