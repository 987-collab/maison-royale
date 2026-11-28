# Maison Royale — website de demonstração

Site estático (HTML, CSS, JavaScript). Sem instalação nem compilação.

## Estrutura
- index.html, style.css, script.js
- assets/ (imagens SVG de demonstração, favicon, og-image.png)
- netlify.toml, 404.html, robots.txt, sitemap.xml

## Antes de apresentar a um cliente real
1. script.js, topo do ficheiro (CONFIG): substituir o número de WhatsApp (só dígitos, com indicativo 244), o número mostrado e o Instagram.
   Enquanto o número for o de exemplo, o formulário mostra a mensagem em vez de abrir o WhatsApp.
2. Substituir as ilustrações em assets/img/ por fotografias reais (manter os nomes ou atualizar o HTML).
3. Substituir o URL "https://maison-royale-demo.netlify.app/" em index.html (canonical, og:url, og:image), robots.txt e sitemap.xml.
4. Rever menu, preços, horário e morada (todos fictícios).

## Publicar no Netlify
Arrastar a pasta maison-royale para https://app.netlify.com/drop (ou ligar um repositório; publish directory: raiz).

## Serviços externos
- Google Fonts (Bodoni Moda e Jost). Sem ligação, o site usa Didot/Georgia e Helvetica/Arial.
- WhatsApp (wa.me): o formulário abre uma conversa com a mensagem preparada. Não há servidor nem base de dados; a reserva só é confirmada pelo restaurante.
