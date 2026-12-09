# CON.GE.SI. — Strumenti interni: Setup e aggiornamenti

Questo repository contiene **solo i programmi di installazione (Setup) e i file delle versioni** degli strumenti
interni di CON.GE.SI. Consulting S.r.l. Il codice sorgente e la documentazione completa sono in repository privati.

Ogni strumento si installa con un Setup **senza permessi di amministratore** e **si aggiorna da solo**: controlla
le novità in background e mostra una barra gialla quando una versione nuova è pronta.

## Strumenti

| Strumento | A cosa serve | Scarica |
|---|---|---|
| **Word in PDF** | Converte documenti Word in PDF, con protezione, ZIP e «Pacchetto DVR» | [word-pdf-v1.0.1](../../releases/tag/word-pdf-v1.0.1) |
| **Da DOC a DOCX** | Converte in blocco `.doc`, `.rtf`, `.odt`, `.wps` in `.docx` | [doc-docx-v1.0.0](../../releases/tag/doc-docx-v1.0.0) |
| **Alleggerisci PDF** | Riduce il peso dei PDF (le pagine diventano immagini: si perde testo selezionabile e firme) | [pdf-protetto-v1.0.0](../../releases/tag/pdf-protetto-v1.0.0) |
| **Aggiorna DVR** | Aggiorna dati azienda, medico, date e firme nei DVR | [aggiorna-dvr-v1.0.0](../../releases/tag/aggiorna-dvr-v1.0.0) |
| **Aggiorna Tabella** | Sostituisce in blocco la tabella «Dati aziendali» nei documenti | [aggiorna-tabella-v1.0.0](../../releases/tag/aggiorna-tabella-v1.0.0) |
| **Sistema Documenti** | Uniforma formattazione e struttura dei documenti Word | [sistema-documenti-v1.0.0](../../releases/tag/sistema-documenti-v1.0.0) |
| **Generatore Rischi** | Copertine e nuovi rischi dei documenti di sicurezza | [generatore-rischi-v1.0.0](../../releases/tag/generatore-rischi-v1.0.0) |
| **Verbali Informazione** | Genera i verbali di informazione ai lavoratori | [verbali-informazione-v1.0.0](../../releases/tag/verbali-informazione-v1.0.0) |
| **Fornitura DPI** | Dichiarazioni di consegna dei DPI, una per lavoratore | [fornitura-dpi-v1.0.0](../../releases/tag/fornitura-dpi-v1.0.0) |
| **Elenco Lavoratori** | Aggiorna l'elenco dei lavoratori nei documenti Word | [elenco-lavoratori-v1.0.0](../../releases/tag/elenco-lavoratori-v1.0.0) |

## Installazione
1. Apri la pagina dello strumento e scarica `…-Setup-<versione>.exe`.
2. Avvia il file. Al primo download Windows può mostrare **«Editore sconosciuto»** (i Setup non hanno ancora un
   certificato di firma): scegli *Ulteriori informazioni → Esegui comunque*.
3. Segui l'installazione (non servono permessi di amministratore). Troverai lo strumento nel menu Start.

Gli aggiornamenti successivi arrivano da soli e **non** mostrano questo avviso. Per disinstallare: *Impostazioni →
App installate*.

## Sicurezza degli aggiornamenti
Ogni aggiornamento è descritto in `manifests/<strumento>.json`, firmato (Ed25519) e con impronta SHA-256 del Setup:
un file alterato o non firmato viene rifiutato dal programma.

Per problemi o richieste rivolgersi al responsabile interno degli strumenti.

Guida completa: [INSTALLAZIONE.md](INSTALLAZIONE.md).
