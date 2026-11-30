# Página de download do app

Branch: `feat/download-page` · Período: 30/11/2026

## Para quem usa

- **Página para baixar o Kolae no Android:** <https://thesatiru.github.io/kolae-mobile/>, com o
  que o app faz, como funciona em três passos, a parte para donos de quadra, a equipe e o passo a
  passo da instalação do APK (inclusive o aviso do Play Protect).
- No computador, um **QR code** abre a página no celular, já no download.
- A página mostra sozinha a **versão, o tamanho e a data** do APK mais recente, e o código
  **SHA-256** para conferir o arquivo. Enquanto o APK não estiver na release, o botão mostra
  "APK em breve".

## Para quem desenvolve

- `site/index.html` (desenho do João, texto reescrito fiel ao app da v1.0: nada de times,
  rachas ou eventos, que não existem), `site/img/` (símbolo em SVG a partir do `Logo.tsx` e o
  ícone do app em 192 px).
- `.github/workflows/pages.yml` publica `site/` no GitHub Pages a cada mudança na `main`.
  Precisa ativar uma vez: Settings › Pages › Source = GitHub Actions.
- O APK vai **só na release**, com o nome `kolae.apk`; o botão aponta para
  `releases/latest/download/kolae.apk` e os dados vêm de `api.github.com/.../releases/latest`.
- Acessibilidade: abas dos passos com `tablist`/`tabpanel` e setas, sem troca automática com
  "reduzir movimento" (nem depois de tocar), painéis escondidos do leitor de tela quando
  inativos, celular decorativo escondido, link "Pular para o download".
- Conferida no Edge sem janela em 390 px (celular) e 1366 px: nada passa da largura da tela.
- Equipe: João Pedro Slengman (@Slengm4n), Rafael Lana dos Santos (@Thesatiru), Kaue Boscariol
  (@kauebbs) e o Prof. Jeferson Roberto de Lima (orientador).
