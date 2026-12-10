---
name: homelab-assistant
description: Solo su invocazione esplicita con @homelab-assistant. Dato il link di una repository, integra il nuovo servizio in HomeLab-Compose seguendo AGENTS.md (cartella, compose, porta 80xx, .env.example, Homepage) e aggiorna AGENTS.md.
disable-model-invocation: true
metadata:
  opencode/autoinvoke: false
---

# Homelab assistant

Si attiva **solo** quando l'utente invoca `@homelab-assistant`. Il messaggio deve indicare il
servizio e contenere il link della repository upstream; se manca uno dei due, chiedilo e
fermati.

`AGENTS.md` nella root di questa repo è la fonte di verità: rileggilo per intero a ogni
invocazione (può essere cambiato) e seguilo. Se questo file e `AGENTS.md` sono in disaccordo,
vince `AGENTS.md`. La repository linkata è **il servizio da aggiungere**, non la fonte delle
convenzioni: un suo eventuale `AGENTS.md` descrive quel progetto, non l'homelab.

Rispondi in italiano.

## Regole ferree

- Un solo servizio per invocazione; non toccare gli altri.
- Mai indovinare o riusare una porta: sceglila libera, verificala e registrala.
- Mai committare `.env`, config reali, database o media.
- Non aggiungere reverse proxy, TLS o esposizione su Internet senza chiedere.
- Non eseguire `docker compose down -v`, `docker system prune` o cancellare `data/`,
  `pgdata/`, `media/`.
- Non cambiare IP, porte o path host esistenti; se indispensabile, aggiorna tutti i punti
  insieme.
- Non committare né pushare: prepara il messaggio di commit secondo la convenzione e lascialo
  all'utente.

## 1. Ricognizione della repository upstream

Leggi README/install docs, compose e Dockerfile, `.env.example`, release e licenza. Estrai:
immagine (ufficiale o `ghcr.io`), porta interna, variabili richieste, volumi e dati
persistenti, healthcheck, dipendenze (DB/cache/queue), autenticazione/SSO, architetture
supportate, esigenze particolari (`privileged`, `devices`, host networking).

## 2. Ricognizione dell'homelab

- Rileggi la mappa porte in `AGENTS.md` §3 e l'elenco delle cartelle.
- La prossima porta libera è `8023` (poi `8024`, …). La `8019` è libera ma la convenzione
  recente è proseguire in sequenza: usala solo se l'utente lo chiede.
- Scegli l'host: primario `10.0.0.51` di default, secondario `10.0.0.52` per servizi pesanti o
  con hardware (vedi §2).
- Se puoi accedere all'host, verifica la porta con `docker ps` / `ss -ltnp`; altrimenti dichiara
  che la verifica va fatta a mano.
- Copia nomi, volumi e stile dal servizio più simile, non dai default upstream.

## 3. Piano prima di modificare

Elenca in breve: cartella, file da creare, porta e host, variabili `.env`, eventuale `config/`
da versionare, voce Homepage e riga in `AGENTS.md`. Se una scelta è ambigua, fai una domanda
invece di indovinare.

## 4. Implementa

- Crea una cartella nella root col nome del prodotto e un `docker-compose.yml` (o `.yaml`,
  controlla cosa usano i servizi simili), **senza** `version:`.
- Segui lo stile di §4: `container_name` esplicito minuscolo, `image` (pinna la versione solo
  se serve), `ports` con `"80xx:porta-interna"` tra virgolette, volumi bind in `./data` (o
  directory esplicite `./config`, `./pgdata`, `./media`), `env_file: .env`,
  `restart: unless-stopped`, `dns` solo se il container deve risolvere su Internet.
- Un servizio per container. Se lo stack ne ha più di uno che condividono rete/DB, usa una
  rete dedicata e non pubblicare le porte interne.
- Ogni variabile/segreto nuovo va in `.env` **e** documentato in `.env.example` (versionato),
  usando `${VARIABILE}` nel compose.
- Se aggiungi una cartella `config/` da versionare, aggiungi l'eccezione
  `!servizio/config/**` al `.gitignore`, altrimenti viene ignorata in silenzio.
- Commenti brevi in italiano sul *perché*, quando servono.

## 5. Homepage

Registra il servizio in `homepage/config/services.yaml`, nella categoria giusta
(`Infrastruttura`, `Lifestyle`, `Produttività`, `Smart Home`, `Sviluppo`), con:
`icon` (dashboard-icons o `/icons/nome.png`), `href` `http://10.0.0.5x:<porta>`,
`server` + `container` (`my-docker` o `server-secondario`) e `widget` solo se supportato
(segreti via `{{HOMEPAGE_VAR_*}}` in `homepage/.env`). Se aggiungi una categoria, dichiarala
anche in `settings.yaml` → `layout`.

## 6. Aggiorna AGENTS.md

- Aggiungi la riga nella mappa porte §3: porta, servizio, cartella, host, note.
- Aggiorna le altre sezioni solo se il servizio le cambia davvero (host, checklist, ecc.).
- Mantieni formato, ordine e colonne esistenti; non ristrutturare il file.

## 7. Valida

- `docker compose config` nella cartella del servizio (le variabili `${…?required}` devono
  essere soddisfatte).
- Se l'host è raggiungibile: `docker compose up -d`, controlla `docker compose ps` e i log,
  poi raggiungi il servizio sulla porta scelta. Non usare `down -v`.
- Se non puoi eseguirlo da qui, dillo e lascia i comandi esatti da lanciare; non dichiarare
  successo.

## Report finale

Indica: cosa è stato aggiunto, porta e URL, file toccati (compose, `.env.example`, Homepage,
`AGENTS.md`, `.gitignore`), come avviarlo/aggiornarlo e cosa resta da fare all'utente (tunnel,
DNS, credenziali, verifica porta sull'host). Proponi il messaggio di commit nello stile della
cronologia (`servizio: descrizione` oppure `add servizio`/`fix servizio`), senza committare.
