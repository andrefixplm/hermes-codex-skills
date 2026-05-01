---
name: codex-test-generation
description: "Templates para geração eficiente de testes com Codex CLI"
version: 1.0.0
author: andrefixplm
license: MIT
metadata:
  hermes:
    tags: [Codex, Testing, Jest, Pytest, Unit Tests, Integration Tests]
    related_skills: [codex-router, codex-frontend-task, codex-backend-task]
---

# Codex Test Generation

Templates e estratégias para gerar testes unitários, de integração e E2E de forma eficiente usando Codex CLI.

## Quando Usar

- Criar testes para código novo
- Aumentar cobertura de código legado
- Gerar testes de regressão
- Criar testes de edge cases
- Testes de snapshot para UI

## Princípios

> **"Testes devem ser confiáveis, legíveis e manuteníveis"**

## Checklist Pré-Teste

```
□ Entendo o que o código deve fazer?
□ Conheço os casos de uso principais?
□ Identifiquei os edge cases críticos?
□ Sei quais dependências mockar?
□ Tenho dados de teste realistas?
```

## Estratégias de Prompt

### 1. Testes Unitários (Função/Classe Isolada)

```bash
codex exec --full-auto "Create: Unit tests for [função/classe].

Contexto:
- Framework: Jest / Pytest / Vitest / etc
- Arquivo a testar: src/utils/[nome].ts
- Arquivo de teste: src/utils/[nome].test.ts

Função:
```typescript
[Colar assinatura e docstring da função]
```

Casos de Teste:

**Happy Path:**
1. Input: [valor típico] -> Expected: [resultado esperado]
2. Input: [outro caso válido] -> Expected: [resultado]

**Edge Cases:**
3. Input: [valor limite] -> Expected: [comportamento]
4. Input: [vazio/null/undefined] -> Expected: [erro/valor padrão]
5. Input: [valor muito grande/inválido] -> Expected: [erro]

**Error Cases:**
6. [cenário de erro específico]

Mocks Necessários:
- [dependência externa 1]: mock return [valor]
- [dependência externa 2]: mock implementation [função]

Setup:
- beforeEach: [resetar estado/mocks]
- afterEach: [cleanup]

Estilo:
- Usar describe blocks por contexto
- Nomes descritivos: 'should [comportamento] when [condição]'
- Assertivas explícitas (não genéricas)
- Cobertura: 100% de branches

Seguir padrão do arquivo src/utils/formatDate.test.ts"
```

### 2. Testes de Componente (React/Vue/etc)

```bash
codex exec --full-auto "Create: Component tests for [Nome].

Contexto:
- Framework: React Testing Library / Vue Test Utils
- Componente: src/components/[Nome].tsx
- Arquivo de teste: src/components/[Nome].test.tsx

Props do Componente:
```typescript
interface Props {
  prop1: Type;
  prop2?: Type;
  onEvent: () => void;
}
```

Cenários de Teste:

**Renderização:**
1. Renderiza com props obrigatórias
2. Renderiza estado vazio/loading
3. Renderiza com dados completos

**Interatividade:**
4. Click em [elemento] chama [handler]
5. Input de [campo] atualiza estado
6. Submit de formulário dispara [ação]

**Estados:**
7. Estado de loading mostra spinner
8. Estado de erro mostra mensagem
9. Estado de sucesso mostra [elemento]

**Acessibilidade:**
10. Elementos têm labels/aria corretos
11. Navegação por teclado funciona

Mocks:
- [API call]: mockResolvedValue [dados]
- [Router]: mock useNavigate
- [Context]: mock Provider com [valor]

Utilitários:
- Factory de dados: criar função make[Entidade]()
- Helpers: renderWithProviders(), userEvent setup

Seguir padrão do arquivo src/components/Button.test.tsx"
```

### 3. Testes de API/Integração

```bash
codex exec --full-auto "Create: Integration tests for [endpoint/feature].

Contexto:
- Framework: Supertest / pytest-aiohttp / etc
- Base URL: /api/v1/[recurso]
- Arquivo de teste: tests/integration/[nome].test.ts

Setup:
- Database: resetar antes de cada teste
- Autenticação: criar token de teste
- Seed: inserir dados iniciais necessários

Test Cases:

**POST /[endpoint]:**
1. Cria recurso com dados válidos -> 201 + schema correto
2. Retorna 400 com dados inválidos
3. Retorna 409 com dados duplicados
4. Retorna 401 sem autenticação
5. Retorna 403 sem permissão

**GET /[endpoint]:**
6. Lista recursos com paginação
7. Filtra por [campo]
8. Ordena por [campo]
9. Retorna 404 para ID inexistente

**PUT /[endpoint]/:id:**
10. Atualiza parcialmente
11. Atualiza completamente
12. Retorna 404 se não existe
13. Validações de negócio aplicadas

**DELETE /[endpoint]/:id:**
14. Remove existente -> 204
15. Retorna 404 se já removido
16. Cascata remove relacionamentos

Validações de Schema:
- Response deve conter: [campos obrigatórios]
- Timestamps devem ser ISO8601
- IDs devem ser UUID

Cleanup:
- Remover dados de teste após cada teste
- Fechar conexões

Seguir padrão do arquivo tests/integration/auth.test.ts"
```

### 4. Testes de Regressão/Edge Cases

```bash
codex exec "Create: Edge case tests for [funcionalidade].

Contexto:
- Bug report: [referência ao issue]
- Cenário problemático: [descrição]
- Arquivo: [caminho do teste]

Casos Específicos:

**Timezone:**
1. Dados em UTC vs local
2. Horário de verão
3. Ano bissexto

**Unicode/Encoding:**
4. Caracteres especiais: é, ñ, 中文, 🎉
5. Strings muito longas
6. Null bytes

**Números:**
7. Valores negativos
8. Zero
9. Float precision (0.1 + 0.2)
10. Números muito grandes (MAX_SAFE_INTEGER)

**Concurrencia:**
11. Múltiplas requisições simultâneas
12. Race conditions
13. Deadlocks

**Boundary:**
14. Limites exatos de validação
15. Um acima/um abaixo do limite
16. Arrays vazios vs null

Asserts:
- Verificar mensagens de erro específicas
- Verificar estado final do sistema
- Verificar logs gerados

Documentar:
- Adicionar comentário explicando o bug original
- Referenciar issue/ticket"
```

## Cobertura de Código Legado

### Estratégia: "Testes de Caracterização"

```bash
codex exec "Create: Characterization tests for [módulo legado].

Objetivo:
- Documentar comportamento atual (mesmo se estiver errado)
- Permitir refatoração segura no futuro

Abordagem:
1. Para cada função pública:
   - Chamar com inputs típicos do sistema
   - Capturar output atual
   - Criar assert que "congela" esse comportamento

2. Marcar no teste:
   ```typescript
   // CHARACTERIZATION TEST
   // Behavior verified against production data
   // TODO: Review if this is correct business logic
   ```

3. Priorizar:
   - Funções mais usadas
   - Funções com bugs conhecidos
   - Funções que serão refatoradas

Notas:
- Não julgar se o comportamento está correto
- Documentar entradas reais vistas em produção
- Separar em arquivo .characterization.test.ts"
```

## Mocks e Fixtures

### Gerar Factories

```bash
codex exec "Create: Factory functions for test data.

Contexto:
- Arquivo: tests/factories/[entidade].ts
- Entidade: [Nome]

Schema:
```typescript
interface [Nome] {
  id: string;
  field1: string;
  field2: number;
  createdAt: Date;
}
```

Factories:
1. make[Nome](override?: Partial<[Nome]>): [Nome]
   - Gera dados válidos aleatórios
   - Permite sobrescrever campos

2. make[Nome]List(count: number): [Nome][]
   - Gera array com dados variados

3. create[Nome]InDB(override?): Promise<[Nome]>
   - Insere no banco de testes
   - Retorna com ID gerado

Bibliotecas:
- Usar faker.js para dados realistas
- Usar chance.js para variações

Exemplo de uso:
```typescript
const user = makeUser({ role: 'admin' });
const products = makeProductList(10);
```

Seguir padrão de tests/factories/user.ts"
```

## Verificação Pós-Geração

```
□ Todos os testes passam?
□ Testes são determinísticos (sem flakes)?
□ Mocks estão isolados entre testes?
□ Setup/cleanup são apropriados?
□ Nomenclatura segue padrão do projeto?
□ Cobertura atingiu meta?
□ Testes são legíveis (arrange-act-assert claro)?
□ Assertions são específicos (não genéricos)?
```

## Exemplo Completo

```bash
codex exec --full-auto "Create: Unit tests for calculateDiscount function.

Contexto:
- Arquivo: src/pricing/discount.ts
- Função: calculateDiscount(price: number, couponCode: string): number
- Framework: Jest

Regras de Negócio:
- Coupon 'SAVE10': 10% off, máx $50
- Coupon 'SAVE20': 20% off, máx $100
- Coupon 'FREESHIP': $0 (frete grátis, não afeta preço)
- Cupons inválidos: retorna preço original
- Preço negativo: lança error

Test Cases:

1. 'applies 10% discount correctly'
   Input: price=100, coupon='SAVE10'
   Expected: 90

2. 'applies 10% with maximum cap'
   Input: price=1000, coupon='SAVE10'
   Expected: 950 (10% = 100, mas cap é 50)

3. 'applies 20% discount'
   Input: price=100, coupon='SAVE20'
   Expected: 80

4. 'returns original price for invalid coupon'
   Input: price=100, coupon='INVALID'
   Expected: 100

5. 'returns original price for shipping coupon'
   Input: price=100, coupon='FREESHIP'
   Expected: 100

6. 'throws error for negative price'
   Input: price=-10, coupon='SAVE10'
   Expected: throw Error('Price must be positive')

7. 'handles zero price'
   Input: price=0, coupon='SAVE10'
   Expected: 0

8. 'handles decimal prices'
   Input: price=99.99, coupon='SAVE10'
   Expected: 89.99 (arredondar 2 casas)

9. 'coupon is case-insensitive'
   Input: price=100, coupon='save10'
   Expected: 90

10. 'empty coupon returns original price'
    Input: price=100, coupon=''
    Expected: 100

Setup: Nenhum (função pura)

Estilo:
- describe('calculateDiscount')
- it('should [comportamento]')
- expect(result).toBe(expected)

Seguir padrão de src/pricing/tax.test.ts"
```

## Anti-Padrões a Evitar

| ❌ Ruim | ✅ Bom |
|---------|--------|
| Testar implementação em vez de comportamento | Testar inputs/outputs |
| Mocks excessivos | Mocks só de fronteiras externas |
| Testes que dependem de estado de outros | Isolamento completo |
| expect(true).toBe(true) | Assertions específicas |
| Testes muito lentos | Fast feedback (< 100ms cada) |
