# Site — estruturas de dados e receitas das tarefas comuns

> Parte do runbook do site (ver `CLAUDE.md` na raiz). Build, deploy e armadilhas: `site.md`. Repo público.
>
> Texto novo escrito por nós sobre artista ou release (bio, linha do tempo, texto de release) vai ao ar só depois de
> o Carlos ver PT e EN e dar o OK. Mudança que ele mesmo pediu e descreveu (corrigir dado, trocar texto que ele
> mandou, subir episódio) se publica e se avisa a hora da rodada do cron.

Índice: Estruturas (roster, evento, release) · Artista novo · Release novo · Corrigir release · Trocar o texto de um
release · Episódio da Lab Series · Evento · Foto de artista

## Estruturas de dados

### Entrada do roster (`roster.html`)

```js
{n:"NomeArtístico",c:"BR",s:1,sc:"https://soundcloud.com/handle",bc:null,p:"https://i1.sndcdn.com/avatars-XXX.jpg",yt:null,r:[["album_id","Título"]],va:[["va_id","VA Título"]],b:"<b>Nome</b>, Cidade, País. Bio...",e:D}
```

- `n`: nome de palco (exibição e chave). `c`: país (BR/PT/GR…). `s`: 1 = confirmado, 0 = em revisão.
- `sc`: URL do SoundCloud (pode ser busca). `bc`: Bandcamp próprio do artista ou `null` (preenchido, aparece "on
  bandcamp" no modal; preencher conforme o Carlos informar).
- `p`: avatar (hotlink do SoundCloud ou `./img/artists/<slug>.jpg`; há fallback para gradiente + iniciais).
- `yt`: `null` ou `[["Rótulo","id_do_video"]]`.
- `r`: EPs/LPs do artista na Padang, `[["album_id","Título"]]`.
- **`va`: só as VAs que o artista compilou.** O site exibe o campo como "coletâneas · compiladas por". Artista que
  só tem faixa numa VA **não** entra em `va:`; a participação vai no texto da bio (ver "Release novo").
- `b`: bio em PT com `<b>` nos destaques; e-mail do artista nunca no corpo. `e`: e-mail ou `D` (constante →
  demos@padangrecords.net).
- Posição alfabética: `grep -nE '^\{n:"' roster.html`.

### Evento (`events.html`)

```html
<div class="ev">
  <div class="dt">
    <div class="fest-logo" style="..."><span>XX</span></div>
    <div class="day">DD</div><div class="mo">mmm/YY</div>
  </div>
  <div class="body">
    <span class="tag fest">festival</span>
    <span class="tag label">padang artists</span>
    <div class="name" data-i18n="ev_<slug>_n">Texto padrão em inglês</div>
    <div class="lineup" data-i18n="ev_<slug>_lu">Datas, palcos, quem da Padang</div>
    <div class="lineup-avs"><a href="..." class="av"><img src="..."><span>Artista</span></a></div>
    <div class="loc" data-i18n="ev_<slug>_loc">país · cidade · local</div>
  </div>
  <span class="arr">→</span>
</div>
```

Registrar também no `EVDATA` (title, about, site, tickets) e as 3 chaves em `i18n-extra.js` nos 6 idiomas.

### Release (`data/releases.json`)

Campos: `slug`, `url`, `title`, `artist` (`null` = VA), `released` (ISO), `released_label` ("02 Sep 2026"), `lastmod`,
`tracks`, `album_id`, `type` (`EP`/`LP`/`VA`), `beatport_url` (ou `null`: sem botão Beatport), `cover_url`
(`https://f4.bcbits.com/img/a<art_id>_10.jpg`), `description_en` e `credits` (do Bandcamp, ou `null`), `tracklist`
(`[{"n":1,"title":"…","duration":449}]`).

O build gera `/release/<slug>/` × 6 (capa, tracklist, embed, Buy on Bandcamp/Beatport, frase indexável traduzida,
JSON-LD `MusicAlbum`, link para o roster e "mais de <artista>") e põe no sitemap. Contadores `<b class="pc-n">` e
`<span class="rel-count">` são sincronizados pelo build; os de `index.html` (`N releases`, `+N`) são à mão.

**Desconfie de `artist: null`.** Já houve EPs de um artista só gravados como VA (Byte Boulevard do Stancke,
Isolation Protocol do DMnT; corrigidos em 01/11) e artista duplicado no título vindo do próprio Bandcamp ("Yildun
Theory - Yildun Theory - …"). Confira `artist` e `type` no `data-tralbum`.

## Artista novo

1. Dados: SoundCloud (bio, avatar) e o que o Carlos mandou (`fotos artistas/<slug>/`). Só fatos verificáveis; bio
   de quem não está no roster não se escreve de cabeça. Para o tom, ver a voz da label na skill `padangweb`.
2. Entrada em `roster.html` na posição alfabética; foto local em `img/artists/<slug>.jpg` quando houver.
3. Bios EN/ES/DE/FR/JA em `i18n-bios.js`, antes do próximo artista alfabético.
4. Mostrar a bio em PT e EN ao Carlos; publicar com o OK.
5. Fluxo de deploy. A página `/artists/<slug>/` nasce no build.

## Release novo

Só depois de o álbum estar **público** no Bandcamp (em rascunho, embed e links não funcionam). Grafia, ordem e
artistas: os do Bandcamp publicado (podem diferir do Beatport/Proton; releia o `data-tralbum` depois de publicar).

1. Dados do Bandcamp: `https://padang.bandcamp.com/album/<slug>`, JSON `data-tralbum` (`current.id` = album_id,
   `art_id`, `trackinfo`, `current.about`, `current.credits`, `current.release_date`).
2. `data/releases.json`: acrescentar no topo a entrada com todos os campos; `beatport_url` quando houver.
3. `index.html`: trocar o card ★ LATEST e rebaixar o anterior a card normal; somar 1 em `N releases` (todas as
   ocorrências) e no `+N`; legenda e iframe da Latest Signal; release no ticker `.tkr` (2×: o loop é duplicado).
4. **Hero**: `img/hero.jpg` = capa do último release, 1800 px de largura, JPEG q82, cortada para tirar letreiro,
   coroa e textos laterais da arte (no Nyctophilia III ficou 1800×1292). O CSS de `.hero .hb::before` já aponta
   para ela.
5. `releases.html`: trocar o ★ LATEST do ano e somar no contador do ano.
6. Roster:
   - EP/LP de artista do roster: `r:[["album_id","Título"]]` e o release na lista "Pela Padang Records" da bio, em
     PT (`roster.html`) e nos 5 idiomas (`i18n-bios.js`).
   - VA: o(a) compilador(a) ganha o release em `va:`. **Cada artista do roster com faixa na VA ganha uma frase na
     bio**, PT e 5 idiomas, seguindo o padrão daquela bio (antes do "Booking:/Contact:" quando existe). No
     Nyctophilia III foram 8 artistas. Bio é texto público: PT e EN para o Carlos antes de publicar.
7. Linha do tempo do ano em `about.html`: chaves `tl_<ano>_t` e `tl_<ano>_d` em `i18n-extra.js` (6 idiomas),
   marcando o novo como ★ latest.
8. `node build-i18n.js` → páginas do release, card linkado, sitemap, contadores `pc-n`/`rel-count`.
9. Fluxo de deploy.

## Corrigir release já publicado

Correção em catálogo publicado só com o OK do Carlos e em tarefa separada (não junto com vídeo ou outra coisa).
Além do `data/releases.json` (`artist`, `type`, `description_en`, que pode dizer "Various Artists… compilation"),
mexer nos **cards escritos à mão** em `releases.html` e `index.html` (classe, selo EP/VA, título do player, `alt`
da capa, artista no rodapé) e na lista `r:`/`va:` do artista no `roster.html`. Exemplo: commit `b2a82b14` (01/11).
Uma auditoria `releases.json` × Bandcamp (`artist`, `type`, grafia) acha os outros casos de uma vez.

## Trocar o texto de um release

O texto mora em lugares separados: `description` do Bandcamp, `description_en` do `data/releases.json` (que
alimenta `/release/<slug>/`) e a descrição do preview no SoundCloud. Trocar num não muda os outros.

- Texto já publicado no Bandcamp só se troca com ordem dele.
- Texto de artista ou curadora (VA) entra palavra por palavra. Se chegou como legenda de WhatsApp, tirar só os
  asteriscos de negrito e as linhas de legenda do fim (`Compiled by @…`, `Presenting following artists`,
  `Artwork by @…`, `BUY HERE`, `STREAM HERE`); compilação e arte ficam nos créditos.
- No site: atualizar `description_en` → build → commit (ex.: `3e702aec`, 12/11).

## Episódio da Lab Series

1. `data/lab-series.json`: acrescentar no topo `{ep, title, subtitle, sc_url, track_id, date, tags}` (`"live"` em
   `tags` = gravação ao vivo).
2. `node sync-lab.js` → duração, capa, descrição, tracklist (se estiver na descrição do SoundCloud). Tracklist
   mandada pelo artista: à mão no campo `tracklist`. Tracklist com horários é o conteúdo que mais falta nessas
   páginas (em 31/10 só 7 episódios tinham).
3. `lab.html`: card na grade (+ destaque `.news` se for o caso; para a página do episódio usar o relato, pôr
   `"story": "<prefixo>"` no JSON) e a chave `ep<N>_t` em `i18n-lab.js`.
4. `about.html`: atualizar o número do episódio no parágrafo fixo em inglês ("now at EP.NN"); ele não tem chave e
   já ficou três episódios atrasado.
5. `node build-i18n.js` → `/lab/<slug>/` × 6, card linkado, sitemap e página do artista.

Texto do episódio: o Carlos costuma dar o ângulo (ex.: VORG no Arkana, "a apresentação mais aclamada do período do
crepúsculo"). Pergunte antes o que não dá para verificar.

## Evento

1. Card em `events.html`, em ordem cronológica, na seção de próximos (ou no histórico, se já passou).
2. Entrada no `EVDATA` (title, about, site, tickets).
3. 3 chaves em `i18n-extra.js` (`ev_<slug>_n`, `_lu`, `_loc`) nos 6 idiomas.
4. Chips do lineup com avatar do SoundCloud ou foto local.
5. O JSON-LD `MusicEvent` é gerado só para eventos futuros: o evento sai dele sozinho quando a data passa.

## Foto de artista para local

1. O Carlos deixa a foto em `fotos artistas/<slug>/` ou `fotos artistas/<slug>.jpg` (esperar sumir o `.crdownload`).
2. Copiar por Python para `img/artists/<slug>.jpg`.
3. Trocar o `p:` no `roster.html` e qualquer chip em `events.html` que use o avatar antigo.
4. Deploy.
