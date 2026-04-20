# CLAUDE.md — 44dev Landing Page
> Guia de contexto, decisões de design e padrões técnicos para o agente de IA

---

## 🧠 Identidade do Projeto

**Projeto:** Landing Page institucional da **44dev**
**Objetivo:** Converter visitantes em leads qualificados por meio de uma experiência visual de alto impacto — posicionando a 44dev como referência em transformação digital, IA e desenvolvimento lean.
**Stack:** HTML5 + CSS3 + Vanilla JS (sem frameworks — máxima performance, zero dependências desnecessárias)
**Entregável:** Arquivo único `index.html` totalmente funcional e autocontido

---

## 🎨 Identidade Visual (Design System)

### Paleta de Cores (CSS Custom Properties)
```css
--color-bg:           #0D0D0F;   /* Deep Charcoal — fundo principal */
--color-bg-surface:   #13131A;   /* Superfície de cards e seções */
--color-bg-glass:     rgba(255,255,255,0.04); /* Glassmorphism base */
--color-violet:       #7B2FFF;   /* Electric Violet — cor de marca */
--color-violet-glow:  rgba(123,47,255,0.3);   /* Glow para borders/sombras */
--color-cyan:         #00F5FF;   /* Cyan Neon — detalhes e destaques */
--color-cyan-glow:    rgba(0,245,255,0.2);
--color-text-primary: #F0F0F5;   /* Texto primário */
--color-text-muted:   #8A8A9A;   /* Texto secundário */
--color-border:       rgba(123,47,255,0.15); /* Bordas sutis */
```

### Tipografia
- **Display/Hero:** `Syne` (Google Fonts) — Peso 700/800 — geométrica, robusta, única
- **Body/UI:** `DM Sans` (Google Fonts) — Peso 300/400/500 — clean e legível
- **Código/Detalhe:** `JetBrains Mono` — para badges técnicos e snippets

### Escala Tipográfica
```
--text-xs:   0.75rem    (12px)
--text-sm:   0.875rem   (14px)
--text-base: 1rem        (16px)   ← base de legibilidade
--text-lg:   1.25rem    (20px)
--text-xl:   1.5rem     (24px)
--text-2xl:  2rem        (32px)
--text-3xl:  3rem        (48px)
--text-hero: clamp(3rem, 7vw, 6rem) ← fluido e responsivo
```

### Spacing System (8px base)
```
--space-1: 8px    --space-2: 16px   --space-3: 24px
--space-4: 32px   --space-6: 48px   --space-8: 64px
--space-12: 96px  --space-16: 128px
```

---

## 🏗️ Arquitetura de Seções

### 1. `<nav>` — Navbar Sticky Minimalista
- Logo "44dev" + links âncora + CTA "Fale Conosco"
- Backdrop blur ao scrollar (`scroll-triggered`)
- Sem menu hamburguer visual pesado — ícone SVG elegante em mobile

### 2. `#hero` — Hero Section
- **Background:** Gradiente mesh animado em CSS (`conic-gradient` + `radial-gradient`)
- **Canvas:** Malha 3D de pontos conectados com parallax no mouse (Canvas API 2D)
- **Título:** `clamp()` fluido + `gradient text` Violet → Cyan
- **CTA Principal:** Botão com efeito magnético (JS `mousemove`)
- **Sub-headline:** Tipografia fina com `letter-spacing` generoso

### 3. `#servicos` — Bento Grid de Serviços
- Layout: CSS Grid com `grid-template-areas` irregulares (bento)
- Cards com Glassmorphism: `backdrop-filter: blur(12px)` + borda sutil
- 3 serviços: Landing Pages · Agentes de IA · Sistemas Lean
- Ícones: SVG inline custom (sem biblioteca externa)
- Hover: float animado (`transform: translateY`) + glow de borda

### 4. `#sobre` — Quem Somos
- Layout assimétrico — texto à esquerda, elemento visual abstrato à direita
- Tipografia de autoridade: números grandes, frases curtas e diretas
- Stats animados ao entrar no viewport (Intersection Observer)

### 5. `#contato` — Formulário Flutuante
- Card com glassmorphism flutuante (box-shadow em camadas)
- Campos com label animado (floating label pattern)
- Botão de envio com loader state e feedback visual
- Sem dependências de formulário externas

### 6. `<footer>` — Footer Minimalista
- Logo + links legais + "@44dev todos os direitos reservados"

---

## ⚡ Padrões de Animação

### Princípios
- **Duração:** 150ms (micro) → 400ms (transições) → 800ms (reveals)
- **Easing:** `cubic-bezier(0.16, 1, 0.3, 1)` — suave e rápida (spring feel)
- **Acessibilidade:** Todos os keyframes respeitam `@media (prefers-reduced-motion: reduce)`

### Animações Implementadas
```
1. hero-mesh-parallax     → Canvas + mousemove listener
2. reveal-on-scroll       → Intersection Observer API (threshold: 0.15)
3. float-card             → CSS keyframe translateY(-6px) infinito
4. magnetic-button        → JS mousemove + transform translate
5. gradient-text-shimmer  → CSS animation background-position
6. border-glow-pulse      → CSS keyframe box-shadow
7. counter-up             → JS requestAnimationFrame ao entrar no viewport
8. navbar-blur-scroll     → JS scroll listener + class toggle
```

### Reveal Pattern (JS)
```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(el => {
    if (el.isIntersecting) {
      el.target.classList.add('revealed');
      observer.unobserve(el.target); // once only
    }
  });
}, { threshold: 0.15, rootMargin: '0px 0px -50px 0px' });

document.querySelectorAll('[data-reveal]').forEach(el => observer.observe(el));
```

---

## 🔧 Padrões Técnicos

### Performance
- Fontes carregadas com `preconnect` + `font-display: swap`
- Canvas hero com `requestAnimationFrame` e `devicePixelRatio` correto
- Imagens: nenhuma — apenas SVG inline e CSS shapes
- CSS Critical acima do fold inline no `<head>`
- Scripts ao final do `<body>` ou com `defer`

### Responsividade (Mobile-First)
```
Base:   < 640px   (mobile portrait)
sm:     640px+    (mobile landscape / tablet pequeno)
md:     768px+    (tablet)
lg:     1024px+   (desktop)
xl:     1280px+   (desktop wide)
```
- Bento Grid colapsa para 1 coluna em mobile
- Hero mesh canvas reduz complexidade em mobile (`pointCount / 2`)
- Navbar transforma em drawer em < 768px

### Acessibilidade (WCAG AA)
- Contraste mínimo 4.5:1 para texto normal, 3:1 para texto grande
- Todos os botões/links com `aria-label` quando sem texto visível
- Focus rings visíveis (`outline: 2px solid var(--color-violet)`)
- `role` semânticos corretos (navigation, main, section)
- Form labels explícitos associados via `for`/`id`

---

## 📐 Glassmorphism Spec

```css
.glass-card {
  background: var(--color-bg-glass);
  backdrop-filter: blur(12px) saturate(150%);
  -webkit-backdrop-filter: blur(12px) saturate(150%);
  border: 1px solid var(--color-border);
  border-radius: 16px;
  box-shadow:
    0 0 0 1px rgba(123,47,255,0.1) inset,
    0 24px 48px rgba(0,0,0,0.4),
    0 0 32px var(--color-violet-glow);
}
```

---

## 🚫 Anti-Padrões Proibidos

- ❌ Fontes genéricas: Inter, Roboto, Arial, system-ui
- ❌ Gradientes roxo-em-branco (clichê de IA)
- ❌ Imagens de banco de dados / stock photos
- ❌ Emojis como ícones estruturais (usar SVG)
- ❌ Animações decorativas sem propósito (distração)
- ❌ Layout simétrico e previsível
- ❌ Botões sem estado de hover/focus/active/loading
- ❌ Scroll horizontal acidental

---

## 🛠️ Skills Ativas Neste Projeto

| Skill | Aplicação |
|-------|-----------|
| `frontend-design` | Direção estética, escolhas de tipografia, composição visual |
| `ui-ux-pro-max` | Bento grid, glassmorphism, acessibilidade, spacing system |
| `frontend-patterns` | Intersection Observer, Event delegation, Performance patterns |
| `ckmui-styling` | Design tokens CSS, dark mode, card system |
| `ckmdesign` | Identidade visual, paleta de cores, ícones SVG |

---

## 📋 Checklist de Qualidade (pré-entrega)

- [ ] Hero canvas roda sem travamentos (60fps) em mobile e desktop
- [ ] Todas as animações têm fallback para `prefers-reduced-motion`
- [ ] Contraste de texto verificado em todos os componentes
- [ ] Formulário de contato com validação e feedback visual
- [ ] Layout responsivo testado: 375px, 768px, 1280px, 1440px
- [ ] Nenhum scroll horizontal em mobile
- [ ] CTAs com cursor:pointer e area de toque >= 44px
- [ ] `<title>`, `<meta description>` e OG tags preenchidos
- [ ] `lang="pt-BR"` no `<html>`
- [ ] Sem erros de console