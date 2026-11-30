# Rimborsi Trasferta – istruzioni (versione 1.1)

Web app gratuita per fotografare gli scontrini in trasferta, archiviarli giorno per giorno, organizzarli in cartelle per trasferta e generare il PDF A4 del rimborso spese analitico, con gli estratti conto in coda se vuoi.

## Contenuto della cartella

| File | A cosa serve |
|---|---|
| `index.html` | L'app completa: HTML, CSS e JavaScript in un unico file |
| `sw.js` | Service worker: l'app si apre anche offline e riceve gli aggiornamenti |
| `manifest.webmanifest` | Installazione nella schermata Home |
| `icons/` | Icone dell'app |
| `lib/pdf-lib.min.js` | Libreria per creare il PDF (licenza MIT), inclusa: il PDF si genera anche offline |

Nel codice non ci sono dati personali. Nome, P.IVA, indirizzo ecc. si inseriscono nell'app (Impostazioni) e restano sul telefono.

---

## 1. Pubblicazione gratuita su GitHub Pages (una volta sola, circa 10 minuti)

1. Crea un account gratuito su **github.com**.
2. In alto a destra **+ → New repository**. Nome: `rimborsi`. Visibilità: **Public** (necessario per GitHub Pages gratuito; nel repository c'è solo codice). Poi **Create repository**.
3. Nella pagina del repository tocca **uploading an existing file**. Decomprimi lo zip sul computer e trascina nella pagina **tutto il contenuto** della cartella: `index.html`, `sw.js`, `manifest.webmanifest` e le cartelle `icons` e `lib`. Poi **Commit changes**.
4. **Settings → Pages**. In *Build and deployment* scegli: Source **Deploy from a branch**, Branch **main**, cartella **/ (root)**. Poi **Save**.
5. Dopo 1–2 minuti l'app è online all'indirizzo `https://TUONOME.github.io/rimborsi/` (lo trovi in Settings → Pages).

## 2. Installazione sul telefono

- **iPhone**: apri l'indirizzo con **Safari** → **Condividi** → **Aggiungi alla schermata Home**. Da quel momento aprila sempre dall'icona.
- **Android**: apri con Chrome → menu **⋮** → **Installa app**.

Installarla è importante. Così l'app funziona a schermo intero e offline. Inoltre iOS non cancella i dati salvati, cosa che può fare con i siti aperti nel browser e non usati per qualche giorno.

## 3. Primo avvio

**Impostazioni → I tuoi dati**: nome, titolo, iscrizione all'Ordine, P.IVA, indirizzo, PEC. Compaiono nell'intestazione del PDF.

## 4. Google Drive (facoltativo, consigliato)

Con Drive collegato:
- ogni scontrino viene copiato in automatico nel tuo Drive;
- la lettura OCR usa Google ed è più precisa;
- anche i PDF generati finiscono su Drive;
- su un telefono nuovo puoi ripristinare tutto.

### Creare il Client ID (gratis, una volta sola, meglio da computer)

1. Vai su **console.cloud.google.com** con l'account Google che vuoi usare.
2. Selettore progetti → **Nuovo progetto** → "Rimborsi Trasferta" → **Crea**.
3. **API e servizi → Libreria** → cerca **Google Drive API** → **Abilita**.
4. **Schermata consenso OAuth** (nelle versioni recenti: *Google Auth Platform*): tipo **Esterno**, nome app "Rimborsi Trasferta", la tua email come contatto.
5. **Accesso ai dati / Ambiti**: aggiungi solo `https://www.googleapis.com/auth/drive.file`. È un permesso ristretto: l'app vede **solo i file che crea lei**.
6. **Pubblico**: **Pubblica app** ("In produzione"). In alternativa lasciala "In test" e aggiungi la tua email come utente di test.
7. **Credenziali → Crea credenziali → ID client OAuth → Applicazione web**:
   - *Origini JavaScript autorizzate*: `https://TUONOME.github.io`
   - *URI di reindirizzamento autorizzati*: `https://TUONOME.github.io/rimborsi/` (esatto, con la barra finale)
8. **Crea** e copia l'ID client (finisce con `.apps.googleusercontent.com`).

Nell'app vai in **Impostazioni → Google Drive**: attiva, incolla il Client ID e tocca **Collega Google Drive**. Se Google mostra "app non verificata", è la tua app personale: scegli **Avanzate → Vai a Rimborsi Trasferta**. Nell'app (Impostazioni → Guida) trovi gli indirizzi esatti già pronti da copiare.

**Struttura creata su Drive:**
```
Rimborsi/
  Da organizzare/2026-11-30/2026-11-30_1342_Trattoria-da-Mario_Vitto.jpg
  Trasferte/Dubai – Royal Atlantis – Nov 2026/2026-11-25/…jpg
  Trasferte/Dubai – Royal Atlantis – Nov 2026/PDF/Rimborso_….pdf
  _dati/archivio.json      (dati di tutti gli scontrini, per il ripristino)
```
Quando sposti giorni tra le trasferte, rinomini o unisci cartelle, i file su Drive vengono spostati di conseguenza. Le cartelle dei giorni rimaste vuote vengono eliminate. Non mettere altri file dentro le cartelle dell'app.

**Accesso da rinnovare:** per sicurezza Google concede un accesso di circa un'ora. Se scade, l'app mostra un avviso "Ricollega" (un tocco). Nel frattempo continua a funzionare: foto e caricamenti restano in coda e non si perde nulla.

### Spazio su Google Drive (v1.1.1)
I 15 GB gratuiti di Google sono condivisi tra Gmail, Google Foto e Drive. In **Impostazioni → Spazio su Google Drive → Analizza** l'app mostra quanto occupa davvero (foto, PDF, dati) rispetto al resto dell'account e cosa può liberare: versioni vecchie delle foto ricompresse, copie doppie, file dell'app nel cestino, file OCR temporanei rimasti. **Libera** li elimina definitivamente; le foto attuali, i dati e i PDF non vengono toccati e l'app non può vedere gli altri file del tuo Drive.
Da questa versione l'app non lascia più versioni vecchie quando aggiorna una foto e, quando elimini uno scontrino, lo cancella da Drive senza passare dal cestino.

## 5. Uso quotidiano

1. **+** → foto dello scontrino → **Fine** oppure **Scatta un altro**. L'app ritaglia, raddrizza e migliora la foto. Poi legge in automatico data, esercente, categoria e importo e mette lo scontrino nel giorno giusto.
2. **Organizzare** (quando hai tempo): Archivio → **Da organizzare**. Tieni premuto un giorno (oppure usa il pulsante ☑) per selezionarne più di uno, poi **Sposta in…** → nuova trasferta o trasferta esistente. In un giorno con spese di due trasferte, entra nel giorno e sposta i singoli scontrini.
3. **Trasferta in corso** (facoltativo, dal menu della trasferta): i nuovi scontrini entrano direttamente lì.
4. **Fine trasferta**: **Genera PDF** → scegli la trasferta (o un intervallo di date). Decidi se includere importi e totali, se convertirli in EUR e se aggiungere gli estratti conto. Poi **Genera PDF** → **Condividi / Salva su File**.

Il PDF contiene:
- un riepilogo con i tuoi dati, cliente, progetto, periodo e l'elenco numerato dei giustificativi;
- la nota "art. 54 TUIR" e lo spazio per la firma;
- le foto raggruppate giorno per giorno, impaginate in automatico;
- gli estratti conto, se aggiunti;
- "Pagina n di N" su tutte le pagine.

### Modificare una foto (bordi e contrasto)

Dopo lo scatto tocca **Modifica bordi e contrasto**. Lo stesso editor si apre anche dal pulsante **Modifica** dentro ogni scontrino.
- **Bordi**: trascina i 4 angoli sui bordi dello scontrino oppure tocca *Auto*. Con le frecce puoi ruotare la foto.
- **Contrasto**: 6 livelli con anteprima immediata:
  - *Originale*;
  - *Colore*;
  - *Leggero*;
  - *Medio* (consigliato);
  - *Forte*, per gli scontrini sbiaditi;
  - *Bianco e nero*.
- Tocca **Applica**. Se lo scontrino non è ancora stato letto, la lettura riparte da sola; se è su Google Drive, anche la copia lì viene aggiornata.

Il livello di contrasto predefinito si sceglie in Impostazioni → Foto.

### Date da verificare

Quando la data letta sullo scontrino è diversa dal giorno della foto (es. scontrino del 6 ottobre fotografato il 30 ottobre) o è ambigua (03/04), lo scontrino è segnato "da verificare". In Archivio compare la scheda **Date da verificare**: elenca gli scontrini giorno per giorno, già tutti spuntati.
- **Conferma date**: gli scontrini restano nel giorno letto.
- **Usa data della foto**: gli scontrini spuntati passano al giorno dello scatto.

Puoi togliere la spunta ai singoli scontrini o a interi giorni, e ogni operazione si può annullare. Dentro un giorno c'è anche il pulsante **Conferma tutte**.

## 6. Backup su iCloud

**Impostazioni → Backup → Salva backup su iCloud…** → tutto, solo le novità o una trasferta → **Salva su iCloud** → *Salva su File* → *iCloud Drive*. Se vuoi, il backup può essere cifrato con password. Per il ripristino usa **Ripristina da file…**: puoi unire i dati a quelli attuali oppure sostituirli. L'app ti ricorda di fare il backup quando chiudi una trasferta e, se non usi Drive, quando ci sono dati non salvati da più di 2 giorni.

**Spazio occupato dalle foto**:
- *Foto leggere*: dalla versione 1.1 ogni scontrino pesa circa 60–120 KB. È salvato a circa 230 DPI, con il testo reso più nitido e lo sfondo bianco pulito.
- *Originali*: l'originale della foto serve solo per rifare bordi e contrasto. Viene eliminato in automatico dopo 7 giorni; puoi scegliere un periodo diverso in Impostazioni → Foto → Conserva originali.
- *Foto già salvate*: in Impostazioni → Spazio sul telefono trovi lo spazio usato e due pulsanti, **Alleggerisci le foto già salvate** ed **Elimina gli originali ora**.
- *Liberare spazio da una trasferta*: dal menu di una trasferta già al sicuro (su Drive o in un backup recente) puoi togliere le foto dal telefono. Miniature e dati restano.

## 7. Aggiornare l'app (senza perdere i dati)

1. Su GitHub apri la cartella dove si trova `index.html`.
2. **Add file → Upload files**, trascina tutti i nuovi file e le cartelle `icons` e `lib`. I file con lo stesso nome vengono sostituiti. Poi **Commit changes**.
3. Dopo 1–2 minuti apri l'app **dall'icona sulla Home**: compare "È disponibile una nuova versione" → **Aggiorna**.

Scontrini, trasferte, impostazioni e collegamento a Drive restano sul telefono e non vengono toccati. Non cambiare l'indirizzo o la cartella su GitHub. Se modifichi il codice, cambia `VERSION` in `sw.js`.

## 8. Checklist di prova

- [ ] Scatto in raffica di 5 scontrini (+ → Scatta un altro)
- [ ] Selezione di 4 giorni in "Da organizzare" e spostamento in una nuova trasferta
- [ ] Spostamento di un solo scontrino di un giorno "misto" in un'altra trasferta
- [ ] Unione di due trasferte e verifica delle cartelle su Drive
- [ ] Lettura OCR online (Google) e offline (nel telefono, dopo il primo uso)
- [ ] Scontrino americano con data mm/gg dentro una trasferta con paese Stati Uniti
- [ ] PDF di 3 giorni con e senza importi
- [ ] PDF con estratti conto allegati
- [ ] Sincronizzazione con Drive dopo un periodo offline (modalità aereo → foto → rete → coda svuotata)
- [ ] Backup su iCloud e ripristino ("Unisci")

## 9. Note

- **Lettura automatica**: è molto affidabile su scontrini nitidi. Su scontrini sbiaditi o in lingue poco comuni può sbagliare: le voci incerte sono segnate come "da verificare". Il controllo non è obbligatorio, perché fanno fede gli estratti conto.
- **Tracciabilità**: se segni (o l'app riconosce) un pagamento in **contanti** per vitto, alloggio o taxi in Italia, compare un avviso. Per queste spese l'esclusione del rimborso dal reddito richiede il pagamento tracciabile. L'avviso è un promemoria e non sostituisce il parere del commercialista.
- **Lettura nel telefono**: al primo uso scarica circa 10 MB (Tesseract.js da jsDelivr), poi funziona anche offline.
- **Date ambigue** (es. 03/04): l'app usa il paese della trasferta e la data della foto. Se resta il dubbio, chiede conferma con un tocco.
- **Date con il mese in lettere**: l'app le riconosce in italiano, inglese, francese, tedesco, spagnolo, portoghese, olandese e turco, sia per esteso sia abbreviate. Vale anche con il punto, con "de"/"of" e senza anno. Esempi: 6 ott 2026, 6 Oct 2026, October 6th, 2026, 6 de octubre de 2026, 06.Okt.2026, 06-OCT-26, 6 OTT 13:42. Riconosce anche date cinesi e giapponesi (2026年10月6日) e corregge errori di lettura tipici come 0CT al posto di OCT.
