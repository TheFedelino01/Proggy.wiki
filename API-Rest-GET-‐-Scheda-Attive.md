## GET /api/devices/attive/

Elenco di schede attive

## Descrizione
Consente di ottenere l'elenco delle schede attualmente in utilizzo (associate ad un cliente)

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* produces: `application/xml`

## Risposte
<table>
<tr>
  <th>Codice</th>
  <th>Descrizione</th>
  <th>Schema</th>
</tr>
<tr>
  <td>200</td>
  <td>Elenco schede attive</td>
  <td>

```xml
<xs:element name="result">
   <xs:sequence>
      <xs:element name="device" minOccurs="0" maxOccurs="unbounded">
         <xs:complexType>
            <xs:sequence>
               <xs:element name="id" type="xs:int"/>
               <xs:element name="idEnte" type="xs:string"/>
            </xs:sequence>
         </xs:complexType>
      </xs:element>
   </xs:sequence>
</xs:element>
```
</td>
</tr>
<tr>
  <td>403</td>
  <td>Non autorizzato alla richiesta</td>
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
SELECT scheda.* 
FROM utilizza 
    JOIN scheda ON Utilizza.idScheda = scheda.cod 
WHERE utilizza.dataOraFine IS NULL
ORDER BY utilizza.idScheda, utilizza.dataOraInizio ASC
```
