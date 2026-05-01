---
name: codex-router
description: "Avalia tarefas de programação e decide como usar o Codex de forma otimizada"
version: 1.0.0
author: andrefixplm
license: MIT
metadata:
  hermes:
    tags: [Codex, OpenAI, Decision, Router, GPT-5.5]
    related_skills: [codex-frontend-task, codex-backend-task, codex-refactoring, codex-test-generation]
---

# Codex Router

Skill para avaliar tarefas de programação e decidir a melhor forma de usar o Codex CLI, considerando o modelo GPT-5.5 e seus diferentes níveis de "reasoning effort".

## Quando Usar

Antes de qualquer tarefa com Codex, use esta skill para:
- Avaliar a complexidade da tarefa
- Escolher o modo correto (exec, review, etc.)
- Decidir flags apropriadas (--full-auto, --yolo)
- Determinar se precisa dividir em subtarefas

## Checklist Pré-Codex

Sempre responda estas perguntas antes de executar:

```
□ A tarefa está bem definida?
□ Tenho critérios de sucesso claros?
□ O código relacionado está versionado (git)?
□ Quantos arquivos serão afetados?
□ É refactoring ou nova feature?
□ É frontend, backend, testes ou infra?
□ Tem dependências externas complexas?
□ É seguro usar --full-auto ou preciso de revisão manual?
□ Devo dividir em subtarefas menores?
□ Preciso de contexto adicional (docs, exemplos)?
```

## Decision Tree

### Passo 1: Classificar a Tarefa

| Característica | Classificação |
|----------------|---------------|
| **Tipo** | Bug fix / Feature / Refactoring / Test / Review |
| **Escopo** | 1 arquivo / Poucos arquivos / Múltiplos módulos |
| **Domínio** | Frontend / Backend / Database / Infra / Test |
| **Complexidade** | Simples / Moderada / Complexa / Muito Complexa |
| **Risco** | Baixo / Médio / Alto |

### Passo 2: Escolher o Modo

#### Bug Fix Simples (1 arquivo, baixo risco)
```bash
codex exec "Fix: [descrição do bug]. Critérios: [critérios claros]"
```
**Flags**: Nenhuma (modo padrão com confirmações)

#### Refactoring Moderado (poucos arquivos)
```bash
codex exec --full-auto "Refactor: [descrição]. Manter: [comportamentos]. Testar: [cenários]"
```
**Flags**: `--full-auto` para aprovação automática no workspace

#### Nova Feature Complexa
```bash
codex exec "Implement: [feature]. Contexto: [contexto]. Requisitos: [lista]. Não alterar: [restrições]"
```
**Flags**: Sem auto-aprovação (revisão manual recomendada)

#### Code Review
```bash
codex review --base origin/main
# ou
codex exec "Review PR #[número]. Foco em: [aspectos específicos]"
```

#### Tarefa Exploratória/Iterativa
```bash
codex  # Modo interativo sem 'exec'
```

### Passo 3: Escolher o "Reasoning Effort"

O GPT-5.5 (modelo do Codex) tem diferentes níveis de raciocínio. Embora o Codex CLI não exponha diretamente esses níveis, você pode influenciar via prompt:

| Complexidade | Estratégia no Prompt |
|--------------|---------------------|
| **Low** | "Implemente de forma direta..." / "Código simples que..." |
| **Medium** | "Considere edge cases..." / "Siga as melhores práticas..." |
| **High** | "Analise cuidadosamente..." / "Projete uma solução robusta..." |
| **xHigh** | Dividir em subtarefas + prompts detalhados por etapa |

## Regras de Ouro

1. **Git é obrigatório** - Codex só roda em repositórios git
2. **Defina critérios de sucesso** - Sempre inclua no prompt
3. **Estabeleça restrições** - "Não altere X", "Mantenha compatibilidade com Y"
4. **Divida tarefas complexas** - Melhor 3 execuções focadas do que 1 confusa
5. **Use contexto relevante** - Mencione padrões do projeto, exemplos de código
6. **Prefira --full-auto para tarefas seguras** - Mais rápido, mas só quando o escopo é claro
7. **Evite --yolo a menos que seja necessário** - Sem sandbox, use com cautela

## Exemplos de Prompts Otimizados

### ❌ Prompt Ruim
```
"Arruma o código de login"
```

### ✅ Prompt Bom
```
"Fix: O login com OAuth Google falha quando o usuário tem 2FA ativado. 
Critérios: 
- Manter compatibilidade com login normal
- Tratar erro específico de 2FA
- Adicionar teste unitário para este caso
Não alterar: Fluxo de login por email/senha"
```

### ❌ Prompt Ruim
```
"Cria uma API"
```

### ✅ Prompt Bom
```
"Implement: Endpoint REST POST /api/v1/users com validação de email único.
Contexto: FastAPI project com SQLAlchemy.
Requisitos:
- Validar formato de email
- Verificar duplicidade no banco
- Retornar 201 com user criado ou 409 se duplicado
- Incluir testes de integração
Seguir padrão do arquivo src/routes/auth.py"
```

## Comandos Úteis

### Verificar status de tarefas em background
```bash
# Listar sessões
process(action="list")

# Ver progresso
process(action="poll", session_id="<id>")

# Ver logs completos
process(action="log", session_id="<id>")
```

### Trabalho Paralelo com Worktrees
```bash
# Criar worktrees para múltiplas tarefas
git worktree add -b fix/issue-78 /tmp/issue-78 main
git worktree add -b fix/issue-99 /tmp/issue-99 main

# Executar Codex em paralelo
codex --yolo exec "Fix issue #78..."  # em /tmp/issue-78
codex --yolo exec "Fix issue #99..."  # em /tmp/issue-99
```

## Relacionado

- [codex-frontend-task](../codex-frontend-task/) - Tarefas de UI/Frontend
- [codex-backend-task](../codex-backend-task/) - APIs e lógica de negócio
- [codex-refactoring](../codex-refactoring/) - Refatoração de código
- [codex-test-generation](../codex-test-generation/) - Geração de testes
