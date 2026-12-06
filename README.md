# O Grimório de Guilherme

Meu portfólio, em forma de livro medieval em 3D. Acende a vela, rompe o selo e vira as páginas para ver projetos, jogos e um pouco sobre mim. Tem versão em português, inglês e espanhol.

https://gorilaas.github.io

Feito em HTML, CSS e JavaScript puro, sem build. three.js e GSAP vêm de CDN.

## Rodar localmente

Os módulos JS precisam de um servidor HTTP (abrir o `index.html` direto do disco não funciona):

```bash
python -m http.server 8080
```

E abrir http://localhost:8080.

## Onde mexer

- Textos do livro, nos três idiomas: `src/data/conteudo.js`. `SITE` guarda o que não muda com o idioma (links, jogos, músicas); `TEXT.pt`, `TEXT.en` e `TEXT.es` têm o resto.
- Posição dos objetos na mesa e das ilustrações animadas: `src/scene/layout.js`.
- Cena 3D e interação: `src/scene/world.js`. Desenho das páginas: `src/book/`.

## Créditos

Modelos, imagens, músicas e fontes são de domínio público, CC0 ou licenças livres. A lista com links e licenças está em [CREDITOS.md](CREDITOS.md).
