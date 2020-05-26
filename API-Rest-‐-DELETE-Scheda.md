## DELETE /api/devices/{idScheda}

Elimina una scheda

## Descrizione
Consente ai gestori degli enti di eliminare una determinata scheda

## Parametri
| Nome | Collocato in | Descrizione | Richiesto | Schema |
| --- | --- | --- |--- | --- |
| idScheda | path | id della scheda | Sì | `xs:integer` |

## Risposte
<table>
<tr>
  <th>Codice</th>
  <th>Descrizione</th>
  <th>Schema</th>
</tr>
<tr>
  <td>200</td>
  <td>Elenco delle persone</td>
  <td></td>
</tr>
<tr>
  <td>404</td>
  <td>Scheda non trovata</td>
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
DELETE FROM scheda 
   WHERE cod = [idScheda]
```
