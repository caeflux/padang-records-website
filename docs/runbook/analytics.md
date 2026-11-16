# Analytics — GA4, Meta Pixel e UTMs

> Parte do runbook do site (ver `CLAUDE.md` na raiz). Como ler os números e refazer análises de venda e audiência:
> skill `padangweb` (`references/audiencia-dados.md`).

## GA4 `G-355LVX96J2`

Nas 8 páginas e nas páginas geradas de release, artista e episódio. **Nunca** em `/admin/`, `/artist/` e `/g/`.

| Evento | Onde | Parâmetros |
|---|---|---|
| `outbound_click` | `track.js` — clique (e clique do meio) em link para Bandcamp, Beatport, SoundCloud, Spotify, YouTube, Spreadshop, Padang Store | `platform`, `page`, `release_slug`, `lang`, `link_url` |
| `follow_click` | `track.js` — clique em `a[data-follow]` (seguir a label no Bandcamp: Padang Complete, newsletter, convite após inscrição) | `platform`, `placement`, `page`, `release_slug`, `lang` |
| `language_selected` | `track.js` — botão de idioma | `lang`, `from_lang`, `page` |
| `embed_play` | `player.js` — play no card (abre o embed do Bandcamp); `track.js` também conta a janela perdendo o foco para um iframe (heurística, 1× por iframe por pageview) | `platform`, `page`, `release_slug`, `album_id`, `lang` |
| `demo_submit` | `demo.html` — envio aceito | `genre`, `lang` |
| `newsletter_signup` | `newsletter.js` — inscrição aceita | `lang`, `page` |
| `checkout_open` | `shop.html` — abre o checkout embutido da Padang Store | `platform` (`padangstore`), `page`, `product`, `lang` |

`page` = `index`, `releases`, `roster`, `lab`, `events`, `about`, `demo`, `shop`, `release`, `artist` ou
`lab_episode`. `lang` = idioma da URL.

**Na interface do GA4 (clique do Carlos ou com ele logado):** marcar como eventos-chave `outbound_click`,
`demo_submit`, `newsletter_signup`; registrar como dimensões personalizadas (escopo evento) `platform`,
`placement`, `page`, `release_slug`, `lang`, `from_lang`, `genre`, `album_id`. Em 19/09 isso estava pendente:
confira antes de montar relatório por parâmetro.

O Google Ads está vinculado a esta propriedade (a tag do site foi reaproveitada; nenhuma tag nova). O público "All
Users of Padang" vem daqui.

## UTMs

`track.js` acrescenta em runtime, em todo link para Bandcamp, Beatport e Padang Store,
`utm_source=padangrecords.net&utm_medium=<page>&utm_campaign=<release_slug|catalog>&utm_content=<lang>` (o bloco
Padang Complete usa `utm_campaign=full-discography` via `data-release`; a loja, `padang-store`). Não mexe em UTMs de
terceiros e preserva query strings. O relatório de vendas do Bandcamp mostra o referrer; as vendas guardadas no
admin anteriores às UTMs não têm esse dado.

## Meta Pixel `2047697899170790`

- `PageView` — automático nas páginas públicas
- `Lead` — `demo.html` quando `send-demo.php` devolve ok (payload com o gênero)
- `ViewContent` — `roster.html` ao abrir o modal de artista (nome) e `events.html` ao abrir o modal de evento (id)
- `Contact` — clique em qualquer `mailto:`

## Testar sem sujar a medição

No espelho local, desligue o carregamento do GA e do Pixel e inspecione o `dataLayer` (o `gtag()` continua
enfileirando). No site ao vivo, confira por `curl`, não pelo navegador.
