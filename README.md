# Lobinho Website

Site estático de apresentação do Lobinho, um bot para Discord, feito com Bootstrap.

## O que tem na página

- **Barra de navegação fixa** com links para "Recursos", "Comandos" e "Status".
- **Cabeçalho** com o logo (`assets/img/lobinho.png`), o nome do bot e botões "Server Home", "Suporte" e "Recursos" (com animação `tada` do Animate.css).
- **Recursos do bot**: três cards — Rápido, Seguro e Usuários Felizes — com ícones do Font Awesome.
- **Contadores animados** de "Total de Servidores" e "Total de usuários", que sobem de 0 até o valor fixo no HTML quando a seção aparece na tela (`assets/js/Counting.js`).
- **Lista de comandos** em acordeão ("Commands All" e "Outros"); o conteúdo ainda é texto de exemplo ("seus comandos aqui").
- **Principais servidores**: três imagens circulares de servidores parceiros (links vazios).
- **Rodapé** com botão de voltar ao topo e copyright.
- Rolagem suave nos links internos (`assets/js/untitled.js`).

## Tecnologias

- HTML5 e CSS3 (variáveis CSS em `assets/css/styles.css`)
- Bootstrap 4 (local, em `assets/bootstrap/`)
- jQuery (local)
- Font Awesome e Ionicons (locais, em `assets/fonts/`)
- Animate.css e Google Fonts (via CDN)

## Estrutura

```
index.html
assets/
  bootstrap/   # CSS e JS do Bootstrap
  css/         # styles.css (tema e componentes)
  fonts/       # Font Awesome e Ionicons
  img/         # logo e imagens dos servidores parceiros
  js/          # jQuery, contador e rolagem/acordeão
```

## Como abrir localmente

Abra o `index.html` no navegador ou sirva a pasta com um servidor estático:

```bash
npx serve .
# ou
python -m http.server 8000
```

Animate.css e a fonte do Google são carregados pela internet; sem conexão, o site abre normalmente, só sem essas animações e fonte.

## Personalização

- Cores do tema: variáveis no início de `assets/css/styles.css` (`--main-color`, `--background` etc.).
- Números dos contadores: valores dentro de `.love_count` no `index.html`.
- Comandos: substitua o texto de exemplo dentro de `.accordion-content`.
- Os botões "Server Home", "Suporte" e "Status" apontam para um canal de DM do Discord; troque pelo convite ou link do seu servidor.
