# Checklist collaudo e rilascio

- [ ] Esportare un backup della versione attuale prima di qualunque sostituzione.
- [ ] Caricare questa candidate solo sul ramo di sviluppo.
- [ ] Verificare che IndexedDB si apra in Safari iOS/iPadOS.
- [ ] Verificare creazione, modifica di stato e cancellazione in tutte le 13 aree.
- [ ] Verificare che la ricorrenza giornaliera/settimanale/mensile generi la prossima occorrenza senza duplicati.
- [ ] Verificare entrate, uscite e saldo Finance con importi di prova.
- [ ] Esportare e reimportare un backup di prova.
- [ ] Verificare importazione di file malformati e rifiuto di aree non riconosciute.
- [ ] Verificare che Chatty locale non mostri dati salute/diario.
- [ ] Solo dopo aver deployato e verificato un backend sicuro, testare Chatty generativo.
- [ ] Verificare installazione PWA, cache e aggiornamento service worker.
- [ ] Testare su iPhone e iPad, orientamento verticale/orizzontale, accessibilità e tastiera.
- [ ] Preparare rollback e pubblicare su main solo dopo approvazione esplicita.
