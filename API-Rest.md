Il Web Service è stato realizzato utilizzando [Jersey](https://eclipse-ee4j.github.io/jersey/), un framework open source che implementa [JAX-RS](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services).

La documentazione delle API può essere trovata anche [qui](https://github.com/TheFedelino01/Proggy/tree/master/Documentazione) in formato pdf.

## Descrizione API

### Schede
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | `/api/devices/{idScheda}` | [Elenco clienti che l'hanno utilizzata](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-GET-Scheda) |
| POST | `/api/devices` |  [Registra una nuova scheda](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-POST-Scheda)|
| DELETE| `/api/devices/{idScheda}` | [Elimina una scheda](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-DELETE-Scheda) |
| POST | `/api/devices/associa` |  [Associa una scheda a un cliente](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-Associa-Scheda)|
| PUT | `/api/devices/dissocia` |  [Dissocia una scheda da un cliente](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-Dissocia-Scheda)|
| GET | `/api/devices/attive` |  [Elenco schede attive](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-GET-‐-Scheda-Attive)|

### Contatti
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | `/api/contatti`| [Elenco dei contatti ](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-GET-Contatti) |
| POST | `/api/contatti`| [Salva contatto ](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-POST-Contatti) |

### Posizioni
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | `/api/posizioni/{idScheda}` | [Elenco posizioni della scheda](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-GET-Posizioni) |
| POST | `/api/posizioni` | [Salva posizione](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-POST-Posizioni) |

### Utenti
| Metodo HTTP | Path | Descrizione|
| --- | --- | --- |
| GET | `/api/users/` | [Login utente](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-GET-Utenti) |
| POST | `/api/users` | [Crea nuovo utente](https://github.com/TheFedelino01/Proggy/wiki/API-Rest-‐-POST-Utenti) |