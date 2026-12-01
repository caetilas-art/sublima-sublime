# Sublima Sublime · site oficial

Site de página única (`index.html`) com estúdio de mockup fotorrealista (Canvas 2D + transições CSS 3D, sem bibliotecas externas), catálogo de camisetas e canecas, coleções com vídeo e pedido direto no WhatsApp.

## Estrutura

```
index.html            → site completo (HTML + CSS + JS)
assets/img/*.webp     → fotos dos produtos e coleções (recortadas de /referencias)
assets/img/mockup-camiseta-*.webp → mapas de luz/sombra e área de estampa da camiseta (frente e costas)
assets/video/*.mp4    → vídeos em loop das coleções (silenciosos; o de "Sua Ideia" é gerado pelo próprio estúdio)
referencias/          → prints de referência (não são usados pelo site)
```

## Onde editar

Tudo fica no começo do `<script>` do `index.html`:

- `CONFIG.whatsapp` → número que recebe os pedidos
- `CONFIG.tiers` → faixas de desconto progressivo
- `CONFIG.extraBothSides` → acréscimo por estampa na frente e no verso
- `PRODUCTS` → nome, preço, foto e textos das abas de cada produto
- `COLLECTIONS` → história, vídeo e foto de cada coleção

Para trocar um vídeo, substitua o arquivo em `assets/video/` mantendo o nome (MP4 H.264, sem áudio, até ~2 MB).

## Publicação

- **Vercel:** importar o repositório do GitHub como projeto estático (sem build). Framework: *Other*.
- **Hostinger:** subir `index.html` e a pasta `assets/` para `public_html/`, ou apontar o domínio da Hostinger para a Vercel (registro CNAME).
