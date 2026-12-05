# Gabriela Camargo · Fotografia

Site de página única da fotógrafa Gabriela Camargo (Goiânia GO), desenvolvido pela Kyber Tech.

Domínio: **https://gabrielacamargofoto.com.br**

## Stack

HTML e CSS estáticos, sem build e sem dependências. O CSS fica inline no `<head>` do `index.html`, e o único JavaScript é o lightbox da galeria (baunilha, no fim do arquivo). Não há Node, npm nem framework: o que está no repositório é exatamente o que vai ao ar.

```
index.html      # a página inteira (head, CSS, conteúdo, lightbox e JSON-LD)
links.html      # página da bio do Instagram (/links), noindex
img/            # fotos em .webp, mais favicon, apple-touch-icon e a capa og.jpg
fonts/          # Playfair Display e Inter, self-hospedadas em .woff2
robots.txt      # libera tudo e aponta o sitemap
sitemap.xml     # a única URL do site
vercel.json     # URLs limpas e cache das imagens e fontes
```

## Rodar local

Não precisa de build. Sirva a pasta com qualquer servidor estático, para os caminhos absolutos (`/img/...`, `/fonts/...`) resolverem:

```bash
npx serve .
```

Abrir o `index.html` direto pelo sistema de arquivos não funciona bem: os caminhos são absolutos e as imagens não carregam.

## Deploy

Vercel, ligada a este repositório. Push na `main` publica. O projeto é estático: framework "Other", sem comando de build, output na raiz.

## Convenções

- **Nunca usar travessão** (`—`) em lugar nenhum: nem no texto, nem em `alt`, nem em comentário. Use vírgula, ponto, dois-pontos ou `·`.
- **Foto sempre em `.webp`**, com `width`, `height`, `loading="lazy"` e `decoding="async"`. Exceções que ficam no formato original: `favicon.png`, `apple-touch-icon.png` e `og.jpg`.
- **Caminhos absolutos** (`/img/...`), nunca relativos.
- `alt` descritivo em toda imagem.
- Todos os botões de WhatsApp apontam para o mesmo número, com mensagem pré-preenchida.
- O selo "Desenvolvido por Kyber Tech" no rodapé fica.

## Links

- Instagram: [@studiocamargophotos](https://www.instagram.com/studiocamargophotos/)
- Desenvolvido por [Kyber Tech](https://somoskyber.com.br)
