---
name: codex-frontend-task
description: "Templates otimizados para tarefas de frontend com Codex CLI"
version: 1.0.0
author: andrefixplm
license: MIT
metadata:
  hermes:
    tags: [Codex, Frontend, React, Vue, UI, CSS]
    related_skills: [codex-router, codex-test-generation]
---

# Codex Frontend Task

Templates e padrões otimizados para tarefas de frontend usando Codex CLI.

## Quando Usar

- Criar/modificar componentes React/Vue/Angular/etc
- Implementar estilos CSS/Tailwind/Styled Components
- Criar formulários com validação
- Implementar layouts responsivos
- Adicionar interatividade (estados, eventos)

## Estrutura de Prompt Recomendada

```
[Contexto do Componente]
[Requisitos Visuais]
[Requisitos Funcionais]
[Integração com Estado/API]
[Estilos/Design System]
[Acessibilidade]
[Restrições]
```

## Templates por Tipo

### 1. Componente React Simples

```bash
codex exec "Create: Componente React [Nome] para [propósito].

Contexto:
- Projeto usa React 18 + TypeScript
- Local: src/components/[Nome].tsx
- Estilização: Tailwind CSS

Requisitos:
- Props: [lista de props com tipos]
- Renderizar: [descrição do UI]
- Estados: [estados necessários]
- Eventos: [handlers]

Design:
- Layout: [descrição visual]
- Cores: [do design system]
- Responsivo: [breakpoints]

Acessibilidade:
- [atributos aria necessários]
- Suporte a keyboard navigation

Restrições:
- Usar hooks padrão (useState, useEffect)
- Não adicionar novas dependências
- Seguir padrão do arquivo src/components/Button.tsx"
```

### 2. Formulário com Validação

```bash
codex exec --full-auto "Implement: Formulário [Nome] com validação.

Contexto:
- React Hook Form + Zod para validação
- Ja existe schema em src/schemas/[nome].ts

Campos:
- [campo1]: [tipo], obrigatório, validação: [regra]
- [campo2]: [tipo], opcional, validação: [regra]

Comportamento:
- Submit: chamar [função/API]
- Erros: exibir abaixo de cada campo
- Loading: estado durante submit
- Sucesso: [ação após submit]

UI:
- Estilo: seguir componente Input existente
- Layout: [descrição do grid/layout]

Testar:
- Validação de campos obrigatórios
- Máscaras (se aplicável)
- Submit com dados válidos"
```

### 3. Layout/Container

```bash
codex exec "Create: Layout [Nome] para [página/seção].

Estrutura:
- Header: [componentes/comportamento]
- Sidebar: [itens/collapse/responsivo]
- Main Content: [área dinâmica]
- Footer: [conteúdo]

Responsivo:
- Desktop: [layout]
- Tablet: [layout]
- Mobile: [layout]

Integração:
- Recebe children como prop
- Props adicionais: [lista]

Restrições:
- Usar CSS Grid/Flexbox
- Manter altura 100vh mínimo
- Não usar position: fixed indiscriminado"
```

### 4. Integração com API

```bash
codex exec "Implement: Componente [Nome] com fetch de dados.

API:
- Endpoint: [URL]
- Método: GET/POST/etc
- Params: [parâmetros]

Estados:
- loading: skeleton/spinner
- error: mensagem + retry
- empty: estado vazio
- data: renderização principal

Cache/Optimização:
- [usar React Query/SWR/simple cache]
- Refetch em: [condições]

UI:
- Loading: [componente]
- Error: [mensagem/botão retry]
- Success: [layout dos dados]"
```

## Boas Práticas por Prompt

### Sempre Incluir

1. **Exemplo de código existente**
   ```
   "Seguir padrão do arquivo src/components/Card.tsx"
   ```

2. **Design system/estilos**
   ```
   "Usar classes do Tailwind: bg-primary, text-secondary, rounded-lg"
   ```

3. **Props interface**
   ```
   "Props: { title: string; onClick?: () => void; disabled?: boolean }"
   ```

4. **Estados iniciais**
   ```
   "Estado inicial: { loading: false, data: null, error: null }"
   ```

### Evitar

- ❌ "Deixe bonito" (subjetivo)
- ❌ "Igual ao Facebook" (referência externa vaga)
- ❌ Sem especificar estrutura de props

## Verificação Pós-Codex

```
□ Componente renderiza sem erros?
□ Props estão tipadas corretamente?
□ Estados funcionam como esperado?
□ Responsivo funciona nos breakpoints?
□ Acessibilidade (aria-labels, roles)?
□ Não há console warnings?
□ Segue padrão de código do projeto?
```

## Exemplo Completo

```bash
codex exec --full-auto "Create: Componente UserProfileCard.

Contexto:
- React 18 + TypeScript
- Local: src/components/UserProfileCard.tsx
- Tailwind CSS para estilos
- Ícones: Lucide React

Props:
interface UserProfileCardProps {
  user: {
    name: string;
    email: string;
    avatar?: string;
    role: 'admin' | 'user' | 'guest';
  };
  onEdit?: () => void;
  compact?: boolean;
}

UI:
- Avatar: 64x64px (ou 40x40 se compact), rounded-full, fallback com iniciais
- Nome: font-semibold text-lg (text-base se compact)
- Email: text-sm text-gray-500
- Badge de role: cor diferente por tipo (admin: red, user: blue, guest: gray)
- Botão edit: ícone Pencil, só aparece se onEdit fornecido

Layout:
- Modo normal: horizontal (flex row), gap-4
- Modo compact: vertical (flex col items-center), gap-2

Acessibilidade:
- aria-label no botão edit: 'Editar perfil de {name}'
- role='img' no avatar com alt text

Restrições:
- Não adicionar novas dependências
- Usar apenas ícones do Lucide
- Seguir padrão de export do arquivo Button.tsx"
```
