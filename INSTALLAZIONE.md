# Guida all'installazione e all'uso degli aggiornamenti

Guida per chi usa gli strumenti interni di CON.GE.SI. Consulting S.r.l.

## Requisiti
- Windows 10 o 11.
- **Microsoft Word** per gli strumenti che lavorano sui documenti Word (se manca, il programma lo segnala; dove
  possibile usa LibreOffice).
- Non servono permessi di amministratore.

## Installare uno strumento
1. Nella pagina principale del repository scegli lo strumento e apri la sua release.
2. Scarica `<strumento>-Setup-<versione>.exe` e avvialo.
3. Se Windows mostra **«Windows ha protetto il PC»** o **«Editore sconosciuto»**: scegli *Ulteriori informazioni*,
   poi *Esegui comunque*. Succede solo al primo download dal browser, perché i Setup non hanno ancora un certificato
   di firma del codice.
4. Segui la procedura. Lo strumento si installa nella tua cartella utente
   (`%LOCALAPPDATA%\Programs\CONGESI\<strumento>`) e compare nel menu Start.

## Aggiornamenti automatici
- All'avvio e poi circa ogni 6 ore lo strumento controlla in background se esiste una versione nuova.
- Se c'è, la scarica da solo e mostra una barra gialla: **«Aggiornamento x.y.z pronto»**.
  - **Aggiorna ora**: chiude lo strumento, aggiorna in pochi secondi e lo riapre.
  - **Alla chiusura**: l'aggiornamento parte quando chiudi il programma.
- Se sei senza rete non succede nulla e non compaiono errori.
- Ogni aggiornamento è firmato: se il file fosse alterato, il programma lo rifiuta.
- Un aggiornamento segnalato come *obbligatorio* (correzione importante) va installato prima di proseguire.
- Il pulsante **Informazioni → Controlla aggiornamenti** forza un controllo.
- I tuoi dati non vengono toccati dall'aggiornamento.

## Dove sono i dati
| Cosa | Dove |
|---|---|
| Impostazioni e ultime cartelle usate | `%APPDATA%\CONGESI\<strumento>\` |
| File di registro (log) | `%LOCALAPPDATA%\CONGESI\<strumento>\logs\` |
| Aggiornamenti scaricati | `%LOCALAPPDATA%\CONGESI\<strumento>\updates\` |

I documenti non vengono mai inviati in rete: gli strumenti lavorano solo sul tuo PC.
Prima di modificare un documento gli strumenti creano una copia di sicurezza e non cancellano mai gli originali.

## Disinstallare
*Impostazioni → App → App installate → CON.GE.SI. … → Disinstalla*. Impostazioni e log restano nelle cartelle
sopra: puoi cancellarle a mano se non ti servono più.

## Se qualcosa non va
1. Apri **Informazioni → Apri cartella log** e conserva il file `.log` più recente.
2. Se compare la finestra «Qualcosa non va», usa **Copia dettagli**.
3. Invia log e dettagli al responsabile interno degli strumenti, indicando lo strumento, la versione (in alto nella
   finestra) e cosa stavi facendo.

Problemi frequenti:
- **L'installazione non parte / SmartScreen:** vedi il punto 3 di «Installare uno strumento».
- **L'antivirus blocca il file:** segnalalo al responsabile; i Setup sono privi di certificato di firma.
- **«Microsoft Word non risulta installato»:** serve Word per quella funzione.
- **Una conversione si blocca:** lo strumento la interrompe da solo dopo un tempo massimo e segnala il file.
