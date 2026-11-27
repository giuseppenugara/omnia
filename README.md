<h1 align="center">🔐 Omnia</h1>

<p align="center">
  Cassaforte digitale cifrata per password e informazioni personali, in un solo file HTML.<br>
  Nessun server, nessun account, nessun cloud obbligatorio: i dati restano tuoi.
</p>

<p align="center">
  <a href="https://giuseppenugara.github.io/omnia/"><strong>▶ Prova Omnia online</strong></a>
</p>

---

## Cos'è

Omnia è una web app per custodire password, credenziali e note riservate in una
**cassaforte cifrata** salvata come file in una cartella a tua scelta.
Puoi tenere quella cartella sul computer o dentro un servizio di sincronizzazione
(iCloud Drive, Google Drive, Dropbox): il file viaggia già cifrato.

## Funzionalità

- **Cassaforte protetta da password**, con suggerimento facoltativo
- **Oggetti** con nome utente, password, indirizzo web e note, organizzati nella *Cassettiera*
- **Codice di recupero** per reimpostare la password se la dimentichi
- **Cambio password** della cassaforte
- **Blocco** immediato con un clic
- **Backup automatici** della cassaforte nella cartella scelta
- **Tema** chiaro, scuro o automatico

## Sicurezza

- Cifratura **AES-GCM a 256 bit** tramite la Web Crypto API del browser
- Chiave derivata dalla password con **PBKDF2-SHA-256 a 600.000 iterazioni**
  (il valore raccomandato da OWASP)
- La password non viene mai salvata: senza di essa (o senza il codice di recupero)
  i dati non si possono leggere
- Nessuna libreria esterna e nessuna connessione a internet: tutto avviene nel browser

> Omnia è un progetto personale e non ha ricevuto un audit di sicurezza indipendente.
> Conserva il codice di recupero in un posto sicuro.

## Come si usa

1. Apri la [versione online](https://giuseppenugara.github.io/omnia/) con **Chrome** o **Edge**,
   oppure scarica `omnia.html` e aprilo dal computer
2. Scegli la cartella dove salvare la cassaforte
3. Crea la cassaforte con una password robusta e **annota il codice di recupero**

> La scelta della cartella usa la File System Access API, disponibile nei browser
> basati su Chromium (Chrome, Edge, Brave, Opera). Safari e Firefox non la supportano.

## Tecnologie

- HTML, CSS e JavaScript puri, senza framework né dipendenze
- Web Crypto API (AES-GCM, PBKDF2)
- File System Access API (`showDirectoryPicker`)
- IndexedDB e localStorage per le preferenze locali

## Autore

**Giuseppe Nugara** · [nglab.it](https://www.nglab.it) · [Profilo GitHub](https://github.com/giuseppenugara)
