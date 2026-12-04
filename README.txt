# Asia's World — Release 2.0 Candidate

Pacchetto di sviluppo candidato, NON release definitiva e NON ancora collaudato su dispositivi reali.

## Contenuto
- `index.html`: PWA responsive con 13 aree, IndexedDB v3, CRUD locale, backup/import JSON, planner con generazione della ricorrenza successiva, mini quiz patente e predisposizione endpoint Chatty.
- `manifest.webmanifest`: metadati installazione PWA.
- `sw.js`: cache offline di base.
- `icon.svg`: icona.
- `backend/CHAT_ENDPOINT_CONTRACT.md`: contratto per collegare un backend AI sicuro.
- `docs/TEST_AND_RELEASE_CHECKLIST.md`: controlli prima della pubblicazione.

## Funzioni presenti
Tutte le 13 aree hanno moduli di registrazione e consultazione; alcune includono funzioni specifiche:
- Planner: priorità, data/ora, completamento e generazione dell'occorrenza successiva per attività ricorrenti.
- Finance: entrate, uscite e saldo dei movimenti registrati.
- Knowledge Academy: registro lezioni e materie.
- Style Studio: capi, categorie, colori e stagioni.
- Home Management: frequenze, stanze e scadenze.
- Smart Shopping: wishlist, negozi, budget e stati che richiedono approvazione umana.
- Driving School: quiz dimostrativo di esercitazione.
- Chatty: assistenza locale limitata e chiamata opzionale a endpoint backend configurato.

## Limiti importanti
- Chatty NON è un modello generativo incluso. Per AI generativa serve un backend HTTPS protetto, da implementare e distribuire separatamente.
- Il client non invia al backend dati di salute o diario; il contesto trasmesso è un riepilogo limitato.
- I dati IndexedDB sono locali ma NON cifrati e NON sincronizzati tra dispositivi.
- Le ricorrenze generano la prossima occorrenza quando viene salvata l'attività; non esiste ancora un motore di scheduler in background.
- Le notifiche push non sono implementate.
- Il quiz patente è dimostrativo, non sostituisce il database ufficiale dei quiz ministeriali né il materiale dell'autoscuola.
- Nessun test E2E su iPhone/iPad è stato eseguito.

## Installazione di prova
Caricare i file nel ramo di sviluppo, verificare la configurazione GitHub Pages su ambiente di test o usare un hosting di staging. Non sostituire `main` prima dei controlli e di un backup dei dati.

Aprire da Safari via HTTPS e usare Condividi → Aggiungi alla schermata Home.
