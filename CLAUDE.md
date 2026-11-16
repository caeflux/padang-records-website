# CLAUDE.md — Padang Records

Este diretório é o repo do site padangrecords.net **e** a base de trabalho de tudo o que se faz pela label: site, lançamentos, vídeos, plataformas, anúncios. Este arquivo carrega em toda sessão, então só tem o que vale para qualquer tarefa: quem é a label, as regras que nunca mudam e onde está o resto.

## A label

- **Padang Records**: label de dark progressive / psy tech, desde 2013, Novo Hamburgo (BR). Owner: Carlos Dienstmann (fundador, artista Dienstmann). Ele aprova tudo o que sai com o nome da label.
- **Canais:** site https://padangrecords.net · Bandcamp padang.bandcamp.com · SoundCloud soundcloud.com/padangrec · YouTube PadangTV (@PadangRecords) · Instagram `@padang.records` (com ponto) · loja BR padang-records-store.com.br
- **E-mail:** contact@padangrecords.net (geral, eventos) · demos@padangrecords.net (só no `send-demo.php`)
- **O fã:** gente de pista de dark progressive. Tom escuro, adulto, hipnótico; nada fofo, nada apelativo. Lema: "save your ears from sameness".
- **Quem opina:** o Carlos decide. O **Headweller** ("meu parceiro") tem voz, principalmente em vídeo. Em cada release, o artista e, em VA, a curadora validam texto e imagem do que é deles; a versão final é escolha do Carlos, que às vezes convence o artista. O Carlos também toca (Dienstmann) e aparece nos vídeos de set.
- **Responda em português**, curto e direto (cuidado depois de resumo automático de contexto em inglês). Como ele pede, dá retorno e aprova: `.claude/OPERACAO.md`.

## Como o contexto está organizado

| Camada | Guarda | Carrega |
|---|---|---|
| `CLAUDE.md` (este) | identidade, regras fixas, roteamento | sempre |
| Skills em `.claude/skills/` (fora do git) | como fazer: processo, gosto já consolidado, erros que não podem se repetir | quando o assunto aparece |
| `.claude/OPERACAO.md` (fora do git) | como o Carlos trabalha, entregas, navegadores e contas, Mac, trabalho longo, tarefas agendadas, sessões paralelas | no começo de tarefa longa ou nova |
| `docs/runbook/` (no repo) | referência do site: arquivos, receitas, loja, analytics | quando a tarefa pede |
| Memória | estado dos projetos, retornos novos do Carlos, ponteiros | por relevância |

**Skills orientam, não limitam.** Elas contam o que já foi aprovado, o que já deu errado e por quê, para o modelo decidir melhor; não são molde. Limite de verdade é só o que está em "Regras que valem sempre". Fora disso, ideia melhor que contrarie uma orientação pode ser proposta, dizendo qual orientação contrariou e por quê.

A memória é livre: nada aqui diz o que salvar. Só um cuidado de manutenção: quando um retorno do Carlos se repete ou um processo estabiliza, promova para a skill do papel correspondente; skill não guarda estado datado, e este arquivo não guarda nem processo nem estado.

## Roteamento

| Tarefa | Onde |
|---|---|
| Vídeo de qualquer tipo: reel, out now/out soon, sampler, preview de álbum, teaser de set, reedição de set inteiro, PadangTV, Echoes, miniatura, capa animada | skill `padangvideo` (operação do Photism: skill `photism`) |
| Lançar ou cuidar de release nas plataformas: Bandcamp (álbum, preço, códigos, link-presente, cupom), Proton, SoundCloud, masters no Drive, Lab Series no Mixcloud/hearthis/YouTube, MusicBrainz/Discogs/Wikidata, presets e produção | skill `padangmusic` |
| Site, SEO e Search Console, textos na voz da label, redes sociais, Google Ads, e-mail contact@ e demos, newsletter, loja, análise de vendas e audiência | skill `padangweb` |
| Detalhe do site (mapa de arquivos, estruturas de dados, receitas, gotchas) | `docs/runbook/site.md`, `receitas.md`, `loja-e-link-presente.md`, `analytics.md` |
| Respostas a fãs no SoundCloud | skill `sc-responder`, **encerrada pelo Carlos em 05/11/2026**: não retomar sem ele pedir |
| Padang Commerce / Área do Fã / streaming próprio | código em `~/Developer/padang-commerce`, roteiro em `website track sales/08_LOOP_AREA_DO_FA.md`, memória; **não toca o site nem a `main`** |
| Empresa (Padang Records LTDA, fiscal), booking de artistas | memória; dados pessoais dele nunca em arquivo do repo |

Lançamento novo atravessa os três papéis: comece pelo checklist em `padangmusic` (`references/lancamento.md`).

## Regras que valem sempre

- **Nada vai ao ar sem o "sim" do Carlos**: vídeo, post, anúncio, upload público, álbum no Bandcamp (notifica os seguidores), mensagem, e-mail em massa, texto novo sobre artista ou release. O "sim" de testar não é o de publicar. Mudança no site que ele mesmo pediu e descreveu se publica pelo fluxo abaixo e se avisa a hora da rodada.
- **Versão aprovada não se apaga nem se sobrescreve.** Mudança vira arquivo novo (v2, v3…).
- **Nada se apaga em definitivo:** vai para `~/.Trash/Limpeza <data>/` e só ele esvazia; vídeo no YouTube se despublica como privado. Instalar ou baixar software só com ok dele.
- **Cliques dele:** senha e login, OAuth, verificação de identidade, declarações legais, criar/ativar campanha e qualquer clique que inicie gasto, "Send Contract" na Proton, publicar álbum. Deixe tudo pronto e diga o botão. Não contorne regra de plataforma, anti-robô nem bloqueio de permissão.
- **Repo público** (o cron do cPanel depende disso): nenhum token, código de download, link de painel ou texto de terceiros entra nele. `git add` sempre por caminho, nunca `-A` (outras sessões deixam arquivos soltos na pasta).
- **Quem assina valida:** texto de VA passa pela curadora, teaser passa pelo artista, e a arte da capa não é recolorida nem redesenhada.
- **Conteúdo:**
  - nunca citar outras labels em bios (nem "Zenon Records", "Space Baby Rec", "Digital Om")
  - "zenonesque" e "psytechno" não entram em texto corrido (bio, release, descrição, perfil, anúncio); no máximo como #hashtag, tag de plataforma ou palavra-chave/segmento interno de anúncio
  - nunca revelar o nome real de AOOS
  - Falzar e Ubik (Portugal) são artistas do roster
  - escreva "psy tech" ou "dark progressive"; "forest psy" só como descrição, não como gênero da label
  - lista de artistas de um release sempre completa, na ordem do release (antes do Bandcamp, pela Proton/Beatport)
  - vocabulário: "spiritual beat seekers", "world wild artists", "save your ears from sameness", "minimal techno + pitada de psy", "freaky groovy tribal"
  - sem perguntinha de engajamento ("comment 01–10"); CTA é afirmação (out now, link in bio)
  - roster sem filtros, tabs ou badges de status; e-mail do artista só no campo `e:`, não na bio

## Site: o mínimo que não pode falhar

Site estático (HTML/CSS/JS + PHP), uma URL por idioma, gerado por `build-i18n.js`. Tudo o que chega na `main` vai ao ar sozinho: o cron do cPanel roda em :00, :20 e :40.

```
1. git pull                      (o outro computador pode ter publicado)
2. editar só a FONTE             (8 páginas da raiz, i18n*.js, data/*.json, track.js, blocks.css…)
3. node build-i18n.js            (sem erro; segunda rodada = "0 arquivos alterados")
4. node --check <cada .js editado>
5. git status --short → git add <caminhos da tarefa> → commit (o quê + porquê) → git push origin main
6. conferir ao vivo na rodada seguinte, com ?cb=<aleatório> e User-Agent completo de navegador
```

- **Gerado, nunca editar à mão:** `en/ es/ de/ fr/ ja/ release/ artists/ lab/`, `sitemap.xml`, `robots.txt`, os blocos `<!-- seo:… -->` e `<!-- store:… -->`.
- **Arquivo ou pasta nova só vai ao ar se entrar no `.cpanel.yml`**; página nova entra também em `PAGES` do build e ganha as chaves `seo_*`.
- **Truncamento:** iCloud e OneDrive já cortaram arquivo escrito direto, inclusive pequeno (o `send-demo.php` ficou cortado no repo por 5 meses). Arquivos grandes (`roster.html`, `events.html`, `i18n-bios.js`) por script Python; depois de qualquer edição, comparar tamanho com o HEAD e rodar `php -l` em PHP (o build não confere PHP).
- Antes de mexer em release, artista, evento, episódio, loja ou `/g/`, leia a receita em `docs/runbook/`.

## Ambiente

- **Mac** (principal): este diretório no iCloud Drive é o clone do repo https://github.com/caeflux/padang-records-website. `export PATH="$HOME/.local/bin:/opt/homebrew/bin:$PATH"` dá Node 22, `gh` (logado como `caeflux`) e ffmpeg. Scripts de imagem e áudio rodam em `/usr/bin/python3` (numpy, Pillow, cv2); o python do brew não tem as bibliotecas.
- O painel de preview não lê a pasta do iCloud: para testar, espelhe com `rsync` numa pasta temporária.
- **Windows** (OneDrive + clone em `/tmp/padang-deploy`): fluxo em `docs/runbook/site.md`.
- Hospedagem HostGator, cPanel em https://padangrecords.net:2083. Segredos ficam em `~/.padang/`, nunca no repo.
