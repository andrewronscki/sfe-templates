# Plano de Implementação – <Nome da Feature>

> **O que é?** Passo a passo executável da implementação, baseado nas duas specs.
> Aqui alguém (humano ou agente IA) sabe **em que ordem** tocar nos arquivos.
> Pré-requisito: [spec funcional](./_TEMPLATE-spec-funcional.md) e [spec técnica](./_TEMPLATE-spec-tecnica.md) aprovadas.

**Specs relacionadas**:
- Funcional: `./<feature>-funcional.md`
- Técnica: `./<feature>-tecnica.md`

---

## 1. Pré-condições

- [ ] Spec funcional revisada e aprovada
- [ ] Spec técnica revisada e aprovada
- [ ] Permissões/acessos definidos (se aplicável)
- [ ] Branch criada: `<tipo>/<dominio>-<feature>` (ex.: `feat/user-registration`)
- [ ] Ambiente de dev rodando

## 2. Ordem de implementação

> **Princípio**: comece pelo **núcleo** (modelo/regras) e vá para fora (persistência → interface).
> Adapte os passos ao padrão arquitetural do projeto — o esqueleto abaixo é um ponto de partida.

### Passo 1 – Modelo / Regras de negócio

- [ ] Criar/alterar entidade ou modelo em `<caminho>`
- [ ] Implementar invariantes / validações (RN-01..RN-XX)
- [ ] Criar enums, value objects ou tipos auxiliares

**Commit**: `feat(<area>): modelo e regras de <feature>`

### Passo 2 – Lógica de aplicação

- [ ] Criar service / use case / handler em `<caminho>`
- [ ] Injetar dependências (repositório, gateway, publisher)
- [ ] Implementar pseudocódigo da spec técnica §4

**Commit**: `feat(<area>): logica de aplicacao de <feature>`

### Passo 3 – Persistência

- [ ] Schema / migração em `<caminho>`
- [ ] Implementação de repositório/DAO em `<caminho>`
- [ ] Criar índices descritos na spec técnica §5

**Commit**: `feat(<area>): persistencia de <feature>`

### Passo 4 – Interface externa (HTTP, CLI, evento)

- [ ] DTO / schema de entrada em `<caminho>`
- [ ] Endpoint / handler / comando em `<caminho>`
- [ ] Wire-up (DI, registro de rota, binding de evento)
- [ ] Documentação da interface (OpenAPI, help de CLI, etc.)

**Commit**: `feat(<area>): expoe <interface> de <feature>`

### Passo 5 – Integrações externas (se aplicável)

- [ ] Cliente HTTP / SDK configurado
- [ ] Tratamento de erro, timeout, retry
- [ ] Mock para testes

**Commit**: `feat(<area>): integracao com <servico>`

### Passo 6 – Segurança, permissões e auditoria

- [ ] Autenticação/autorização aplicada ao endpoint
- [ ] Logs sem dados sensíveis
- [ ] Auditoria (se exigida pela spec técnica §9)

**Commit**: `feat(<area>): seguranca de <feature>`

### Passo 7 – Testes

- [ ] Testes de unidade – cada RN dos cenários
- [ ] Testes de integração – lógica + repositório
- [ ] Testes de contrato/E2E – interface externa

**Commit**: `test(<area>): cobertura de <feature>`

### Passo 8 – Documentação

- [ ] Swagger / OpenAPI / README atualizados
- [ ] Backlog ou quadro atualizado (item como concluído)
- [ ] Specs em `docs/specs/` refletem o que foi implementado (atualizar se algo mudou)

**Commit**: `docs(<area>): <feature>`

## 3. Mapa de arquivos (rastreabilidade)

| Arquivo | Ação | Referência na spec técnica |
|---------|------|----------------------------|
| `<caminho/arquivo>` | criar / alterar | §X |
| | | |

## 4. Definition of Done

- [ ] Todos os cenários da spec funcional §5 têm teste correspondente (verde)
- [ ] Linter / formatter sem erros
- [ ] Documentação da interface atualizada
- [ ] Specs condizem com o código final
- [ ] PR referencia as 3 specs
- [ ] Revisor aprovou

## 5. Riscos / pontos de atenção

- (ex.: alterar entidade X pode quebrar feature Y — rodar testes daquele módulo)
- (ex.: índice novo em tabela grande — aplicar em janela de baixo tráfego)

## 6. Rollback

> Como reverter se algo der errado em produção?

- (feature flag, revert do merge, migração inversa, etc.)

---

> **Uso com agente IA**:
> Peça ao agente "execute o Passo N do plano em `docs/specs/<feature>-plano.md`" — ele deve reler a seção correspondente da spec técnica antes.
