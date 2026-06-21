# Indev — Captações

Repositório de MVPs e landing pages para captação de clientes da Indev.

Cada cliente tem sua própria pasta, com landings hospedadas via **GitHub Pages**.

---

## Clientes ativos

| Cliente | Segmento | Link |
|---|---|---|
| Mariana Campos — Avantar | Corretora (Saúde, Seguros, Consórcio, Previdência) | [mariana-avantar/](https://the-indev.github.io/indev-captacoes/mariana-avantar/) |

---

## Estrutura de pastas

```
indev-captacoes/
├── README.md
└── <slug-do-cliente>/
    ├── index.html          # landing principal (foco do cliente)
    ├── <produto>.html      # landings adicionais (1 por produto)
    └── <foto-cliente>.jpg  # foto real do profissional
```

---

## Stack técnico

- **HTML5 estático** (single-file por landing — sem build, sem framework)
- **CSS inline** dentro do `<style>` (zero dependências externas além de Google Fonts)
- **Tipografia:** [Inter](https://fonts.google.com/specimen/Inter) (pesos 400 a 900) via Google Fonts
- **Imagens:**
  - Foto real do cliente: arquivo local renomeado (ex: `mariana.jpg`)
  - Mocks contextuais: [Unsplash](https://unsplash.com) via URL direta com `?w=` + `&q=80` + `&auto=format&fit=crop`
- **Ícones:** emojis nativos (zero biblioteca, performance máxima)
- **Hospedagem:** GitHub Pages (servido direto do `main`)
- **Form:** apenas HTML por enquanto (sem backend — placeholder visual)
- **CTA principal:** WhatsApp via `wa.link` (link real do cliente)

---

## Design System

### Paleta (variáveis CSS — `:root`)

```css
--p:    #7B2FBE;   /* roxo primary  */
--p2:   #9D4EDD;   /* roxo hover    */
--p3:   #C77DFF;   /* roxo accent   */
--p-bg: #F3E8FF;   /* roxo bg suave */
--white:#FFFFFF;   /* fundo dominante */
--gray: #F7F7F9;   /* faixas neutras  */
--ink:  #111111;   /* texto + dark sections */
--muted:#6B7280;   /* texto secundário */
--line: #E5E7EB;   /* bordas leves    */
```

> **Regra de fundo:** branco domina o site. Roxo é sotaque, não fundo. **Dark mode (preto `--ink`) só na seção de depoimentos.**

### Tipografia
- Família: `Inter, system-ui, sans-serif`
- H1 hero: `clamp(2.4rem, 4.5vw, 3.8rem)` · weight 900 · letter-spacing -0.03em
- Big titles: `clamp(1.8rem, 3.5vw, 2.8rem)` · weight 900
- Labels (uppercase): 0.72rem · weight 700 · letter-spacing 0.12em
- Body: 0.88-1.05rem · line-height 1.6-1.75

### Componentes recorrentes
- **Cards:** border-radius 16-24px · sombra suave roxa no hover
- **Botões principais:** border-radius 100px (pill) · sombra colorida
- **Pills/badges:** padding 6-8px / 12-22px · uppercase em alguns casos
- **Avatares:** circular 40-80px · borda branca + sombra roxa

---

## Anatomia da landing (ordem das seções)

1. **Nav fixo** — logo `Cliente · Marca` + CTA pill
2. **Hero (2 colunas)** — tag → authority pills (cross-sell) → H1 com `<span class="hl">` roxo → sub → 2 botões (main + ghost) | profile-card do cliente + stats-row (3) + quote-card
3. **Parceiras** — faixa cinza com logo-pills das empresas/operadoras
4. **Como Funciona** — 4 passos em grid (numeração + ícone + título + descrição)
5. **Dores (2 colunas)** — título + imagem com badge | 4 cards de dor (ícone esquerdo + texto)
6. **Benefícios** — grid 3×2 (6 cards com ícone em quadrado roxo)
7. **Depoimentos (dark)** — 3 cards com 5 estrelas + texto itálico + avatar real
8. **Form (2 colunas)** — título + imagem com overlay + feat-list | form-card com 5 campos
9. **Outros serviços** — cross-sell para outras landings do mesmo cliente (3 cards linkados)
10. **Footer** — logo + copyright + footer-links
11. **WhatsApp float** (canto inferior direito)
12. **Tag "Desenvolvido por INDEV · MVP"** (canto inferior esquerdo)

---

## Convenções de copy

- **H1 hero:** 2-3 linhas curtas. Última linha com `<span class="hl">` (roxo + underline sutil)
- **Big titles:** usar `<em>` para destacar palavra-chave em roxo (NÃO itálico)
- **Tag hero:** uppercase, formato "Produto · Subcategoria · Subcategoria"
- **CTA principal:** `💜 [Verbo direto]` (ex: "💜 Quero Minha Cotação")
- **Linguagem:** primeira pessoa do profissional (ex: "Eu cuido de tudo", "Comigo, isso não acontece")
- **Form:** máximo 5 campos · trust badge "🔒 Seus dados estão protegidos" no rodapé
- **Depoimentos:** sempre 3 cards · sempre 5 estrelas · sempre com profissão + número/contexto na assinatura

---

## Cross-selling (multi-produto do mesmo cliente)

Quando o cliente oferece **múltiplos produtos/serviços**:

1. Criar 1 HTML por produto (ex: `seguros.html`, `consorcio.html`, `previdencia.html`)
2. **Authority pills** no hero — todas as opções listadas, a atual com classe `.active`
3. **Seção "Outros serviços"** antes do footer — 3 cards linkando para as outras landings
4. **Footer links** — todos os produtos listados

Cada landing é focada em **conversão de 1 produto**, mas reforça a autoridade ampla do cliente.

---

## Responsivo

- **Breakpoint 900px:** hero vira 1 coluna · `.hero-visual` escondido · grids 4 colunas viram 2 · form vira 1 coluna
- **Breakpoint 560px:** todos os grids viram 1 coluna · stats-row mantém 3 cols

---

## Workflow para novo cliente

1. **Criar pasta** com slug URL-friendly (ex: `joao-silva-imoveis/`)
2. **Copiar uma landing existente como base** (ex: `mariana-avantar/index.html`)
3. **Substituir conteúdo** mantendo a estrutura/anatomia acima
4. **Trocar foto** (sempre `<slug>.jpg` ou nome curto)
5. **Trocar link do WhatsApp** (procurar `wa.link/9f0t65` e substituir)
6. **Se múltiplos produtos:** duplicar para `<produto>.html` e cruzar links
7. **Atualizar este README** na tabela de Clientes ativos
8. **Commit + push:**
   ```bash
   git add . && git commit -m "feat: <slug> — <breve descrição>" && git push
   ```
9. **GitHub Pages atualiza em ~1 min** automaticamente

---

## Boas práticas

- ✅ Sempre incluir foto real do profissional (humaniza, gera confiança)
- ✅ Usar imagens mock estratégicas (Unsplash) em 2-3 pontos: dores, form, depoimentos
- ✅ Personalizar dores e benefícios para o segmento real do cliente
- ✅ Manter Indev tag visível discretamente (autoria do trabalho)
- ❌ Não criar mais de 5 campos no form (atrito mata conversão)
- ❌ Não usar gradientes/cores fora da paleta roxa
- ❌ Não usar fontes além de Inter
- ❌ Não adicionar JS sem necessidade real (landings são estáticas)

---

© Indev · [infinitydev.tech](https://infinitydev.tech/)
