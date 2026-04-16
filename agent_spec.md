# Agent Spec — Gerador de Landing Pages Mobile (Material 3)

## 1. Visão Geral

Agente de IA especializado na geração de landing pages mobile-first utilizando o design system **Material Design 3 (M3)** do Google. A partir de um briefing em linguagem natural, o agente produz código pronto para uso, respeitando as diretrizes de componentes, tokens de cor, tipografia e layout do M3.

---

## 2. Objetivo

Reduzir o tempo de criação de landing pages mobile de dias para minutos, garantindo consistência visual e acessibilidade por padrão, através de um agente que interpreta intenções de negócio e as traduz em interfaces M3.

---

## 3. Inputs do Agente

| Campo | Tipo | Descrição |
|---|---|---|
| `objetivo` | string | O que a landing page deve converter (ex: captação de leads, download de app) |
| `produto` | string | Nome e descrição curta do produto ou serviço |
| `publico_alvo` | string | Perfil do usuário final |
| `tom` | enum | `formal` \| `neutro` \| `descontraído` |
| `esquema_de_cor` | enum | `light` \| `dark` \| `system` |
| `cor_primaria` | hex (opcional) | Cor-semente para geração do esquema M3 via Material Theme Builder |
| `secoes` | array (opcional) | Seções desejadas: hero, features, testimonials, faq, cta, footer |
| `logo_url` | url (opcional) | URL da logo do cliente |

---

## 4. Outputs do Agente

```
/output
  ├── index.html          # Página completa, mobile-first
  ├── styles/
  │   ├── theme.css       # Tokens M3 gerados (CSS custom properties)
  │   └── components.css  # Estilos dos componentes M3
  ├── scripts/
  │   └── main.js         # Interações leves (ripple, scroll, menu)
  └── assets/
      └── icons/          # Material Symbols usados na página
```

---

## 5. Arquitetura do Agente

```
┌─────────────────────────────────────────────────────────┐
│                     ORQUESTRADOR                        │
│  Recebe briefing → planeja seções → coordena sub-agentes│
└────────────────┬────────────────────────────────────────┘
                 │
    ┌────────────┼────────────┐
    ▼            ▼            ▼
┌────────┐  ┌────────┐  ┌──────────┐
│ Theme  │  │Layout  │  │ Content  │
│ Agent  │  │ Agent  │  │  Agent   │
└────────┘  └────────┘  └──────────┘
    │            │            │
    ▼            ▼            ▼
┌────────┐  ┌────────┐  ┌──────────┐
│Tokens  │  │  HTML  │  │  Copy /  │
│CSS M3  │  │Sections│  │Microcopy │
└────────┘  └────────┘  └──────────┘
                 │
                 ▼
         ┌──────────────┐
         │  Validator   │
         │ a11y + M3    │
         └──────────────┘
```

### 5.1 Sub-agentes

#### Theme Agent
- Consome a `cor_primaria` (ou gera uma cor padrão) e chama a **Material Theme Builder API**
- Gera os tokens CSS M3: `--md-sys-color-*`, `--md-sys-typescale-*`, `--md-sys-shape-*`
- Retorna o arquivo `theme.css`

#### Layout Agent
- Decide quais seções renderizar com base no `objetivo` e `secoes` informados
- Monta o HTML semântico usando componentes M3:
  - **Hero:** `TopAppBar` + `FAB` / `FilledButton` como CTA principal
  - **Features:** `Card` com `Icon` (Material Symbols)
  - **Testimonials:** `Card` variante outlined
  - **FAQ:** `List` com expansão via `NavigationDrawer` simplificado
  - **CTA:** `FilledButton` + `OutlinedButton`
  - **Footer:** `Divider` + links tipografados com `Label Large`

#### Content Agent
- Gera headline, subheadline, body copy e microcopy de botões
- Adapta o tom conforme `tom` e `publico_alvo`
- Segue boas práticas de copywriting para conversão mobile

#### Validator
- Checa contraste WCAG AA com base nos tokens gerados
- Valida uso correto de roles ARIA
- Alerta sobre componentes M3 usados fora das diretrizes

---

## 6. Componentes M3 Utilizados

| Componente M3 | Uso na Landing Page |
|---|---|
| `TopAppBar` (small) | Navegação fixa no topo |
| `FilledButton` | CTA principal |
| `OutlinedButton` | CTA secundário |
| `ElevatedCard` | Bloco de features |
| `OutlinedCard` | Depoimentos |
| `FAB` (extended) | Botão flutuante de conversão |
| `NavigationBar` | Menu inferior (se multi-seção) |
| `List` | FAQ expansível |
| `Divider` | Separação de seções |
| `ProgressIndicator` | Carregamento de imagens |
| `Snackbar` | Feedback de formulário |
| `TextField` (outlined) | Campo de captura de e-mail/lead |
| `Chip` (filter) | Tags de features |

---

## 7. Tokens e Tipografia M3

O agente usa exclusivamente as escalas tipográficas M3:

| Role | Uso |
|---|---|
| `Display Large` | Headline principal do Hero |
| `Headline Medium` | Títulos de seção |
| `Title Large` | Cards de feature |
| `Body Large` | Parágrafos e descrições |
| `Label Large` | Texto de botões |
| `Label Small` | Metadados e rodapé |

Fonte padrão: **Roboto** (M3 default). Alternativa configurável via variável `--md-ref-typeface-brand`.

---

## 8. Restrições e Diretrizes

- **Mobile-first obrigatório:** breakpoint base em `360px`, adaptações a partir de `600px`
- **Sem frameworks JS pesados:** vanilla JS + Web Components ou MDC-Web leve
- **Nenhum componente fora do M3:** nada de Bootstrap, Tailwind ou similares
- **Dark mode:** suporte obrigatório via `@media (prefers-color-scheme: dark)` usando tokens M3
- **Performance:** LCP < 2.5s, sem bloqueio de render no critical path

---

## 9. Fluxo de Execução

```
1. Usuário envia briefing
       │
2. Orquestrador valida inputs e define plano de seções
       │
3. Theme Agent gera theme.css com tokens M3
       │
4. Content Agent gera todos os textos por seção
       │
5. Layout Agent monta o HTML com componentes M3
       │
6. Validator audita acessibilidade e conformidade M3
       │
7. Agente entrega /output com relatório de validação
```

---

## 10. Exemplos de Briefing

**Exemplo 1 — App de finanças:**
```json
{
  "objetivo": "download do aplicativo",
  "produto": "FinTrack — controle financeiro pessoal",
  "publico_alvo": "jovens adultos de 20 a 35 anos",
  "tom": "descontraído",
  "esquema_de_cor": "system",
  "cor_primaria": "#1B6EF3",
  "secoes": ["hero", "features", "cta"]
}
```

**Exemplo 2 — Curso online:**
```json
{
  "objetivo": "captação de leads",
  "produto": "MBA Digital — Gestão e Tecnologia",
  "publico_alvo": "profissionais de 30 a 50 anos",
  "tom": "formal",
  "esquema_de_cor": "light",
  "cor_primaria": "#2E7D32",
  "secoes": ["hero", "features", "testimonials", "faq", "cta", "footer"]
}
```

---

## 11. Métricas de Sucesso

| Métrica | Meta |
|---|---|
| Tempo de geração | < 60 segundos |
| Conformidade M3 | 100% dos componentes dentro das diretrizes |
| Acessibilidade | WCAG 2.1 AA |
| Lighthouse Mobile | Performance ≥ 90, Accessibility ≥ 95 |
| Taxa de retrabalho humano | < 20% dos outputs gerados |

---

## 12. Tecnologias de Referência

- [Material Design 3 — Guidelines](https://m3.material.io/)
- [Material Web Components](https://github.com/material-components/material-web)
- [Material Theme Builder](https://m3.material.io/theme-builder)
- [Material Symbols](https://fonts.google.com/icons)
- [MDC-Web](https://github.com/material-components/material-components-web)
