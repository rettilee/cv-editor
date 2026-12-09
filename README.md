# Editor CV

Editor di curriculum in un singolo file HTML. Niente account, niente server: quello che scrivi resta sul tuo computer.

**Usalo online:** https://rettilee.github.io/cv-editor/
(oppure scarica `index.html` e aprilo con un doppio clic)

## Come si usa

1. Apri l'editor in Chrome o Edge (Safari e Firefox funzionano, con qualche passaggio in più per i file).
2. Scegli **Nuovo CV**, oppure **Carica CV** per riaprire il file JSON del tuo CV (si aprono anche i vecchi PDF «modificabili»).
3. Compila le sezioni: panoramica a sinistra (con ricerca e riordino a trascinamento), una sezione alla volta al centro, anteprima a destra (puoi scrivere anche lì).
   - **Copia e incolla** tra campi, sezioni o dentro la stessa sezione, dal modulo o dall'anteprima: nei testi liberi (profilo, descrizioni, nota finale) il **grassetto resta**. Funziona anche incollando da Word, Google Docs o pagine web: si tengono solo testo, a capo, punti elenco e grassetto (niente colori o caratteri estranei). Nei campi brevi (nome, date, ecc.) si incolla testo semplice.
4. Esporta, con i due pulsanti in alto a destra:
   - **Stampa PDF**: il PDF da inviare (nella stampa scegli «Salva come PDF», A4).
   - **Esporta JSON** (⌘S / Ctrl+S): il file con tutti i dati del CV, foto compresa, da riaprire qui con «Carica CV» per modificarlo.

## Privacy

- L'editor non conserva il CV nel browser: all'apertura parte sempre vuoto, quindi su un computer condiviso nessuno vede i dati di altri.
- Il CV esiste solo nei file che esporti. Il JSON contiene tutti i dati, foto originale compresa: tienilo per te e invia solo il PDF.

## Note tecniche

- Lettura e scrittura dei dati nel PDF usano [pdf-lib](https://pdf-lib.js.org/) (licenza MIT), caricata da internet solo quando serve. I caratteri vengono da Google Fonts.
- Le versioni precedenti dell'editor restano nella cronologia dei commit.
