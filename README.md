# Editor CV

Editor di curriculum in un singolo file HTML. Niente account, niente server: quello che scrivi resta sul tuo computer.

**Usalo online:** https://rettilee.github.io/cv-editor/
(oppure scarica `index.html` e aprilo con un doppio clic)

## Come si usa

1. Apri l'editor in Chrome o Edge (Safari e Firefox funzionano, con qualche passaggio in più per i file).
2. Scegli **Nuovo CV**, oppure **Carica CV** per aprire un PDF modificabile o un JSON.
3. Compila le sezioni: panoramica a sinistra (con ricerca e riordino a trascinamento), una sezione alla volta al centro, anteprima a destra (puoi scrivere anche lì).
4. Esporta:
   - **Stampa PDF**: solo il PDF da inviare (nella stampa scegli «Salva come PDF», A4).
   - **Esporta PDF modificabile**: salva il PDF dalla stampa, poi selezionalo nella finestra che compare: l'editor scarica anche `… (modificabile).pdf`, con dentro i dati del CV, da riaprire con «Carica CV».
   - **File → Esporta JSON**: copia dei dati in formato JSON.

## Privacy

- L'editor non conserva il CV nel browser: all'apertura parte sempre vuoto, quindi su un computer condiviso nessuno vede i dati di altri.
- Il CV esiste solo nei file che esporti. Il PDF «(modificabile)» contiene tutti i dati, foto originale compresa: tienilo per te e invia la copia senza dati.

## Note tecniche

- Lettura e scrittura dei dati nel PDF usano [pdf-lib](https://pdf-lib.js.org/) (licenza MIT), caricata da internet solo quando serve. I caratteri vengono da Google Fonts.
- Le versioni precedenti dell'editor restano nella cronologia dei commit.
