## PUT /api/devices/dissocia/

Informazione sulla scheda

## Descrizione
Consente di avere l’elenco dei clienti che hanno utilizzato una determinata scheda

## Parametri
| Nome | Collocato in | Descrizione | Richiesto | Schema |
| --- | --- | --- |--- | --- |
| idScheda | query | id della scheda | Sì | `xs:integer` |

## Risposte
<table>
<tr>
  <th>Codice</th>
  <th>Descrizione</th>
  <th>Schema</th>
</tr>
<tr>
  <td>200</td>
  <td>Dissociazione effettuata</td>
  <td></td>
</tr>
<tr>
  <td>403</td>
  <td>Non autorizzato alla richiesta</td>
  <td></td>
</tr>
<tr>
  <td>404</td>
  <td>Scheda non trovata</td>
  <td></td>
</tr>
<tr>
  <td>406</td>
  <td>Parametri di input errati</td>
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
UPDATE `utilizza` 
    SET `dataOraFine`= CURRENT_TIMESTAMP 
WHERE idScheda = [idScheda] AND dataOraFine IS NULL
```
