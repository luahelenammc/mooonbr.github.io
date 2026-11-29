# Portal da Moon

[Abra o portal](https://www.mooon.com.br/) · [IA e projetos de Lua Helena](https://www.luahelena.com.br/ia/?lang=pt) · [Moon Source](https://www.luahelena.com.br/moonsource/?lang=pt)

O portal é uma porta visual de atalhos com estética de desktop nostálgico. A página inicial agrupa destinos de nostalgia, redes sociais, música, TV e jogos. Os ícones abrem os destinos em uma nova guia.

## IA e projetos públicos

Conheça as quatro arquiteturas públicas de IA e receba uma recomendação de módulos baseada no contexto que sua própria IA já conhece: [Bootstrap de Configuração Personalizada de IA](https://github.com/luahelenammc/Moon-Cortex/blob/main/AI_ECOSYSTEM_BOOTSTRAP.md).

## Como as peças se encaixam

```mermaid
flowchart TD
    home["index.html · desktop e menu"]
    styles["common.css · estilos compartilhados"]
    icons["images/ · ícones e imagens locais"]
    shortcuts["atalhos · destinos internos e externos"]
    home --> styles
    home --> icons
    home --> shortcuts
```

## Onde editar

- A lista `ICONS` em `index.html` define os atalhos da área de trabalho e do menu.
- `common.css` guarda estilos usados por mais de uma página; a página inicial também contém estilos locais.
- `images/` reúne os ícones e outras imagens do portal. Alguns recursos visuais vêm de URLs externas, então uma cópia local não é totalmente autônoma.
- Há páginas locais para [playlists nostálgicas](/musicas.html), [música com IA](/aimusic.html), [Moon TV](/tv/index.html) e [Pokémon](/pokemon.html). As pastas e subprojetos mantêm seus próprios arquivos e fluxos.

## Prévia e compatibilidade

Na raiz do repositório, rode:

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000/`. O código muda a disposição dos ícones para duas ou três colunas em dispositivos móveis, conforme a largura da janela ou o tipo de ponteiro. Isso descreve a lógica existente; confira a interface real depois de alterações visuais. O atalho de idioma depende de um serviço de tradução externo.

O repositório publica arquivos estáticos no domínio configurado em `CNAME`. Não há manifesto de build na raiz. Este README não altera configuração de hospedagem nem promete funcionamento offline dos recursos externos.

## Autoria

Portal autoral de Lua Helena Moon Martins Cardoso. Mais sobre o trabalho público: [IA e projetos](https://www.luahelena.com.br/ia/?lang=en) · [Moon Source](https://www.luahelena.com.br/moonsource/?lang=en) · [GitHub](https://github.com/luahelenammc).
