# RFC – <Nome do Produto/Iniciativa> – <Nome do Serviço/Componente>

> **O que é?** Proposta arquitetural e de design **antes** da implementação.
> Serve para alinhar integrações, contratos, dados e observabilidade com o time e stakeholders.
> Complementa (não substitui) a [spec funcional](./specs/_TEMPLATE-spec-funcional.md) e a [spec técnica](./specs/_TEMPLATE-spec-tecnica.md).

**Status:** <Rascunho | Em Revisão | Aprovado | Em Progresso | Concluído | Rejeitado>
**Contribuidores:** <Nome(s) completo(s)>
**Time:** <Nome do Time>
**Última atualização:** <AAAA-MM-DD>

**Documentos relacionados**:
- Spec funcional: `./specs/<feature>-funcional.md`
- Spec técnica: `./specs/<feature>-tecnica.md`
- Plano de implementação: `./specs/<feature>-plano.md`
- ADRs: `./adrs/ADR-XXX-<topico>.md`

---

## Índice

1. [Introdução](#1-introdução)
2. [Arquitetura Proposta](#2-arquitetura-proposta)
3. [Definições](#3-definições)
4. [Backlog](#4-backlog)
5. [Plano de Testes](#5-plano-de-testes)
6. [Plano de Rollout](#6-plano-de-rollout)
7. [Pendências](#7-pendências)
8. [Perguntas e Respostas](#8-perguntas-e-respostas)
9. [Referências](#9-referências)

---

## 1. Introdução

### 1.1 Objetivo

**<Nome do Serviço>** <descrição do propósito e justificativa de negócio em 1–3 frases>.

### 1.2 Escopo

- **Dentro do escopo**: <quem/o que é afetado, que capacidades serão entregues>.
- **Fora do escopo (non-goals)**: <o que explicitamente NÃO faz parte desta RFC>.

---

## 2. Arquitetura Proposta

### 2.1 Diagrama de Integração – Modelo C2

> Relação entre contêineres/serviços. Notação: `|"Ação ou dado transferido"| ProximoNo`.

```mermaid
graph LR
    subgraph "Sua Plataforma"
        SVC[<Nome do Serviço><br/>Contêiner: <Linguagem>, <Banco de Dados><br/><descrição curta>]
    end

    subgraph "<Domínio Externo A>"
        EXT_A[<Serviço A><br/>Contêiner: <tipo><br/><responsabilidade>]
    end

    subgraph "<Domínio Externo B>"
        EXT_B[<Serviço B><br/>Contêiner: <tipo><br/><responsabilidade>]
    end

    SVC -->|"<ação/dado>"| EXT_A
    SVC -->|"<ação/dado>"| EXT_B
```

### 2.2 Diagrama de Componentes – Modelo C3

> Componentes internos do serviço e seus adaptadores.

```mermaid
graph TB
    subgraph "<Nome do Serviço>"
        API[API <tipo><br/><rotas principais>]

        subgraph "Componentes Internos"
            UC1[<UseCase 1><br/><responsabilidade>]
            UC2[<UseCase 2><br/><responsabilidade>]
        end

        subgraph "Adaptadores Externos"
            REPO_A[<ClienteA><br/><responsabilidade>]
            REPO_B[<ClienteB><br/><responsabilidade>]
            REPO_C[<Repositório><br/><responsabilidade>]
        end
    end

    subgraph "<Serviço Externo A>"
        EXT_A[<Serviço A>]
    end

    subgraph "<Serviço Externo B>"
        EXT_B[<Serviço B>]
    end

    API --> UC1
    UC1 --> UC2
    UC2 -->|"1. <passo>"| REPO_A
    UC1 -->|"2. <passo>"| REPO_C
    UC1 -->|"3. <passo>"| REPO_B
    REPO_A --> EXT_A
    REPO_B --> EXT_B
```

### 2.3 Fluxo Principal

```mermaid
sequenceDiagram
    participant CLI as Cliente
    participant SVC as <Nome do Serviço>
    participant EXT as <Serviço Externo>
    participant DB as Banco de Dados
    participant NOTIF as <Notificação/Evento>

    CLI->>SVC: <Requisição>
    SVC->>SVC: 1. Validar entrada
    SVC->>EXT: 2. <Consulta/validação>
    EXT-->>SVC: <Resposta>
    SVC->>DB: 3. Persistir
    DB-->>SVC: <Resultado>
    SVC->>NOTIF: 4. <Evento assíncrono>
    SVC-->>CLI: <Resposta final>
```

**Etapas do fluxo:**

1. <descrição da etapa 1>
2. <descrição da etapa 2>
3. <descrição da etapa 3>
4. <descrição da etapa 4>

> <Ressalvas importantes, ex.: etapas assíncronas que não devem bloquear a resposta.>

---

## 3. Definições

### 3.1 Integrações

#### <Nome do Sistema Externo A>

##### <Nome do Recurso / Endpoint>

<1–2 frases descrevendo o que o endpoint retorna e como seu serviço o utiliza.>

- **Documentação:** <link para Confluence, issue, spec interna>
- **Staging:** `MÉTODO https://<url-staging>/path/{param}`
- **Produção:** `MÉTODO https://<url-producao>/path/{param}`

**Parâmetros de path:**
- `nome_param` (obrigatório/opcional): <descrição>

**Parâmetros de query:**
- `query_param`: <descrição>

**Headers:**
- `Nome-Header` (obrigatório/opcional): <valor esperado ou descrição>

**Permissões de acesso:**
- **Staging:** `<nome-da-permissao-staging>`
- **Produção:** `<nome-da-permissao-producao>`

**Exemplo de resposta:**

```json
{
  "campo": "valor_exemplo"
}
```

> <Ressalvas, limitações conhecidas, notas importantes sobre o comportamento.>

---

#### <Nome do Sistema Externo B>

##### <Nome do Recurso / Endpoint>

<Descrição.>

---

### 3.2 Contratos

<Descreva o contrato que seu serviço expõe, ou linke para a spec OpenAPI/Swagger.>

- **OpenAPI:** `<caminho ou link>`
- **Versionamento:** `<estratégia, ex.: /v1, semver>`

### 3.3 Modelagem de Dados

```go
// <Entidade auxiliar>
type Address struct {
    Street  string `json:"street"`
    City    string `json:"city"`
    Country string `json:"country"`
}

// <Agregado principal>
type User struct {
    ID        string    `json:"id"`         // UUID gerado na persistência
    Name      string    `json:"name"`
    Email     string    `json:"email"`
    Document  string    `json:"document"`
    Address   Address   `json:"address"`
    CreatedAt time.Time `json:"created_at"`
}
```

**Exemplo de resposta – `POST /v1/<recurso>`**

```
POST https://<app>-<env>.<dominio>.com/v1/<recurso>
```

```json
{
  "id": "<uuid>",
  "name": "<nome>",
  "email": "<email>",
  "created_at": "<ISO-8601-UTC>"
}
```

### 3.4 Dicionário de Campos

| Atributo | Origem | Descrição |
|----------|--------|-----------|
| id | <Entidade> | <descrição> |
| name | <Entidade> | <descrição> |
| email | <Entidade> | <descrição> |
| created_at | <Entidade> | Data e hora de criação (UTC) |

### 3.5 Banco de Dados

Conforme detalhado em [ADR-XXX – Decisão de Banco de Dados](./adrs/ADR-XXX-<topico>.md), **<Tecnologia>** foi escolhida pelos seguintes requisitos:

- <Requisito 1>
- <Requisito 2>
- <Requisito 3>

Para justificativa completa e alternativas consideradas, consulte o ADR vinculado.

### 3.6 Observabilidade

As métricas de **<Nome do Serviço>** são coletadas via **<biblioteca/ferramenta>**.

- **Referência da lib:** <link>
- **Dashboard:** <link para Datadog/Grafana/etc.>

Principais métricas coletadas:
- <Métrica 1: descrição>
- <Métrica 2: descrição>
- <Métrica 3: descrição>

---

## 4. Backlog

- [ ] [<TICKET-KEY>](https://<issue-tracker>/<TICKET-KEY>) – <breve descrição>
- [ ] [<TICKET-KEY>](https://<issue-tracker>/<TICKET-KEY>) – <breve descrição>

---

## 5. Plano de Testes

> Preencher após aprovação da arquitetura. Referenciar cenários da spec funcional §5.

- [ ] Testes de unidade: <escopo>
- [ ] Testes de integração: <escopo>
- [ ] Testes de contrato/E2E: <escopo>
- [ ] Testes de carga / resiliência (se aplicável): <escopo>

---

## 6. Plano de Rollout

> Como essa mudança chega em produção com segurança?

- **Estratégia:** <feature flag | canary | dark launch | big bang>
- **Ambientes:** dev → staging → produção
- **Critérios de promoção:** <métricas/observações que liberam o próximo estágio>
- **Rollback:** <como reverter se algo der errado>

---

## 7. Pendências

1. **<Título da pendência>**
   - <Contexto ou raciocínio atual>
2. **<Título da pendência>**
   - <Contexto ou raciocínio atual>

---

## 8. Perguntas e Respostas

### 1. <Texto da pergunta?>

**Resposta:**
- <Detalhe da resposta>
- <Detalhe da resposta>

### 2. <Texto da pergunta?>

**Resposta:**
- <Detalhe da resposta>

---

## 9. Referências

- [Repositório](https://<git-host>/<org>/<nome-do-repo>)
- [Documentação Interna](https://<wiki-ou-portal>/<nome-do-projeto>)
- [Dashboard de Monitoramento](https://<ferramenta-observabilidade>/dashboard/<id>)
- [ADR-XXX – <Nome da Decisão>](./adrs/ADR-XXX-<topico>.md)

---

> **Próximos passos após aprovar esta RFC**:
> 1. Atualizar/validar a [spec técnica](./specs/_TEMPLATE-spec-tecnica.md) com as decisões aqui firmadas.
> 2. Gerar/atualizar o [plano de implementação](./specs/_TEMPLATE-plano.md).
> 3. Registrar ADRs para decisões irreversíveis mencionadas aqui (§3.5, §3.2 etc.).
