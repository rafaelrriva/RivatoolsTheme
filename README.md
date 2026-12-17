# RivatoolsTheme

Tema CSS compartilhado pelas ferramentas (CorteCut, Gerador de Notícia, Gerador de Rodapé, Gerador de Lettering…).
Base visual do CorteCut, com a cor principal **roxa** (`--violet`) e secundária **azul-claro** (`--sky`).

## Uso

No `<head>` de cada ferramenta, antes do CSS próprio:

```html
<link rel="stylesheet" href="https://rafaelrriva.github.io/RivatoolsTheme/v1/theme.css">
<link rel="stylesheet" href="app.css"> <!-- só o que é específico da ferramenta -->
```

Regras:
- Use sempre as variáveis (`var(--accent)`, `var(--s1)`, `rgba(var(--accent-rgb),.3)`), nunca hex direto, para que uma mudança aqui apareça em todas as ferramentas.
- `v1/` é estável. Mudanças que quebram layout vão para `v2/`; as ferramentas migram quando quiserem.
- O GitHub Pages tem cache de ~10 min: alterou o tema, espere um pouco e recarregue.

## Arquivos
- `v1/tokens.css` — cores, raios, fontes, brilhos.
- `v1/base.css` — reset, tipografia, botões, campos, cards, abas, modal, toast, rail, drop, picker.
- `v1/theme.css` — importa fontes + tokens + base (é este que se linka).
- `index.html` — demonstração dos componentes.

## Publicar
Settings → Pages → Branch `main` / root. O repositório precisa ser público (ou ter plano com Pages privado).

## v2 (em avaliação)
Estilo inspirado no ttm.supply (Poppins, quase-preto + seções creme, chips pastel com texto escuro, cantos suaves) com a paleta
`#6531DE · #71E89B · #F2D7C3 · #3B374C · #2B342B`. Prévia com editor de tokens ao vivo: `preview-v2.html`.
As ferramentas continuam no `v1/` até o v2 ser aprovado; para migrar, basta trocar `v1` por `v2` no `<link>`.
