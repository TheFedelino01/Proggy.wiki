Il Web Service è stato realizzato utilizzando [Jersey](https://eclipse-ee4j.github.io/jersey/), un framework open source che implementa [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services).

## Descrizione API

### Schede
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | /api/devices | Elenco clienti che l'hanno utilizzata |
| POST | /api/devices | Registra una nuova scheda |
| DELETE| /api/devices/{idScheda} | Elimina una scheda |