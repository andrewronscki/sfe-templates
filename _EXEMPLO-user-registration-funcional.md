# Spec Funcional – Cadastro de Usuário

> Exemplo **preenchido**, simples e agnóstico de padrão arquitetural.
> Usa como referência de preenchimento do `_TEMPLATE-spec-funcional.md`.

---

## 1. Contexto e objetivo

- **Área / módulo**: `autenticação / usuários`
- **Tipo**: nova feature
- **Problema a resolver**: O produto hoje não tem cadastro próprio — usuários acessam apenas via convite. Precisamos de uma porta de entrada pública para crescimento orgânico.
- **Objetivo de negócio**: Permitir que um visitante crie sua própria conta com email e senha, começando a usar o produto na sequência (verificação por email pode ser assíncrona).

## 2. Atores / Personas

| Ator | Descrição | O que faz |
|------|-----------|-----------|
| Visitante anônimo | Pessoa sem conta | Preenche formulário de cadastro |
| Serviço de email | Sistema externo | Envia email de verificação |
| Usuário recém-cadastrado | Já tem conta, email ainda não verificado | Confirma clicando no link recebido |

## 3. Histórias de usuário

- [x] Como visitante, quero criar uma conta com meu email e uma senha, para começar a usar o produto.
- [x] Como visitante, quero ser avisado se meu email já está em uso, para usar "esqueci minha senha" se for eu mesmo.
- [x] Como usuário recém-cadastrado, quero receber um email para verificar minha identidade, para ter minha conta totalmente ativa.

## 4. Regras de negócio

- **RN-01**: Email deve ter formato válido (RFC 5322 simplificada).
- **RN-02**: Email deve ser **único** no sistema (case-insensitive: `João@X.com` = `joao@x.com`).
- **RN-03**: Senha deve ter no mínimo 8 caracteres, pelo menos 1 letra e 1 número.
- **RN-04**: Nome é obrigatório, entre 2 e 80 caracteres.
- **RN-05**: Ao cadastrar, usuário é criado com status `PENDING_VERIFICATION`.
- **RN-06**: Um email de verificação é enviado com token válido por 24h.
- **RN-07**: Usuário não-verificado pode acessar funcionalidades básicas, mas não pode realizar ações sensíveis (a ser detalhado por feature).
- **RN-08**: Senha nunca é armazenada em texto claro.

## 5. Cenários (critérios de aceite)

### Cenário 1 – Cadastro válido

- **Dado que** não existe usuário com email `maria@exemplo.com`
- **Quando** o visitante envia `{ name: "Maria", email: "maria@exemplo.com", password: "senha123" }`
- **Então** o sistema cria o usuário com status `PENDING_VERIFICATION`
- **E** retorna `201` com o `id` do usuário
- **E** dispara email de verificação para `maria@exemplo.com`

### Cenário 2 – Email já cadastrado

- **Dado que** existe usuário com email `maria@exemplo.com`
- **Quando** um visitante tenta se cadastrar com esse mesmo email
- **Então** o sistema retorna `409` com código `EMAIL_ALREADY_EXISTS`
- **E** não envia novo email

### Cenário 3 – Senha fraca

- **Dado que** o visitante envia senha `"1234"`
- **Quando** submete o cadastro
- **Então** o sistema retorna `400` com código `WEAK_PASSWORD`
- **E** nenhum usuário é criado

### Cenário 4 – Email inválido

- **Dado que** o visitante envia email `"abc@"` (formato inválido)
- **Quando** submete o cadastro
- **Então** o sistema retorna `400` com código `INVALID_EMAIL`

### Cenário 5 – Verificação de email com sucesso

- **Dado que** existe usuário `PENDING_VERIFICATION` com token válido
- **Quando** acessa o link `GET /auth/verify?token=<t>`
- **Então** o status do usuário passa a `ACTIVE`
- **E** retorna página/resposta de sucesso

### Cenário 6 – Token expirado

- **Dado que** o token foi emitido há mais de 24h
- **Quando** o usuário clica no link
- **Então** o sistema retorna `400` com código `TOKEN_EXPIRED`
- **E** oferece reenvio (opcional — fora deste escopo)

## 6. Entradas e saídas

**Entrada (cadastro)**:
- `name`: nome de exibição da pessoa
- `email`: endereço para login e comunicação
- `password`: segredo de acesso

**Saída**:
- `id`: identificador único do usuário recém-criado
- `status`: situação atual (`PENDING_VERIFICATION`)

## 7. Erros e mensagens

| Código | Status HTTP | Quando | Mensagem |
|--------|-------------|--------|----------|
| `INVALID_EMAIL` | 400 | Formato inválido | "Email em formato inválido" |
| `WEAK_PASSWORD` | 400 | Não atende critérios | "Senha deve ter ao menos 8 caracteres, 1 letra e 1 número" |
| `INVALID_NAME` | 400 | Tamanho inválido | "Nome deve ter entre 2 e 80 caracteres" |
| `EMAIL_ALREADY_EXISTS` | 409 | Email já cadastrado | "Email já está em uso" |
| `TOKEN_EXPIRED` | 400 | Token expirou | "Link de verificação expirado" |
| `TOKEN_INVALID` | 400 | Token desconhecido | "Link de verificação inválido" |

## 8. Fora de escopo

- **NÃO** inclui login social (Google, GitHub, Apple).
- **NÃO** inclui "esqueci minha senha" (outra feature).
- **NÃO** inclui reenvio de email de verificação (próxima iteração).
- **NÃO** inclui 2FA.
- **NÃO** inclui CAPTCHA anti-bot (pode ser adicionado conforme volume).

## 9. Dependências e impactos

- **Dependências**:
  - Serviço/provedor de envio de email (SMTP, SendGrid, SES, etc.).
  - Biblioteca de hash de senha (bcrypt, argon2, etc.).
- **Impactos**:
  - Novo estado `PENDING_VERIFICATION` a ser respeitado em outras features (middleware/guard).
  - Fluxo de login precisa considerar o status.

## 10. Métricas de sucesso

- ≥ 90% dos cadastros concluídos com sucesso na 1ª tentativa.
- ≥ 60% dos usuários verificam o email em até 24h.
- Taxa de `EMAIL_ALREADY_EXISTS` monitorada (picos podem indicar bot).
