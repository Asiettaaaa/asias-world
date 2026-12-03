ASIA'S WORLD — DEVELOPMENT PREVIEW v1.4

CONTENUTO
- index.html: applicazione web con navigazione e moduli base
- manifest.webmanifest: configurazione PWA
- sw.js: service worker con cache versionata
- icon.svg: icona

FUNZIONI PRESENTI
- 13 aree e navigazione centrale
- archivio locale IndexedDB
- migrazione di base dai dati legacy in localStorage (chiave asias-world-pwa-v1)
- Planner: attività, scadenze e campo ricorrenza
- Finance: entrate, uscite e saldo dei movimenti registrati
- Growth, My World, Evolution e contenuti generici per le altre aree
- ricerca globale nei contenuti salvati
- esportazione/importazione backup JSON
- impostazioni Chatty: autonomia assistita, shopping con approvazione, dati salute privati
- Chatty locale a risposte guidate

LIMITI E PRIVACY
Questa è una preview di sviluppo, non una release definitiva.
IndexedDB è un archivio locale del browser, non una cifratura. I dati non si sincronizzano automaticamente tra dispositivi.
Chatty non è ancora un modello AI generativo. Non sono presenti integrazioni esterne, pagamenti, notifiche push affidabili o backend.
Le aree specialistiche sono strutturate e pronte per ulteriori moduli, ma non tutte hanno ancora le funzioni di prodotto complete.
Non inserire password, numeri completi di carte o segreti.

INSTALLAZIONE
Servire i file via HTTPS e aprire il sito in Safari; su iPhone/iPad usare Condividi > Aggiungi alla schermata Home.

PUBBLICAZIONE
Non caricare questa preview direttamente su main senza test e backup. Usare prima un branch o repository di staging.
