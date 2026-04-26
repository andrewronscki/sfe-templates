# Prompt mestre — Criar workflow SDD (skill/rule)

Este arquivo foi feito para você **copiar e colar no agente** (Cursor, Claude Code ou Codex) e pedir a criação de um workflow completo de Spec Driven Development com base nos templates desta pasta.

---

## Como usar

1. Abra uma sessão com seu agente.
2. Copie o prompt da seção **Prompt (copy/paste)**.
3. Cole e execute.
4. Revise os arquivos gerados e ajuste nomes/caminhos se necessário.

---

## Prompt (copy/paste)

```text
Você é um agente de engenharia responsável por criar um workflow de Spec Driven Development (SDD) neste repositório.

Contexto:
- Existe uma pasta `specs/` com templates oficiais:
  - `specs/TEMPLATE-spec-funcional.md`
  - `specs/TEMPLATE-spec-tecnica.md`
  - `specs/TEMPLATE-plano.md`
- O fluxo obrigatório é:
  1) Spec funcional
  2) Spec técnica
  3) Plano de implementação
  4) Implementação guiada pelo plano

Objetivo:
Criar os artefatos de governança para que agentes IA sigam esse fluxo automaticamente.

Tarefas obrigatórias:
1) Ler os templates em `specs/` e extrair a estrutura/seções.
2) Criar uma regra global de agente (AGENTS.md) na raiz do projeto, com:
   - obrigatoriedade de consultar as 3 specs antes de codar
   - bloqueio de implementação quando faltar spec
   - execução por passos do plano
   - atualização de specs quando requisito mudar
   - validação final de aderência (funcional, técnica, plano, testes)
3) Criar uma rule para Cursor em `.cursor/rules/sdd-workflow.mdc` com instruções objetivas e curtas.
4) Criar uma skill de SDD para Cursor em `.cursor/skills/sdd-workflow/SKILL.md` contendo:
   - quando usar
   - entradas esperadas
   - procedimento passo a passo
   - formato de saída
   - exemplos de prompts
5) Criar um guia para Codex em `specs/CODEX-PROMPTS.md` contendo:
   - prompt de sessão (spec-first)
   - prompts para gerar funcional, técnica, plano
   - prompt para executar “Passo N”
   - prompt para auditoria de aderência do código às specs
6) Atualizar `specs/README.md` com uma seção “Usando com agentes IA” apontando para os novos arquivos.
7) Garantir que todos os caminhos/nomes gerados estejam consistentes com este repositório.

Regras de qualidade:
- Não inventar caminhos que não existem sem criar os arquivos correspondentes.
- Escrever instruções acionáveis (imperativas), sem ambiguidade.
- Preservar compatibilidade com diferentes arquiteturas (MVC, DDD, hexagonal, serverless).
- Não sobrescrever conteúdo existente sem preservar contexto útil.

Critérios de pronto:
- Arquivos criados/atualizados:
  - `AGENTS.md`
  - `.cursor/rules/sdd-workflow.mdc`
  - `.cursor/skills/sdd-workflow/SKILL.md`
  - `specs/CODEX-PROMPTS.md`
  - `specs/README.md` (seção de referência)
- Cada arquivo com conteúdo completo e utilizável.
- Resumo final com:
  - o que foi criado
  - como ativar/usar no dia a dia
  - exemplo de comando para “iniciar uma nova feature com SDD”.

Agora execute as tarefas acima diretamente no código.
```

---

## Dica prática

Se quiser restringir para um único agente:

- **Só Cursor**: peça para executar apenas os itens 2, 3, 4 e 6.
- **Só Codex**: peça para executar apenas os itens 2, 5 e 6.
- **Só Claude**: use `AGENTS.md` + seção no `specs/README.md` com prompts operacionais.

---

## Prompt curto (versão rápida)

```text
Crie um workflow SDD neste repositório usando os templates de `specs/` (funcional, técnica, plano). Gere `AGENTS.md`, `.cursor/rules/sdd-workflow.mdc`, `.cursor/skills/sdd-workflow/SKILL.md`, `specs/CODEX-PROMPTS.md` e atualize `specs/README.md` com links e instruções de uso. A implementação deve obrigar spec-first, execução por passos do plano e validação final de aderência.
```
