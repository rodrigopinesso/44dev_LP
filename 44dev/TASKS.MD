# TASK.md — 44dev Landing Page
> Plano de execução orientado a tarefas, com contexto técnico e critérios de aceite

---

## 🎯 Objetivo da Tarefa

Construir uma **Landing Page ultra-moderna e futurista para a 44dev** como um único arquivo HTML autocontido (`index.html`), sem dependências externas além de Google Fonts e nenhuma biblioteca JS de terceiros. A página deve converter visitantes em leads de forma elegante, posicionando a 44dev como autoridade máxima em tecnologia e transformação digital.

---

## 📦 Entregável

- **Arquivo:** `index.html`
- **Localização:** `/mnt/user-data/outputs/index.html`
- **Requisito:** Arquivo único (HTML + CSS + JS inline)
- **Fontes externas permitidas:** Google Fonts CDN (`Syne`, `DM Sans`, `JetBrains Mono`)

---

## 🗂️ Tarefas de Execução

### FASE 1 — Setup & Design Tokens

**T-01: Estrutura base HTML**
```
- DOCTYPE, lang="pt-BR", meta charset/viewport
- Open Graph tags (title, description, image placeholder)
- Google Fonts preconnect + @import
- <style> block com todos os CSS custom properties
- <body> vazia com estrutura semântica (nav, main, footer)
```
Critério de aceite: HTML válido, sem erros de console, fontes carregando.

**T-02: CSS Reset e Design Tokens**
```
- CSS reset moderno (box-sizing, margin, padding)
- Todas as --color-* variables
- Escala tipográfica com clamp()
- Spacing system (--space-*)
- Border-radius tokens
- Transition/easing tokens
```
Critério de aceite: Variables aplicadas, nenhum valor hardcoded nos componentes.

---

### FASE 2 — Navbar

**T-03: Navbar sticky com blur on scroll**
```
- Logo "44dev" com gradient text (violet → cyan)
- Links de navegação: Serviços · Sobre · Contato
- CTA button "Fale Conosco" com borda violet
- JS: adiciona classe .scrolled ao scroll > 50px
- CSS: .scrolled aplica backdrop-filter blur(16px) + border-bottom sutil
- Responsive: menu hamburguer SVG em < 768px com drawer animado
```
Critério de aceite: Navbar funcional em mobile e desktop, blur ativo ao scrollar.

---

### FASE 3 — Hero Section (Alta Complexidade)

**T-04: Background mesh canvas (parallax)**
```
- <canvas id="hero-mesh"> posicionado absolute full-width no hero
- JS: gerar N pontos aleatórios com velocidade própria
- Conectar pontos próximos com linhas (alpha baseada na distância)
- Points: cor --color-violet com opacity variável
- Lines: gradiente violet → cyan
- mousemove listener: offset leve nos pontos (parallax 0.02 factor)
- requestAnimationFrame loop contínuo
- devicePixelRatio para telas retina
- Mobile: reduzir pointCount pela metade
```
Critério de aceite: Animação fluida 60fps, sem memory leaks, parallax responsivo ao mouse.

**T-05: Hero content**
```
- Badge topo: "[ IA · DESIGN · CÓDIGO ]" com JetBrains Mono + borda cyan
- Título H1: "Transformação" em duas linhas com gradient text
- Sub-headline: frase de posicionamento (DM Sans light, letter-spacing 0.04em)
- CTA primário: "Iniciar Projeto" com efeito magnético (JS mousemove)
- CTA secundário: "Ver Serviços ↓" link âncora, estilo ghost
- Scroll indicator: seta animada pulsando para baixo
```
Critério de aceite: Tipografia impactante, CTAs com interatividade, gradient text visível.

**T-06: Efeito botão magnético**
```
JS: ao hover no botão CTA, calcular distância do mouse ao centro do botão
Aplicar transform: translate(dx * 0.3, dy * 0.3) suavizado
Ao mouseleave: reset com transition de spring
```
Critério de aceite: Botão "atrai" o mouse de forma elegante e sutil.

---

### FASE 4 — Seção de Serviços (Bento Grid)

**T-07: Bento Grid layout**
```
CSS Grid layout irregular:
- Desktop (>1024px): 3 colunas, alturas variadas
  [card-grande | card-medio] 
  [card-medio  | card-pequeno | card-info]
- Tablet (768-1024px): 2 colunas
- Mobile (<768px): 1 coluna

grid-template-areas com naming semântico
gap: var(--space-2)
```
Critério de aceite: Layout assimétrico correto em todos os breakpoints.

**T-08: Service Cards com Glassmorphism**
```
Cada card contém:
- Ícone SVG inline (único para cada serviço)
- Tag de categoria (JetBrains Mono, cyan)
- Título do serviço (Syne, bold)
- Descrição curta (DM Sans, muted)
- "→" link ou badge de feature

CSS glass-card spec conforme CLAUDE.md
Hover state: translateY(-8px) + box-shadow intensificado + borda cyan
CSS keyframe: float infinito sutil (translateY -4px, 3s ease-in-out)
```
Critério de aceite: 3 cards renderizados, glassmorphism visível, hover fluido.

**T-09: Ícones SVG dos serviços**
```
Serviço 1 — Landing Pages: ícone de cursor/conversão (traços clean)
Serviço 2 — Agentes de IA: ícone de rede neural abstrata
Serviço 3 — Sistemas Lean: ícone de fluxograma/engrenagem minimalista

Todos: stroke-based, cor currentColor, 48x48px, sem fill sólido
```
Critério de aceite: Ícones únicos, coerentes com o estilo, escaláveis.

---

### FASE 5 — Seção Quem Somos

**T-10: Layout assimétrico "Sobre"**
```
- Grid 2 colunas em desktop (60/40)
- Coluna esquerda: conteúdo textual de autoridade
- Coluna direita: elemento visual abstrato (CSS shapes + gradients)
- Headline: frase de manifesto (<h2> com gradient)
- Parágrafo: posicionamento técnico em 2-3 linhas
```
Critério de aceite: Layout quebra o padrão, visual distinto do hero.

**T-11: Stats animados com Intersection Observer**
```
3-4 números de impacto (ex: "98% satisfação", "3x conversão", "47+ projetos")
JS IntersectionObserver: ao entrar no viewport, animar counter-up
requestAnimationFrame: incremento smooth em 1200ms
Números grandes (text-3xl) com label descritivo pequeno abaixo
```
Critério de aceite: Números animam apenas ao entrar na viewport, não no load.

---

### FASE 6 — Seção de Contato

**T-12: Formulário flutuante glassmorphism**
```
Card centralizado com glassmorphism (conforme spec CLAUDE.md)
Floating label pattern nos inputs:
  - label inicialmente no placeholder
  - ao focus/fill: label sobe e reduz com CSS transition
Campos: Nome · E-mail · Mensagem (textarea)
Botão submit com estado de loading (spinner SVG inline)
Validação JS inline (required, email format)
Feedback visual: border cyan ao focus, vermelho ao erro
```
Critério de aceite: Formulário funcional, floating labels suaves, validação ativa.

**T-13: Elemento decorativo de fundo do contato**
```
Círculos com radial-gradient e blur posicionados absolutamente
Efeito de "glow" de fundo que sugere profundidade
Sem interferir na legibilidade do formulário
```
Critério de aceite: Seção tem atmosfera visual distinta das anteriores.

---

### FASE 7 — Footer e Polimento

**T-14: Footer minimalista**
```
- Logo 44dev pequeno + tagline em uma linha
- Links: Serviços · Sobre · Política de Privacidade
- Copyright com JetBrains Mono
- Linha separadora com gradient violet → transparent
```

**T-15: Reveal on Scroll global**
```
Aplicar data-reveal em todas as seções e elementos chave
CSS:
  [data-reveal] { opacity: 0; transform: translateY(24px); transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1); }
  [data-reveal].revealed { opacity: 1; transform: translateY(0); }
JS staggered: delay incremental para elementos em grupo (data-reveal-delay="100")
```
Critério de aceite: Página "constrói" suavemente conforme o scroll.

**T-16: Otimizações finais**
```
- prefers-reduced-motion: desativar todas as animações CSS + canvas motion
- Verificar contraste de todas as combinações texto/fundo
- Testar em 375px (iPhone SE), 768px, 1280px, 1440px
- Validar HTML com W3C Validator (mentalmente)
- Remover console.log de debug
- Minificar nenhum (legibilidade > minificação neste contexto)
```

---

## 🎨 Seção de Conteúdo (Copywriting)

### Hero
```
Badge: [ TRANSFORMAÇÃO DIGITAL · IA · DESENVOLVIMENTO ]
H1: "Construímos o futuro
     da sua empresa."
Sub: "Da estratégia ao código — soluções de alto impacto para negócios que não aceitam mediocridade."
CTA1: "Iniciar Projeto →"
CTA2: "Ver Serviços"
```

### Serviços
```
S1 — Landing Pages de Alta Conversão
"Design que vende. Experiências que convertem visitantes em clientes com precisão cirúrgica."

S2 — Agentes de IA Personalizados
"Automação inteligente sob medida. Seus processos operando em piloto automático com IA de ponta."

S3 — Sistemas de Gestão Lean
"Menos ruído, mais resultado. Sistemas enxutos que eliminam o que não gera valor."
```

### Sobre
```
H2: "Código é nossa linguagem.
     Resultado é nossa métrica."

P: "Somos um estúdio de tecnologia obcecado por excelência técnica e impacto real. Cada projeto é tratado como produto — com estratégia, arquitetura e entrega sem desculpas."

Stats:
- 98%  → Taxa de satisfação
- 3x   → Média de aumento em conversão
- 47+  → Projetos entregues
- < 30 → Dias médios de entrega
```

### Contato
```
H2: "Pronto para
     transformar?"
Sub: "Nos conte seu projeto. Respondemos em menos de 24h."
```

---

## 📊 Dependências Externas Permitidas

| Recurso | URL | Motivo |
|---------|-----|--------|
| Google Fonts | `fonts.googleapis.com` | Tipografia — Syne, DM Sans, JetBrains Mono |

**Nenhuma outra dependência externa é permitida.**

---

## 🔍 Critérios de Aceite Globais

1. **Performance:** Page carrega abaixo de 2s em 3G simulado (sem assets externos além de fonts)
2. **Visual:** Impressão "WOW" imediata — distinta de qualquer template genérico
3. **Funcionalidade:** Formulário valida, smooth scroll funciona, navbar responde ao scroll
4. **Responsivo:** Perfeito em mobile (375px), tablet (768px) e desktop (1280px+)
5. **Acessibilidade:** Navegável por teclado, sem erros de contraste graves
6. **Código:** Organizado, comentado por seção, sem repetições desnecessárias

---

## 🚀 Ordem de Execução Recomendada

```
T-01 → T-02 → T-03           (Setup + Navbar)
T-04 → T-05 → T-06           (Hero: Canvas + Content + Magnético)
T-07 → T-08 → T-09           (Serviços: Grid + Cards + Ícones)
T-10 → T-11                  (Sobre: Layout + Stats)
T-12 → T-13                  (Contato: Form + Decorativo)
T-14 → T-15 → T-16           (Footer + Reveal + Polimento)
```

**Tempo estimado por fase:**
- Fase 1 (Setup): ~15 min
- Fase 2 (Navbar): ~15 min
- Fase 3 (Hero): ~30 min ← mais complexa
- Fase 4 (Serviços): ~25 min
- Fase 5 (Sobre): ~15 min
- Fase 6 (Contato): ~20 min
- Fase 7 (Polimento): ~15 min

**Total estimado: ~2h para uma execução cuidadosa**

---

## 📝 Notas para o Agente

1. **Nunca use placeholder text (Lorem Ipsum)** — todo o copy está definido neste arquivo.
2. **O canvas do hero é prioritário** — se tiver conflito de tempo, priorize-o sobre elementos decorativos secundários.
3. **Glassmorphism só funciona bem** sobre fundos com gradiente/cor visível atrás. Certifique-se de que o background do body tem textura suficiente.
4. **Os SVG icons devem ser inline** — não use image tags ou background-image para ícones.
5. **Teste o efeito magnético** — deve ser sutil (fator 0.3), não exagerado.
6. **Scroll suave:** adicione `scroll-behavior: smooth` no `:root` ou `html`.
7. **O arquivo final deve ser autocontido** — abrir o `index.html` no browser sem servidor deve funcionar perfeitamente.