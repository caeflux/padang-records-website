# Site padangrecords.net — build, deploy, arquivos e armadilhas

> Parte do runbook do site (ver `CLAUDE.md` na raiz). Repo **público**: nada de token, código de download, link de
> painel, dado de fã ou de demo aqui. Receitas das tarefas comuns: `receitas.md`. Loja e `/g/`:
> `loja-e-link-presente.md`. Medição: `analytics.md`.

Índice: 1. Contexto · 2. Build por idioma · 3. Fluxo de deploy (Mac / Windows) · 4. Como editar sem truncar ·
5. Testar antes de publicar · 6. Conferir ao vivo · 7. Mapa de arquivos · 8. Armadilhas conhecidas · 9. Checklist

## 1. Contexto

- **Ao vivo:** https://padangrecords.net (HostGator, hospedagem compartilhada, cPanel).
- **Repo:** https://github.com/caeflux/padang-records-website. **Precisa ficar público**: o cron do cPanel clona por
  HTTPS sem chave; se virar privado, o deploy para sem avisar.
- **Deploy:** cron do cPanel a cada 20 min, nos minutos :00, :20 e :40 (medido em 18/09/2026 pelo `last-modified`
  do `index.html` contra a hora do push) → `git fetch origin main` + `reset --hard` + cópia para `public_html/` pelo
  `.cpanel.yml`. **Arquivo ou pasta nova só vai ao ar se estiver listado no `.cpanel.yml`.**
- **Dois computadores:** Mac (clone direto, no iCloud Drive) e Windows (cópia no OneDrive + clone em `/tmp`).
  **Antes de começar em qualquer um: `git pull` e `git log`**, o outro pode ter publicado. Já aconteceu de uma
  sessão no Windows oferecer refazer quatro blocos que já estavam no ar (19/09).

## 2. Build por idioma — obrigatório antes de todo push

Uma URL por idioma: PT na raiz (`/releases.html`) e `/en/`, `/es/`, `/de/`, `/fr/`, `/ja/` (`/de/releases.html`).
As versões de idioma são **geradas**: nunca edite nada dentro de `en/ es/ de/ fr/ ja/ release/ artists/ lab/`, nem
`sitemap.xml`, `robots.txt`, o bloco `<!-- seo:start … seo:end -->` do `<head>` ou o bloco `<!-- store:… -->` do
`shop.html`.

```bash
node build-i18n.js
```

Rode depois de qualquer mudança nas 8 páginas, em `i18n*.js` ou em `data/*.json`, e antes de todo commit. O build:

- aplica as traduções dos `data-i18n` (PT fica gravado na raiz, que é fonte e saída ao mesmo tempo);
- gera `<title>`, `meta description`, `canonical`, `hreflang` (6 idiomas + `x-default` → `/en/`) e `og:locale` a
  partir de `seo_title_<página>` / `seo_desc_<página>` do `i18n.js`;
- gera as páginas de release, artista e episódio da Lab (× 6 idiomas) a partir de `data/releases.json`,
  `roster.html` e `data/lab-series.json`; troca o `<iframe>` dos cards de release pela capa (`coverCards()`);
- traduz as fichas da loja por `data/store-i18n.json` e reescreve o bloco da loja a partir de `data/store.json`;
- reescreve `sitemap.xml` e `robots.txt`; sincroniza os contadores `pc-n` e `rel-count`;
- valida a sintaxe de todo `<script>` inline gerado (erro aborta). **Não valida PHP.**

Idempotente: a segunda rodada deve dizer `0 arquivos alterados`. Depois de mudança grande pode precisar de duas
passagens para assentar (a raiz é fonte e saída); só é problema se a terceira ainda alterar arquivos.

Texto novo em HTML ganha `data-i18n="chave"` + a chave nos 6 idiomas; sem chave, sai igual em todos. **Atributos
não são traduzidos** (`aria-label`, `title`, `alt` fixos saem em PT nos 6 idiomas): use texto oculto com
`data-i18n`. Página nova entra em `PAGES` no `build-i18n.js`, ganha as duas chaves `seo_*` e entra no `.cpanel.yml`.

Troca de idioma: o botão navega para a URL do idioma e salva a escolha em `localStorage` (`padang-lang`). Na
chegada, só essa escolha explícita redireciona, **nunca o idioma do navegador** (o Googlebot precisa ver cada URL
no idioma dela).

## 3. Fluxo de deploy

```
1. git pull                       (o outro computador pode ter publicado)
2. editar a FONTE: as 8 páginas da raiz, i18n*.js, data/*.json, track.js, blocks.css, player.js…
3. node build-i18n.js             (sem erro; 2ª rodada = "0 arquivos alterados")
4. node --check <cada .js editado>; php -l <cada .php editado>
5. git status --short → git add <caminhos da tarefa> → git commit -m "o quê + porquê" → git push origin main
6. o cron publica na rodada seguinte (:00, :20, :40) — conferir ao vivo (seção 6)
```

**`git add` sempre por caminho, nunca `-A`.** Outras sessões e ferramentas deixam arquivos soltos na pasta
(`.agents/`, `.codex/`, `AGENTS.md`, rascunhos); em 31/10/2026 um `git add -A` publicou prompts de outra sessão no
repo público. Adicione só os caminhos da tarefa (fontes editadas, pastas geradas, `sitemap.xml`, `robots.txt`) e
diga o que ficou de fora. Mudança que espera aprovação não fica aplicada na pasta: guarde como script fora do repo
e reaplique depois do OK, para um `git add` de outra sessão não publicar texto não aprovado.

**O build mexe em arquivos que você não tocou**: `events.html` (e os 6 idiomas) muda sozinho com a data, porque o
JSON-LD só lista eventos futuros; o `lastmod` do sitemap acompanha a data do commit. Se aparecer `events.html`
alterado sem você ter mexido, é isso: commit separado ("eventos passados saem do JSON-LD"), não misture.

**Sitemap e data do commit:** o `lastmod` vem de `git log -1 --format=%cs` por página. Receita limpa: commit → build
→ se só o `sitemap.xml` mudou, `git commit --amend` com ele → build de novo = `0 arquivos alterados`.

### Mac

```bash
cd "$HOME/Library/Mobile Documents/com~apple~CloudDocs/Padang Records"
export PATH="$HOME/.local/bin:/opt/homebrew/bin:$PATH"
git pull && node build-i18n.js && git status --short
git add <caminhos da tarefa> && git commit -m "…" && git push origin main
```

`gh` já está logado (`gh auth status`). Se precisar relogar: o Carlos roda no Terminal.app
`gh auth login --hostname github.com --git-protocol https --web` e depois `gh auth setup-git` (token colado no
terminal do app falhou duas vezes em 17/09).

### Windows / sandbox Linux (workspace no OneDrive + clone em /tmp)

```bash
cd /tmp
[ -d padang-deploy ] || {
  GH_PAT="<pat_here>"   # pedido ao Carlos no início da sessão; só para push; nunca commitar
  git clone "https://caeflux:${GH_PAT}@github.com/caeflux/padang-records-website.git" padang-deploy
  cd padang-deploy
  git config user.name "Carlos Eduardo"
  git config user.email "$(git log -1 --format=%ae)"   # mesmo e-mail dos commits dele
  cd ..
}
cd /tmp/padang-deploy && git pull
cp "/sessions/<session>/mnt/Website Padang Records/padang-final/<arquivo>" <arquivo>   # só FONTES alteradas
node build-i18n.js
git add <caminhos da tarefa>   # nunca -A
git commit -m "mensagem descritiva" && git push origin main
# depois do push, traga de volta ao OneDrive o que o build reescreveu na raiz
# (as 8 páginas recebem o PT e o bloco <!-- seo -->), senão a próxima cópia desfaz o build
```

Ferramentas do sandbox: `mcp__workspace__bash` (shell), `mcp__workspace__web_fetch` (não renderiza JS; bloqueado
para alguns domínios, como o CDN do SoundCloud), Chrome MCP para páginas pesadas (YouTube, Bandcamp, cPanel).

## 4. Como editar sem truncar

iCloud (Mac) e OneDrive (Windows) já **truncaram em silêncio** arquivos escritos direto por Edit/Write. Sintomas:
arquivo menor do que deveria, script quebrado no meio, JS que não valida, PHP que devolve 500.

- **Não é só arquivo grande.** O caso mais caro foi o `send-demo.php` (5 KB): ficou cortado dentro do repo desde
  31/05/2026, no meio do `if ($sent) {`, e o formulário de demo passou cinco meses fora do ar sem ninguém notar.
- `roster.html`, `events.html`, `i18n-bios.js`: altere por script Python (salvo fora da pasta sincronizada):

```python
from pathlib import Path
p = Path("roster.html")
s = p.read_text(encoding="utf-8")
assert s.count("texto antigo") == 1
s = s.replace("texto antigo", "texto novo")
p.write_text(s, encoding="utf-8")
```

- Depois de qualquer edição: compare tamanho e linhas com o HEAD (`git diff --stat`, `wc -c`), `node --check` nos
  JS, **`php -l` nos PHP** (o build não confere PHP).
- Strings de `i18n-bios.js` são JS com aspas simples: apóstrofo entra como `\'` (já houve um `d\\\'électronique`
  errado numa bio em francês).
- Depois de alterar um arquivo por Python, o `Write` recusa sobrescrever até reler o arquivo; e uma edição que falha
  em silêncio ("File has not been read yet") deixa o arquivo antigo: confira que o patch entrou.
- No zsh do Mac, `echo =====` falha (expansão `=cmd`); o grep do ambiente falha com regex de repetição limitada:
  use Python para buscas complexas. `grep -c` conta linhas, não ocorrências (13 linhas do `releases.html` têm dois
  cards cada): para contar, `grep -o … | wc -l`.

## 5. Testar antes de publicar

- O painel de preview do app **não lê a pasta do iCloud**: espelhe com `rsync` numa pasta temporária e sirva com
  `python3 -m http.server` (sem suporte a Range: seek de áudio não funciona nesse teste).
- No espelho local, **desligue o carregamento do GA4 e do Pixel** para não sujar a medição; o `gtag()` continua
  enfileirando no `dataLayer`, que é o que se inspeciona.
- O painel roda com `visibilityState: hidden`: IntersectionObserver não dispara e imagens/iframes `lazy` não
  carregam. Teste de animação de entrada ou lazy-load ali não vale como reprodução. O painel é Chromium; não há
  acesso ao Safari do Mac.
- A emulação de celular congela animações e transições CSS: **nada essencial pode depender delas**.
- **Teste em 375 px** tudo o que mexe em layout. No celular o roster tem 2 colunas com cards de ~136 px.
- Mudança de UX (player, grade, loja): mostre o resultado ao Carlos antes de publicar. O player de releases levou
  quatro deploys num dia (15/10) até fechar, e ele olhava a versão velha antes do cron.
- Bug que não se reproduz: pergunte aparelho e navegador antes da primeira hipótese; se ele só responder "persiste",
  **tire a dependência** em vez de tentar a terceira hipótese (capas da home, 19–20/09: a solução foi a capa deixar
  de depender do iframe).

## 6. Conferir ao vivo

- Diga ao Carlos a hora da rodada que vai publicar e avise quando entrou. Ele confere na hora e reclama rápido se
  não vê ("não vi a nova versão online").
- `curl` com **User-Agent completo de navegador** (o mod_security da HostGator devolve 406 para `-A "Mozilla/5.0"`
  puro, o que parece deploy que não saiu) e `?cb=<aleatório>`. `/index.html` responde 301 para `/`: confira
  `https://padangrecords.net/?cb=…`. Conferência por `curl`, não pelo navegador, para não gerar visita falsa.
- Espera sem `sleep` em primeiro plano: laço `until` em segundo plano consultando a URL a cada minuto, comparando a
  página ao vivo com o commit (byte a byte, ou o tamanho de `roster.html`/`i18n-bios.js` servidos × locais).
- **Uma rodada pode atrasar ou falhar** (11/11: pushes de 14:25 e 14:34 só entraram às 14:53). Não conclua "deploy
  quebrado" antes da rodada seguinte.
- JS e CSS têm cache de 5 min (`.htaccess`): logo depois do deploy o navegador pode juntar HTML novo com JS velho.
  `blocks.css` é versionado na URL (`blocks.css?v=AAAAMMDDx` em `index.html` e `releases.html`): ao mudar, suba a
  versão nos dois. O mesmo vale para `g/page.html` (`gift.css`/`gift.js`). O Safari às vezes segura o HTML mesmo com
  `no-cache`: fechar e reabrir a aba.

## 7. Mapa de arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Home: hero (capa do último release em `img/hero.jpg`), roster em carrossel, releases recentes, Padang Complete, Latest Signal, ticker `.tkr`, PadangTV, newsletter |
| `roster.html` | Artistas: grade de cards + modal de bio; array JS embutido; deep link `roster.html#artist=<slug>`; tem o script do botão ☰ do menu (já sumiu num commit: confira ao mexer) |
| `releases.html` | Catálogo por ano; card = capa + play (o build troca o iframe pela capa); nome do artista linka `/release/<slug>/`; filtro EP/LP/VA lê o tipo do card, não o texto da etiqueta; Padang Complete no fim |
| `events.html` | Eventos: card + modal; dicionário `EVDATA` inline; JSON-LD `MusicEvent` só dos futuros (gerado) |
| `lab.html` | Episódios da Lab Series; cada card linka `/lab/ep-<n>-<artista>/` (feito pelo build) |
| `about.html` | Linha do tempo 2013→hoje (chaves `tl_<ano>_t/_d` em `i18n-extra.js`) + parágrafo fixo em inglês, sem chave, com o número do último episódio da Lab escrito à mão |
| `demo.html` + `send-demo.php` | Formulário de demo (valida SoundCloud/Drive/Dropbox); o PHP envia e-mail ao contact@ e grava a demo na lista do admin |
| `send-newsletter.php` + `newsletter.js` | Inscrição: honeypot + validação, e-mail `[newsletter] <lang> <email>` ao contact@ (fallback FormSubmit); evento `newsletter_signup` |
| `shop.html` | Padang Store (cards de `data/store.json`, ficha do produto, checkout embutido, estoque ao vivo via `store.php`) + Spreadshirt |
| `store.php`, `sync-store.js`, `data/store.json`, `data/store-i18n.json` | Loja: ver `loja-e-link-presente.md` |
| `404.html` | Página "signal lost" |
| `build-i18n.js` | O build (Node, sem dependências) |
| `track.js` | GA4: `outbound_click`, UTMs, `language_selected`, `follow_click` (ver `analytics.md`) |
| `player.js` + `blocks.css` | Player: play do card troca a capa pelo embed grande do Bandcamp e o card ocupa 2×2; um embed por vez; dock fino no rodapé com capa pequena e "now playing // artista — álbum"; evento `embed_play` |
| `sync-lab.js`, `data/lab-series.json` | Episódios da Lab: completa duração, capa, descrição e tracklist a partir do SoundCloud (só campos ausentes; `--force`, `--ep N`); nunca sobrescreve tracklist escrita à mão |
| `data/releases.json` | Fonte canônica do catálogo (data desc): páginas de release, sitemap, contadores |
| `i18n.js` | Nav, genéricas, `seo_*`, `rel_*`, `pc_*`, `nl_*`, `ar_*` (página de artista) |
| `i18n-bios.js` | Bios EN/ES/DE/FR/JA (PT é a fonte, em `roster.html`) |
| `i18n-extra.js` | Eventos, Lab, demo, loja (`store_*`), linha do tempo |
| `i18n-lab.js` | Títulos dos episódios (`ep<N>_t`) |
| `img/artists/`, `img/hero.jpg`, `img/logo-full.png`, `img/logo.svg`, `img/padang-logo.png`, `img/og-padang.jpg` | Fotos, hero, logos. Os logos saem do original do Drive (`Arquivos Padang/Marketing/PADANG LOGO/padang white2.png`, 5000 px; coroa 1,70:1, lockup empilhado 1,44:1), nunca de redesenho. Imagem tem cache de 30 dias `immutable`: ao trocar uma no mesmo nome, suba o `?v=` em todas as referências |
| `fotos artistas/<slug>/` | Onde o Carlos deixa fotos e bios originais (entrada, não é servido) |
| `en/ es/ de/ fr/ ja/`, `release/`, `artists/`, `lab/`, `sitemap.xml`, `robots.txt` | **Gerados** |
| `admin/` | Área restrita (login Supabase com allowlist): relatórios e royalties a partir do CSV do Bandcamp, insights, checklist, e `demos.html` + `demos.js` + `demos.css` + `demo-reply.php` (triagem e resposta de demos). Sem GA/Pixel, noindex |
| `artist/` | Portal do artista: login próprio, receita líquida e saldo por RPC sem dado pessoal; PT/EN; sem GA/Pixel, noindex, não linkar no site |
| `g/` | Link-presente (ver `loja-e-link-presente.md`); sem GA/Pixel, noindex, não linkar |
| `.cpanel.yml` | Script de deploy (`cp -R` + `chmod`); `chmod` só nas pastas de idioma, não aumentar o `maxdepth` (afetaria o resto do `public_html`) |
| `.htaccess` | HTML `no-cache`, CSS/JS 5 min, imagens 30 dias; 301 de `http://`, `www.` e `index.html` para `https://padangrecords.net/<url limpa>`, com proteção contra loop |

## 8. Armadilhas conhecidas

- **Cron de 20 min, não 5.** Push logo depois de :00/:20/:40 espera a rodada seguinte.
- **Pastas geradas**: editar `en/…`, `release/…`, `sitemap.xml` ou o bloco `<!-- seo -->` à mão se perde no próximo
  build.
- **Host único**: o 301 do `.htaccess` evita quatro cópias do site para o Google; ao mexer no `.htaccess`, confira
  que `/admin/` e `/g/<token>` continuam abrindo.
- **`<nav>` herda o estilo do menu global** (fixo no topo): para anterior/próximo dentro da página, use `div`.
- **Nome de artista quebrando com hífen** no card: o CSS só quebra entre palavras (sem `hyphens:auto` nem
  `overflow-wrap:anywhere`); no rodapé do card, reticências.
- **Classe `.cta` da home** já vazou para o card "+N more": ao criar classe, confira se o nome não colide.
- **Embed do Bandcamp**: player grande (`size=large/artwork=none/tracklist=true`) = 120 px de controles + lista;
  largura interna máxima 700 px; `t=N` pré-seleciona a faixa; sem autoplay; só emite `postMessage("playerinited")`
  (não dá para saber a faixa tocando nem desenhar espectrograma). O Carlos quer a tracklist inteira visível no
  primeiro clique e um álbum por vez.
- **Release só no site depois de público no Bandcamp**: com o álbum em rascunho, embed e links não funcionam.
- **SoundCloud bloqueia hotlink de avatar** às vezes: o roster degrada para gradiente + iniciais (`probe.onerror`).
  Solução permanente: foto em `img/artists/`. Link do SoundCloud se valida por oEmbed (a página devolve 200 até para
  faixa inexistente).
- **`.crdownload`**: foto salva pelo Chrome aparece primeiro como `.jpg.crdownload`; espere terminar.
- **YouTube por `web_fetch`** estoura o tempo (página pesada): use o Chrome e o `ytInitialData`.
- **Data de lançamento do Bandcamp** não vem nas metas `og:`: leia o `data-tralbum` (`current.release_date`).
- **Instagram da label é `@padang.records`** (com ponto). O site já apontou para `@padangrecords` (inexistente) em
  todas as páginas e no JSON-LD até 31/10. O `@PadangRecords` da faixa do PadangTV na home é o handle do YouTube.

## 9. Checklist ao fim de qualquer edição

- [ ] `node build-i18n.js` rodado; 2ª rodada = 0 arquivos alterados
- [ ] `node --check` nos JS e `php -l` nos PHP editados
- [ ] tamanho e linhas comparáveis ao HEAD (truncamento)
- [ ] `git status --short` lido; `git add` só dos caminhos da tarefa
- [ ] commit com mensagem clara (o quê + porquê) e push para `main`
- [ ] hora da rodada dita ao Carlos; conferido ao vivo com `?cb=` e User-Agent completo
