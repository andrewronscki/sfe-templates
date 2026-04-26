# Plano de Implementação – Cadastro de Usuário

> Exemplo **preenchido** e adaptável a qualquer padrão arquitetural.
> Os caminhos de arquivo aqui são genéricos — troque pelos do seu projeto.

**Specs relacionadas**:
- Funcional: [`./_EXEMPLO-user-registration-funcional.md`](./_EXEMPLO-user-registration-funcional.md)
- Técnica: [`./_EXEMPLO-user-registration-tecnica.md`](./_EXEMPLO-user-registration-tecnica.md)

---

## 1. Pré-condições

- [x] Spec funcional aprovada
- [x] Spec técnica aprovada
- [x] Provedor de email definido (SendGrid em sandbox)
- [ ] Variáveis de ambiente criadas: `EMAIL_API_KEY`, `EMAIL_FROM`, `APP_BASE_URL`
- [ ] Branch criada: `feat/user-registration`

## 2. Ordem de implementação

### Passo 1 – Modelo e regras (User + VerificationToken)

- [ ] Criar entidade/model `User` em `<src/users/user.(entity|model).ts>`
  - Validar `name` (RN-04), `email` (RN-01), normalização lowercase (RN-02)
  - Construtor default com status `PENDING_VERIFICATION` (RN-05)
- [ ] Criar entidade/model `VerificationToken` em `<src/auth/verification-token.(entity|model).ts>`
- [ ] Definir enum `UserStatus` (`PENDING_VERIFICATION | ACTIVE | BLOCKED`)
- [ ] Criar erros de domínio: `EmailAlreadyExistsError`, `WeakPasswordError`, `InvalidEmailError`, `TokenExpiredError`, `TokenInvalidError`

**Commit**: `feat(users): modelo e regras de cadastro`

### Passo 2 – Serviço de cadastro (lógica de aplicação)

- [ ] Criar `RegisterUserService` em `<src/users/register-user.service.ts>`
- [ ] Injetar: `UserRepository`, `VerificationTokenRepository`, `PasswordHasher`, `EmailSender`, `Clock`
- [ ] Implementar pseudocódigo da spec técnica §4
- [ ] Criar `VerifyEmailService` em `<src/auth/verify-email.service.ts>`

**Commit**: `feat(users): servicos de cadastro e verificacao`

### Passo 3 – Persistência

- [ ] Migração SQL / schema NoSQL para tabelas `users` e `verification_tokens`
  - Índice único em `users(email)`
  - Índice em `verification_tokens(expiresAt)`
- [ ] Implementar `UserRepository` e `VerificationTokenRepository` em `<src/infrastructure/...>`
- [ ] `findByEmail` deve ser case-insensitive (normalizar input)

**Commit**: `feat(users): persistencia`

### Passo 4 – Interface HTTP

- [ ] DTOs em `<src/users/dtos/>`:
  - `RegisterUserDto` com validações (class-validator/Zod/Joi)
  - `VerifyEmailQueryDto`
- [ ] Controller / route handler em `<src/users/users.controller.ts>`:
  - `POST /auth/register` (pública)
  - `GET /auth/verify` (pública)
- [ ] Mapear erros de domínio → códigos HTTP conforme spec técnica §2
- [ ] Documentação Swagger/OpenAPI

**Commit**: `feat(users): expoe endpoints de cadastro e verificacao`

### Passo 5 – Integração com provedor de email

- [ ] Implementar `EmailSender` com cliente do provedor (`SendGridClient` / `SesClient` / …)
- [ ] Template `verification-email` (assunto + corpo com link `${APP_BASE_URL}/auth/verify?token=...`)
- [ ] Retry com backoff (3 tentativas)
- [ ] Mock/stub para uso nos testes

**Commit**: `feat(users): integracao com provedor de email`

### Passo 6 – Segurança

- [ ] Hash de senha: bcrypt cost 12 (ou argon2id)
- [ ] Rate limit no endpoint `POST /auth/register` (5/IP/10min)
- [ ] Logs sem senha e sem token completo
- [ ] (Opcional) CAPTCHA — fora deste escopo

**Commit**: `feat(users): seguranca do cadastro`

### Passo 7 – Testes

- [ ] Unit – `User`: RN-01..RN-04 (um teste por regra)
- [ ] Unit – `RegisterUserService`: happy path, `EMAIL_ALREADY_EXISTS`, senha fraca, falha do `EmailSender`
- [ ] Unit – `VerifyEmailService`: token válido / expirado / inválido / já usado
- [ ] Integração – repositórios com banco real (test container ou equivalente)
- [ ] E2E – `POST /auth/register` e `GET /auth/verify` cobrindo cenários 1–6 da spec funcional

**Commit**: `test(users): cobertura de cadastro`

### Passo 8 – Documentação

- [ ] Swagger/OpenAPI revisado (exemplos de request/response)
- [ ] README do projeto com seção "Cadastro de Usuário"
- [ ] Specs em `docs/specs/` atualizadas se algo mudou durante a implementação

**Commit**: `docs(users): cadastro de usuario`

## 3. Mapa de arquivos

> Adapte os caminhos ao seu projeto. Exemplo para estrutura plana por feature:

| Arquivo | Ação | Spec técnica § |
|---------|------|----------------|
| `src/users/user.entity.ts` | criar | §3 |
| `src/users/user-status.enum.ts` | criar | §3 |
| `src/users/register-user.service.ts` | criar | §4 |
| `src/users/register-user.errors.ts` | criar | §2 (códigos de erro) |
| `src/users/user.repository.ts` | criar | §5 |
| `src/users/dtos/register-user.dto.ts` | criar | §2 |
| `src/users/users.controller.ts` | criar | §2 |
| `src/auth/verification-token.entity.ts` | criar | §3 |
| `src/auth/verify-email.service.ts` | criar | §4 |
| `src/auth/verification-token.repository.ts` | criar | §5 |
| `src/auth/dtos/verify-email.query.ts` | criar | §2 |
| `src/infrastructure/email/email-sender.ts` | criar | §7 |
| `src/infrastructure/email/templates/verification-email.html` | criar | §7 |
| `migrations/YYYYMMDD-create-users.sql` | criar | §5 |
| `migrations/YYYYMMDD-create-verification-tokens.sql` | criar | §5 |

## 4. Definition of Done

- [ ] Cenários 1–6 da spec funcional §5 têm teste verde
- [ ] Linter/formatter sem erros
- [ ] Swagger/OpenAPI mostra os dois endpoints com request/response corretos
- [ ] Rate limit em produção testado manualmente
- [ ] Email de verificação chega (testar em staging)
- [ ] Specs em `docs/specs/` refletem o que foi implementado
- [ ] PR com link para as 3 specs + revisão aprovada

## 5. Riscos / atenção

- Provedor de email pode estar em sandbox e recusar emails fora da allowlist → testar em staging com contas reais da equipe.
- Índice único em `users(email)` pode demorar em base grande se tabela já existir → criar em migração com `CONCURRENTLY` (Postgres) ou equivalente.
- Token em URL aparece em logs de proxy/CDN → documentar para ops e manter TTL curto (24h).

## 6. Rollback

- Feature é aditiva (novo endpoint). Revert do merge remove os endpoints.
- Migração: manter reversível (`DROP TABLE` nos dois schemas) — mas avaliar se há dados reais antes.
