# Mudanças no site maintorflow.com.br, prontas para aplicar

Este repositório está vazio; o site é publicado a partir de `maintor-app`
(fonte no ramo `main`, build no `gh-pages`). A sessão que fez este trabalho não
tinha permissão de escrita no `maintor-app`, então as mudanças ficaram aqui
como dois commits exportados em `patches/`.

## Como aplicar

```bash
cd maintor-app
git checkout main && git pull
git am /caminho/para/patches/*.patch
cd site && npm install && npm run build
```

Nada foi publicado. A publicação segue o caminho de sempre (`npm run publicar`
e o push do `gh-pages`).

## O que os commits fazem

- `/privacidade/`: página nova, com link no rodapé de todas as páginas e na
  nota do formulário da home.
- `404.html` próprio e leve; o `publicar.mjs` deixa de copiar a home por cima.
- Modo lista: na Ala 01, um link troca o tour 3D pela página em lista, e volta.
- Celular: reflexo em 512 px e taco em 1k (tour de 5,8 MB para 4,1 MB).
- Sem 3D, o boneco não é mais carregado (ele trazia o three.js inteiro).
- Seis títulos de página encurtados; `areaServed` inclui o Brasil.
- `prerender.mjs`: caminhos do Playwright por variável de ambiente.
- Teste novo: `site/testes/aceite-lista-404-privacidade.mjs` (28 de 28).

## Antes de publicar, leia

O texto de `/privacidade/` faz afirmações em nome da empresa (prazo de resposta
de 15 dias, exclusão a pedido, contato não repassado). Confira se cada uma
vale na prática.
