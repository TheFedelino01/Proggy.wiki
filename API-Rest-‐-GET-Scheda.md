## GET /api/devices/{idScheda}

Informazione sulla scheda

## Descrizione
Consente di avere l’elenco dei clienti che hanno utilizzato una determinata scheda

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* produces: `application/xml`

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
  <td>

```xml
<xs:element name=“clienti”>
   <xs:complexType>
       <xs:sequence>
           <xs:element name=“cliente” minOccurs=“0” maxOccurs=“unbounded”>
               <xs:complexType>
                   <xs:sequence>
                       <xs:element name=“id” type=“xs:integer” />
                       <xs:element name=“nome” type=“xs:string” />
                       <xs:element name=“cognome” type=“xs:string” />
                       <xs:element name=“dataOraInizio” type=“xs:dateTime” />
                       <xs:element name=“dataOraFine” type=“xs:dateTime” />
                   </xs:sequence>
               </xs:complexType>
           </xs:element>
       </xs:sequence>
   </xs:complexType>
</xs:element>
```

  </td>
</tr>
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
  <td>defualt</td>
  <td>Errore non previsto</td>
  <td></td>
</tr>
</table>

### Query
```sql
SELECT Cliente.id, nome, cognome, dataOraInizio, dataOraFine
FROM Cliente
   INNER JOIN Utilizza ON (Cliente.id = Utilizza.idCliente)
WHERE Utilizza.idScheda = [idScheda]
```
