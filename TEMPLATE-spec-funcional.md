# Spec Funcional – <Nome da Feature>

> **O que é?** Descreve **o que** o sistema deve fazer sob a perspectiva do usuário/negócio.
> **Agnóstico de tecnologia**: nenhuma menção a framework, lib, banco ou padrão arquitetural.
> Se um stakeholder não técnico ler, deve entender.

---

## 1. Contexto e objetivo

- **Área / módulo**: (ex.: autenticação, cadastro, pagamentos)
- **Tipo**: (nova feature | evolução | correção | refactor)
- **Problema a resolver**: (1–2 parágrafos)
- **Objetivo de negócio**: (o que o usuário/empresa ganha com isso)

## 2. Atores / Personas

| Ator | Descrição | O que faz nesta feature |
|------|-----------|-------------------------|
| | | |

## 3. Histórias de usuário

Formato: **Como** `<ator>` **quero** `<ação>` **para** `<benefício>`.

- [ ]
- [ ]

## 4. Regras de negócio

> Numere para ser fácil referenciar depois (ex.: "viola RN-03").

- **RN-01**:
- **RN-02**:
- **RN-03**:

## 5. Cenários (critérios de aceite)

> Formato Given/When/Then. Um cenário por regra + caminho feliz + erros.

### Cenário 1 – Caminho feliz

- **Dado que** ...
- **Quando** ...
- **Então** ...
- **E** ...

### Cenário 2 – <descrição>

- **Dado que** ...
- **Quando** ...
- **Então** ...

### Cenário 3 – <descrição>

- ...

## 6. Entradas e saídas (alto nível)

> Apenas os campos relevantes para o negócio. **Sem JSON, sem tipos técnicos.**

**Entrada**:
- `campoA`: (o que significa para o negócio)
- `campoB`: ...

**Saída**:
- `campoX`: ...
- `campoY`: ...

## 7. Erros e mensagens

| Código | Quando acontece | Mensagem ao usuário |
|--------|-----------------|---------------------|
| | | |

## 8. Fora de escopo (non-goals)

> Liste explicitamente o que **NÃO** faz parte para evitar escopo crescente.

-
-

## 9. Dependências e impactos

- **Dependências**: (outras features, dados pré-existentes, integrações)
- **Impactos**: (o que pode quebrar, quais áreas afetadas, breaking changes?)

## 10. Métricas de sucesso

- (ex.: 95% dos cadastros concluídos sem erro em 1ª tentativa)
- (ex.: redução de X% em tickets de suporte sobre tema Y)

---

> **Próximo passo**: após aprovar a spec funcional, criar a [Spec Técnica](./_TEMPLATE-spec-tecnica.md).
