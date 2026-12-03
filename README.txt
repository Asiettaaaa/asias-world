ASIA'S WORLD — FOUNDATION v1.5
Pacchetto di sviluppo, NON ancora release definitiva.

CONTENUTO
- index.html: PWA responsive con aree modulari, form specifici, salvataggio locale, ricerca, Chatty guidata e backup.
- manifest.webmanifest: configurazione installabile.
- sw.js: cache versionata v1.5.
- icon.svg: icona.
- docs/IMPLEMENTATION_PLAN_v2.0.md: piano e criteri per la release completa.

AREE
Home, Planner, Growth, Finance, My World, The Evolution, Knowledge Academy,
Style Studio, Home Management, Wellness & Nutrition, Self-Care & Beauty,
Smart Shopping, Driving School e Chatty.

FUNZIONI DI QUESTA CONSEGNA
- Database IndexedDB versionato (schema v2) con upgrade non distruttivo dello store esistente.
- Form dedicati per ogni area e registrazione di elementi.
- Elenco ed eliminazione con conferma.
- Planner con campi data, priorità e ripetizione registrata (la generazione automatica delle ricorrenze è ancora da implementare).
- Finance con entrate/uscite e saldo dei movimenti registrati.
- Ricerca globale.
- Backup JSON ed importazione con conferma.
- Migrazione di base dai dati legacy localStorage.
- Regole Chatty: autonomia assistita, acquisti con approvazione, salute privata per impostazione predefinita.

LIMITI IMPORTANTI
- Non è ancora una release completa: alcune aree hanno moduli di registrazione di base, non workflow specialistici completi.
- Chatty usa risposte guidate locali, non è un modello AI generativo.
- IndexedDB non è cifrata e i dati non si sincronizzano tra dispositivi.
- Nessun backend, integrazione bancaria, accesso automatico agli shop, pagamento o push notification affidabile.
- I dati salute non vanno considerati un archivio clinico.
- Non inserire password, numeri completi di carte o segreti.

INSTALLAZIONE / TEST
1. Caricare i file nella root del branch di sviluppo, non in una sottocartella.
2. Servire via HTTPS e aprire in Safari.
3. Prima di importare dati reali, testare con dati fittizi.
4. Verificare su iPhone e iPad: navigazione, salvataggio, eliminazione, ricerca, export e import.
5. Conservare un backup prima di qualsiasi aggiornamento.

PUBBLICAZIONE
Non sostituire main né la sorgente GitHub Pages finché i test e i criteri del piano v2.0 non sono superati e Asia non approva la release.
