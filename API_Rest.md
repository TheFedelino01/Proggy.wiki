Il Web Service è stato realizzato utilizzando [Jersey](https://eclipse-ee4j.github.io/jersey/), un framework open source che implementa [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services).

## Descrizione API

### Schede
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | /api/devices | [Elenco clienti che l'hanno utilizzata](https://github.com/TheFedelino01/Proggy/wiki/API_Rest_GET_Scheda) |
| POST | /api/devices |  [Registra una nuova scheda](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-POST Scheda)|
| DELETE| /api/devices/{idScheda} | [Elimina una scheda](https://github.com/TheFedelino01/Proggy/wiki/API_Rest_DELETE_Scheda) |
| POST | /api/devices/associa |  [Associa una scheda a un cliente](https://github.com/TheFedelino01/Proggy/wiki/API_Rest_Associa_Scheda)|
| PUT | /api/devices/dissocia |  [Dissocia una scheda da un cliente](https://github.com/TheFedelino01/Proggy/wiki/API_Rest_Dissocia_Scheda)|
| GET | /api/devices/attive |  [Elenco schede attive](https://github.com/TheFedelino01/Proggy/wiki/API_Rest_GET_Scheda_Attive)|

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

### Utenti
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | /api/users/ | Login utente |
| POST | /api/users | Crea nuovo utente |