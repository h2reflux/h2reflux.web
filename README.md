# Sito H2REFLUX

Sito statico Jekyll, pubblicato con GitHub Pages.

## Pubblicazione (una volta sola)
1. Crea un repository su GitHub e carica questi file.
2. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Il sito sarà su `https://<utente>.github.io/<repo>/` dopo 1–2 minuti.

## Aggiungere una news
Crea un file in `_posts/` chiamato `AAAA-MM-GG-titolo-breve.md`:

```markdown
---
title: "Titolo della news"
---
Testo in Markdown. Il primo paragrafo appare come anteprima nella pagina News.
```

## Aggiungere un evento
Crea un file in `_eventi/` (es. `kickoff-2026.md`):

```markdown
---
title: "Kick-off meeting"
date: 2026-01-20
luogo: "Roma"
---
Descrizione, programma, link…
```

Gli eventi vengono divisi in "prossimi" e "passati" in base alla data dell'ultima pubblicazione del sito.

## Immagini
Mettile in `assets/img/` e richiamale con `![testo]({{ '/assets/img/nome.jpg' | relative_url }})`.

## Anteprima locale (facoltativa)
Serve Ruby: `gem install bundler jekyll github-pages` e poi `jekyll serve`.

`src_material/` contiene il materiale di partenza e non viene pubblicato.
