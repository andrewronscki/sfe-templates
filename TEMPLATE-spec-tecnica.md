# Spec Técnica – <Nome da Feature>

> **O que é?** Traduz a spec funcional em **como** implementar: contrato, modelo de dados, componentes, integrações.
> **Adapte as seções** ao padrão arquitetural do seu projeto (MVC, DDD, hexagonal, layered, serverless, etc.).
> Pré-requisito: [spec funcional](./_TEMPLATE-spec-funcional.md) aprovada.

**Spec funcional relacionada**: `./<feature>-funcional.md`

---

## 1. Visão arquitetural

> Desenhe (ASCII, mermaid, ou link para figma) o fluxo da requisição até o efeito final.
> Indique as **camadas/componentes** envolvidos segundo o padrão do seu projeto.

```
<ator>
  └─▶ <ponto de entrada, ex.: controller / handler / endpoint>
        └─▶ <lógica de aplicação, ex.: service / use case / command>
             ├─▶ <regras de negócio, ex.: entity / domain model>
             └─▶ <persistência, ex.: repository / ORM / DAO>
```

## 2. Contrato (API, CLI, evento, etc.)

> Se a feature expõe interface externa (HTTP, gRPC, fila, CLI), documente aqui.

### Interface

- **Tipo**: (REST / GraphQL / gRPC / evento / comando CLI)
- **Endereço**: `<método> <caminho>` ou `<nome-do-tópico>` ou `<comando>`

### Entrada (request / payload / args)

```json
{
  "campoA": "string",
  "campoB": 0
}
```

| Campo | Tipo | Obrigatório | Validação | RN relacionada |
|-------|------|-------------|-----------|----------------|
| | | | | |

### Saída (response / ack)

```json
{
  "id": "...",
  "status": "..."
}
```

### Códigos / status de erro

| Código / Status | Quando ocorre |
|-----------------|---------------|
| | |

## 3. Modelo de dados

> Entidades, objetos de valor, agregados, ou o que fizer sentido no seu padrão.

### <Entidade 1>

| Campo | Tipo | Restrições | Observação |
|-------|------|------------|------------|
| `id` | | | |
| `...` | | | |

### Invariantes / regras no modelo

> Regras que devem valer **sempre**, independente de quem cria a entidade.
> Liste as RNs que serão garantidas aqui.

- (ex.: RN-01 – email sempre em lowercase)

## 4. Lógica de aplicação

> Como a entrada vira ação. Pseudocódigo do fluxo principal.

**Componente responsável**: `<service / use case / handler / ...>`

**Dependências**: (repositório, gateway externo, publisher de eventos, etc.)

### Pseudocódigo

```
entrada: <dto>, <contexto>
saída:   <resultado>

1. validar entrada (tipo, formato)
2. buscar estado atual (se necessário)
3. aplicar regras da RN-01..RN-XX
4. persistir mudança
5. publicar evento / notificar (se aplicável)
6. retornar resultado
```

## 5. Persistência

> Banco, estrutura de armazenamento, índices, migrações.

- **Tecnologia**: (SQL, NoSQL, cache, filesystem, etc.)
- **Tabela / coleção / estrutura**: `<nome>`

| Campo | Tipo | Index | Observação |
|-------|------|-------|------------|
| | | | |

### Migração / backfill

- (script de schema, dados iniciais, ou "não aplicável")

## 6. Eventos / Mensageria (se aplicável)

| Evento emitido | Payload | Consumidor | Efeito |
|----------------|---------|------------|--------|
| | | | |

## 7. Integrações externas (se aplicável)

- **Serviço**: (nome)
- **Endpoint / contrato**: (referência)
- **Auth**: (OAuth, API key, mTLS, ...)
- **Timeout / retry / fallback**: (política)
- **Riscos**: (SLA, rate limit, custo)

## 8. Segurança e autorização

- **Autenticação**: (JWT, sessão, API key, pública)
- **Autorização**: (role, permissão, escopo)
- **Dados sensíveis**: (quais são, como protegidos — hash, encrypt, mascarar em log)
- **Rate limit / abuse**: (se relevante)

## 9. Observabilidade

- **Logs**: (o que logar em info/warn/error; sem dados sensíveis)
- **Métricas**: (contadores, latência, taxa de erro)
- **Tracing**: (spans relevantes, atributos)
- **Auditoria**: (ações que precisam registro imutável)

## 10. Testes

| Tipo | Cobertura esperada |
|------|--------------------|
| Unit | Regras do modelo (um teste por RN dos cenários) |
| Integração | Lógica de aplicação + repositório / gateway |
| Contrato / E2E | Interface externa (request/response, status, permissão) |

## 11. Riscos técnicos

> O que pode dar errado e como mitigar.

- **Risco 1**: ... → Mitigação: ...
- **Risco 2**: ... → Mitigação: ...

## 12. Decisões de design (ADR resumido)

| Decisão | Alternativa(s) considerada(s) | Motivo da escolha |
|---------|-------------------------------|-------------------|
| | | |

---

> **Próximo passo**: com as duas specs prontas, gerar o [Plano de implementação](./_TEMPLATE-plano.md).
