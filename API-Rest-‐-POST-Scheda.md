## POST /api/devices

Registra una scheda

## Descrizione
Consente registrare una nuova scheda presso un determinato ente

## Parametri
| Nome | Collocato in | Descrizione | Richiesto | Schema |
| --- | --- | --- |--- | --- |
| scheda | body | scheda da associare | Sì | `xs:integer` |

## Risposte
<table>
<tr>
  <th>Codice</th>
  <th>Descrizione</th>
  <th>Schema</th>
</tr>
<tr>
  <td>200</td>
  <td>La scheda è già stata registrata</td>
  <td></td>
</tr>
<tr>
  <td>201</td>
  <td>Scheda registrata correttamente</td>
  <td></td>
</tr>
<tr>
  <td>403</td>
  <td>Non autorizzato alla richiesta</td>
  <td></td>
</tr>
<tr>
  <td>409</td>
  <td>La scheda è già stata registrata da un altro ente</td>
  <td></td>
</tr>
<tr>
  <td>defualt</td>
  <td>Errore non previsto</td>
  <td></td>
</tr>
</table>

### Query
```sql
INSERT INTO scheda ( cod, idEnte ) VALUES ( [idScheda], [idEnte] )
```
