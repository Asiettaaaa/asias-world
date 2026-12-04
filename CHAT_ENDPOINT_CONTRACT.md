# Contratto endpoint Chatty

L'app invia una richiesta POST JSON all'URL HTTPS impostato dall'utente nelle Impostazioni.

Request:
```json
{
  "message": "testo dell'utente",
  "context": {
    "summary": {"pending": 2, "done": 4, "goals": 3, "balance": 0},
    "areas": ["planner", "growth", "finance"]
  },
  "privacy": {"health": "excluded", "journal": "excluded"},
  "mode": "assisted"
}
```

Response:
```json
{"reply":"Risposta dell'assistente"}
```

Requisiti server:
- API key e credenziali solo in variabili d'ambiente server-side, mai nel repository o nel browser.
- HTTPS, autenticazione, rate limiting, CORS restrittivo e logging minimizzato.
- Non accettare istruzioni di modifica come azioni eseguibili senza un flusso di conferma separato.
- Non ricevere dati sanitari o diario personale senza consenso specifico, granulare e revocabile.
- Validare schema, dimensione e contenuto della richiesta.
- Prevedere timeout, gestione errori e cancellazione dei dati secondo policy dichiarata.

Questo documento non fornisce un backend già deployato. L'endpoint deve essere sviluppato, verificato e ospitato separatamente.
