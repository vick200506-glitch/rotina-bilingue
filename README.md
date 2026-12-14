# Rotina Bilíngue

Landing page do **Rotina Bilíngue**, um planner de Inglês em Notion criado pela Teacher Soraia Flores e pela Vic para encaixar o Inglês na rotina, com atividades de cerca de 20 minutos por dia.

## Seções

- Início, com logo e chamada principal
- Nossa história
- Você se reconhece aqui?
- Como funciona
- O Método (The art of noticing, Active listening, Find your voice)
- Três entregas: Planner, Close Friends e Speaking Session
- Get to know us (Teacher Soraia e Vic)
- O que dizem os alunos (carrossel de depoimentos)
- Valor e como garantir o acesso (pagamento pelo Mercado Pago)
- Dúvidas frequentes

## Tecnologias

- HTML em um único arquivo (`index.html`), com as imagens embutidas
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- Google Fonts (Montserrat e Caveat) e Font Awesome
- JavaScript puro para as animações ao rolar, o FAQ e o carrossel de depoimentos

## Como ver localmente

Basta abrir o arquivo `index.html` no navegador. Não precisa instalar nada.

## Publicar com GitHub Pages

1. No repositório, vá em **Settings → Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)` e salve.

Em alguns minutos o site fica disponível em `https://vick200506-glitch.github.io/rotina-bilingue/`.


## Publicação (Cloudflare)

- Os arquivos do site ficam na pasta `public/`.
- O `wrangler.jsonc` diz ao Cloudflare para publicar essa pasta.
- Cada envio para a branch `main` publica o site automaticamente.
- Trabalhe na branch `dev` e leve para a `main` quando estiver pronto.
