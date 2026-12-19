# Desenha Comigo ✏️

App web infantil para aprender a desenhar passo a passo, em português. Feito pensando em entreter e ensinar crianças — inspirado no app Simply Draw, mas gratuito e sem assinatura.

## Funcionalidades

- **Aprender a desenhar** — ~60 desenhos em 6 categorias (Animais, Fantasia, Veículos, Comida, Natureza, Diversão). Cada figura é um contorno vetorial construído em etapas, que a criança segue passo a passo.
- **Assistir** — o desenho se monta sozinho, etapa por etapa, pra ver como se faz antes de copiar.
- **Grade (quadrículas)** — liga uma grade com letras/números para copiar o desenho para uma folha de papel (A4) sem precisar de impressora.
- **Traçar foto** — carrega qualquer foto do aparelho e desenha por cima, com controle de transparência. Desenhos realistas e ilimitados.
- **Desenho livre** — tela em branco com todas as ferramentas.
- **Meus desenhos** — galeria que guarda as criações (no próprio navegador, via `localStorage`).
- **Pintar (balde)** — seleciona o balde, clica dentro de uma forma fechada e preenche o interior inteiro com a cor escolhida (flood fill), parando na borda.
- Paleta com 24 cores (inclui tons de pele), 3 espessuras de pincel, borracha, desfazer e limpar.

## Tecnologia

- HTML + CSS + JavaScript puro (sem framework, sem build).
- Desenho em `<canvas>`; as figuras-guia são `Path2D` renderizados num espaço virtual 240×240.
- Fonte **Fredoka** via Google Fonts.
- Sem backend. A galeria usa `localStorage` (fica só no navegador do aparelho).
- Arquivo único: `index.html`.

## Como rodar localmente

Basta abrir o `index.html` no navegador. Não precisa de servidor.

> Observação: para a câmera/foto e a galeria funcionarem bem, alguns navegadores preferem que a página seja servida por `http(s)` em vez de `file://`. Um jeito rápido:
>
> ```bash
> # Python
> python -m http.server 8000
> # depois acesse http://localhost:8000
> ```

## Publicar no GitHub Pages

O projeto é 100% estático (um `index.html` na raiz), então roda direto no Pages:

1. Suba o repositório para o GitHub com o `index.html` na raiz.
2. No repositório: **Settings → Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
4. Selecione a branch (`main`) e a pasta **/ (root)**. Salve.
5. Aguarde ~1 minuto. O endereço será `https://<seu-usuario>.github.io/<nome-do-repo>/`.

A fonte Fredoka é carregada do Google Fonts (precisa de internet), o que funciona normalmente no Pages. Todo o resto é offline.

## Instalar no celular/tablet (como app)

O projeto é um **PWA**: depois de publicado no Pages (https), dá para instalar na tela de início e usar em tela cheia, como se fosse um app instalado — inclusive offline.

- **Android (Chrome):** abra o link → menu (⋮) → **Adicionar à tela inicial** / **Instalar app**.
- **iPhone/iPad (Safari):** abra o link → botão **Compartilhar** → **Adicionar à Tela de Início**.

Arquivos que fazem isso: `manifest.webmanifest`, `sw.js` (service worker) e os ícones `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`. Mantenha todos na mesma pasta do `index.html`.

> Atenção: a instalação só funciona via **https** (o Pages já é https). Abrindo por `file://` o atalho/instalação não aparece.

## Licença

Uso pessoal/familiar. Ajuste como quiser.
