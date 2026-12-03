# Asia's World — Piano di sviluppo e criteri di rilascio

**Stato:** sviluppo sul branch `development/v1-4`  
**Release target:** v2.0 — prima release completa verificata  
**Regola:** non modificare `main` né la sorgente GitHub Pages fino all'accettazione.

## Regole di prodotto
1. Chatty: autonomia assistita; conferma prima di modifiche o azioni rilevanti.
2. Shopping: approvazione obbligatoria; nessun checkout o pagamento automatico.
3. Salute: privata per impostazione predefinita; nessuna trasmissione a servizi esterni senza consenso specifico.
4. Nessuna chiave API o segreto nel frontend.
5. Nessuna migrazione distruttiva senza backup e ripristino verificato.
6. Distinguere dati inseriti, calcolati e generati.
7. Ogni modulo deve avere validazione, stati vuoti, modifica/eliminazione con conferma e gestione errori.

## Moduli e criteri
- **Home:** riepilogo, scadenze, obiettivi, accesso aree, ricerca e notifiche in-app.
- **Planner:** attività, descrizione, area, priorità, date, ricorrenze effettive, filtri e storico.
- **Growth:** percorsi università, danza e fitness, sessioni e progressi.
- **Finance:** conti, categorie, budget, trasferimenti, ricorrenze e report; nessun collegamento bancario implicito.
- **My World:** diario, note, progetti, tag e preferiti.
- **The Evolution:** obiettivi, tappe, metriche e revisioni.
- **Knowledge Academy:** materie, lezioni, flashcard, esercizi, verifiche e ripetizione dilazionata.
- **Style Studio:** guardaroba, categorie, colori, materiali, stagioni, outfit e wishlist.
- **Home Management:** pulizie giornaliere/settimanali/mensili, stanze e manutenzioni.
- **Wellness & Nutrition:** pasti, idratazione, movimento, sonno e benessere; no diagnosi o prescrizioni.
- **Self-Care & Beauty:** routine, prodotti, scadenze e promemoria.
- **Smart Shopping:** liste, budget, wishlist e registro acquisti; nessun accesso autonomo ad account e pagamenti.
- **Driving School:** teoria, segnali, quiz, errori e registro guida; norme da verificare su fonti ufficiali aggiornate.
- **Chatty:** assistente contestuale, approvazioni esplicite, registro azioni; AI generativa solo tramite backend sicuro.

## Fondamenta tecniche
- Schema IndexedDB versionato e migrazioni testate.
- Backup versionati, validazione, anteprima e restore testato.
- Valutare cifratura reale prima di memorizzare salute o diario sensibili.
- Sincronizzazione solo dopo progettazione di autenticazione, cifratura, conflitti e recupero.
- Push iOS/iPadOS solo dopo test reale; notifiche in-app come baseline.
- Accessibilità, contrasto, tastiera, screen reader e target touch.

## Sequenza
1. Audit, backup e test v1.4/v1.5.
2. Modello dati, migrazioni, validazione e restore.
3. Planner, Growth, Finance, My World, Evolution.
4. Academy, Style, Home Management.
5. Wellness, Beauty, Shopping, Driving.
6. Chatty locale e successivo backend AI sicuro.
7. Test iPhone/iPad, privacy, accessibilità e regressione.
8. Release candidate, accettazione, backup e rollback.
9. Solo dopo approvazione: merge su `main` e pubblicazione.

## Gate di rilascio
Tutti i moduli dichiarati devono superare test CRUD e validazione; backup e restore devono essere verificati; migrazioni devono preservare i dati; privacy e limiti devono essere visibili; PWA e service worker devono essere verificati su iOS/iPadOS; deve esistere rollback.
