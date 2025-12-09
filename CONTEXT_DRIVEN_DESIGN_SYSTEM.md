# Context Driven Design System (CDDS)

**Versão:** 1.0
**Data:** 09/12/2025
**Projeto:** DSZé - Design System Zé Delivery

---

## 📖 Índice

1. [Visão Geral](#-visão-geral)
2. [O que é Context Driven Design System](#-o-que-é-context-driven-design-system)
3. [Filosofia e Princípios](#-filosofia-e-princípios)
4. [Arquitetura do Sistema](#-arquitetura-do-sistema)
5. [Sistema de Tokens em 3 Camadas](#-sistema-de-tokens-em-3-camadas)
6. [Workflow de Desenvolvimento](#-workflow-de-desenvolvimento)
7. [Estrutura de Diretórios](#-estrutura-de-diretórios)
8. [Context Directory - O Coração do Sistema](#-context-directory---o-coração-do-sistema)
9. [Implementação Prática](#-implementação-prática)
10. [Stack Tecnológica](#-stack-tecnológica)
11. [Integração com Figma](#-integração-com-figma)
12. [Benefícios e Vantagens](#-benefícios-e-vantagens)
13. [Exemplos Práticos](#-exemplos-práticos)
14. [Guia de Contribuição](#-guia-de-contribuição)

---

## 🎯 Visão Geral

O **Context Driven Design System (CDDS)** é uma abordagem inovadora para construção de Design Systems que utiliza **contexto estruturado** como fonte de verdade para decisões de implementação. Em vez de depender exclusivamente de documentação escrita ou comunicação verbal, o CDDS armazena toda a inteligência do sistema em uma estrutura de diretórios contextual que guia o desenvolvimento.

### Em Resumo

- ✅ **Contexto como Fonte de Verdade**: Toda informação necessária está estruturada em `_context/`
- ✅ **Especificações Extraídas do Figma**: Dados estruturados dos componentes
- ✅ **Arquitetura de Tokens em 3 Camadas**: Primitive → Semantic → Component
- ✅ **Regras de Implementação Explícitas**: Documentação executável em `.cursor/rules/`
- ✅ **Aprendizado Contínuo**: Sistema de learnings que documenta problemas e soluções
- ✅ **AI-First**: Otimizado para trabalho com assistentes de código (Cursor, Claude)
- ✅ **Cross-Platform**: React Native, Web e iOS/Android com Tamagui

---

## 🧠 O que é Context Driven Design System?

### Conceito Central

O **Context Driven Design System** é um paradigma que inverte a abordagem tradicional de Design Systems:

**Abordagem Tradicional:**
```
Design → Documentação → Implementação → Manutenção
```
❌ Problemas:
- Documentação desatualizada
- Inconsistência entre design e código
- Decisões implícitas e não documentadas
- Dificuldade de escalar e manter

**Abordagem Context Driven:**
```
Design (Figma) → Extração Estruturada → Context → Regras → Implementação Automática
```
✅ Benefícios:
- Sincronização automática com Figma
- Decisões explícitas e documentadas
- Implementação guiada por regras
- Escalável e manutenível
- AI-friendly (assistentes conseguem implementar corretamente)

### Os 3 Pilares do CDDS

#### 1. **Context Directory** (`_context/`)
Estrutura de diretórios que contém toda a inteligência do sistema:
- Especificações extraídas do Figma
- Documentação de suporte
- Histórico de aprendizados
- Tokens base

#### 2. **Rules as Code** (`.cursor/rules/`)
Regras de implementação como código executável:
- Workflow padronizado
- Padrões de código
- Checklist automatizáveis
- Guias de arquitetura

#### 3. **Token Architecture** (Arquitetura de 3 Camadas)
Sistema de design tokens estruturado:
- Primitive: valores raw
- Semantic: intenção e contexto
- Component: aplicação específica

---

## 💎 Filosofia e Princípios

### Princípios Fundamentais

#### 1. **Context Over Documentation**
> "O contexto é a documentação viva"

Em vez de escrever documentação que pode ficar desatualizada, o CDDS armazena informações estruturadas que podem ser:
- Lidas por humanos
- Processadas por máquinas
- Validadas automaticamente
- Mantidas em sincronia com o design

#### 2. **Single Source of Truth**
> "Cada valor é definido uma única vez"

Através do sistema de tokens em 3 camadas:
- Valores primitivos definidos uma vez em `primitive`
- Intenções semânticas referenciam primitivos
- Componentes referenciam semânticos
- Zero duplicação de valores

#### 3. **Explicit Over Implicit**
> "Decisões explícitas, não implícitas"

Todas as decisões de design são documentadas:
- Cores → Por que usamos `#ffcc00`? (Amarelo Zé, cor da marca)
- Espaçamentos → Por que `12px`? (Padding vertical do botão medium)
- Estados → Por que este hover? (Feedback interativo)

#### 4. **Reusability First**
> "Reutilizar antes de criar"

Antes de adicionar novos tokens ou componentes:
- ✅ Verificar se já existe algo similar
- ✅ Reutilizar tokens semânticos
- ✅ Compartilhar comportamentos
- ❌ Não duplicar código

#### 5. **AI-First Architecture**
> "Projetado para humanos e assistentes de IA"

A estrutura é otimizada para:
- Assistentes de código entenderem o contexto
- Implementarem componentes corretamente
- Seguirem padrões automaticamente
- Aprenderem com exemplos anteriores

#### 6. **Design-Code Sync**
> "Design e código sempre sincronizados"

Através de:
- Extração automática de especificações do Figma
- Code Connect para sincronização bidirecional
- Validação de tokens
- Testes visuais

---

## 🏗️ Arquitetura do Sistema

### Visão de Alto Nível

```
┌─────────────────────────────────────────────────────────────┐
│                         FIGMA                               │
│                   (Fonte de Design)                         │
└─────────────┬───────────────────────────────────────────────┘
              │
              │ Extração Estruturada
              ▼
┌─────────────────────────────────────────────────────────────┐
│                    _context/                                │
│            (Context Directory - Fonte de Verdade)           │
│                                                             │
│  ├── component_data/   (Especificações do Figma)          │
│  ├── tokens/           (Tokens extraídos)                  │
│  ├── learnings/        (Conhecimento acumulado)            │
│  └── support-docs/     (Documentação adicional)            │
└─────────────┬───────────────────────────────────────────────┘
              │
              │ Referenciado por
              ▼
┌─────────────────────────────────────────────────────────────┐
│                   .cursor/rules/                            │
│              (Regras de Implementação)                      │
│                                                             │
│  ├── main.mdc              (Workflow principal)            │
│  ├── 015-tokens-arch.mdc   (Arquitetura de tokens)        │
│  ├── 011-component.mdc     (Estrutura de componentes)     │
│  └── 013-storybook.mdc     (Padrões de stories)           │
└─────────────┬───────────────────────────────────────────────┘
              │
              │ Guiam a implementação
              ▼
┌─────────────────────────────────────────────────────────────┐
│                      tokens.ts                              │
│           (Design Tokens - 3 Camadas)                       │
│                                                             │
│  Primitive → Semantic → Component                          │
└─────────────┬───────────────────────────────────────────────┘
              │
              │ Usados por
              ▼
┌─────────────────────────────────────────────────────────────┐
│                   components/                               │
│              (Componentes React/Tamagui)                    │
│                                                             │
│  ├── Button/                                               │
│  ├── Checkbox/                                             │
│  └── ...                                                   │
└─────────────┬───────────────────────────────────────────────┘
              │
              │ Documentados em
              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Storybook                                │
│              (Documentação Interativa)                      │
└─────────────────────────────────────────────────────────────┘
```

### Fluxo de Dados

1. **Design → Context**
   - Designer cria/atualiza componente no Figma
   - Especificação é extraída e armazenada em `_context/component_data/`
   - Tokens são extraídos e documentados

2. **Context → Implementation**
   - Developer/AI lê especificação
   - Consulta regras em `.cursor/rules/`
   - Adiciona tokens em `tokens.ts`
   - Implementa componente seguindo padrões

3. **Implementation → Validation**
   - Storybook valida visualmente
   - Scripts validam tokens
   - Testes verificam funcionalidade
   - Code Connect sincroniza com Figma

4. **Feedback Loop**
   - Problemas documentados em `_context/learnings/`
   - Regras atualizadas se necessário
   - Conhecimento acumulado

---

## 🎨 Sistema de Tokens em 3 Camadas

### Arquitetura Completa

O sistema de tokens é o coração do CDDS, implementando uma arquitetura em 3 camadas baseada nas melhores práticas da indústria (Salesforce Lightning, Material Design, Brad Frost).

```
┌──────────────────────────────────────────────────────────┐
│ CAMADA 1: PRIMITIVE TOKENS (Fundação)                   │
│ ──────────────────────────────────────────────────────── │
│ "O que existe" - Valores raw, agnósticos de contexto    │
│                                                          │
│ color.zeYellow = '#ffcc00'                              │
│ color.gray800 = '#333333'                               │
│ color.red = '#e91935'                                   │
│ space[16] = 16                                          │
│ size[24] = 24                                           │
│                                                          │
│ 🎨 Paleta completa de valores disponíveis               │
│ ✅ Valores absolutos sem significado semântico          │
│ ✅ Definidos UMA ÚNICA VEZ                              │
│ ❌ NUNCA usar diretamente em componentes                │
│ ❌ NUNCA expor no export público                        │
└──────────────────┬───────────────────────────────────────┘
                   │ ref()
                   ▼
┌──────────────────────────────────────────────────────────┐
│ CAMADA 2: SEMANTIC TOKENS (Decisão)                     │
│ ──────────────────────────────────────────────────────── │
│ "Para que serve" - Tokens com intenção e contexto       │
│                                                          │
│ brand.primary = ref(primitive.color.zeYellow)           │
│ feedback.error = ref(primitive.color.red)               │
│ text.primary = ref(primitive.color.gray800)             │
│ interactive.hover = ref(primitive.color.gray700)        │
│                                                          │
│ 🎯 Intenção e contexto claros                           │
│ ✅ Decisões de design centralizadas                     │
│ ✅ Independentes de componentes específicos             │
│ ✅ Fácil mudança de tema (dark mode)                    │
└──────────────────┬───────────────────────────────────────┘
                   │ ref()
                   ▼
┌──────────────────────────────────────────────────────────┐
│ CAMADA 3: COMPONENT TOKENS (Aplicação)                  │
│ ──────────────────────────────────────────────────────── │
│ "Como é usado" - Tokens específicos de cada componente  │
│                                                          │
│ button.primary.normal.bg = ref(semantic.brand.primary)  │
│ button.primary.normal.color = ref(semantic.text.onBrand)│
│ checkbox.error.text = ref(semantic.feedback.errorStrong)│
│                                                          │
│ 🧩 Específico de componente                             │
│ ✅ Estados e variantes mapeados                         │
│ ✅ Pronto para uso - desenvolvedores pegam daqui       │
│ ✅ Referenciam tokens semânticos (não primitivos)       │
└──────────────────┬───────────────────────────────────────┘
                   │ ref() resolve
                   ▼
              Tamagui recebe '#ffcc00'
```

### Benefícios da Arquitetura

#### 1. Manutenção Centralizada
```typescript
// ❌ Sem camada semântica: Mudar "cor de erro" requer editar N lugares
button.destructive.color = '#e91935'
checkbox.error.text = '#e91935'
input.error.border = '#e91935'
// ... 50+ ocorrências

// ✅ Com camada semântica: Mudar em 1 lugar
semantic.feedback.error = ref(primitive.color.red)
// Todos os componentes herdam automaticamente
```

#### 2. Contexto e Legibilidade
```typescript
// ❌ Sem contexto
bg: primitive.color.gray200  // Cinza 200... mas para quê?

// ✅ Com contexto
bg: semantic.surface.secondary  // Superfície secundária (auto-explicativo)
```

#### 3. Tematização Fácil (Dark Mode)
```typescript
// Light Theme
const semanticLight = {
  text: {
    primary: ref(primitive.color.gray800),    // Texto escuro
  },
  surface: {
    primary: ref(primitive.color.white),      // Fundo claro
  }
}

// Dark Theme
const semanticDark = {
  text: {
    primary: ref(primitive.color.white),      // Texto claro
  },
  surface: {
    primary: ref(primitive.color.gray900),    // Fundo escuro
  }
}

// Component tokens NÃO MUDAM! Sempre referenciam semantic.*
```

#### 4. Reutilização e Consistência
```typescript
// RadioButton reutiliza 100% das cores do Checkbox
export const tokens = {
  radioButton: {
    state: {
      normal: {
        enabled: {
          textColor: ref(semantic.color.text.primary),        // ← Mesmo token
          borderColor: ref(semantic.color.interactive.default),// ← Mesmo token
        }
      },
      error: {
        enabled: {
          textColor: ref(semantic.color.feedback.errorStrong), // ← Mesmo token
        }
      }
    }
  }
}
```

### Implementação em TypeScript

```typescript
/**
 * CAMADA 1: Primitive Tokens
 */
const primitive = {
  color: {
    // Brand - Amarelo Zé
    zeYellow: '#ffcc00',
    zeYellowDark: '#cca300',

    // Neutral Colors
    black: '#000000',
    white: '#ffffff',

    // Gray Scale
    gray800: '#333333',
    gray500: '#888888',
    gray300: '#bbbbbb',

    // Error - Red
    red: '#e91935',
    redDark: '#bc1229',

    // Success - Green
    successGreen: '#2c855f',
  },

  space: {
    0: 0,
    4: 4,
    8: 8,
    12: 12,
    16: 16,
  },

  size: {
    20: 20,
    24: 24,
    48: 48,
  },

  radius: {
    12: 12,
    16: 16,
    round: 1000,
  },
} as const

/**
 * Helper para criar referências (mantém rastreabilidade)
 */
function ref<T>(value: T): T {
  return value
}

/**
 * CAMADA 2: Semantic Tokens
 */
const semantic = {
  color: {
    // Intenções de marca
    brand: {
      primary: ref(primitive.color.zeYellow),
      primaryHover: ref(primitive.color.zeYellowDark),
    },

    // Intenções de feedback
    feedback: {
      error: ref(primitive.color.red),
      errorStrong: ref(primitive.color.redDark),
      success: ref(primitive.color.successGreen),
    },

    // Intenções de texto
    text: {
      primary: ref(primitive.color.gray800),
      secondary: ref(primitive.color.gray500),
      inverse: ref(primitive.color.white),
      onBrand: ref(primitive.color.black),
    },

    // Intenções de superfície
    surface: {
      primary: ref(primitive.color.white),
      secondary: ref(primitive.color.gray300),
    },

    // Estados interativos
    interactive: {
      default: ref(primitive.color.gray800),
      hover: ref(primitive.color.gray500),
      disabled: ref(primitive.color.gray300),
    },
  }
} as const

/**
 * CAMADA 3: Component Tokens
 */
export const tokens = {
  button: {
    size: {
      medium: {
        height: 48,
        paddingVertical: ref(primitive.space[12]),
        paddingHorizontal: ref(primitive.space[16]),
        borderRadius: ref(primitive.radius[16]),
        fontSize: 16,
        iconSize: ref(primitive.size[24]),
      },
    },
    variant: {
      primary: {
        normal: {
          bg: ref(semantic.color.brand.primary),
          color: ref(semantic.color.text.onBrand),
          borderColor: ref(semantic.color.brand.primary),
        },
        hover: {
          bg: ref(semantic.color.brand.primaryHover),
        },
      },
    }
  },

  checkbox: {
    state: {
      error: {
        enabled: {
          textColor: ref(semantic.color.feedback.errorStrong),
          borderColor: ref(semantic.color.feedback.error),
        }
      }
    }
  }
} as const
```

---

## 🔄 Workflow de Desenvolvimento

### Fluxo Completo de Implementação

```
1. 📋 Especificação
   ↓
2. 🎨 Tokens
   ↓
3. ⚛️  Componente
   ↓
4. 📖 Stories
   ↓
5. 📝 Documentação
   ↓
6. 📦 Export
```

### Passo a Passo Detalhado

#### **Passo 1: Especificação (Input)**

**Fonte:** Arquivo `.md` em `_context/component_data/`

Cada componente tem uma especificação extraída do Figma contendo:

```markdown
# Button - Especificação Técnica

**Componente:** Button
**Figma Node ID:** 3856:7612
**Figma URL:** [Link]
**Data de Extração:** 08/10/2025

## Estrutura do Componente

### Variantes Identificadas
Total de 108 variantes (4 hierarchies × 3 sizes × 6 states × 3 icon configs)

### Tokens Extraídos

#### Cores
- Primary Normal BG: `#ffcc00` → `tokens.color.zeYellow`
- Text Color: `#000000` → `tokens.color.black`
- Error Text: `#bc1229` → `tokens.color.redDark`

#### Dimensões
- Small height: 36px
- Medium height: 48px
- Large height: 56px

#### Estados
- Normal
- Hover
- Focus
- Active
- Disabled
- Loading

## Props Esperadas
- variant: 'primary' | 'secondary' | 'ghost' | 'destructive'
- size: 'small' | 'medium' | 'large'
- disabled: boolean
- loading: boolean
```

**Onde consultar:**
```bash
_context/component_data/Button.md
_context/component_data/Checkbox-clean.md
_context/component_data/RadioButton-clean.md
```

---

#### **Passo 2: Adicionar Tokens**

**Arquivo:** `/tokens.ts`
**Regras:** `.cursor/rules/015-ds-tokens-architecture.mdc`

**Checklist antes de adicionar:**
- [ ] Essas cores já existem em outro componente?
- [ ] Esses tamanhos já existem em outro componente?
- [ ] Posso reutilizar semantic tokens?
- [ ] Respeitei a hierarquia: Primitive → Semantic → Component?

**Exemplo - Adicionar novo componente:**

```typescript
// 1. Verificar se primitivos já existem (geralmente sim)
const primitive = {
  color: {
    zeYellow: '#ffcc00',  // ← Já existe
    // ...
  }
}

// 2. Verificar se semânticos já existem (reutilizar!)
const semantic = {
  color: {
    brand: {
      primary: ref(primitive.color.zeYellow),  // ← Já existe
    },
    feedback: {
      error: ref(primitive.color.red),  // ← Já existe
    }
  }
}

// 3. Adicionar apenas component tokens (referenciando semantic)
export const tokens = {
  // ... tokens existentes

  newComponent: {
    variant: {
      primary: {
        normal: {
          bg: ref(semantic.color.brand.primary),       // ← Reutiliza!
          color: ref(semantic.color.text.onBrand),     // ← Reutiliza!
        }
      }
    }
  }
} as const
```

---

#### **Passo 3: Implementar Componente**

**Arquivo:** `/components/ComponentName/ComponentName.tsx`
**Regras:**
- `.cursor/rules/011-ds-component-structure.mdc` (estrutura)
- `.cursor/rules/012-ds-tamagui-patterns.mdc` (Tamagui)

**Template:**

```typescript
import React from 'react'
import { styled } from 'tamagui'
import { tokens } from '../../tokens'

// 1. Definir Props
export interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost' | 'destructive'
  size?: 'small' | 'medium' | 'large'
  disabled?: boolean
  loading?: boolean
  children: React.ReactNode
  onPress?: () => void
}

// 2. Criar Styled Component com Tamagui
const StyledButton = styled('button', {
  // Base styles
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'center',
  cursor: 'pointer',
  fontFamily: tokens.typography.fontFamily.main,
  transition: 'all 0.2s',

  // Variants
  variants: {
    variant: {
      primary: {
        backgroundColor: tokens.button.variant.primary.normal.bg,
        color: tokens.button.variant.primary.normal.color,

        '$hover': {
          backgroundColor: tokens.button.variant.primary.hover.bg,
        }
      },
      // ... outras variants
    },

    size: {
      small: {
        height: tokens.button.size.small.height,
        paddingVertical: tokens.button.size.small.paddingVertical,
        paddingHorizontal: tokens.button.size.small.paddingHorizontal,
      },
      medium: {
        height: tokens.button.size.medium.height,
        paddingVertical: tokens.button.size.medium.paddingVertical,
        paddingHorizontal: tokens.button.size.medium.paddingHorizontal,
      },
      // ... outros sizes
    },
  },

  defaultVariants: {
    variant: 'primary',
    size: 'medium',
  },
})

// 3. Implementar Componente
export const Button: React.FC<ButtonProps> = ({
  variant = 'primary',
  size = 'medium',
  disabled = false,
  loading = false,
  children,
  onPress,
}) => {
  return (
    <StyledButton
      variant={variant}
      size={size}
      disabled={disabled || loading}
      onPress={onPress}
      // Acessibilidade
      role="button"
      aria-disabled={disabled || loading}
      aria-busy={loading}
    >
      {loading ? <LoadingSpinner /> : children}
    </StyledButton>
  )
}
```

---

#### **Passo 4: Criar Stories**

**Arquivo:** `/components/ComponentName/ComponentName.stories.tsx`
**Regras:** `.cursor/rules/013-ds-storybook.mdc`

**Template:**

```typescript
import type { Meta, StoryObj } from '@storybook/react'
import { Button } from './Button'

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'ghost', 'destructive'],
    },
    size: {
      control: 'select',
      options: ['small', 'medium', 'large'],
    },
  },
}

export default meta
type Story = StoryObj<typeof Button>

// Story Interativa Padrão
export const Interactive: Story = {
  args: {
    children: 'Button',
    variant: 'primary',
    size: 'medium',
  },
}

// Todas as Variantes
export const AllVariants: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: 16 }}>
      <Button variant="primary">Primary</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="destructive">Destructive</Button>
    </div>
  ),
}

// Todos os Tamanhos
export const AllSizes: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: 16, alignItems: 'center' }}>
      <Button size="small">Small</Button>
      <Button size="medium">Medium</Button>
      <Button size="large">Large</Button>
    </div>
  ),
}

// Estados
export const States: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: 16 }}>
      <Button>Normal</Button>
      <Button disabled>Disabled</Button>
      <Button loading>Loading</Button>
    </div>
  ),
}

// Matriz Completa (opcional, para componentes complexos)
export const FullMatrix: Story = {
  render: () => (
    <div style={{ display: 'grid', gap: 16 }}>
      {['primary', 'secondary', 'ghost', 'destructive'].map(variant => (
        <div key={variant}>
          <h3>{variant}</h3>
          <div style={{ display: 'flex', gap: 8 }}>
            {['small', 'medium', 'large'].map(size => (
              <Button key={size} variant={variant} size={size}>
                {size}
              </Button>
            ))}
          </div>
        </div>
      ))}
    </div>
  ),
}
```

---

#### **Passo 5: Documentação**

**Arquivos:**
- `/components/ComponentName/README.md` (800-1000 linhas)
- `/components/ComponentName/QUICK_START.md` (100-200 linhas)

**Estrutura do README.md:**

```markdown
# Button

Componente de botão versátil com múltiplas variantes, tamanhos e estados.

## Visão Geral

[Descrição geral do componente]

## Instalação

[Como instalar e importar]

## API Reference

### Props

| Prop | Type | Default | Descrição |
|------|------|---------|-----------|
| variant | 'primary' \| 'secondary' \| 'ghost' \| 'destructive' | 'primary' | Variante visual |
| size | 'small' \| 'medium' \| 'large' | 'medium' | Tamanho do botão |
| disabled | boolean | false | Desabilita o botão |
| loading | boolean | false | Mostra loading spinner |

## Exemplos de Uso

### Uso Básico
[Código exemplo]

### Com Ícone
[Código exemplo]

### Loading State
[Código exemplo]

## Variantes

### Primary
[Explicação e exemplo]

### Secondary
[Explicação e exemplo]

## Tamanhos

[Explicações e exemplos]

## Estados

### Normal
### Hover
### Focus
### Active
### Disabled
### Loading

## Acessibilidade

- ✅ Navegação por teclado (Tab)
- ✅ Ativação por Enter/Space
- ✅ ARIA labels
- ✅ Focus visible

## Design Tokens

Lista de tokens usados no componente

## Figma

Link para o componente no Figma

## Casos de Uso

[Exemplos práticos de uso]

## Melhores Práticas

[Recomendações]

## Troubleshooting

[Problemas comuns e soluções]
```

**Estrutura do QUICK_START.md:**

```markdown
# Button - Quick Start

Guia rápido de uso do componente Button.

## Instalação

```tsx
import { Button } from './components/Button'
```

## Uso Básico

```tsx
<Button>Click me</Button>
```

## Variantes

```tsx
<Button variant="primary">Primary</Button>
<Button variant="secondary">Secondary</Button>
```

## Tamanhos

```tsx
<Button size="small">Small</Button>
<Button size="medium">Medium</Button>
```

## Estados

```tsx
<Button disabled>Disabled</Button>
<Button loading>Loading</Button>
```

## Ver Mais

Para documentação completa, consulte [README.md](./README.md)
```

---

#### **Passo 6: Export**

**Arquivo:** `/components/ComponentName/index.ts`

```typescript
export { Button } from './Button'
export type { ButtonProps } from './Button'
```

---

### Checklist Completo

#### Antes de Começar
- [ ] Especificação `.md` existe em `_context/component_data/`
- [ ] Ícones necessários existem em `components/icons/`
- [ ] Entendi todas as variantes e estados
- [ ] Li as regras relevantes em `.cursor/rules/`

#### Durante Implementação
- [ ] Tokens adicionados em `tokens.ts`
- [ ] Verifiquei reutilização de tokens existentes
- [ ] Respeitei arquitetura de 3 camadas
- [ ] Componente `.tsx` criado com todos os estados
- [ ] Stories `.stories.tsx` com todas as variantes
- [ ] README.md completo (800-1000 linhas)
- [ ] QUICK_START.md conciso (100-200 linhas)
- [ ] index.ts com exports

#### Após Implementação
- [ ] Sem erros de lint
- [ ] Storybook renderiza corretamente
- [ ] Todas as variantes funcionam
- [ ] Acessibilidade testada (Tab, Space, Enter)
- [ ] Estados interativos funcionam (hover, focus, active)
- [ ] Documentação revisada

---

## 📂 Estrutura de Diretórios

### Estrutura Completa

```
contextdriven-ds/
│
├── .cursor/                          # Regras de implementação
│   └── rules/
│       ├── INDEX.md                  # Índice de todas as regras
│       ├── main.mdc                  # ⭐ Regras principais (LEIA PRIMEIRO)
│       ├── 001-aibd-ts.mdc          # TypeScript - Naming
│       ├── 002-aibd-ts-types.mdc    # TypeScript - Types
│       ├── 003-aibd-ts-function.mdc # TypeScript - Functions
│       ├── 010-ds-architecture.mdc  # Arquitetura de diretórios
│       ├── 011-ds-component.mdc     # Estrutura de componentes
│       ├── 012-ds-tamagui.mdc       # Padrões Tamagui
│       ├── 013-ds-storybook.mdc     # Padrões Storybook
│       ├── 014-ds-tokens.mdc        # Uso de tokens
│       └── 015-ds-tokens-arch.mdc   # ⭐ Arquitetura de 3 camadas
│
├── _context/                         # ⭐ Context Directory (Fonte de Verdade)
│   ├── component_data/              # Especificações extraídas do Figma
│   │   ├── Button.md
│   │   ├── Checkbox-clean.md
│   │   ├── RadioButton-clean.md
│   │   ├── InputField-clean.md
│   │   ├── Tag-clean.md
│   │   └── ...
│   │
│   ├── tokens/                      # Tokens extraídos do Figma
│   │   ├── foundation/
│   │   │   ├── tokens-colors.json
│   │   │   ├── tokens-spacing.json
│   │   │   └── tokens-typography.json
│   │   └── primitives/
│   │       ├── tokens-colors.json
│   │       ├── tokens-dimensions.json
│   │       └── tokens-radius.json
│   │
│   ├── learnings/                   # ⭐ Sistema de Learnings
│   │   ├── README.md
│   │   └── 21-10/                   # Organizado por data (DD-MM)
│   │       └── icons_nomenclature-validation.md
│   │
│   ├── support-docs/                # Documentação adicional
│   │   ├── README.md
│   │   ├── TOKENS_3_CAMADAS.md
│   │   ├── CODE_CONNECT_GUIA.md
│   │   └── REFACTORING_PROPOSAL.md
│   │
│   ├── icons/                       # Ícones SVG originais do Figma
│   └── font-files/                  # Fontes originais
│
├── components/                       # Componentes do Design System
│   ├── Button/
│   │   ├── Button.tsx               # Implementação
│   │   ├── Button.stories.tsx       # Stories do Storybook
│   │   ├── Button.figma.tsx         # Code Connect (Figma)
│   │   ├── index.ts                 # Barrel export
│   │   ├── README.md                # Documentação completa
│   │   └── QUICK_START.md           # Guia rápido
│   │
│   ├── Checkbox/
│   ├── RadioButton/
│   ├── InputField/
│   ├── InputSelect/
│   ├── InputTextarea/
│   ├── Tag/
│   ├── ListMenu/
│   └── icons/                       # Ícones processados
│       ├── index.ts
│       ├── Add.tsx
│       ├── Close.tsx
│       └── ...
│
├── tokens.ts                         # ⭐ Design Tokens (3 Camadas)
├── tamagui.config.ts                 # Configuração Tamagui
│
├── .storybook/                       # Configuração Storybook
│   ├── main.ts
│   └── preview.tsx
│
├── scripts/                          # Scripts utilitários
│   ├── validate_tokens.ts           # Validação de tokens
│   └── token_priority_analyzer.js   # Análise de prioridades
│
├── package.json
├── tsconfig.json
└── README.md
```

### Descrição dos Diretórios Principais

#### **`.cursor/rules/`**
Contém todas as regras de implementação como "código executável":
- Workflow padronizado
- Padrões de código
- Guias de arquitetura
- Checklist de implementação

**Quem usa:** Desenvolvedores e assistentes de IA
**Quando atualizar:** Quando descobrir novos padrões ou boas práticas

#### **`_context/`** ⭐
O coração do sistema - contém toda a inteligência contextual:
- **component_data/**: Especificações técnicas extraídas do Figma
- **tokens/**: Tokens base (JSON) extraídos do Figma
- **learnings/**: Documentação de problemas e soluções
- **support-docs/**: Guias adicionais e documentação de apoio

**Quem usa:** Todo o time
**Quando atualizar:** Sempre que houver mudanças no design ou descobrir problemas

#### **`components/`**
Implementação dos componentes:
- Código React/Tamagui
- Stories do Storybook
- Code Connect para Figma
- Documentação específica do componente

**Quem usa:** Desenvolvedores consumindo o Design System
**Quando atualizar:** Ao implementar novos componentes ou features

#### **`tokens.ts`** ⭐
Arquivo central de design tokens com arquitetura de 3 camadas:
- Primitive tokens (valores raw)
- Semantic tokens (intenções)
- Component tokens (aplicações)

**Quem usa:** Todos os componentes
**Quando atualizar:** Ao adicionar novos componentes ou valores

---

## 🧭 Context Directory - O Coração do Sistema

O diretório `_context/` é o diferencial do CDDS. Ele contém toda a inteligência necessária para guiar a implementação.

### Anatomia do Context Directory

```
_context/
├── component_data/      # Especificações técnicas
├── tokens/              # Tokens base do Figma
├── learnings/           # Conhecimento acumulado
└── support-docs/        # Documentação adicional
```

### 1. `component_data/` - Especificações Técnicas

**Propósito:** Armazenar especificações estruturadas extraídas do Figma

**Formato:** Markdown (`.md`)

**Conteúdo Típico:**
```markdown
# ComponentName - Especificação Técnica

**Componente:** Button
**Figma Node ID:** 3856:7612
**Figma URL:** https://www.figma.com/...
**Data de Extração:** 08/10/2025

## Estrutura do Componente (Metadata Extraído)

### Frame Principal
- **ID:** 3856:7612
- **Nome:** Button 🟠
- **Dimensões:** 1041 × 821

### Variantes Identificadas
Total de 108 variantes (4 hierarchies × 3 sizes × 6 states)

#### PRIMARY - Medium (48×48px)
| Node ID | Nome da Variante | Dimensões |
|---------|------------------|-----------|
| 3856:7613 | Primary, Medium, Normal | 48 × 48 |
| 3856:7623 | Primary, Medium, Hover | 48 × 48 |

## Tokens Extraídos

### Cores
- **Background Primary:** `#ffcc00` → `tokens.color.zeYellow`
- **Text Color:** `#000000` → `tokens.color.black`
- **Error Text:** `#bc1229` → `tokens.color.redDark`

### Dimensões
- **Small:** height: 36px, padding: 8/16
- **Medium:** height: 48px, padding: 12/16
- **Large:** height: 56px, padding: 16/24

### Estados
1. Normal
2. Hover
3. Focus
4. Active
5. Disabled
6. Loading

## Props Esperadas

```typescript
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'ghost' | 'destructive'
  size: 'small' | 'medium' | 'large'
  disabled?: boolean
  loading?: boolean
}
```

## Notas de Implementação

- Loading state substitui conteúdo por spinner
- Focus ring deve ser visível para acessibilidade
- Hover state não aparece em disabled
```

**Quando criar:**
- Ao extrair novo componente do Figma
- Ao atualizar componente existente no Figma

**Como usar:**
- Consultar antes de implementar componente
- Verificar todas as variantes esperadas
- Mapear tokens corretamente

---

### 2. `tokens/` - Tokens Base do Figma

**Propósito:** Armazenar tokens extraídos diretamente do Figma em formato JSON

**Estrutura:**
```
tokens/
├── foundation/          # Tokens de fundação
│   ├── tokens-colors.json
│   ├── tokens-spacing.json
│   ├── tokens-typography.json
│   └── tokens-radius.json
│
└── primitives/          # Tokens primitivos
    ├── tokens-colors.json
    ├── tokens-dimensions.json
    └── tokens-elevation.json
```

**Exemplo - tokens-colors.json:**
```json
{
  "color": {
    "brand": {
      "zeYellow": {
        "value": "#ffcc00",
        "type": "color"
      }
    },
    "neutral": {
      "black": {
        "value": "#000000",
        "type": "color"
      }
    }
  }
}
```

**Quando atualizar:**
- Ao sincronizar com Figma
- Ao adicionar novas cores/espaçamentos no design

**Como usar:**
- Scripts de validação consultam estes arquivos
- Desenvolvedores verificam valores originais do Figma
- Fonte de verdade para comparações

---

### 3. `learnings/` - Sistema de Aprendizado

**Propósito:** Documentar problemas encontrados, soluções aplicadas e lições aprendidas

**Estrutura:**
```
learnings/
├── README.md            # Índice de todos os learnings
└── DD-MM/               # Organizados por data (dia-mês)
    └── [categoria]_[resumo-do-problema].md
```

**Exemplo de Learning:**

`learnings/21-10/icons_nomenclature-validation.md`
```markdown
# 🔴 Icons - Validação de Nomenclatura

**Data:** 21/10/2025
**Categoria:** Icons / Design System
**Severidade:** Alta

## 📝 Problema

Uso de ícones com nomenclatura incorreta (`Closefilled`, `Starratingfilled`) que não existem nos exports.

## 🔍 Contexto

No arquivo `ButtonIcon.stories.tsx`, tentamos usar:
```tsx
iconName: 'Closefilled'  // ❌ Não existe
```

## ✅ Solução

1. Sempre validar ícones disponíveis em `components/icons/index.ts`
2. Nomenclatura correta: PascalCase + sufixo (`Closeoutlined`)

## 🎓 Lição Aprendida

**NUNCA assumir nomenclatura de ícones** - sempre verificar exports disponíveis

## 📂 Arquivos Afetados

- `components/ButtonIcon/ButtonIcon.stories.tsx`
- `components/icons/index.ts`

## 🔗 Referências

- Issue no GitHub: #123
- Documentação de ícones: components/icons/USAGE_GUIDE.md
```

**Quando criar:**
- Após resolver um problema não trivial
- Ao descobrir um padrão ou anti-padrão
- Ao encontrar comportamentos inesperados

**Como criar:**
```bash
# Use o comando /learning (se disponível)
/learning [descrição do problema resolvido]

# Ou crie manualmente:
_context/learnings/DD-MM/categoria_resumo.md
```

**Como consultar:**
```bash
# Por data (mais recentes)
ls -lt _context/learnings/

# Por palavra-chave
grep -r "ícone" _context/learnings/ --include="*.md"
```

**Benefícios:**
- ✅ Evita repetir erros
- ✅ Acelera onboarding de novos membros
- ✅ Documenta decisões de design/arquitetura
- ✅ Assistentes de IA aprendem com erros passados

---

### 4. `support-docs/` - Documentação Adicional

**Propósito:** Armazenar guias, propostas e documentação que não cabe em READMEs de componentes

**Quando criar:**
- Guias complexos de setup (ex: Code Connect)
- Propostas de refatoração
- Documentação de arquitetura
- Troubleshooting guides

**Quando NÃO criar:**
- ❌ Documentação de componentes (vai em `/components/ComponentName/`)
- ❌ Regras de implementação (vai em `.cursor/rules/`)
- ❌ Especificações Figma (vai em `component_data/`)

**Exemplos Existentes:**
- `TOKENS_3_CAMADAS.md` - Guia completo da arquitetura de tokens
- `CODE_CONNECT_GUIA.md` - Como configurar Code Connect do Figma
- `REFACTORING_PROPOSAL.md` - Proposta de refatoração de tokens

---

## 💻 Implementação Prática

### Como Implementar um Novo Componente

#### Exemplo Completo: Implementando `Toggle`

**1. Consultar Especificação**
```bash
# Ler especificação
cat _context/component_data/Toggle-clean.md
```

**2. Consultar Regras**
```bash
# Workflow geral
cat .cursor/rules/main.mdc

# Arquitetura de tokens
cat .cursor/rules/015-ds-tokens-architecture.mdc

# Estrutura de componentes
cat .cursor/rules/011-ds-component-structure.mdc
```

**3. Adicionar Tokens**

```typescript
// tokens.ts

// Verificar se pode reutilizar tokens existentes
// Toggle pode reutilizar cores do Checkbox!

export const tokens = {
  // ... tokens existentes

  toggle: {
    size: {
      small: {
        width: ref(primitive.size[36]),
        height: ref(primitive.size[20]),
        thumbSize: ref(primitive.size[16]),
      },
      medium: {
        width: ref(primitive.size[44]),
        height: ref(primitive.size[24]),
        thumbSize: ref(primitive.size[20]),
      },
    },

    state: {
      normal: {
        unchecked: {
          bg: ref(semantic.color.interactive.default),
          thumbColor: ref(semantic.color.surface.primary),
        },
        checked: {
          bg: ref(semantic.color.brand.primary),  // ← Reutiliza
          thumbColor: ref(semantic.color.surface.primary),
        }
      },

      error: {
        unchecked: {
          bg: ref(semantic.color.feedback.error),  // ← Reutiliza do Checkbox
        }
      }
    }
  }
} as const
```

**4. Implementar Componente**

```typescript
// components/Toggle/Toggle.tsx

import React, { useState } from 'react'
import { styled } from 'tamagui'
import { tokens } from '../../tokens'

export interface ToggleProps {
  size?: 'small' | 'medium'
  checked?: boolean
  defaultChecked?: boolean
  disabled?: boolean
  error?: boolean
  onChange?: (checked: boolean) => void
}

const StyledToggleTrack = styled('button', {
  position: 'relative',
  borderRadius: tokens.radius.round,
  transition: 'all 0.2s',
  cursor: 'pointer',
  border: 'none',

  variants: {
    size: {
      small: {
        width: tokens.toggle.size.small.width,
        height: tokens.toggle.size.small.height,
      },
      medium: {
        width: tokens.toggle.size.medium.width,
        height: tokens.toggle.size.medium.height,
      },
    },

    checked: {
      true: {
        backgroundColor: tokens.toggle.state.normal.checked.bg,
      },
      false: {
        backgroundColor: tokens.toggle.state.normal.unchecked.bg,
      },
    },

    error: {
      true: {
        backgroundColor: tokens.toggle.state.error.unchecked.bg,
      },
    },

    disabled: {
      true: {
        opacity: 0.4,
        cursor: 'not-allowed',
      },
    },
  },

  defaultVariants: {
    size: 'medium',
    checked: false,
  },
})

const StyledToggleThumb = styled('div', {
  position: 'absolute',
  borderRadius: tokens.radius.round,
  backgroundColor: tokens.toggle.state.normal.unchecked.thumbColor,
  transition: 'all 0.2s',

  variants: {
    size: {
      small: {
        width: tokens.toggle.size.small.thumbSize,
        height: tokens.toggle.size.small.thumbSize,
      },
      medium: {
        width: tokens.toggle.size.medium.thumbSize,
        height: tokens.toggle.size.medium.thumbSize,
      },
    },

    checked: {
      true: {},
      false: {},
    },
  },
})

export const Toggle: React.FC<ToggleProps> = ({
  size = 'medium',
  checked: controlledChecked,
  defaultChecked = false,
  disabled = false,
  error = false,
  onChange,
}) => {
  const [internalChecked, setInternalChecked] = useState(defaultChecked)

  const checked = controlledChecked !== undefined
    ? controlledChecked
    : internalChecked

  const handleToggle = () => {
    if (disabled) return

    const newChecked = !checked

    if (controlledChecked === undefined) {
      setInternalChecked(newChecked)
    }

    onChange?.(newChecked)
  }

  return (
    <StyledToggleTrack
      size={size}
      checked={checked}
      error={error}
      disabled={disabled}
      onClick={handleToggle}
      role="switch"
      aria-checked={checked}
      aria-disabled={disabled}
    >
      <StyledToggleThumb
        size={size}
        checked={checked}
        style={{
          transform: checked
            ? `translateX(${size === 'small' ? '16px' : '20px'})`
            : 'translateX(2px)',
        }}
      />
    </StyledToggleTrack>
  )
}
```

**5. Criar Stories**

```typescript
// components/Toggle/Toggle.stories.tsx

import type { Meta, StoryObj } from '@storybook/react'
import { Toggle } from './Toggle'

const meta: Meta<typeof Toggle> = {
  title: 'Components/Toggle',
  component: Toggle,
  argTypes: {
    size: {
      control: 'select',
      options: ['small', 'medium'],
    },
  },
}

export default meta
type Story = StoryObj<typeof Toggle>

export const Interactive: Story = {
  args: {
    size: 'medium',
  },
}

export const AllSizes: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: 16, alignItems: 'center' }}>
      <Toggle size="small" />
      <Toggle size="medium" />
    </div>
  ),
}

export const Checked: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: 16 }}>
      <Toggle checked={false} />
      <Toggle checked={true} />
    </div>
  ),
}

export const States: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: 16 }}>
      <Toggle />
      <Toggle disabled />
      <Toggle error />
      <Toggle checked disabled />
    </div>
  ),
}
```

**6. Documentação (README.md e QUICK_START.md)**

Seguir template da seção "Workflow de Desenvolvimento"

**7. Export**

```typescript
// components/Toggle/index.ts
export { Toggle } from './Toggle'
export type { ToggleProps } from './Toggle'
```

---

## 🛠️ Stack Tecnológica

### Core

- **React** 18.2.0 - Biblioteca UI
- **React Native** 0.74.5 - Framework mobile
- **TypeScript** 5.5.0 - Type safety
- **Tamagui** 1.112.0 - UI primitives e styling cross-platform

### Desenvolvimento

- **Storybook** 8.3.0 - Documentação interativa
  - `@storybook/react-native` - Storybook on-device
  - `@storybook/react-vite` - Storybook web
- **Expo** 51.0.0 - Tooling React Native
- **Vite** 5.4.0 - Build tool (web)

### Design System

- **Figma Code Connect** 1.3.7 - Sincronização Figma ↔ Código
- **Figma Tokens** - Extração de tokens
- **Style Dictionary** (opcional) - Transformação de tokens

### Qualidade

- **ESLint** - Linting
- **Prettier** - Formatação
- **TypeScript** - Type checking

### Motivo das Escolhas

#### Por que Tamagui?

1. **Cross-Platform Real**: Mesmo código roda em Web, iOS e Android
2. **Performance**: Otimizado para React Native
3. **Type-Safe**: TypeScript first-class
4. **Variants System**: Sistema de variantes poderoso
5. **Design Tokens**: Suporte nativo a tokens

#### Por que Storybook?

1. **Desenvolvimento Isolado**: Testar componentes independentemente
2. **Documentação Viva**: Stories servem como documentação
3. **Visual Testing**: Validar visualmente todas as variantes
4. **On-Device Support**: Testar no device real

#### Por que Figma Code Connect?

1. **Sincronização Bidirecional**: Design ↔ Código
2. **Single Source of Truth**: Figma como fonte de verdade
3. **Developer Experience**: Desenvolvedores veem código correto no Figma
4. **Manutenção Facilitada**: Atualização automática

---

## 🎨 Integração com Figma

### Code Connect

O Figma Code Connect permite sincronização bidirecional entre design e código.

#### Setup

```bash
# 1. Instalar pacote (já instalado)
yarn add @figma/code-connect

# 2. Autenticar
yarn figma:auth

# 3. Criar arquivo .figma.tsx
components/Button/Button.figma.tsx
```

#### Implementação

```typescript
// components/Button/Button.figma.tsx

import { figma } from '@figma/code-connect'
import { Button } from './Button'

figma.connect(
  Button,
  'https://www.figma.com/design/FILE_ID?node-id=NODE_ID',
  {
    props: {
      // Mapear variantes do Figma para props
      variant: figma.enum('Variant', {
        'Primary': 'primary',
        'Secondary': 'secondary',
        'Ghost': 'ghost',
        'Destructive': 'destructive',
      }),

      size: figma.enum('Size', {
        'Small': 'small',
        'Medium': 'medium',
        'Large': 'large',
      }),

      disabled: figma.boolean('Disabled'),
      loading: figma.boolean('Loading'),

      children: figma.textContent('Label'),
    },

    example: (props) => (
      <Button
        variant={props.variant}
        size={props.size}
        disabled={props.disabled}
        loading={props.loading}
      >
        {props.children}
      </Button>
    ),
  }
)
```

#### Publicar

```bash
# Publicar todas as conexões
yarn figma:publish

# Dry run (testar antes)
yarn figma:publish:dry

# Publicar componente específico
yarn figma:publish:button
```

#### Resultado

Designers veem no Figma Dev Mode:
- Código React correto
- Props mapeadas
- Exemplos de uso
- Link para documentação

---

## 🎁 Benefícios e Vantagens

### Para o Time de Design

- ✅ **Single Source of Truth**: Figma é a fonte de verdade
- ✅ **Validação Automática**: Tokens validados contra o Figma
- ✅ **Feedback Rápido**: Code Connect mostra implementação real
- ✅ **Rastreabilidade**: Cada valor rastreável até o Figma

### Para Desenvolvedores

- ✅ **Contexto Rico**: Toda informação em `_context/`
- ✅ **Regras Claras**: `.cursor/rules/` define padrões
- ✅ **Zero Ambiguidade**: Especificações estruturadas
- ✅ **Reutilização Fácil**: Sistema de tokens em 3 camadas
- ✅ **Documentação Viva**: Storybook sempre atualizado

### Para Assistentes de IA

- ✅ **Estrutura Compreensível**: Context Directory auto-explicativo
- ✅ **Regras Executáveis**: Conseguem seguir `.mdc` files
- ✅ **Exemplos Claros**: Componentes existentes como referência
- ✅ **Learnings Disponíveis**: Aprendem com erros passados
- ✅ **Validação Automática**: Scripts de validação guiam implementação

### Para a Organização

- ✅ **Escalabilidade**: Fácil adicionar novos componentes
- ✅ **Manutenibilidade**: Fonte única de verdade
- ✅ **Consistência**: Tokens centralizados
- ✅ **Onboarding Rápido**: Documentação clara e estruturada
- ✅ **Qualidade**: Padrões enforçados por regras

### Comparação

| Aspecto | Design System Tradicional | Context Driven DS |
|---------|--------------------------|-------------------|
| **Documentação** | Manual, desatualizada | Automática, viva |
| **Sincronização Design** | Manual, demorada | Automática (Code Connect) |
| **Decisões** | Implícitas | Explícitas e documentadas |
| **Tokens** | Espalhados, duplicados | Centralizados, 3 camadas |
| **AI Support** | Limitado | Nativo |
| **Escalabilidade** | Difícil | Fácil |
| **Onboarding** | Semanas | Dias |

---

## 📚 Exemplos Práticos

### Exemplo 1: Reutilização de Tokens

**Problema:** Implementar RadioButton que usa cores similares ao Checkbox

**Solução Context Driven:**

```typescript
// 1. Consultar especificação
// _context/component_data/RadioButton-clean.md mostra:
// "Cores idênticas ao Checkbox"

// 2. Verificar tokens existentes
// tokens.ts já tem semantic.color.* do Checkbox

// 3. Reutilizar!
export const tokens = {
  radioButton: {
    state: {
      normal: {
        enabled: {
          // ✅ Reutiliza tokens semânticos existentes
          textColor: ref(semantic.color.text.primary),
          borderColor: ref(semantic.color.interactive.default),
        }
      },
      error: {
        enabled: {
          // ✅ Reutiliza feedback do Checkbox
          textColor: ref(semantic.color.feedback.errorStrong),
          borderColor: ref(semantic.color.feedback.error),
        }
      }
    }
  }
}

// Resultado: 100% reutilização, zero duplicação
```

### Exemplo 2: Implementação Guiada por Regras

**Problema:** Implementar novo componente InputField

**Solução Context Driven:**

```bash
# 1. Ler workflow
cat .cursor/rules/main.mdc

# 2. Ler especificação
cat _context/component_data/InputField-clean.md

# 3. Consultar regras específicas
cat .cursor/rules/011-ds-component-structure.mdc  # Estrutura
cat .cursor/rules/015-ds-tokens-architecture.mdc  # Tokens

# 4. Seguir checklist do main.mdc
# ✅ Tokens adicionados
# ✅ Componente implementado
# ✅ Stories criadas
# ✅ Documentação escrita
# ✅ Export configurado

# 5. Validar
yarn tokens:validate
yarn storybook:web
```

### Exemplo 3: Aprendizado com Learnings

**Problema:** Ícones com nomenclatura errada

**Solução Context Driven:**

```bash
# 1. Consultar learnings
cat _context/learnings/21-10/icons_nomenclature-validation.md

# Aprende:
# ❌ Não usar: 'Closefilled'
# ✅ Usar: 'Closeoutlined'
# 📝 Sempre verificar: components/icons/index.ts

# 2. Validar antes de usar
grep "Closeoutlined" components/icons/index.ts
# ✅ Encontrado!

# 3. Usar com confiança
<Icon name="Closeoutlined" />
```

### Exemplo 4: Mudança de Tema (Dark Mode)

**Problema:** Implementar dark mode

**Solução Context Driven:**

Graças ao sistema de 3 camadas, basta criar novos tokens semânticos:

```typescript
// Light Theme (atual)
const semanticLight = {
  color: {
    text: {
      primary: ref(primitive.color.gray800),    // Texto escuro
    },
    surface: {
      primary: ref(primitive.color.white),      // Fundo claro
    }
  }
}

// Dark Theme (novo)
const semanticDark = {
  color: {
    text: {
      primary: ref(primitive.color.white),      // Texto claro
    },
    surface: {
      primary: ref(primitive.color.gray900),    // Fundo escuro
    }
  }
}

// Component tokens NÃO MUDAM!
// Todos continuam referenciando semantic.*
export const tokens = {
  button: {
    variant: {
      primary: {
        normal: {
          // Sempre referencia semantic (funciona em ambos os temas!)
          bg: ref(semantic.color.brand.primary),
          color: ref(semantic.color.text.onBrand),
        }
      }
    }
  }
}
```

---

## 👥 Guia de Contribuição

### Para Novos Membros

#### 1. Entendimento Inicial

**Ler nesta ordem:**
1. Este documento (`CONTEXT_DRIVEN_DESIGN_SYSTEM.md`)
2. `.cursor/rules/main.mdc` - Workflow geral
3. `.cursor/rules/015-ds-tokens-architecture.mdc` - Arquitetura de tokens
4. `_context/support-docs/TOKENS_3_CAMADAS.md` - Guia visual de tokens

**Explorar exemplos:**
- `components/Button/` - Componente base
- `components/Checkbox/` - Componente com 108 variantes
- `components/RadioButton/` - Exemplo de reutilização

#### 2. Primeiro Componente

**Escolha um componente simples:**
- Tag
- Badge
- Avatar
- Divider

**Siga o workflow:**
1. Ler especificação em `_context/component_data/`
2. Adicionar tokens (verificar reutilização!)
3. Implementar componente
4. Criar stories
5. Escrever documentação
6. Solicitar review

#### 3. Checklist de Review

Antes de abrir PR:
- [ ] Li a especificação completa
- [ ] Verifiquei reutilização de tokens
- [ ] Respeitei arquitetura de 3 camadas
- [ ] Implementei todas as variantes
- [ ] Criei todas as stories obrigatórias
- [ ] Escrevi README.md completo
- [ ] Escrevi QUICK_START.md
- [ ] Sem erros de lint
- [ ] Storybook funciona
- [ ] Acessibilidade testada

### Para Contribuidores Experientes

#### Adicionando Novos Padrões

Se descobrir um novo padrão ou best practice:

1. **Documentar como Learning**
   ```bash
   _context/learnings/DD-MM/categoria_resumo.md
   ```

2. **Atualizar Regras**
   ```bash
   .cursor/rules/0XX-nome-relevante.mdc
   ```

3. **Atualizar este Documento**
   Se for um conceito central do CDDS

#### Refactoring

Antes de refatorar:
1. Criar proposta em `_context/support-docs/`
2. Discutir com o time
3. Documentar decisões
4. Executar refactoring
5. Atualizar documentação

### Convenções de Código

#### Commits

```bash
# Formato
<tipo>: <descrição curta>

<corpo opcional>

# Tipos
feat: nova feature
fix: correção de bug
refactor: refatoração
docs: documentação
style: formatação
test: testes
chore: tarefas gerais

# Exemplos
feat: add Toggle component with all variants
fix: Button loading state not showing spinner
docs: update TOKENS_3_CAMADAS.md with examples
refactor: extract semantic tokens from Button
```

#### Pull Requests

```markdown
## Descrição
[Descrição do que foi feito]

## Tipo de Mudança
- [ ] Nova feature
- [ ] Bug fix
- [ ] Refactoring
- [ ] Documentação

## Checklist
- [ ] Especificação lida
- [ ] Tokens adicionados (verificada reutilização)
- [ ] Componente implementado
- [ ] Stories criadas
- [ ] Documentação escrita
- [ ] Testes passando
- [ ] Storybook funciona
- [ ] Acessibilidade verificada

## Screenshots
[Screenshots do Storybook]

## Notas
[Notas adicionais]
```

---

## 🎯 Conclusão

O **Context Driven Design System** representa uma evolução na forma de construir e manter Design Systems. Ao colocar o **contexto como fonte de verdade** e implementar uma **arquitetura em 3 camadas de tokens**, criamos um sistema:

- ✅ **Escalável**: Fácil adicionar novos componentes
- ✅ **Manutenível**: Fonte única de verdade
- ✅ **Consistente**: Decisões centralizadas
- ✅ **Documentado**: Contexto estruturado
- ✅ **AI-Friendly**: Assistentes conseguem implementar corretamente
- ✅ **Sincronizado**: Design e código sempre alinhados

### Próximos Passos

1. **Expandir Semantic Tokens**: Adicionar mais contextos (marketing, onboarding, etc)
2. **Implementar Dark Theme**: Aproveitar a camada semântica
3. **Automatizar Validações**: Scripts que verificam conformidade
4. **Ampliar Code Connect**: Conectar todos os componentes
5. **Documentar Patterns**: Patterns de composição de componentes

### Recursos

- **Documentação Interna**: `.cursor/rules/` e `_context/support-docs/`
- **Exemplos**: `components/Button/`, `components/Checkbox/`
- **Storybook**: `yarn storybook:web`
- **Validação de Tokens**: `yarn tokens:validate`

---

**Feito com ❤️ pelo time DSZé**
**Data:** 09/12/2025
**Versão:** 1.0
