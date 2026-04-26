# Guia de Specs (SDD) – Para alunos e colaboradores

Este diretório contém as **specs** que dirigem a implementação seguindo **Spec Driven Development (SDD)**.
Os templates aqui são **agnósticos de padrão arquitetural** — servem tanto para um projeto DDD/Clean Architecture quanto para MVC clássico, hexagonal, serverless, etc.

> Leia primeiro: [`../SPEC-DRIVEN-DEVELOPMENT.md`](../SPEC-DRIVEN-DEVELOPMENT.md) para o contexto geral.

---

## 1. Por que três artefatos (funcional + técnica + plano)?

Separar ajuda a não misturar preocupações e a ensinar/aprender o fluxo:

| Artefato | Pergunta que responde | Público |
|----------|-----------------------|---------|
| **Spec funcional** | *O que* o sistema faz? Quais regras de negócio? | PO, QA, dev, cliente |
| **Spec técnica** | *Como* implementar? Contrato, modelo, integrações, riscos? | Dev, arquiteto |
| **Plano** | *Em que ordem* mexer nos arquivos? | Dev (ou agente IA) que vai codar |

Se a regra muda, altera-se **a funcional primeiro**. Se só a implementação muda, altera-se **a técnica**.

---

## 2. Templates disponíveis

Copie o template, remova o prefixo `_TEMPLATE-` e renomeie para sua feature.

| Template | Copiar para |
|----------|-------------|
| [`TEMPLATE-spec-funcional.md`](./TEMPLATE-spec-funcional.md) | `<area>-<feature>-funcional.md` |
| [`TEMPLATE-spec-tecnica.md`](./TEMPLATE-spec-tecnica.md) | `<area>-<feature>-tecnica.md` |
| [`TEMPLATE-plano.md`](./TEMPLATE-plano.md) | `<area>-<feature>-plano.md` |

**Convenção de nome**: `<area>-<feature>-<tipo>.md` (ex.: `users-registration-funcional.md`, `billing-invoice-generation-tecnica.md`).

Também disponível um script utilitário:

```bash
./.claude/skills/sdd-workflow/scripts/new-spec.sh <area> <feature>
```

---

## 3. Exemplos preenchidos

### 3.1. Simples e agnóstico – **Cadastro de Usuário**

Recomendado para **primeira leitura** e material de aula. Usa uma feature universal (cadastro com email + senha + verificação) que qualquer arquitetura implementa.

- [`_EXEMPLO-user-registration-funcional.md`](./_EXEMPLO-user-registration-funcional.md)
- [`_EXEMPLO-user-registration-tecnica.md`](./_EXEMPLO-user-registration-tecnica.md)
- [`_EXEMPLO-user-registration-plano.md`](./_EXEMPLO-user-registration-plano.md)

### 3.2. Projeto-específico – **Transferência (wallet-api)**

Exemplo mais denso, aplicado ao **wallet-api** com DDD + Clean Architecture, EventEmitter, idempotência, auditoria. Bom como segundo material depois que o aluno entende o fluxo.

- [`_EXEMPLO-operation-transfer-funcional.md`](./_EXEMPLO-operation-transfer-funcional.md)
- [`_EXEMPLO-operation-transfer-tecnica.md`](./_EXEMPLO-operation-transfer-tecnica.md)
- [`_EXEMPLO-operation-transfer-plano.md`](./_EXEMPLO-operation-transfer-plano.md)

---

## 4. Fluxo passo a passo

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  1. Ideia /      │ ──▶ │  2. Spec         │ ──▶ │  3. Spec         │ ──▶ │  4. Plano        │
│     Problema     │     │     Funcional    │     │     Técnica      │     │                  │
└──────────────────┘     └──────────────────┘     └──────────────────┘     └──────────────────┘
                                                                                     │
                                                                                     ▼
                         ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
                         │  7. Revisão +    │ ◀── │  6. Testes +     │ ◀── │  5. Implementação│
                         │     Merge        │     │     Docs         │     │     (passo a passo)│
                         └──────────────────┘     └──────────────────┘     └──────────────────┘
```

### 4.1. Ideia / Problema

Um stakeholder ou dev identifica uma necessidade. Nada escrito ainda além de uma frase/ticket.

### 4.2. Spec Funcional

Preenche o template respondendo: **que problema resolve? quem usa? quais regras? quais cenários?**.
Sem código. Aprovar com PO/time.

### 4.3. Spec Técnica

A partir da funcional, desenhar: **interface (API/CLI/evento), modelo de dados, lógica de aplicação, persistência, integrações, riscos**.
Aqui discute-se trade-offs técnicos (ADR resumido na §12).

### 4.4. Plano

Traduzir a técnica em **checklist executável**, do núcleo para fora (modelo → lógica → persistência → interface → integrações → segurança → testes → docs).
Cada passo = um commit.

### 4.5. Implementação

Executar o plano. Se algo mudar no meio (regra nova descoberta), **atualize a spec antes** de mudar o código.

### 4.6. Testes + Docs

Cobrir **todos os cenários** da funcional. Atualizar docs da interface (Swagger/OpenAPI/README).

### 4.7. Revisão + Merge

PR deve linkar as 3 specs. Reviewer valida que código reflete spec.

---

## 5. Como os templates se adaptam ao padrão arquitetural

O template **não assume** um padrão. Você traduz as seções conforme seu projeto:

| Seção da spec técnica | MVC clássico | DDD / Clean | Hexagonal | Serverless |
|-----------------------|--------------|-------------|-----------|------------|
| §1 Arquitetura | Controller → Service → Model | Controller → Use Case → Entity → Repo | Handler → Use Case → Ports/Adapters | Function → Handler → DynamoDB |
| §3 Modelo de dados | Model (Active Record ou anêmico) | Entity + VO + Aggregate | Domain Model | Item (tabela NoSQL) |
| §4 Lógica | Service | Use Case | Command Handler | Lambda function |
| §5 Persistência | Model/ORM | Repository + Schema | Adapter de porta outbound | DynamoDB SDK / RDS Proxy |
| §6 Eventos | (opcional) | EventEmitter/Outbox | Event bus | SNS/SQS/EventBridge |

O **plano** também vira outro: em MVC os passos podem ser "Model → Service → Controller → Teste"; em DDD é "Entity → Use Case → Repository → Controller → Teste"; em serverless pode ser "Schema → Function → IAM → API Gateway → Teste".

---

## 6. Dicas para alunos

1. **Sempre comece pela funcional**. Se não consegue explicar o problema em 2 parágrafos, ainda não entendeu.
2. **Numere as regras** (RN-01, RN-02…). Cita-se depois no código e nos testes.
3. **Cenários em Given/When/Then**. Praticamente o esqueleto do teste.
4. **Na técnica, cite o caminho** (`src/users/...`). Remove ambiguidade.
5. **No plano, faça commits pequenos**. Um commit por "Passo X" funciona bem.
6. **Use o agente IA citando a spec**:
   > "Implemente o Passo 2 do plano em `docs/specs/users-registration-plano.md`, seguindo a spec técnica."

---

## 7. Usando com agentes IA

- **Cursor rule** em [`.cursor/rules/sdd-workflow.mdc`](../../.cursor/rules/sdd-workflow.mdc) — força o agente a consultar as specs antes de codar.
- **Cursor skill** em [`.cursor/skills/sdd-workflow/SKILL.md`](../../.cursor/skills/sdd-workflow/SKILL.md).
- **Claude skill** em [`.claude/skills/sdd-workflow/`](../../.claude/skills/sdd-workflow/) (formato Anthropic, com `reference.md`, `examples.md` e script).
- **Codex (prompt de sessão)**: use um prompt inicial para forçar workflow spec-first antes de qualquer implementação.

### 7.1 Prompt base para Codex

Copie e cole no início da sessão com o agente:

```text
Você deve seguir Spec Driven Development (SDD) neste repositório.

Regras obrigatórias:
1) Antes de implementar, localizar e ler:
   - spec funcional da feature
   - spec técnica da feature
   - plano da feature
2) Se alguma spec estiver ausente/incompleta, pare e peça para criar/completar.
3) Implementar estritamente conforme o plano, passo a passo.
4) Em caso de conflito entre código e spec, priorizar spec e reportar divergência.
5) Ao final, validar se os cenários da spec funcional foram cobertos por testes.
```

### 7.2 Frases prontas para Codex

Frases prontas para pedir ao agente:

- *"Crie a spec funcional de `<feature>` em `docs/specs/` usando o template."*
- *"Com base em `docs/specs/<feature>-funcional.md`, gere a spec técnica."*
- *"Com base nas specs funcional e técnica, gere o plano de implementação."*
- *"Execute o Passo 1 do plano."*
- *"Releia `docs/specs/<feature>-tecnica.md` e implemente apenas o Passo 2 do plano com testes."*
- *"Compare o código atual com `docs/specs/<feature>-funcional.md` e liste divergências antes de alterar arquivos."*

---

## 8. Checklist rápido antes de abrir PR

- [ ] Existe spec funcional aprovada
- [ ] Existe spec técnica aprovada
- [ ] Existe plano com todos os passos `[x]`
- [ ] Todos os cenários da funcional têm teste verde
- [ ] Documentação da interface atualizada (Swagger / OpenAPI / README)
- [ ] Specs condizem com o código final
- [ ] Backlog atualizado (se a feature estava lá)
