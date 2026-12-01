<p align="center">
  <img src=".github/capa.svg" width="100%" alt="DIZE Jeans: catálogo com pedido pelo WhatsApp" />
</p>

<p align="center">
  <a href="https://dize-jeans.vercel.app"><img src="https://img.shields.io/badge/ver%20no%20ar-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=000000" alt="Ver no ar" /></a>
  <img src="https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=white&labelColor=000000" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=white&labelColor=000000" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white&labelColor=000000" alt="JavaScript" />
  <img src="https://img.shields.io/badge/WhatsApp-000000?style=for-the-badge&logo=whatsapp&logoColor=white&labelColor=000000" alt="WhatsApp" />
</p>

## Sobre
Site feito para a **DIZE Jeans**, loja de jeans. Mostra o catálogo de peças e transforma a sacola do cliente em uma mensagem pronta de WhatsApp, sem servidor e sem dependências.

## O que ele faz
- Lista peças em catálogo com filtros por categoria (calças, jaquetas, bermudas e shorts) e contadores que se atualizam sozinhos.
- Abre a ficha de cada peça com escolha de lavagem e tamanho.
- Desenha as peças em SVG na cor da lavagem quando não há foto real.
- Monta a sacola no navegador (localStorage) e envia o pedido como mensagem para o WhatsApp.
- Traz um mapa com as cidades atendidas, uma trena interativa de tamanhos e posts do Instagram carregados sob demanda.
- Respeita "reduzir movimento" e funciona em celular.
- Inclui SEO técnico: dados estruturados, Open Graph, sitemap, `robots.txt` e `llms.txt`.

## Como funciona
```mermaid
flowchart LR
  A[Catálogo] --> B[Ficha da peça]
  B --> C[Sacola no navegador]
  C --> D[Mensagem pronta no WhatsApp]
```

Nenhum dado do cliente vai para servidor: o pedido sai como link `wa.me` com texto preenchido.

## Tecnologias
| Camada | Ferramentas |
|---|---|
| Páginas | HTML5 |
| Estilo | CSS3 |
| Lógica | JavaScript puro |
| Hospedagem | Vercel |

## Como rodar
Site estático. Abra `index.html` no navegador ou:

```bash
npx serve .
```

## Estrutura
```
index.html            conteúdo, SEO e dados estruturados
404.html              página de erro
assets/css/style.css  visual e animações
assets/js/main.js     catálogo, sacola, mapa, trena de tamanhos
assets/img/           logo, ícones e imagem de compartilhamento
llms.txt  robots.txt  sitemap.xml  site.webmanifest
```

## Manutenção

O passo a passo para trocar produtos, cidades atendidas, WhatsApp e Instagram e publicar o site está em [docs/guia-de-manutencao.md](docs/guia-de-manutencao.md).

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
