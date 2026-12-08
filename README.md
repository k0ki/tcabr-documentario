# Landing page do documentário "A energia das estrelas" (TCABR · IFUSP)

Publicada em https://k0ki.github.io/tcabr-documentario/ — destino do QR do banner (bit.ly/tcabr-doc).

- `index.html`: página única (HTML + CSS + JS, sem dependências). Texto didático sobre o projeto, plasma e física nuclear;
  termos em amarelo abrem cartões com explicação mais funda.
- `img/`: foto do TCABR e logotipo.

## Quando o documentário estiver no ar
Abra `index.html`, procure `const VIDEO_ID = "";` perto do fim e coloque o ID do vídeo do YouTube
(a parte depois de `v=` no endereço). Faça commit e push: o quadro "EM BREVE" vira o player do vídeo.
Se for outro formato (podcast etc.), troque o bloco `<div class="video">` pelo embed correspondente.
