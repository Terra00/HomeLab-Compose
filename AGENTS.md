# AGENTS.md — HomeLab-Compose

Istruzioni per agenti AI che lavorano su questa repository. Il contenuto è in italiano come il resto della documentazione. Leggi questo file prima di modificare compose, porte o config di Homepage.

> Nota sul nome: `AGENTS.md` (plurale) è il nome che gli agenti (OpenCode, Codex, Cursor, ecc.) leggono automaticamente. Se preferisci `AGENT.md`, rinominalo, ma perdi il rilevamento automatico.

---

## 1. Cos'è questa repository

Raccolta dei `docker-compose` del mio homelab personale. **Non è un monorepo con un compose unico**: ogni cartella è un servizio (o uno stack di servizi correlati) deployato in modo indipendente.

- Un servizio = una cartella nella root.
- File compose: `docker-compose.yml` (maggioranza) **oppure** `docker-compose.yaml` (es. `homepage/`, `bentoPDF/`, `openGym/`… controlla sempre entrambi).
- Nessun `version:` nei file: si usa la spec Compose moderna.
- Il nome del progetto Compose di default è il nome della cartella; alcuni stack lo forzano con `name:` (`bookorbit`, `portainer`, `opengym`).
- I segreti e i dati non sono versionati (vedi `.gitignore`). Per ogni servizio che ne ha bisogno esiste un `.env.example` / `config.*.example` da copiare.

## 2. Infrastruttura

Due host Docker sulla LAN:

| Host | IP | Ruolo | Nome in Homepage |
|------|----|-------|------------------|
| Primario | `10.0.0.51` | Servizi principali | `my-docker` (socket locale) |
| Secondario | `10.0.0.52` | Servizi pesanti / hardware (Frigate, scanner, libreria) | `server-secondario` (proxy su `:2375`) |

Altri dispositivi citati: Home Assistant `10.0.0.50`, FritzBox `10.0.0.1`, repeater `10.0.0.3`.

L'accesso dall'esterno avviene tramite **Cloudflare Tunnel** (il vecchio `cloudflared`/nginx-proxy-manager è stato rimosso). Non introdurre reverse proxy o certificati nel compose senza chiederlo.

`docker-proxy/` è un `tecnativa/docker-socket-proxy` in sola lettura esposto su `2375`: serve a Homepage per leggere i container del secondario. **Non esporlo mai su Internet.**

## 3. Mappa delle porte host (IMPORTANTE)

Prima di aggiungere un servizio **controlla questa tabella e verifica la porta sull'host** (`docker ps`, `ss -ltnp`). Le porte sono assegnate in modo progressivo, con qualche buco.

| Porta host | Servizio | Cartella | Host | Note |
|-----------:|----------|----------|------|------|
| `53/tcp+udp` | Pi-hole DNS | `pi-hole` | primario | |
| `2375` | Docker socket proxy | `docker-proxy` | primario | sola LAN, read-only |
| `8000` | Pi-hole web | `pi-hole` | primario | |
| `8001` | Homepage | `homepage` | primario | dashboard |
| `8002` | Paperless-ngx | `paperless` | primario | |
| `8003` | ntfy | `ntfy` | primario | |
| `8004` | Podsync | `podsync` | primario | |
| `8005` | Jellyfin | `jellyfin` | primario | |
| `8006` | IT-Tools | `it-tools` | primario | |
| `8007` | Vaultwarden | `vaultwarden` | primario | |
| `8008` | SillyTavern | `silly-tavern` | primario | |
| `8009` | n8n | `n8n` | primario | |
| `8010` | Tandoor | `tandoor` | primario | |
| `8011` | Tugtainer | `tugtainer` | primario | UI aggiornamenti |
| `8012` | Linux Update Dashboard | `linux-update` | primario | |
| `8013` | Obsidian LiveSync (WebDAV) | `obsidian` | primario | |
| `8014` | Actual Budget | `actual-budget` | primario | |
| `8015` | Uptime Kuma | `uptime-kuma` | primario | |
| `8016` | Frigate | `frigate` | secondario | + `8554`, `8555` |
| `8017` | BentoPDF | `bentoPDF` | secondario | |
| `8018` | Grimoire | `grimoire` | secondario | |
| ~~`8019`~~ | — | — | — | **libera** (mai usata) |
| `8020` | BookOrbit | `bookorbit` | secondario | nel compose è `${APP_PORT}` |
| `8021` | ScanservJS | `scanservjs` | secondario | |
| `8022` | openGym | `openGym` | primario | `${WEB_PORT}` |
| `8023` | PairBasket | `pairbasket` | primario | solo HTTPS integrato (self-signed) |
| `8554` | Frigate RTSP | `frigate` | secondario | |
| `8555` | Frigate WebRTC | `frigate` | secondario | |
| `9000` | Portainer | `portainer` | primario | |
| `9001` | Portainer Agent | `portainer-agent` | da verificare | |
| `9413` | Tugtainer Agent | `tugtainer-agent` | da verificare | container `:8001` |

**Prossima porta da usare per un nuovo servizio:** `8024`. Se vuoi riempire il buco, `8019` è libera, ma la convenzione recente è proseguire in sequenza (`8024`, `8025`, …). Dopo aver scelto la porta, **aggiorna questa tabella e `homepage/config/services.yaml`**.

Evita le porte di sistema e quelle già usate da altri host della LAN: la numerazione `80xx` è riservata ai servizi web di questo homelab.

## 4. Convenzioni dei compose

Segui lo stile già presente:

```yaml
services:
  nome-servizio:
    container_name: nome-servizio      # esplicito, minuscolo, con trattini
    image: ghcr.io/.../immagine:latest # pinna la versione solo se serve (paperless lo fa)
    ports:
      - "80xx:porta-interna"            # sempre host:container, tra virgolette
    volumes:
      - ./data:/data                    # bind mount relativi alla cartella del servizio
    env_file:
      - .env
    dns:                                # solo se il container deve risolvere su Internet
      - 8.8.8.8
      - 8.8.4.4
    restart: unless-stopped
```

- `restart: unless-stopped` di default; `always` solo per gli agent (Portainer agent).
- Dati persistenti in `./data` (o directory esplicite: `./config`, `./media`, `./pgdata`…). **Non committare mai** queste cartelle.
- Un solo servizio per container; usa più servizi nello stesso compose solo se condividono rete/DB (es. `paperless`, `bookorbit`, `tandoor`).
- Se lo stack ha più servizi, definisci una rete dedicata (`paperless_network`) e non pubblicare le porte interne.
- Commenti in italiano, brevi, sul *perché* (vedi `scanservjs`, `paperless`).
- Immagini ufficiali o `ghcr.io`, prefisso `docker.io/` solo dove già presente.

## 5. Segreti, `.env` e `.gitignore` (leggere prima di toccare file)

`.gitignore` esclude **tutti** i file `*.env`, `*config.yaml`, `*config.yml`, `*config.toml` e molte cartelle dati (`**/data/`, `**/config/`, `**/pgdata/`, `**/media/`, …).

Regole:

1. Ogni variabile/segreto nuovo va in `.env` **e** documentato in `.env.example` (versionato).
2. I file `config.*` reali non si committano: se serve, aggiungi `config.example.yaml`.
3. Le uniche eccezioni versionate sono `homepage/config/**` e `frigate/config/config.yaml`: se aggiungi un nuovo servizio con una cartella `config/`, **devi aggiungere un'eccezione `!servizio/config/**`** al `.gitignore`, altrimenti viene ignorata in silenzio.
4. Non inserire mai token, password, chiavi o URL interni sensibili nei compose: usa `${VARIABILE}`.
5. Non usare `git add -f` per forzare file ignorati senza motivo esplicito.

## 6. Integrazione con Homepage (dashboard)

`homepage/` è la dashboard e va tenuta allineata a ogni nuovo servizio.

- `homepage/config/services.yaml`: aggiungi il servizio nella categoria giusta (`Infrastruttura`, `Lifestyle`, `Produttività`, `Smart Home`, `Sviluppo`), con:
  - `icon`: nome da [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) oppure `/icons/nome.png` per icone custom in `homepage/config/icons/`;
  - `href`: `http://10.0.0.51:<porta>` o `http://10.0.0.52:<porta>`;
  - `server` + `container` per lo stato del container (`my-docker` o `server-secondario`);
  - `widget` solo se il servizio lo supporta, con segreti via `{{HOMEPAGE_VAR_*}}` (definiti in `homepage/.env`, non versionato).
- `homepage/config/docker.yaml`: server Docker noti (`my-docker` = socket locale, `server-secondario` = `10.0.0.52:2375`).
- `homepage/config/settings.yaml`: titolo, sfondo, layout delle categorie.
- Se aggiungi una categoria, dichiarala anche in `settings.yaml` → `layout`.

## 7. Aggiungere un nuovo servizio — checklist

1. Crea la cartella (nome del prodotto; la repo tollera sia `kebab-case` sia `CamelCase`, mantieni coerenza col nome usato altrove).
2. Aggiungi `docker-compose.yml` seguendo lo stile del punto 4.
3. Se servono variabili: `.env.example` + `.env` locale (ignorato da Git).
4. Scegli la porta libera (`8024` o successive), verifica sull'host e aggiorna la tabella del punto 3.
5. Registra il servizio in `homepage/config/services.yaml` (e icona, se custom).
6. Se introduci una cartella `config/` da versionare, aggiungi l'eccezione al `.gitignore`.
7. Valida: `docker compose config` nella cartella (controlla che le variabili `${…?required}` siano soddisfatte).
8. Commit con messaggio breve, minuscolo, stile cronologia: `servizio: descrizione` o `add servizio` / `fix servizio`.
   Esempi reali: `paperless: update compose to v3 docs (...)`, `add opengym`, `fix logo openGym on homepage`.

## 8. Comandi utili

```bash
# deploy / aggiornamento di un singolo servizio
cd <cartella>
docker compose up -d
docker compose pull && docker compose up -d
docker compose logs -f --tail=100
docker compose ps
docker compose down            # NON usare -v senza motivo: cancella i dati

# validazione prima del commit
docker compose config

# controllo porte occupate (host Linux)
ss -ltnp | sort -k4
```

Tugtainer gestisce gli aggiornamenti automatici delle immagini: non serve un `watchtower` separato.

## 9. Cose da NON fare

- Non eseguire `docker compose down -v`, `docker system prune` o cancellare cartelle `data/`, `pgdata/`, `media/` senza richiesta esplicita.
- Non cambiare IP, domini o porte esistenti: sono referenziati da Homepage, DNS e tunnel. Se serve, aggiorna **tutti** i punti insieme.
- Non riscrivere i path assoluti degli host (`/mnt/dati/...`, `/home/terra/...`, `/mnt/paperless_consume`, `/dev/...`): sono specifici dei server e non funzionano su Windows/macOS.
- Non rimuovere `privileged`, `devices`, `env_file` o mount hardware (`frigate`, `scanservjs`, `portainer-agent`): sono necessari al funzionamento.
- Non committare `.env`, config reali, database o media.
- Non fare `git push --force` su `master` né riscrivere la cronologia.
- Non introdurre servizi pubblici, reverse proxy o esposizione del socket Docker su Internet senza conferma.

## 10. Riferimenti

- Immagini per le icone: https://github.com/homarr-labs/dashboard-icons
- Homepage docs: https://gethomepage.dev
- Remote: `https://github.com/Terra00/HomeLab-Compose` (branch `master`)
