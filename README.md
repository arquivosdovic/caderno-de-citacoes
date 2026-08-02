# Caderno de citações

Projeto de página única (`index.html`) sem dependências de build — é só subir os arquivos.

## Arquivos
- `index.html` — a aplicação inteira (HTML + CSS + JS)
- `logo.svg` — logotipo usado no cabeçalho
- `favicon.ico`, `favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png` — ícone da aba do navegador

## Como os dados são salvos
As citações ficam salvas no `localStorage` do navegador de quem estiver usando o site — ou seja, os dados
são **por navegador/dispositivo**, não ficam num servidor. Por isso o botão **Exportar citações**
(baixa um `.json` com tudo) é a forma de fazer backup ou levar suas citações para outro navegador/computador,
e **Importar citações** lê esse `.json` de volta (mescla com o que já existe, sem duplicar pelo id).

Vale exportar de vez em quando como backup, já que limpar os dados do navegador (ou trocar de navegador) apaga o `localStorage`.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub e suba estes arquivos (mantendo `index.html` na raiz, ou numa pasta `docs/` se preferir).
2. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Escolha a branch (ex: `main`) e a pasta (`/root` ou `/docs`).
4. Salve — o GitHub te dá uma URL do tipo `https://seu-usuario.github.io/nome-do-repo/`.

## Publicar no Netlify
1. Crie conta no [netlify.com](https://netlify.com).
2. **Add new site → Deploy manually** e arraste esta pasta inteira, ou conecte o repositório do GitHub para deploy automático a cada push.
3. Não precisa configurar build command nem publish directory além da raiz (é HTML puro).

Qualquer um dos dois funciona bem para esse projeto; o Netlify é mais rápido para deploys manuais rápidos, o GitHub Pages é mais simples se você já vai manter o código no GitHub de qualquer forma.
