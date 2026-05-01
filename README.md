# 🚀 Hermes Codex Skills

Skills otimizadas para usar o **Codex CLI** (OpenAI) de forma estratégica, baseadas nas melhores práticas do modelo GPT-5.5.

> Inspirado no vídeo "GPT-5.5 na prática" do Rafael Quintanilha (QuantBrasil)

---

## 📚 Skills Disponíveis

| Skill | Descrição | Uso |
|-------|-----------|-----|
| **[codex-router](./codex-router/)** | ✅ **COMECE AQUI** - Decide como usar o Codex | Antes de qualquer tarefa |
| **[codex-frontend-task](./codex-frontend-task/)** | Templates para React/Vue/UI | Componentes, forms, layouts |
| **[codex-backend-task](./codex-backend-task/)** | Templates para APIs/Backend | Endpoints, models, services |
| **[codex-refactoring](./codex-refactoring/)** | Refatoração segura | Extrair, renomear, otimizar |
| **[codex-test-generation](./codex-test-generation/)** | Geração de testes | Unit, integration, edge cases |

---

## 🎯 Conceito Principal

O GPT-5.5 (modelo por trás do Codex) tem diferentes níveis de "reasoning effort":

| Nível | Quando Usar | Como Indicar no Prompt |
|-------|-------------|------------------------|
| **Low** | Tarefas diretas | "Implemente de forma simples..." |
| **Medium** | Tarefas moderadas | "Considere edge cases..." |
| **High** | Problemas complexos | "Analise cuidadosamente..." |
| **xHigh** | Muito complexos | **Dividir em subtarefas** |

> **Nem sempre "máximo" é melhor!** É mais eficiente adaptar o esforço à complexidade real da tarefa.

---

## 🚀 Fluxo Recomendado

```
1. Use [codex-router] para avaliar a tarefa
2. Escolha a skill especializada (frontend/backend/etc)
3. Use o template de prompt apropriado
4. Execute com as flags corretas (--full-auto, etc)
5. Verifique o resultado
```

---

## ⚡ Comandos Rápidos

### Instalar no Hermes

Copie as pastas para seu diretório de skills:
```bash
cp -r codex-* ~/.hermes/skills/
```

Ou carregue diretamente:
```bash
skill_view(name="codex-router")
skill_view(name="codex-frontend-task")
# etc...
```

---

## 📋 Checklist Pré-Codex (de codex-router)

Antes de rodar o Codex, verifique:

- [ ] A tarefa está bem definida?
- [ ] Tenho critérios de sucesso claros?
- [ ] O código está versionado (git)?
- [ ] Quantos arquivos serão afetados?
- [ ] É seguro usar `--full-auto`?
- [ ] Devo dividir em subtarefas menores?

---

## 📝 Exemplo de Uso

```bash
# 1. Carregar a skill de decisão
skill_view(name="codex-router")

# 2. Avaliar a tarefa e escolher o modo
# (A skill guia através do decision tree)

# 3. Exemplo: Criar componente React
codex exec --full-auto "Create: Componente UserProfileCard.

Contexto:
- React 18 + TypeScript
- Tailwind CSS

Props:
interface UserProfileCardProps {
  user: { name: string; email: string; avatar?: string };
  onEdit?: () => void;
}

Requisitos:
- Avatar 64x64px com fallback de iniciais
- Layout horizontal com gap-4
- Botão edit só aparece se onEdit fornecido

Seguir padrão do arquivo src/components/Button.tsx"
```

---

## 🛠￯️ Estrutura do Repositório

```
hermes-codex-skills/
├── codex-router/           # Decision check principal
│   └── SKILL.md
├── codex-frontend-task/    # Templates frontend
│   └── SKILL.md
├── codex-backend-task/     # Templates backend
│   └── SKILL.md
├── codex-refactoring/      # Refatoração segura
│   └── SKILL.md
├── codex-test-generation/  # Geração de testes
│   └── SKILL.md
└── README.md
```

---

## 📖 Recursos

- [OpenAI Codex CLI](https://github.com/openai/codex)
- [Vídeo: GPT-5.5 na prática - Rafael Quintanilha](https://youtu.be/y434gcgRVXU)
- [Hermes Agent Skills](https://hermes-agent.nousresearch.com/docs/features/skills/)

---

## 💪 Contribuindo

Sinta-se à vontade para:
- Sugerir melhorias nos templates
- Adicionar novas skills especializadas
- Compartilhar casos de uso

---

## 📉 Licença

MIT - Use à vontade nos seus projetos!

---

Criado por [@andrefixplm](https://github.com/andrefixplm) com auxílio do Hermes Agent 🤖
