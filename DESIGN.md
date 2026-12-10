# DESIGN.md — Sistema visual do Aflora

Fonte: `index.html` (bloco `<style>`, linhas 17–170, e estrutura do `<header>`, linhas 173–187).

## Conceito
Brochura Y2K de celular: aparência de aparelho prata (painéis cromados, teclas, jog-dial azul, LCD verde), com uso de campo robusto. Uma coluna, máx. 760px, alvos de toque de 44–48px.

## Cores (tokens em `:root`, com `light-dark()`)
| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `--bg1` / `--bg2` | `#eef4fb` / `#b8cfea` | `#0b1220` / `#1a2c47` | fundo em gradiente |
| `--ink` / `--mut` | `#0f1d33` / `#4b5b72` | `#e8eef7` / `#a3b3c9` | texto principal / secundário |
| `--p1` `--p2` `--p3` | `#fdfeff` `#e6ebf2` `#cfd7e2` | `#3d4652` `#2c333d` `#20262e` | painéis cromados |
| `--edge` | `#97a4b6` | `#5b6675` | bordas |
| `--blue` | `#1d55c4` | `#7db3ff` | acento, títulos, links |
| `--bad` | `#b3261e` | `#ff8a80` | ações destrutivas, erro |
| `--field` | `#f7f9fc` | `#161c25` | campos de entrada |
| LCD | `#c3d1a6 → #a7b98a`, texto `#18240f` | — | leituras de coordenadas |

Cor de alerta: laranja `#ff7a1a` (ponto de backup). Foco: `#5fa6ff`, 3px.

## Tipografia
- **Archivo** (corpo 16px/1.5; títulos `italic 800`, `font-stretch: 125%`).
- **Michroma** para rótulos pequenos, selos e contadores (10–13px).
- **Share Tech Mono** para dados do LCD e coordenadas.
- H2: 32px, com gradiente azul e `drop-shadow`.

## Superfícies e componentes
- **`.chrome`**: painel cromado (gradiente 180° com corte em 47–53%), borda `--edge`, sombra interna.
- **`header` / `.bar` / `.crumbs`**: cabeçalho sticky, logo SVG (46px), botão bússola `.cbtn`, backup `.bkb` e migalhas `.crumbs`.
- **`.item`**: linha de lista (18px de raio, 66px mín.) com `.open` (área de toque) e `.more` (botão ⋯ 44px circular).
- **`.btn`**: pílula 48px. Variantes: padrão (cromado), `.p`/`.a` (azul jóia), `.d` (vermelho), `.w` (largura total), `.rec` (vermelho gravação). `.fab` é o botão flutuante inferior.
- **`.card`**: bloco de 20px de raio. `.lcd`: visor com moldura de 4px e `.top` (cabeçalho do visor) + `.coord`.
- **`.ov` + `.sheet`**: sobreposição escura; a folha sobe no mobile e centraliza acima de 600px. `.viewer` é a tela cheia preta de fotos.
- **`.stat`**: grade de 3 colunas de indicadores (`div` + `b`).
- **`.banner`**: faixa azul de aviso; `.banner.inst` para instalação.
- **`.empty`**: estado vazio com borda tracejada.
- **`.toast`** e **`.trkpill`**: avisos flutuantes na base da tela.
- **`.tgl`**: interruptor de 60×34px.
- **`.pb`**: quebra de página, só para impressão.

## Hierarquia de níveis (cor da pasta)
`LV.materia` `#8fc3f2` → `campo` `#eef2f7` → `dia` `#5b6472` → `ponto` `#1d55c4`. A cor identifica o nível na lista.

## Forma e espaçamento
- Raios: 8–12px (campos), 14–16px (cards, grade), 18–22px (itens, folhas), 999px (pílulas).
- Padding de tela: 16px lateral, 18px topo, 130px inferior (espaço do `.fab`).
- Gap padrão: 8–10px. Grade de colunas: `minmax(0,1fr)` para evitar estouro.

## Movimento e acessibilidade
- Animação de entrada da folha (`.18s`), só sem `prefers-reduced-motion`.
- Botões com `:active` deslocam 1px.
- `color-scheme` claro/escuro automático; `data-theme` força um dos dois.
- Toque: `touch-action: manipulation`.

## Telas e classes citadas
- Existem no código: `.ov`, `.top`, `.pb`, `.stat` (singular).
- Não existem no `index.html`: `.scr`, `.seg`, `.cart`, `.stats`. Telas são geradas por JS (`render()`, `renderList()`, `renderPonto()`), e o `.stat` é o indicador.
