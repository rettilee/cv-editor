# Editor CV

Editor di curriculum in un singolo file HTML: si apre con un doppio clic nel browser, senza installare nulla. I dati restano sul computer: nessun server, nessun account.

**Usalo online:** https://rettilee.github.io/cv-editor/

## Le tre versioni

| File | Cosa è |
|---|---|
| `cv_editor_1.html` | La prima versione: un unico modulo lungo, con l'anteprima del CV accanto. |
| `cv_editor_2.html` | Versione interattiva: panoramica delle sezioni a sinistra (con ricerca e riordino a trascinamento), una sezione alla volta con avanti/indietro, barra degli strumenti in alto, menu File unico. |
| `cv_editor_3.html` | Come la 2, ma il CV si salva **dentro il PDF**: «Esporta PDF modificabile» crea il PDF da inviare e una copia «(modificabile)» da riaprire per fare modifiche. In più: scelta del carattere, modalità scura, grassetto vero (senza asterischi), schermata iniziale «Carica CV / Nuovo CV», import/export JSON. |

## Come si usa (versione 3)

1. Apri `cv_editor_3.html` in Chrome o Edge (Safari e Firefox funzionano, con qualche passaggio in più per i file).
2. Scegli **Nuovo CV**, oppure **Carica CV** per aprire un PDF modificabile o un JSON.
3. Compila le sezioni; puoi scrivere anche direttamente sull'anteprima.
4. Esporta:
   - **Stampa PDF**: solo il PDF da inviare (nella stampa scegli «Salva come PDF», A4).
   - **Esporta PDF modificabile**: salva il PDF dalla stampa, poi selezionalo nella finestra che compare: l'editor scarica anche `… (modificabile).pdf`, con dentro i dati del CV.
   - **File → Esporta JSON**: copia dei dati in formato JSON.

## Note

- Lettura e scrittura dei dati nel PDF usano [pdf-lib](https://pdf-lib.js.org/) (licenza MIT), caricata da internet solo quando serve. I caratteri vengono da Google Fonts.
- Il PDF «(modificabile)» contiene tutti i dati del CV, foto originale compresa: tienilo per te e invia la copia senza dati.
- L'editor 3 non conserva il CV nel browser: all'apertura parte sempre vuoto. Le versioni 1 e 2 ricordano l'ultimo CV nel browser di chi le usa (mai online).
- I file personali (PDF, JSON, foto) sono esclusi dal repository tramite `.gitignore`.
