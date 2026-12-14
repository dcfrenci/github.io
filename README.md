# Arcana

Applicazione web statica (Single Page Application) pronta per essere pubblicata gratuitamente su **GitHub Pages** (`github.io`).

## Pubblicazione su GitHub Pages (`github.io`)

Puoi pubblicare il sito in due modi equivalenti:

### Metodo 1 — Diretto dalla branch `main` (più rapido)
1. Carica tutti i file del progetto su un repository GitHub (es. `arcana` oppure `<tuo-username>.github.io`).
2. Vai su **Settings → Pages**.
3. In **Build and deployment → Source**, seleziona **Deploy from a branch**.
4. Scegli la branch `main` e la cartella `/ (root)`, poi clicca **Save**.
5. Dopo pochi secondi il sito sarà online su `https://<tuo-username>.github.io/<nome-repo>/`.

### Metodo 2 — Automatico tramite GitHub Actions
1. Vai su **Settings → Pages**.
2. In **Build and deployment → Source**, seleziona **GitHub Actions**.
3. Ad ogni push su `main`, il workflow `.github/workflows/deploy.yml` compila e pubblica automaticamente l'applicazione.

## Accesso e chiavi configurate

- **Schermata iniziale**: inserire `Lucia Trotta` nel campo **Nome Cognome**.
- Le chiavi sono definite nell'oggetto `ACCESS_KEYS_CONFIG` dentro `index.html`:

- **Arcano I** (Puzzle 40 pezzi + Download PDF): `SEGRETO`
- **Arcano II**: `JSBRVK`
- **Arcano III**: `BSI`
- **Arcano IV**: `CHIAVE4`
- **Arcano V**: `DUOMO`
- **Arcano VI**: `MARIA ADELAIDE SALIMBENI`
- **Arcano VII**: `MASERATI`
- **Arcano VIII**: `INFINITO`
