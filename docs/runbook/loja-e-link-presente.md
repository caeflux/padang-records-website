# Padang Store (Nuvemshop) e link-presente (/g/)

> Parte do runbook do site (ver `CLAUDE.md` na raiz). Repo público: nenhum token, segredo, código de download ou
> link de painel aqui. Operação da loja (operador, banners, token): skill `padangweb`, `references/loja.md`.

## Padang Store — a experiência de compra mora no site

**Regra do Carlos:** a compra do merch acontece inteira dentro do padangrecords.net. Para ele, qualquer clique que
leve à loja Nuvemshop ("o site antigo", "a outra página") é defeito, mesmo quando a limitação é da plataforma
(01/11). E tudo o que aparece no site sai nos 6 idiomas, inclusive o que vem da API ("quando clica na peça não tem
tradução", 02/11).

Loja: https://padang-records-store.com.br (Nuvemshop, plano Essencial, tema Morelia, operada pela Hammerhead
Clothing). Envio só no Brasil; o hero da seção 01 tem botão de WhatsApp para quem compra de fora.

### Como o `shop.html` funciona hoje

- Cards gerados de `data/store.json` (bloco `<!-- store:start … store:end -->`, reescrito pelo build; nunca à mão),
  com seletor de tamanho. Tamanhos esgotados ficam desabilitados e o preço se atualiza pelo `store.php`.
- Clique na foto ou no nome abre a **ficha do produto no próprio site** (galeria, preço, tamanhos, descrição e tabela
  de medidas vindas da API).
- "comprar agora" abre o **checkout embutido** num painel (`#ck`, iframe de `/comprar/<id_da_variação>-1`, que faz
  302 para o checkout). A barra do painel só tem ✕. Sem tamanho escolhido, o botão destaca o seletor.
  Cmd/Ctrl-clique abre o checkout em aba. Evento GA4 `checkout_open`.
- "Abrir Padang Store" e "coleção completa" **rolam até os produtos**; não abrem a loja.
- Só o checkout aceita iframe: as outras páginas da Nuvemshop mandam `frame-ancestors` só para domínios dela. Não há
  checkout headless. Cookies do carrinho funcionam no iframe no Chrome; no Safari seriam de terceiro (domínio
  próprio resolveria).
- **Pagamento real (cartão/Pix) dentro do iframe nunca foi testado**: diga isso ao entregar mudança no checkout.
- `track.js` trata o domínio da loja como platform `padangstore` (UTM `utm_campaign=padang-store`). Chaves de
  interface `store_*` em `i18n-extra.js`.

### Tradução das fichas — `data/store-i18n.json`

Frase por frase: o build troca cada frase PT do produto (título, descrição, características do tecido, cabeçalhos
da tabela) pela do idioma. **Frase nova escrita pelo operador aparece em português até entrar nesse arquivo**: ao
sincronizar produto novo, procure frases sem tradução. Tamanhos ficam P/M/G/GG e a tabela diz "Size (BR)".

### Catálogo sincronizado — `sync-store.js` → `data/store.json`

- `node sync-store.js` (sem dependências): usa a **API oficial** se existir `~/.padang/nuvemshop.json` com
  `access_token`; senão lê a vitrine pública (sitemap + `LS.variants`). Rode antes do build quando houver produto ou
  preço novo.
- API: base `https://api.nuvemshop.com.br/2025-03/<store_id>`, `Authorization: Bearer`, User-Agent obrigatório,
  `per_page` ≤ 200, limite de ~40 requisições em rajada / 2 por segundo.
- A API devolve as fotos em PNG original (~2 MB): o sync troca pela variante WebP de 1024 px do CDN (~270 KB). Há
  fallback local.
- `store.php` (no `.cpanel.yml`) devolve estoque e preço ao vivo com cache de 5 min; usa a API se houver o arquivo
  de credencial no servidor, fora do `public_html`; senão lê as páginas públicas. Depois de trocar o token, espere o
  cache e confira que responde `source: api`.
- Primeira autorização / token novo: `node sync-store.js --authorize-url` → instalar o app na loja →
  `node sync-store.js --auth "<URL de redirect com ?code=>"` (o code vale 5 min). Detalhes e armadilhas na skill.

### Domínio próprio da loja (pendente)

Um subdomínio do padangrecords.net para o checkout foi aceito e adiado pelo Carlos ("deixa pra depois", 01/11).
Confirmar o nome com ele ao retomar (ele respondeu `loja.` e o que foi cadastrado na Nuvemshop foi `shop.`). Quando
o domínio estiver ativo e com SSL, trocar o endereço em: `STORE_URL` do `sync-store.js` (e re-sincronizar), hero do
`shop.html`, regex `padangstore` do `track.js`, `store.php`.

## Link-presente (`/g/`) — códigos do Bandcamp que o DJ repassa aos amigos

- Cada campanha = um DJ + um álbum + N códigos de download gerados no Bandcamp. O DJ recebe **um link de painel**
  (`padangrecords.net/g/<20 hex>`); o painel cria **um link único por amigo** (`/g/<12 hex>`). A página do amigo
  mostra a capa como um ingresso e o botão leva a `padang.bandcamp.com/yum?code=…` com o código preenchido.
- Os links são a credencial: quem tem o link do painel distribui os códigos. Nunca publicar, nunca commitar. A pasta
  não tem GA/Pixel (as URLs levam o token) e responde `X-Robots-Tag: noindex`. **Não** pôr `/g/` no `robots.txt`: os
  robôs de prévia (WhatsApp, Instagram) precisam ler a página.
- Distribuidor no Supabase (projeto do admin), tabelas `padang_gift_campaigns` / `_codes` / `_tickets` com RLS e sem
  policies; tudo passa por funções `security definer`: `padang_gift_load` (abre painel ou ingresso),
  `padang_gift_sent` (DJ confirma o envio), `padang_gift_claim` (devolve o código no toque em resgatar),
  `padang_gift_peek` (só leitura, usada pelo `index.php`) e `padang_gift_admin_load` (carga, protegida por segredo
  guardado só como hash).
- Carga de campanha nova: gerar os códigos no Bandcamp, salvar a lista em `website track sales/codigos-artistas/`
  (gitignored) e rodar o `carregar.py` de lá. O script confere o SHA-256 dos códigos (unidos por `\n`, com `\n` no
  fim, calculado no Bandcamp, no arquivo e no Supabase). Segredo em `~/.padang/`.
- **Só em inglês** (decisão do Carlos, 12/11/2026): página do amigo, painel, mensagem pronta e cartão de prévia. Sem
  seletor de idioma.
- **Números são só do artista.** A página do amigo não mostra nem recebe quantos presentes existem, foram enviados ou
  resgatados (`padang_gift_load` devolve para o ingresso só quem deu, o álbum, o nome e a data do resgate daquele
  link). Contadores e a lista de envios ficam só no painel.
- Tokens `demo-…` (ex.: `/g/demo-rhabia`) rodam um distribuidor simulado no navegador, sem tocar o banco.
- **Mudança que mexe na página e numa função do Supabase**: publicar a página primeiro, esperar o cron e só então
  trocar a função (se a função muda antes, a página antiga mostra "undefined"). Segurar o envio dos links até o
  deploy entrar.
- Antes de carregar códigos reais num fluxo novo, testar no ar com uma campanha de códigos falsos e apagá-la depois.
- Teste local: `php -S` com um roteador que faz o papel do `g/.htaccess` (`/g/<token>` → `g/index.php?t=<token>`);
  o painel de preview não lê a pasta do iCloud, então espelhar `g/` e `img/` numa pasta temporária.
- Ao mexer em `gift.css`/`gift.js`, subir o `?v=` em `g/page.html` (cache de 5 min).
