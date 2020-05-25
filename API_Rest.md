Il Web Service è stato realizzato utilizzando [Jersey](https://eclipse-ee4j.github.io/jersey/), un framework open source che implementa [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services).

## Descrizione API

### Schede
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | /api/devices | Elenco clienti che l'hanno utilizzata |
| POST | /api/devices | Registra una nuova scheda |
| DELETE| /api/devices/{idScheda} | Elimina una scheda |
| POST | /api/devices/associa | Associa una scheda a un cliente |
| PUT | /api/devices/dissocia | Dissocia una scheda da un cliente |
| GET | /api/devices/attive | Elenco schede attive |

### Contatti
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | /api/contatti| Elenco contatti |
| POST | /api/contatti| Salva contatto |

### Posizioni
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | /api/posizioni/{idScheda} | Elenco posizioni della scheda |
| POST | /api/posizioni | Salva posizione |