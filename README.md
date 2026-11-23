# MegaHub

🇮🇹 [Italiano](#-italiano) · 🇬🇧 [English](#-english)

---

## 🇮🇹 Italiano

**MegaHub** è una web app a file singolo (`MegaHub_vault_fix.html`, circa 190 KB, HTML + CSS + JavaScript) per gestire in un'unica interfaccia spazi di archiviazione **MEGA** e spazi **locali**, con un **vault** di password protetto da una password master.

### Funzionalità

- Più account MEGA e spazi locali nella stessa interfaccia, con barra laterale, riordino e personalizzazione (nome, colore).
- Esplorazione dei file: ricerca, ordinamento, navigazione per cartelle, anteprima, creazione cartelle, rinomina, eliminazione, caricamento e scaricamento, selezione multipla.
- Viste salvate, tema chiaro/scuro, pannello delle attività in corso, annulla (undo) dopo le eliminazioni.
- Esportazione e importazione dei dati dell'app in formato JSON.
- **Vault password** con le funzioni:
  - attivazione con password master, blocco e sblocco;
  - salvataggio della password di ogni account MEGA, cifrata;
  - **riconnessione automatica**: dopo aver inserito la master, tutti gli account salvati vengono collegati da soli;
  - gestione del vault: rimozione della sola password o dell'intero account, cambio della master, disattivazione, reset;
  - supporto al codice 2FA per gli account che lo richiedono.
- **Eliminazione account**: pulsante cestino nella barra laterale, nella schermata "Account non connesso", nell'elenco "da riconnettere" della Panoramica e nella finestra del vault. L'eliminazione si può annullare subito dopo.

### Come si usa

1. Apri `MegaHub_vault_fix.html` nel browser. È consigliato servirlo da un indirizzo fisso, ad esempio:
   ```bash
   cd cartella-del-file
   python3 -m http.server 8080
   ```
   poi apri `http://localhost:8080/MegaHub_vault_fix.html`.
2. Aggiungi un account MEGA (email e password). Per salvare la password, attiva prima il vault e scegli una master.
3. Con il vault sbloccato, l'opzione **"Salva password nel vault"** è attiva di default.
4. Al riavvio inserisci la master: gli account salvati si collegano automaticamente. Se un account ha la 2FA, ti viene chiesto il codice a 6 cifre.

### Sicurezza

- Le password sono cifrate con **AES-GCM a 256 bit**; la chiave deriva dalla master con **PBKDF2-SHA-256** (Web Crypto API del browser).
- La master non viene salvata: serve per derivare la chiave a ogni sblocco. **Se la dimentichi, le password salvate non sono recuperabili.**
- I dati restano **solo nel browser** (`localStorage`); l'app non ha un server proprio. Le credenziali vanno solo ai server MEGA, tramite la libreria ufficiale.
- Il vault richiede un contesto sicuro (HTTPS o `localhost`) perché usa `crypto.subtle`.
- Chiunque abbia accesso al tuo profilo del browser può copiare i dati cifrati: usa una master robusta.

### Archiviazione e persistenza

| Chiave `localStorage` | Contenuto |
|---|---|
| `megahub_vaultfix_v1` | account, viste, preferenze, spazi locali |
| `megahub_vault_v2` | vault: salt, controllo della master, password cifrate |

- Il vault ha un salvataggio **separato** dal resto: un errore di spazio sui dati dei file non può farlo perdere. Se il salvataggio del vault fallisce, l'app mostra un errore.
- All'avvio l'app chiede al browser di rendere l'archiviazione persistente (`navigator.storage.persist()`).
- I dati sono legati all'**indirizzo** da cui apri la pagina (origine). Se cambi indirizzo o porta, o cancelli i dati del sito, il vault risulta vuoto. Usa sempre lo stesso indirizzo.
- Le versioni precedenti tenevano il vault dentro `megahub_vaultfix_v1`: al primo avvio viene migrato automaticamente.

### Dipendenze

- [`megajs@1`](https://github.com/qgustavor/mega), caricata da CDN (`cdn.jsdelivr.net`, con `unpkg.com` come alternativa): serve una connessione internet per usare MEGA.
- Nessun altro framework o build step.

### Correzioni in questa versione

- **Bug principale:** dopo ogni riconnessione dal vault la password salvata veniva cancellata, quindi non sopravviveva al secondo riavvio. Corretto.
- La master non viene più richiesta due volte all'apertura di un account.
- Al riavvio il vault si apre da solo e collega tutti gli account salvati.
- Il cambio della master è ora atomico (nessuna perdita se si interrompe a metà).
- Aggiunti i pulsanti per eliminare account già inseriti.

### Limiti noti

- Le password inserite con la versione precedente sono andate perse a causa del bug e vanno reinserite una volta.
- I file caricati in locale sono salvati nel browser con un limite di spazio (circa 1,2 MB per file e pochi MB in totale).
- Non c'è ancora un backup cifrato del vault in un file esterno (possibile sviluppo futuro).

---

## 🇬🇧 English

**MegaHub** is a single-file web app (`MegaHub_vault_fix.html`, about 190 KB of HTML, CSS and JavaScript) that manages **MEGA** storage accounts and **local** spaces in one interface, with a password **vault** protected by a master password.

### Features

- Several MEGA accounts and local spaces in one UI, with a sidebar, reordering and customization (name, color).
- File browsing: search, sorting, folder navigation, preview, create folder, rename, delete, upload and download, multi-select.
- Saved views, light/dark theme, a running-tasks panel, and undo after deletions.
- Export and import of app data as JSON.
- **Password vault:**
  - enable it with a master password, lock and unlock it;
  - store each MEGA account's password, encrypted;
  - **automatic reconnect**: after you enter the master, every saved account connects by itself;
  - vault management: remove only the password or the whole account, change the master, turn the vault off, reset it;
  - 2FA code support for accounts that require it.
- **Account deletion:** a trash button in the sidebar, on the "Account not connected" screen, in the "to reconnect" list on the Overview, and in the vault window. Deletions can be undone right after.

### Usage

1. Open `MegaHub_vault_fix.html` in your browser. Serving it from a fixed address is recommended, for example:
   ```bash
   cd folder-with-the-file
   python3 -m http.server 8080
   ```
   then open `http://localhost:8080/MegaHub_vault_fix.html`.
2. Add a MEGA account (email and password). To save the password, enable the vault first and choose a master.
3. With the vault unlocked, **"Save password in vault"** is on by default.
4. On restart, enter the master: saved accounts connect automatically. If an account has 2FA, you are asked for the 6-digit code.

### Security

- Passwords are encrypted with **AES-GCM (256-bit)**; the key is derived from the master with **PBKDF2-SHA-256** (the browser's Web Crypto API).
- The master is never stored: it is used to derive the key on every unlock. **If you forget it, saved passwords cannot be recovered.**
- Data stays **in the browser only** (`localStorage`); the app has no server of its own. Credentials go only to MEGA's servers, through the official library.
- The vault needs a secure context (HTTPS or `localhost`) because it uses `crypto.subtle`.
- Anyone with access to your browser profile can copy the encrypted data, so use a strong master.

### Storage and persistence

| `localStorage` key | Content |
|---|---|
| `megahub_vaultfix_v1` | accounts, views, preferences, local spaces |
| `megahub_vault_v2` | vault: salt, master check value, encrypted passwords |

- The vault is saved **separately** from the rest, so a quota error on file data cannot lose it. If saving the vault fails, the app shows an error.
- On startup the app asks the browser to make storage persistent (`navigator.storage.persist()`).
- Data is tied to the **address** (origin) you open the page from. If you change address or port, or clear site data, the vault will look empty. Always use the same address.
- Earlier versions kept the vault inside `megahub_vaultfix_v1`; it is migrated automatically on first run.

### Dependencies

- [`megajs@1`](https://github.com/qgustavor/mega), loaded from a CDN (`cdn.jsdelivr.net`, with `unpkg.com` as fallback): an internet connection is needed to use MEGA.
- No other framework or build step.

### Fixes in this version

- **Main bug:** after every reconnect from the vault the saved password was deleted, so it did not survive a second restart. Fixed.
- The master is no longer asked twice when opening an account.
- On restart the vault opens by itself and connects all saved accounts.
- Changing the master is now atomic (nothing is lost if it is interrupted midway).
- Added buttons to delete accounts that were already added.

### Known limitations

- Passwords entered with the previous version were lost because of the bug and must be re-entered once.
- Locally uploaded files are stored in the browser with a space limit (about 1.2 MB per file and a few MB in total).
- There is no encrypted vault backup to an external file yet (a possible future addition).
