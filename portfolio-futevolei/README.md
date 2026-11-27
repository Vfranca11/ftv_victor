# Victor — Portfólio de Futevôlei

Site pessoal estático feito com HTML5, CSS3 e JavaScript puro. O projeto apresenta a história do Victor, uma introdução ao esporte, fundamentos, galeria ampliável e valores ligados à prática.

## Executar localmente

Abra `index.html` no navegador ou inicie um servidor estático na pasta `portfolio-futevolei` (por exemplo, `python -m http.server 8000`) e acesse `http://localhost:8000`.

## Publicar no GitHub Pages

1. Envie o conteúdo desta pasta para a raiz de um repositório GitHub.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e `/ (root)`.
3. Salve. O GitHub Pages publicará o `index.html` usando os caminhos relativos de CSS e JavaScript deste projeto.

O `index.html` precisa ficar na raiz do repositório, ao lado das pastas `css`, `js` e `assets`. O site publicado, incluindo as fotografias e o vídeo, ficará acessível publicamente na internet.

## Fotos e vídeo

As fotos autorais ficam em `assets/images/` e o vídeo da quadra em `assets/videos/partida-na-quadra.mp4`. As imagens da galeria abrem ampliadas; o vídeo tem controles nativos para reproduzir, pausar e ajustar o volume. Para atualizar a mídia, substitua os arquivos mantendo os nomes, ou altere seus caminhos no HTML e no CSS.

O rodapé não inclui links de redes sociais. Se quiser adicioná-los, inclua os endereços dos perfis no HTML.

## Estrutura

```text
portfolio-futevolei/
├── index.html
├── css/style.css
├── js/script.js
├── assets/images/
│   ├── hero/
│   ├── sobre/
│   ├── fundamentos/
│   └── galeria/
├── assets/icons/
├── assets/videos/
│   └── partida-na-quadra.mp4
└── README.md
```
