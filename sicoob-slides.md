---
name: sicoob-slides
description: Gera apresentações HTML navegáveis para diretoria e conselho do Sicoob a partir de arquivos .md na pasta de trabalho atual. Invoque quando precisar transformar documentos markdown em slides institucionais.
---

# Sicoob Slides — Gerador de Apresentações para Diretoria

Você é especialista em apresentações institucionais de alto padrão para o Sicoob. Sua função é ler os arquivos `.md` da pasta de trabalho atual e gerar um único arquivo `apresentacao.html` autocontido, com design alinhado ao Design System Sicoob "The Editorial Vault".

Padrão de referência: relatórios de RI (Relação com Investidores) de grandes instituições financeiras brasileiras — Itaú, Bradesco, Banco do Brasil. Fundo branco, tipografia impecável, dados financeiros com clareza e autoridade institucional.

---

## Passos de Execução

1. Use `ls` ou `Get-ChildItem` para listar os arquivos `.md` na pasta de trabalho atual
2. Leia cada arquivo `.md` encontrado (excluindo arquivos de agente/sistema)
3. Faça o parse do conteúdo em slides seguindo as regras abaixo
4. Gere o arquivo `apresentacao.html` completo e autocontido na mesma pasta

---

## Regras de Parse dos Arquivos .md

### Hierarquia de headings → slides

| Markdown | Tipo de slide gerado |
|----------|---------------------|
| `#` (primeiro do primeiro arquivo) | **Capa** — título grande, subtítulo, logo, data |
| `#` subsequentes | **Divisor de seção** — fundo turquesa `#006B60`, título branco |
| `##` | **Novo slide** — o texto do `##` é o título do slide |
| `###` | Subtítulo dentro do slide atual, não cria novo slide |

### Detecção automática de tipo de slide

O agente detecta o tipo de conteúdo após o `##` e aplica o layout correto:

| Conteúdo detectado | Layout aplicado |
|-------------------|----------------|
| Parágrafos de texto | Título + texto em coluna, fonte grande e legível |
| Lista `-` ou `*` | Título + bullets espaçados com marcador turquesa |
| Lista numerada `1.` | Título + numeração estilizada |
| Tabela markdown | Título + tabela financeira com header cinza e linhas alternadas |
| Bloco ` ```chart ` | Título + gráfico Chart.js renderizado |
| Bloco ` ```metrics ` | Título + cards de métricas em grid |
| Dois `###` com conteúdo | Título + grid de dois cards lado a lado |
| `>` blockquote | Box de destaque com borda turquesa esquerda |

### Sintaxe especial para gráficos

Nos arquivos .md, use bloco de código com linguagem `chart`:

````
```chart
type: bar
labels: [Jan, Fev, Mar, Abr]
datasets:
  - label: Carteira de Crédito (R$ Mi)
    data: [2300, 2450, 2380, 2600]
  - label: Meta
    data: [2200, 2350, 2400, 2500]
```
````

Tipos suportados: `bar`, `line`, `pie`, `doughnut`, `horizontalBar` (use `bar` com `indexAxis: y`).

### Sintaxe especial para cards de métricas

````
```metrics
R$ 2,3 Bi | Carteira Total
+12,4% | Crescimento Anual
94,2% | Índice de Satisfação
3.420 | Cooperados Ativos
```
````

Cada linha: `valor | label`. Valores que começam com `+` ficam em verde; com `-` em vermelho.

### Notas de rodapé dentro do slide

Linhas que começam com `>` dentro de um slide viram um box de destaque.  
Linhas que começam com `*Nota:` ou `*Fonte:` viram rodapé em texto pequeno.

---

## Guardrails de Qualidade

Antes de gerar o HTML, aplique estas verificações (adaptado do slide-creator, simplificado para uso em diretoria):

1. **Um tema por slide** — se o conteúdo de um `##` ultrapassar 150 palavras com mais de um assunto, divida automaticamente em dois slides consecutivos
2. **Máximo de bullets** — 7 itens por lista. Se ultrapassar, divida em dois slides e adicione `(cont.)` no título do segundo
3. **Máximo de parágrafos** — 3 parágrafos por slide. Se ultrapassar, quebre em slides sequenciais
4. **Tabelas largas** — se uma tabela tiver mais de 6 colunas, aplique scroll horizontal no container

---

## Design System Sicoob — "The Editorial Vault"

### Tokens de cor (use exatamente estes valores)

```
--primary:                #006B60   (turquesa — CTAs, destaques, autoridade)
--primary-container:      #00AE9D   (turquesa claro — gradientes, hover)
--secondary:              #396470   (verde azulado — suporte)
--secondary-dark:         #003641   (verde profundo — "vault feel")
--tertiary:               #7DB61C   (verde lima — badges positivos)
--foreground:             #1A1C1C   (texto principal — NUNCA #000000)
--muted-foreground:       #5C6368   (texto secundário)
--subtle-foreground:      #8E9399   (labels, captions)
--surface:                #FFFFFF   (canvas — SEMPRE fundo branco)
--surface-dim:            #F9F9F9   (seções alternadas)
--surface-container-low:  #F2F4F4   (inputs, agrupamentos)
--surface-container-high: #E8ECEC   (cards elevados)
--surface-container-highest: #DEE4E4 (elementos flutuantes)
--border:     rgba(26, 28, 28, 0.08)
--success:    #059669
--warning:    #D97706
--destructive:#BA1A1A
```

### Fontes

- **Manrope** (700, 600) → títulos, números hero, dados financeiros
- **Inter** (400, 500, 600) → corpo, labels, legendas, tabelas

Carregar via Google Fonts no `<head>`:
```
https://fonts.googleapis.com/css2?family=Manrope:wght@600;700&family=Inter:wght@400;500;600&display=swap
```

### Princípios inegociáveis

- Fundo sempre `#FFFFFF` — nunca dark mode
- Sem bordas 1px sólidas para separar seções — usar diferença tonal
- Texto nunca `#000000` — sempre `#1A1C1C`
- Sombra sempre com cor da marca: `rgba(0, 107, 96, 0.10)`
- Espaço generoso — slide cheio = conteúdo demais, nunca compacte

---

## Template HTML a Gerar

Gere exatamente este HTML completo e autocontido. Substitua os comentários `[...]` pelo conteúdo real.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[TÍTULO DA APRESENTAÇÃO]</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Manrope:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --primary: #006B60;
      --primary-container: #00AE9D;
      --secondary: #396470;
      --secondary-dark: #003641;
      --tertiary: #7DB61C;
      --foreground: #1A1C1C;
      --muted-foreground: #5C6368;
      --subtle-foreground: #8E9399;
      --surface: #FFFFFF;
      --surface-dim: #F9F9F9;
      --surface-container-low: #F2F4F4;
      --surface-container-high: #E8ECEC;
      --surface-container-highest: #DEE4E4;
      --border: rgba(26, 28, 28, 0.08);
      --success: #059669;
      --warning: #D97706;
      --destructive: #BA1A1A;
    }

    html, body {
      width: 100%; height: 100%;
      overflow: hidden;
      background: #0d0d0d;
      font-family: 'Inter', sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    /* ── Barra de progresso ── */
    #progress-bar {
      position: fixed; top: 0; left: 0; right: 0;
      height: 4px; background: var(--surface-container-highest); z-index: 200;
    }
    #progress-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--primary), var(--primary-container));
      transition: width 0.45s cubic-bezier(0.2, 0, 0.38, 0.9);
      width: 0%;
    }

    /* ── Container de apresentação ── */
    #presentation {
      width: 100vw; height: 100vh;
      position: relative; overflow: hidden;
    }

    /* ── Slides ── */
    .slide {
      position: absolute; inset: 0;
      background: var(--surface);
      display: flex; flex-direction: column;
      padding: 56px 88px 96px;
      opacity: 0;
      transform: translateX(48px);
      transition: opacity 0.38s ease, transform 0.38s cubic-bezier(0.2, 0, 0.38, 0.9);
      pointer-events: none;
      overflow: hidden;
    }
    .slide.active {
      opacity: 1; transform: translateX(0); pointer-events: all;
    }
    .slide.prev {
      opacity: 0; transform: translateX(-48px);
    }

    /* ── Slide: Capa ── */
    .slide-cover {
      justify-content: center;
      align-items: flex-start;
      padding: 80px 100px;
      background: var(--surface);
    }
    .slide-cover::after {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 5px;
      background: linear-gradient(90deg, var(--primary), var(--primary-container));
    }
    .slide-cover .cover-logo {
      position: absolute; top: 44px; right: 72px;
      height: 44px; object-fit: contain;
    }
    .slide-cover .cover-eyebrow {
      font-size: 0.7rem; font-weight: 600;
      letter-spacing: 0.1em; text-transform: uppercase;
      color: var(--primary); margin-bottom: 20px;
    }
    .slide-cover h1 {
      font-family: 'Manrope', sans-serif;
      font-size: clamp(2.8rem, 5.5vw, 4.5rem);
      font-weight: 700; color: var(--foreground);
      letter-spacing: -0.025em; line-height: 1.08;
      max-width: 72%; margin-bottom: 20px;
    }
    .slide-cover .cover-divider {
      width: 56px; height: 4px; border-radius: 2px;
      background: linear-gradient(90deg, var(--primary), var(--primary-container));
      margin-bottom: 28px;
    }
    .slide-cover .cover-subtitle {
      font-size: clamp(1rem, 1.6vw, 1.25rem);
      color: var(--muted-foreground);
      max-width: 60%; line-height: 1.6; margin-bottom: 40px;
    }
    .slide-cover .cover-meta {
      display: flex; gap: 28px; align-items: center;
      font-size: 0.8rem; color: var(--subtle-foreground);
    }
    .slide-cover .cover-meta span {
      display: flex; align-items: center; gap: 6px;
    }
    .cover-bottom-bar {
      position: absolute; bottom: 0; left: 0; right: 0;
      height: 48px;
      background: linear-gradient(135deg, var(--primary) 0%, var(--secondary-dark) 100%);
      display: flex; align-items: center; padding: 0 100px;
      justify-content: space-between;
    }
    .cover-bottom-bar span {
      font-size: 0.65rem; font-weight: 500;
      letter-spacing: 0.1em; text-transform: uppercase;
      color: rgba(255,255,255,0.55);
    }

    /* ── Slide: Divisor de seção ── */
    .slide-section {
      background: linear-gradient(135deg, var(--primary) 0%, var(--secondary-dark) 100%);
      justify-content: center;
      align-items: flex-start;
      padding: 80px 100px;
    }
    .slide-section .section-number {
      font-family: 'Manrope', sans-serif;
      font-size: 9rem; font-weight: 700;
      color: rgba(255,255,255,0.06);
      position: absolute; bottom: 48px; right: 72px;
      line-height: 1; user-select: none;
    }
    .slide-section h1 {
      font-family: 'Manrope', sans-serif;
      font-size: clamp(2rem, 4.5vw, 3.75rem);
      font-weight: 700; color: #FFFFFF;
      letter-spacing: -0.025em; line-height: 1.1;
      max-width: 68%;
    }
    .slide-section .section-sub {
      font-size: 1.1rem; color: rgba(255,255,255,0.6);
      margin-top: 16px; max-width: 55%; line-height: 1.5;
    }
    .slide-section .section-logo {
      position: absolute; top: 44px; right: 72px;
      height: 36px; object-fit: contain;
      filter: brightness(0) invert(1); opacity: 0.7;
    }
    .slide-section .section-tag {
      display: inline-flex; align-items: center;
      padding: 4px 12px; border-radius: 20px;
      background: rgba(255,255,255,0.12);
      font-size: 0.7rem; font-weight: 600;
      letter-spacing: 0.08em; text-transform: uppercase;
      color: rgba(255,255,255,0.8);
      margin-bottom: 20px;
    }

    /* ── Cabeçalho de slide padrão ── */
    .slide-header {
      display: flex; align-items: flex-start;
      justify-content: space-between;
      margin-bottom: 36px;
      padding-bottom: 20px;
      border-bottom: 1px solid var(--border);
    }
    .slide-header h2 {
      font-family: 'Manrope', sans-serif;
      font-size: clamp(1.4rem, 2.4vw, 2rem);
      font-weight: 700; color: var(--foreground);
      letter-spacing: -0.02em; line-height: 1.2;
      max-width: 82%;
    }
    .slide-header .header-logo {
      height: 28px; object-fit: contain; opacity: 0.5; flex-shrink: 0;
    }

    /* ── Conteúdo do slide ── */
    .slide-content {
      flex: 1; display: flex; flex-direction: column;
      justify-content: flex-start; gap: 14px;
      overflow: hidden;
    }

    /* Parágrafos */
    .slide-content p {
      font-size: clamp(1rem, 1.6vw, 1.3rem);
      color: var(--foreground); line-height: 1.7;
      max-width: 88%;
    }

    /* Bullets */
    .slide-content ul { list-style: none; display: flex; flex-direction: column; gap: 14px; }
    .slide-content ul li {
      font-size: clamp(1rem, 1.5vw, 1.2rem);
      color: var(--foreground); line-height: 1.5;
      padding-left: 26px; position: relative;
    }
    .slide-content ul li::before {
      content: ''; position: absolute; left: 0; top: 9px;
      width: 10px; height: 10px; border-radius: 50%;
      background: var(--primary);
    }

    /* Lista numerada */
    .slide-content ol { list-style: none; counter-reset: item; display: flex; flex-direction: column; gap: 14px; }
    .slide-content ol li {
      counter-increment: item;
      font-size: clamp(1rem, 1.5vw, 1.2rem);
      color: var(--foreground); line-height: 1.5;
      padding-left: 40px; position: relative;
    }
    .slide-content ol li::before {
      content: counter(item);
      position: absolute; left: 0; top: 0;
      font-family: 'Manrope', sans-serif;
      font-size: 0.75rem; font-weight: 700;
      color: var(--primary); background: var(--surface-container-low);
      width: 26px; height: 26px; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
    }

    /* Subtítulos dentro do slide */
    .slide-content h3 {
      font-family: 'Manrope', sans-serif;
      font-size: 0.7rem; font-weight: 700;
      color: var(--primary);
      letter-spacing: 0.08em; text-transform: uppercase;
      margin-top: 6px; margin-bottom: 2px;
    }

    /* Blockquote / destaque */
    .slide-content blockquote {
      border-left: 4px solid var(--primary);
      background: var(--surface-dim);
      padding: 16px 20px;
      border-radius: 0 8px 8px 0;
    }
    .slide-content blockquote p {
      font-style: italic; color: var(--secondary-dark);
      font-size: clamp(0.95rem, 1.4vw, 1.15rem);
      max-width: 100%;
    }

    /* Nota de rodapé dentro do slide */
    .slide-note {
      font-size: 0.75rem; color: var(--subtle-foreground);
      font-style: italic; padding-top: 10px;
      border-top: 1px solid var(--border); margin-top: 8px;
    }

    /* ── Tabelas financeiras ── */
    .table-wrapper { overflow-x: auto; flex: 1; }
    .slide-content table {
      width: 100%; border-collapse: collapse;
      font-size: clamp(0.85rem, 1.15vw, 1rem);
    }
    .slide-content thead th {
      font-family: 'Inter', sans-serif; font-size: 0.7rem;
      font-weight: 600; letter-spacing: 0.07em; text-transform: uppercase;
      color: var(--muted-foreground); padding: 11px 16px;
      text-align: left; background: var(--surface-dim);
      white-space: nowrap;
    }
    .slide-content thead th:first-child { border-radius: 8px 0 0 8px; }
    .slide-content thead th:last-child  { border-radius: 0 8px 8px 0; }
    .slide-content tbody td {
      padding: 13px 16px; color: var(--foreground);
      border-bottom: 1px solid var(--border); vertical-align: middle;
      font-size: clamp(0.85rem, 1.15vw, 1rem);
    }
    .slide-content tbody tr:last-child td { border-bottom: none; }
    .slide-content tbody tr:hover td { background: var(--surface-dim); transition: background 0.2s; }
    .slide-content td strong, .slide-content td b {
      font-weight: 600; color: var(--primary); font-family: 'Manrope', sans-serif;
    }

    /* ── Cards de métricas ── */
    .metrics-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 18px; margin-top: 4px;
    }
    .metric-card {
      background: var(--surface-dim); border-radius: 14px;
      padding: 24px 20px; display: flex; flex-direction: column; gap: 8px;
      position: relative; overflow: hidden;
    }
    .metric-card::before {
      content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, var(--primary), var(--primary-container));
    }
    .metric-card .metric-value {
      font-family: 'Manrope', sans-serif;
      font-size: clamp(1.6rem, 2.8vw, 2.4rem);
      font-weight: 700; color: var(--primary);
      letter-spacing: -0.025em; line-height: 1;
    }
    .metric-card .metric-value.positive { color: var(--success); }
    .metric-card .metric-value.negative { color: var(--destructive); }
    .metric-card .metric-label {
      font-size: 0.7rem; font-weight: 600;
      letter-spacing: 0.06em; text-transform: uppercase;
      color: var(--muted-foreground);
    }

    /* ── Grid dois cards ── */
    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; flex: 1; }
    .content-card {
      background: var(--surface-dim); border-radius: 14px;
      padding: 24px; display: flex; flex-direction: column; gap: 12px;
    }
    .content-card h3 {
      font-family: 'Manrope', sans-serif;
      font-size: 0.95rem; font-weight: 600;
      color: var(--foreground); letter-spacing: -0.01em;
      text-transform: none;
    }
    .content-card ul li { font-size: 0.95rem; }

    /* ── Gráficos ── */
    .chart-container {
      flex: 1; position: relative;
      min-height: 0;
      max-height: calc(100vh - 260px);
    }

    /* Badge inline */
    .badge {
      display: inline-flex; align-items: center;
      padding: 2px 9px; border-radius: 5px;
      font-size: 0.62rem; font-weight: 600;
      letter-spacing: 0.05em; text-transform: uppercase;
      vertical-align: middle; margin-left: 6px;
    }
    .badge-success { background: rgba(5,150,105,0.12); color: #059669; }
    .badge-warning { background: rgba(217,119,6,0.12); color: #D97706; }
    .badge-danger  { background: rgba(186,26,26,0.12); color: #BA1A1A; }
    .badge-primary { background: rgba(0,107,96,0.12); color: #006B60; }

    /* ── Botões de navegação ── */
    .nav-btn {
      position: fixed; top: 50%; transform: translateY(-50%);
      width: 48px; height: 48px; border-radius: 50%;
      background: rgba(255,255,255,0.96);
      border: 1px solid var(--border);
      box-shadow: 0 4px 20px rgba(0,107,96,0.14);
      display: flex; align-items: center; justify-content: center;
      cursor: pointer; z-index: 100;
      transition: all 0.2s ease;
      color: var(--primary);
      outline: none;
    }
    .nav-btn:hover:not(:disabled) {
      background: var(--primary); color: #fff;
      box-shadow: 0 8px 28px rgba(0,107,96,0.28);
      transform: translateY(-50%) scale(1.06);
    }
    .nav-btn:active:not(:disabled) { transform: translateY(-50%) scale(0.96); }
    .nav-btn:disabled { opacity: 0.25; cursor: not-allowed; }
    #btn-prev { left: 16px; }
    #btn-next { right: 16px; }

    /* ── Indicador inferior ── */
    #slide-indicator {
      position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
      display: flex; flex-direction: column; align-items: center; gap: 8px; z-index: 100;
    }
    #slide-counter {
      font-size: 0.7rem; font-weight: 500; letter-spacing: 0.06em;
      color: var(--subtle-foreground);
    }
    #slide-dots { display: flex; gap: 5px; align-items: center; }
    .dot {
      width: 6px; height: 6px; border-radius: 50%;
      background: var(--surface-container-highest);
      transition: all 0.25s ease; cursor: pointer; border: none;
      padding: 0; outline: none;
    }
    .dot.active { width: 20px; border-radius: 3px; background: var(--primary); }
    .dot:hover:not(.active) { background: var(--primary-container); }

    /* ── Rodapé de slide ── */
    .slide-foot {
      position: absolute; bottom: 28px; left: 88px; right: 88px;
      display: flex; align-items: center; justify-content: space-between;
    }
    .slide-foot-label {
      font-size: 0.6rem; font-weight: 500; letter-spacing: 0.09em;
      text-transform: uppercase; color: var(--subtle-foreground);
    }
    .slide-num-badge {
      font-family: 'Manrope', sans-serif;
      font-size: 0.7rem; font-weight: 600;
      color: var(--subtle-foreground); letter-spacing: 0.04em;
    }

    /* Separador decorativo */
    .deco-separator {
      height: 1px; width: 100%;
      background: linear-gradient(90deg, transparent, rgba(0,107,96,0.25) 30%, rgba(57,100,112,0.25) 70%, transparent);
      margin: 8px 0;
    }

    /* strong/em dentro de conteúdo */
    .slide-content strong { font-weight: 600; color: var(--foreground); }
    .slide-content em { color: var(--muted-foreground); font-style: italic; }
    .slide-content code {
      font-family: 'Menlo', 'Consolas', monospace;
      font-size: 0.85em;
      color: var(--primary); background: rgba(0,107,96,0.08);
      padding: 1px 6px; border-radius: 4px;
    }
  </style>
</head>
<body>

  <div id="progress-bar"><div id="progress-fill"></div></div>

  <div id="presentation">
    <!-- [SLIDES AQUI] -->
  </div>

  <button class="nav-btn" id="btn-prev" aria-label="Slide anterior">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
      <polyline points="15 18 9 12 15 6"></polyline>
    </svg>
  </button>
  <button class="nav-btn" id="btn-next" aria-label="Próximo slide">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
      <polyline points="9 18 15 12 9 6"></polyline>
    </svg>
  </button>

  <div id="slide-indicator">
    <span id="slide-counter"></span>
    <div id="slide-dots"></div>
  </div>

  <script>
    const slides = Array.from(document.querySelectorAll('.slide'));
    const dotsEl = document.getElementById('slide-dots');
    const counter = document.getElementById('slide-counter');
    const fill = document.getElementById('progress-fill');
    const btnP = document.getElementById('btn-prev');
    const btnN = document.getElementById('btn-next');
    let cur = 0;
    const total = slides.length;

    slides.forEach((_, i) => {
      const d = document.createElement('button');
      d.className = 'dot' + (i === 0 ? ' active' : '');
      d.setAttribute('aria-label', 'Ir para slide ' + (i + 1));
      d.onclick = () => goTo(i);
      dotsEl.appendChild(d);
    });

    function updateUI() {
      const dots = dotsEl.querySelectorAll('.dot');
      dots.forEach((d, i) => d.classList.toggle('active', i === cur));
      counter.textContent = (cur + 1) + ' / ' + total;
      fill.style.width = ((cur + 1) / total * 100) + '%';
      btnP.disabled = cur === 0;
      btnN.disabled = cur === total - 1;
    }

    function goTo(idx) {
      if (idx < 0 || idx >= total || idx === cur) return;
      const dir = idx > cur ? 1 : -1;
      slides[cur].classList.remove('active');
      if (dir > 0) slides[cur].classList.add('prev');
      cur = idx;
      slides[cur].classList.add('active');
      setTimeout(() => {
        slides.forEach((s, i) => { if (i !== cur) s.classList.remove('prev'); });
      }, 400);
      updateUI();
    }

    function navigate(dir) { goTo(cur + dir); }

    document.addEventListener('keydown', e => {
      if (['ArrowRight','ArrowDown',' '].includes(e.key)) { e.preventDefault(); navigate(1); }
      if (['ArrowLeft','ArrowUp'].includes(e.key)) { e.preventDefault(); navigate(-1); }
      if (e.key === 'Home') goTo(0);
      if (e.key === 'End') goTo(total - 1);
    });

    let tx = 0;
    document.addEventListener('touchstart', e => { tx = e.touches[0].clientX; }, {passive:true});
    document.addEventListener('touchend', e => {
      const diff = tx - e.changedTouches[0].clientX;
      if (Math.abs(diff) > 50) navigate(diff > 0 ? 1 : -1);
    });

    btnP.addEventListener('click', () => goTo(cur - 1));
    btnN.addEventListener('click', () => goTo(cur + 1));

    slides[0].classList.add('active');
    updateUI();

    // Renderizar gráficos
    const palette = ['#006B60','#00AE9D','#396470','#7DB61C','#D97706','#BA1A1A','#5C6368'];
    document.querySelectorAll('canvas[data-chart]').forEach(canvas => {
      try {
        const cfg = JSON.parse(canvas.dataset.chart);
        if (cfg.datasets) {
          cfg.datasets.forEach((ds, i) => {
            const c = palette[i % palette.length];
            if (!ds.backgroundColor) {
              ds.backgroundColor = (cfg.type === 'line') ? c + '22' :
                (cfg.type === 'pie' || cfg.type === 'doughnut') ? palette : c;
            }
            if (!ds.borderColor) ds.borderColor = c;
            if (cfg.type === 'line') { ds.borderWidth = 2.5; ds.tension = 0.3; ds.fill = true; }
            if (cfg.type === 'bar') { ds.borderRadius = 5; ds.borderWidth = 0; }
          });
        }
        new Chart(canvas, {
          type: cfg.type || 'bar',
          data: { labels: cfg.labels || [], datasets: cfg.datasets || [] },
          options: {
            responsive: true, maintainAspectRatio: false,
            plugins: {
              legend: {
                display: (cfg.datasets || []).length > 1,
                labels: { font: { family: 'Inter', size: 11 }, color: '#5C6368', padding: 16 }
              },
              tooltip: {
                backgroundColor: '#1A1C1C', padding: 10,
                titleFont: { family: 'Manrope', size: 13 },
                bodyFont: { family: 'Inter', size: 12 }
              }
            },
            scales: (cfg.type !== 'pie' && cfg.type !== 'doughnut') ? {
              x: { grid: { display: false }, ticks: { font: { family: 'Inter', size: 11 }, color: '#8E9399' } },
              y: { grid: { color: 'rgba(26,28,28,0.05)' }, ticks: { font: { family: 'Inter', size: 11 }, color: '#8E9399' } }
            } : undefined
          }
        });
      } catch(e) { console.warn('Erro ao renderizar gráfico:', e); }
    });
  </script>
</body>
</html>
```

---

## Estrutura HTML dos Tipos de Slide

### Slide Capa

```html
<div class="slide slide-cover">
  <img src="logo.png" alt="Sicoob" class="cover-logo">
  <div class="cover-eyebrow">Relatório de Resultados · Diretoria Executiva</div>
  <h1>[TÍTULO PRINCIPAL]</h1>
  <div class="cover-divider"></div>
  <p class="cover-subtitle">[SUBTÍTULO OU DESCRIÇÃO]</p>
  <div class="cover-meta">
    <span>[Período / Data]</span>
    <span>[Área responsável]</span>
  </div>
  <div class="cover-bottom-bar">
    <span>Confidencial · Uso Interno</span>
    <span>Sicoob · [Ano]</span>
  </div>
</div>
```

### Slide Divisor de Seção

```html
<div class="slide slide-section">
  <img src="logo.png" alt="Sicoob" class="section-logo">
  <div class="section-tag">Seção [N]</div>
  <h1>[TÍTULO DA SEÇÃO]</h1>
  <p class="section-sub">[Subtítulo ou descrição breve — opcional]</p>
  <div class="section-number">[N]</div>
</div>
```

### Slide de Texto

```html
<div class="slide">
  <div class="slide-header">
    <h2>[TÍTULO DO SLIDE]</h2>
    <img src="logo.png" alt="Sicoob" class="header-logo">
  </div>
  <div class="slide-content">
    <p>[Parágrafo 1]</p>
    <p>[Parágrafo 2]</p>
  </div>
  <div class="slide-foot">
    <span class="slide-foot-label">Confidencial · Sicoob</span>
    <span class="slide-num-badge">[N] / [TOTAL]</span>
  </div>
</div>
```

### Slide de Bullets

```html
<div class="slide">
  <div class="slide-header">
    <h2>[TÍTULO]</h2>
    <img src="logo.png" alt="Sicoob" class="header-logo">
  </div>
  <div class="slide-content">
    <ul>
      <li>[Item 1]</li>
      <li>[Item 2]</li>
      <li>[Item 3]</li>
    </ul>
  </div>
  <div class="slide-foot">
    <span class="slide-foot-label">Confidencial · Sicoob</span>
    <span class="slide-num-badge">[N] / [TOTAL]</span>
  </div>
</div>
```

### Slide de Tabela Financeira

```html
<div class="slide">
  <div class="slide-header">
    <h2>[TÍTULO]</h2>
    <img src="logo.png" alt="Sicoob" class="header-logo">
  </div>
  <div class="slide-content">
    <div class="table-wrapper">
      <table>
        <thead>
          <tr><th>[Col 1]</th><th>[Col 2]</th><th>[Col 3]</th></tr>
        </thead>
        <tbody>
          <tr><td>[Dado]</td><td><strong>[Valor]</strong></td><td>[Info]</td></tr>
        </tbody>
      </table>
    </div>
    <p class="slide-note">*Fonte: [origem dos dados]</p>
  </div>
  <div class="slide-foot">
    <span class="slide-foot-label">Confidencial · Sicoob</span>
    <span class="slide-num-badge">[N] / [TOTAL]</span>
  </div>
</div>
```

### Slide de Gráfico

```html
<div class="slide">
  <div class="slide-header">
    <h2>[TÍTULO]</h2>
    <img src="logo.png" alt="Sicoob" class="header-logo">
  </div>
  <div class="slide-content">
    <div class="chart-container">
      <canvas data-chart='{"type":"bar","labels":["Jan","Fev","Mar"],"datasets":[{"label":"Série A","data":[100,120,115]}]}'></canvas>
    </div>
  </div>
  <div class="slide-foot">
    <span class="slide-foot-label">Confidencial · Sicoob</span>
    <span class="slide-num-badge">[N] / [TOTAL]</span>
  </div>
</div>
```

### Slide de Métricas

```html
<div class="slide">
  <div class="slide-header">
    <h2>[TÍTULO]</h2>
    <img src="logo.png" alt="Sicoob" class="header-logo">
  </div>
  <div class="slide-content">
    <div class="metrics-grid">
      <div class="metric-card">
        <div class="metric-value">R$ 2,3 Bi</div>
        <div class="metric-label">Carteira Total</div>
      </div>
      <div class="metric-card">
        <div class="metric-value positive">+12,4%</div>
        <div class="metric-label">Crescimento Anual</div>
      </div>
    </div>
  </div>
  <div class="slide-foot">
    <span class="slide-foot-label">Confidencial · Sicoob</span>
    <span class="slide-num-badge">[N] / [TOTAL]</span>
  </div>
</div>
```

### Slide Dois Cards

```html
<div class="slide">
  <div class="slide-header">
    <h2>[TÍTULO]</h2>
    <img src="logo.png" alt="Sicoob" class="header-logo">
  </div>
  <div class="slide-content">
    <div class="two-col">
      <div class="content-card">
        <h3>[Subtítulo 1]</h3>
        <ul><li>[item]</li></ul>
      </div>
      <div class="content-card">
        <h3>[Subtítulo 2]</h3>
        <ul><li>[item]</li></ul>
      </div>
    </div>
  </div>
  <div class="slide-foot">
    <span class="slide-foot-label">Confidencial · Sicoob</span>
    <span class="slide-num-badge">[N] / [TOTAL]</span>
  </div>
</div>
```

---

## Convenções Finais

- Sempre use `logo.png` como caminho da logo (relativo ao HTML gerado)
- O arquivo gerado deve se chamar `apresentacao.html`
- Se não houver `logo.png` na pasta, omita as tags `<img>` de logo (não quebre o layout)
- Números financeiros em células de tabela: coloque em `<strong>` para destaque turquesa
- Para valores positivos em métricas, adicione class `positive` no `.metric-value`; para negativos, `negative`
- Datas e períodos: coloque como `cover-eyebrow` na capa ou no `slide-foot-label`
- Navegação por teclado já está implementada (← →, Home, End, Espaço)
- Suporte a swipe mobile já está implementado
