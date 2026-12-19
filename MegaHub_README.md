# MegaHub

Dashboard in un **unico file HTML** (`MegaHub_backup_dati.html`) per gestire più spazi di archiviazione (account MEGA e spazi locali), sfogliare i file, vederne le anteprime e conservare le password in un vault cifrato. Si apre direttamente nel browser, senza installare nulla.

---

## Avvio

1. Salva `MegaHub_backup_dati.html` in una cartella, ad esempio sulla Scrivania.
2. Aprilo con Firefox (o un altro browser moderno): `file:///home/<utente>/Scrivania/MegaHub_backup_dati.html`.
3. Serve la connessione internet: la pagina scarica da CDN il caricatore **megajs** (`cdn.jsdelivr.net`, con `unpkg.com` come riserva) e i font da Google Fonts.

Se l'avvio non si completa in 8 secondi compare un messaggio di errore con il motivo.

---

## Funzioni principali

### Spazi
- **Aggiungi spazio**: collega un account MEGA (email e password) oppure crea uno spazio locale.
- Ogni spazio mostra nome, piano (Free 20 GB, Pro Lite, ecc.), quota usata e disponibile, numero di file e cartelle.
- Azioni sullo spazio: **Aggiorna**, **Modifica**, **Disconnetti**, **Elimina**.
- La **Panoramica** riassume tutti gli spazi insieme.

### Striscia dei tipi di file
La barra colorata sotto la scheda dello spazio mostra quanto occupa ogni tipo di file.

| Tipo | Colore | Estensioni riconosciute |
|---|---|---|
| Immagini | verde | jpg, jpeg, png, webp, gif, bmp, svg, avif |
| Audio | rosa | wav, flac, mp3, m4a, aac, ogg, opus, aiff, aup3 |
| Video | blu | mp4, mov, mkv, webm, avi |
| Documenti | giallo | pdf, txt, md, csv, rtf, doc, docx, xls, xlsx, ppt, pptx |
| Archivi | arancione | zip, rar, 7z, tar, gz, zst, iso, img |
| Codice | viola | sh, py, js, ts, json, html, css, xml, yml, yaml, sql, c, cpp, rs, go, log, cfg |
| Altro | grigio | tutto il resto |

**Clic su un segmento della barra o su un pulsante sotto di essa**: l'elenco mostra tutti i file di quel tipo presenti in **tutte le cartelle** dello spazio (non solo quella aperta). Sotto ogni nome compare il percorso della cartella in cui si trova.

- Per cambiare tipo usa i chip sopra l'elenco (Tutti, Cartelle, Immagini, Audio...) con il numero di file.
- Per tornare alle cartelle clicca di nuovo lo stesso tipo oppure la **X** nel percorso in alto.

### Navigazione e ricerca
- Percorso a briciole di pane (breadcrumb) e pulsante "livello superiore".
- Ricerca per nome in tutto lo spazio.
- Ordinamento per nome, dimensione, data o tipo, in senso crescente o decrescente.
- Vista a **griglia** o ad **elenco**.
- Viste rapide nella barra laterale: *Ultimi 7 giorni*, *File grandi (1 MB+)* e viste personalizzate salvate da te.

### Anteprima
Clic su un file per aprire il visualizzatore: foto, audio, video, PDF e testo. Nel visualizzatore sono disponibili zoom, rotazione, scorrimento tra i file e download. Le anteprime sono limitate a file fino a 90 MB; le miniature delle foto arrivano per file fino a 24 MB e vengono caricate solo quando sono visibili sullo schermo.

### Gestione file
- Carica file (anche trascinandoli dal computer), crea cartelle, rinomina, scarica, elimina.
- Trascina un file su una cartella per spostarlo.
- Selezione multipla con scarica ed elimina in blocco.
- **Annulla** (Ctrl+Z) subito dopo un'eliminazione o uno spostamento.
- Pannello **Dettagli** con percorso, dimensione e data.

### Vault password
Un archivio per le password degli account MEGA, protetto da una master password:
- cifratura con derivazione della chiave (200.000 iterazioni);
- si può attivare, bloccare, sbloccare, cambiare la master o eliminarlo;
- con il vault sbloccato basta "Sblocca e connetti" per aprire un account.

### Altro
- Tema chiaro e scuro.
- Esporta e importa i dati dell'app (utile per backup).

---

## Scorciatoie da tastiera

| Tasto | Azione |
|---|---|
| `/` | Cerca nello spazio |
| `Backspace` | Sali di un livello |
| `Canc` | Elimina gli elementi selezionati |
| `Ctrl+Z` | Annulla l'ultima azione |
| `Esc` | Chiudi pannelli, finestre o selezione |
| `←` `→` | Nel visualizzatore: file precedente o successivo |
| `Spazio` | Nel visualizzatore: play o pausa |
| `Z` / `R` | Nel visualizzatore: zoom / ruota |

---

## Dove vengono salvati i dati

Tutto resta **nel browser**, in `localStorage`:

- `megahub_vaultfix_v1`: spazi, viste salvate e preferenze;
- `megahub_vault_v2`: vault cifrato.

Di conseguenza i dati sono legati a **quel browser e a quel profilo**: se cambi browser, cancelli i dati del sito o apri il file da un percorso diverso, ritrovi l'app vuota. Per spostarla usa **Esporta** e poi **Importa**.

---

## Modifica: file per tipo in tutte le cartelle

Questa versione aggiunge la ricerca per tipo su tutto lo spazio, descritta sopra. Nel codice:

- **Azione `bd-kind`**: attiva `ui.special = "files"` e `ui.kind = <tipo>`, per cui l'elenco si basa su tutti i file dello spazio. Un secondo clic sullo stesso tipo ripristina la vista a cartelle.
- **`scopeLabel()`**: nel percorso mostra, ad esempio, «Immagini · tutte le cartelle».
- **`hydrateThumbs()`**: usa `IntersectionObserver` per scaricare le miniature solo quando entrano nello schermo (margine di 300 px). Se il browser non lo supporta, torna al comportamento precedente.
- **CSS**: i segmenti della barra hanno cursore a mano e un leggero effetto al passaggio del mouse.

---

## Limiti noti

- Gli spazi MEGA richiedono la connessione e l'accesso con le credenziali dell'account.
- Gli spazi molto grandi (migliaia di file) possono impiegare un po' a caricare l'indice.
- I file oltre i limiti di anteprima si possono comunque scaricare.
