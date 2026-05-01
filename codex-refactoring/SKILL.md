---
name: codex-refactoring
description: "Templates para refatoração segura de código com Codex CLI"
version: 1.0.0
author: andrefixplm
license: MIT
metadata:
  hermes:
    tags: [Codex, Refactoring, Code Quality, Clean Code]
    related_skills: [codex-router, codex-test-generation]
---

# Codex Refactoring

Templates e estratégias para refatorar código de forma segura usando Codex CLI, garantindo que não haja regressões.

## Quando Usar

- Extrair componentes/funções duplicadas
- Renomear variáveis/funções para maior clareza
- Simplificar lógica complexa
- Migrar para novos padrões/bibliotecas
- Melhorar performance
- Aumentar cobertura de testes em código legado

## Princípio Fundamental

> **"Refatoração muda a estrutura, não o comportamento"**

## Checklist Pré-Refactoring

```
□ Código está versionado e commitado?
□ Existem testes para o código atual?
□ O comportamento esperado está documentado?
□ Identifiquei o escopo exato da mudança?
□ Tenho como reverter rapidamente?
□ Entendo o código suficientemente?
```

## Estratégias de Prompt

### 1. Refactoring Local (1 arquivo)

```bash
codex exec --full-auto "Refactor: [Nome do arquivo] - [objetivo específico].

Escopo:
- Arquivo: src/components/OldComponent.tsx
- Objetivo: Extrair função utilitária duplicada

Comportamento a Preservar:
- [lista de comportamentos atuais]
- [inputs/outputs esperados]
- [efeitos colaterais atuais]

Mudanças Permitidas:
- [estruturas que podem mudar]
- [nomes que podem renomear]

Mudanças PROIBIDAS:
- Não alterar lógica de negócio
- Não mudar assinaturas de funções exportadas
- Não alterar comportamento de UI

Passos:
1. Identificar código duplicado em [localização]
2. Extrair para função em src/utils/[nome].ts
3. Substituir usos no arquivo original
4. Garantir tipagem correta

Verificação:
- Todos os testes existentes devem passar
- Não alterar snapshots de UI (se aplicável)
- Manter performance igual ou melhor"
```

### 2. Renomear/Restruturar (múltiplos arquivos)

```bash
codex exec "Refactor: Renomear [elemento] de [old] para [new].

Escopo:
- Elemento: Componente / Função / Variável / Tipo
- Nome atual: OldName
- Novo nome: NewName
- Arquivos afetados: [lista ou padrão de glob]

Impacto:
- Imports em: [estimativa de arquivos]
- Referências em: [templates/configs/tests]
- Breaking change: [sim/não]

Estratégia:
- Se breaking: manter export alias com @deprecated
- Se interno: renomear completamente

Passos:
1. Renomear definição em [arquivo principal]
2. Atualizar todos imports e referências
3. Atualizar testes
4. Atualizar documentação/stories
5. Se breaking: adicionar alias de compatibilidade

Verificação:
- Build passa sem erros
- Todos testes passam
- Nenhuma referência ao nome antigo (exceto alias)"
```

### 3. Migração de Padrão/Biblioteca

```bash
codex exec "Refactor: Migrar de [padrão/biblioteca antiga] para [nova].

Contexto:
- Atual: [biblioteca/padrão atual]
- Nova: [biblioteca/padrão alvo]
- Arquivos: [lista ou padrão]

Mapping de Mudanças:
- [função/classe antiga] -> [equivalente novo]
- [padrão de uso antigo] -> [padrão novo]

Comportamento a Preservar:
- [lista de comportamentos críticos]

Breaking Changes da Nova Lib:
- [diferenças importantes]

Passos:
1. Migrar arquivo 1: [caminho]
2. Migrar arquivo 2: [caminho]
3. ...
4. Remover dependência antiga do package.json

Testes Específicos:
- [cenário crítico 1]
- [cenário crítico 2]

Rollback Plan:
- Commit intermediário após cada arquivo
- Tag antes de começar"
```

### 4. Otimização de Performance

```bash
codex exec --full-auto "Refactor: Otimizar [componente/função] para performance.

Contexto:
- Arquivo: [caminho]
- Problema: [descrição da lentidão]
- Métrica atual: [tempo/memória]
- Meta: [métrica desejada]

Áreas de Foco:
- [loop/array operation]
- [re-renderização desnecessária]
- [chamadas de API duplicadas]
- [memória/caching]

Técnicas Permitidas:
- Memoização (React.memo, useMemo, useCallback)
- Virtualização de listas
- Lazy loading
- Debounce/throttle
- Caching de resultados

Restrições:
- Não alterar comportamento visual
- Não adicionar novas dependências (exceto se aprovado)
- Manter acessibilidade

Métricas:
- Medir antes/depois com: [ferramenta]
- Componente deve renderizar em < [ms]ms
- Memória não deve aumentar mais que [x]%

Verificação:
- Lighthouse/Core Web Vitals mantidos/melhorados
- Testes de UI passam
- Não introduzir flickering"
```

## Técnicas de Verificação

### 1. Snapshot Testing
```bash
# Antes de refatorar
codex exec "Add snapshot tests for [componente] before refactoring"

# Depois da refatoração - verificar se snapshots não mudam
# ou mudam apenas na estrutura esperada
```

### 2. Testes de Contrato
```bash
codex exec "Create contract tests for [função/api]

Testar que:
- Mesmos inputs -> Mesmos outputs
- Mesmos erros são lançados nos mesmos casos
- Performance não regrediu"
```

### 3. Análise Estática
```bash
codex exec "Run linting and type checking after refactoring

Verificar:
- Nenhum erro de TypeScript
- Nenhum warning de ESLint
- Nenhuma dependência circular nova
- Cobertura de testes mantida"
```

## Anti-Padrões a Evitar

| ❌ Ruim | ✅ Bom |
|---------|--------|
| "Refatorar o código" (vago) | "Extrair função X de utils.ts" |
| Mudar comportamento + refatorar junto | Separar em PRs diferentes |
| Refatorar sem testes | Garantir cobertura antes |
| Grandes refatorações em um commit | Dividir em passos pequenos |
| Ignorar código legado não testado | Adicionar testes de caracterização primeiro |

## Exemplo Completo

```bash
codex exec --full-auto "Refactor: Extrair validação duplicada de formulários.

Contexto:
- Arquivos: src/pages/Login.tsx, src/pages/Register.tsx, src/pages/ForgotPassword.tsx
- Problema: Lógica de validação de email/password duplicada em 3 arquivos

Comportamento a Preservar:
- Email: regex /^[^\s@]+@[^\s@]+\.[^\s@]+$/, erro 'Email inválido'
- Password: mín 8 chars, 1 maiúscula, 1 número, erro 'Senha deve ter...'
- Confirmação: deve igualar password, erro 'Senhas não coincidem'

Mudanças Permitidas:
- Criar arquivo src/utils/validation.ts
- Extrair funções validateEmail, validatePassword, validatePasswordMatch
- Aceitar parâmetros de customização (mensagens de erro)

Mudanças PROIBIDAS:
- Não alterar regex de validação
- Não mudar mensagens padrão de erro
- Não alterar ordem das validações

Passos:
1. Criar src/utils/validation.ts com as 3 funções
2. Criar testes unitários para cada função
3. Substituir validações em Login.tsx
4. Substituir validações em Register.tsx
5. Substituir validações em ForgotPassword.tsx
6. Verificar que não há código duplicado restante

Verificação:
- Testes E2E de login/register passam
- Mensagens de erro aparecem corretamente
- Nenhum comportamento de UX alterado
- Code coverage não diminui

Seguir padrão do arquivo src/utils/formatDate.ts para estrutura"
```

## Fluxo Recomendado

```
1. [codex-router] Avaliar se deve refatorar agora
2. Adicionar testes de caracterização (se não existirem)
3. [codex-refactoring] Executar com escopo bem definido
4. Verificar: testes passam, build ok, lint ok
5. Commit com mensagem clara: "refactor: extrai validação de formulários"
6. Code review focado em: mudanças são puramente estruturais?
```
