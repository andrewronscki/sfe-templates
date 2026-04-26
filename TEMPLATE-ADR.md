# ADR-<NNN> – <Título Curto da Decisão>

> **O que é?** Registro de uma **decisão arquitetural** significativa, com contexto, alternativas avaliadas e consequências aceitas.
> Um ADR é **imutável**: quando uma decisão muda, crie um novo ADR que substitui o anterior (marque o antigo como 🔁 Substituído).
> Use em conjunto com a [RFC](./TEMPLATE-RFC.md), a [spec técnica](./specs/_TEMPLATE-spec-tecnica.md) e o [plano de implementação](./specs/_TEMPLATE-plano.md).

**Data:** <DD/MM/AAAA>
**Status:** <🔄 Proposto | 👀 Em Revisão | ✅ Aceito | ⚠️ Depreciado | ❌ Rejeitado | 🔁 Substituído pelo ADR-XXX>
**Autores:** <Nome(s) completo(s)>
**Time:** <Nome do Time>
**Última atualização:** <AAAA-MM-DD>

**Documentos relacionados**:
- RFC: `./<feature>-rfc.md` ou `./TEMPLATE-RFC.md`
- Spec funcional: `./specs/<feature>-funcional.md`
- Spec técnica: `./specs/<feature>-tecnica.md`
- ADRs relacionados: `./adrs/ADR-XXX-<topico>.md`

---

## Índice

1. [Contexto](#1-contexto)
2. [Requisitos](#2-requisitos)
3. [Alternativas Avaliadas](#3-alternativas-avaliadas)
4. [Decisão](#4-decisão)
5. [Justificativa](#5-justificativa)
6. [Consequências](#6-consequências)
7. [Estrutura Técnica](#7-estrutura-técnica)
8. [Métricas de Sucesso](#8-métricas-de-sucesso)
9. [Referências](#9-referências)

---

## 1. Contexto

O **<Serviço/Componente>** requer <breve descrição da necessidade técnica ou desafio, em 1–3 parágrafos>.

Os principais pontos de pressão são:

- <Requisito/força 1>
- <Requisito/força 2>
- <Requisito/força 3>

> Descreva o **estado do mundo** no momento da decisão: restrições de negócio, limites técnicos, prazos, stack atual, expertise do time.
> Um leitor futuro precisa entender **por que** esta decisão foi considerada, não apenas qual foi tomada.

---

## 2. Requisitos

- ✅ <Requisito obrigatório 1>
- ✅ <Requisito obrigatório 2>
- ✅ <Requisito obrigatório 3>
- ⭐ <Requisito desejável (nice-to-have)>
- ⭐ <Requisito desejável>

---

## 3. Alternativas Avaliadas

> Liste pelo menos **3 alternativas** (incluindo a escolhida e a opção “não fazer nada”, quando couber).
> Seja honesto sobre vantagens e desvantagens — um ADR com só uma opção “obviamente melhor” é um alerta.

### 3.1 <Nome da Alternativa>

**Tipo/Resumo:** <uma frase descrevendo esta opção>.

**Vantagens:**
- ✅ <força real e concreta>
- ✅ <força real e concreta>

**Desvantagens:**
- ❌ <limitação real>
- ⚠️ <trade-off ou risco>

**Cenários recomendados:**
- <quando esta seria a escolha certa?>

---

### 3.2 <Nome da Alternativa>

**Tipo/Resumo:** <uma frase descrevendo esta opção>.

**Vantagens:**
- ✅ <força real>

**Desvantagens:**
- ❌ <limitação real>
- ⚠️ <trade-off ou risco>

**Cenários recomendados:**
- <quando esta seria a escolha certa?>

---

### 3.3 <Nome da Alternativa> ✅ *(Selecionada)*

**Tipo/Resumo:** <uma frase descrevendo esta opção>.

**Vantagens:**
- ✅ <força real>
- ✅ <força real — destaque o que a diferencia>

**Desvantagens:**
- ⚠️ <trade-off honesto aceito com esta escolha>

**Cenários recomendados:**
- <quando esta seria a escolha certa?>

---

## 4. Decisão

**Utilizaremos `<opção escolhida>` para `<componente/propósito>`.**

<1–2 frases reforçando o escopo da decisão e o que ela NÃO decide (para evitar interpretação ampla demais no futuro).>

---

## 5. Justificativa

A adoção de **<opção escolhida>** foi concebida para satisfazer eficientemente os requisitos do projeto, garantindo:

- ✅ <resultado principal 1>
- ✅ <resultado principal 2>

### 5.1 Principais Razões

#### 5.1.1 <Título da Razão>

<Explicação de por que este aspecto da opção escolhida satisfaz um requisito específico. Cite o requisito (ex.: “atende §2, item obrigatório 1”).>

#### 5.1.2 <Título da Razão>

<Explicação.>

#### 5.1.3 <Título da Razão>

<Explicação.>

### 5.2 Principais Benefícios

- ✅ **<Benefício>**: <breve elaboração>
- ✅ **<Benefício>**: <breve elaboração>
- ✅ **<Benefício>**: <breve elaboração>

---

## 6. Consequências

> Toda decisão gera consequências. Seja explícito sobre o **custo** que está aceitando.

### 6.1 Positivas ✅

- <benefício concreto desta decisão>
- <benefício concreto desta decisão>
- <benefício concreto desta decisão>

### 6.2 Negativas ⚠️

- <trade-off aceito ou novo risco introduzido>
- <trade-off aceito ou novo risco introduzido>

### 6.3 Itens de acompanhamento

- [ ] <ação necessária para mitigar uma consequência negativa>
- [ ] <documentação a ser criada/atualizada>
- [ ] <treinamento/onboarding exigido pela decisão>

---

## 7. Estrutura Técnica

> Concretize a decisão em artefatos: schema, organização de diretórios, interface, convenção de nomes etc.
> Se o artefato for muito extenso, deixe um resumo aqui e linke para a spec técnica ou para o código.

### 7.1 <Nome do Artefato — ex.: “Coleção”, “Organização de Diretórios”, “Schema”>

<Conteúdo do artefato técnico. Pode ser bloco de código, tabela, diagrama Mermaid ou lista.>

```text
<exemplo concreto do artefato>
```

### 7.2 <Subseção — ex.: “Índices Secundários”, “Descrição das Camadas”, “Regras de Importação”>

<Conteúdo.>

---

## 8. Métricas de Sucesso

> Como saberemos, daqui a 3/6/12 meses, que esta decisão foi acertada?
> Métricas sem valor-alvo viram opinião. Inclua **número** e **método de medição**.

1. **<Nome da métrica>**: <valor-alvo> — medido via <ferramenta/método>.
2. **<Nome da métrica>**: <valor-alvo> — medido via <ferramenta/método>.
3. **<Nome da métrica>**: <valor-alvo> — medido via <ferramenta/método>.

### 8.1 Gatilhos de revisão

Este ADR deve ser **revisitado** se:

- <condição 1 — ex.: a métrica X ficar abaixo de Y por 2 sprints>
- <condição 2 — ex.: surgir uma alternativa nativa na stack atual>
- <condição 3 — ex.: o volume de dados ultrapassar N>

---

## 9. Referências

- [RFC – <Nome da Iniciativa>](./TEMPLATE-RFC.md)
- [Spec técnica – <Feature>](./specs/_TEMPLATE-spec-tecnica.md)
- [ADR-XXX – <Decisão relacionada>](./adrs/ADR-XXX-<topico>.md)
- [Documentação oficial de <tecnologia escolhida>](https://<url>)
- [Artigo / benchmark / post de referência](https://<url>)

---

> **Como evoluir este ADR**:
> - **Não edite** decisões passadas — crie um novo ADR com `Status: ✅ Aceito` e marque este como `🔁 Substituído pelo ADR-XXX`.
> - Pequenas correções (tipografia, links quebrados) podem ser feitas in-place; registre em **Última atualização**.
