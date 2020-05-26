## GET /api/contatti/

Informazione sui contatti avvenuti tra i clienti

## Descrizione
Consente di avere l’elenco di tutti i contatti che sono avvenuti tra i clienti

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
  <td>Elenco dei contatti</td>
  <td>

```xml
<xs:element name="contatti">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="contatto" minOccurs="0" maxOccurs="unbounded">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="cliente1">
                            <xs:complexType>
                                <xs:sequence>
                                    <xs:element name="id" type="xs:int"/>
                                    <xs:element name="nome" type="xs:string" />
                                    <xs:element name="cognome" type="xs:string" />
                                </xs:sequence>
                            </xs:complexType>
                        </xs:element>
                        <xs:element name="cliente2">
                            <xs:complexType>
                                <xs:sequence>
                                    <xs:element name="id" type="xs:int"/>
                                    <xs:element name="nome" type="xs:string" />
                                    <xs:element name="cognome" type="xs:string" />
                                </xs:sequence>
                            </xs:complexType>
                        </xs:element>
                        <xs:element name="dataOra" type="xs:dateTime" />
                        <xs:element name="latitudine" type="xs:integer" />
                        <xs:element name="longitudine" type="xs:integer" />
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
  <td>defualt</td>
  <td>Errore non previsto</td>
  <td></td>
</tr>
</table>

### Query
```sql
SELECT cliente1.id, cliente1.nome, cliente1.cognome, cliente2.id, cliente2.nome, cliente2.cognome, collisione.* 
FROM collisione 
   INNER JOIN utilizza AS utilizza1 ON (utilizza1.idScheda = collisione.idScheda) 
   INNER JOIN utilizza AS utilizza2 ON (utilizza2.idScheda = collisione.idEstraneo) 
   INNER JOIN cliente AS cliente1 ON (utilizza1.idCliente = cliente1.id) 
   INNER JOIN cliente AS cliente2 ON (utilizza2.idCliente = cliente2.id) 
WHERE (collisione.dataOra > utilizza1.dataOraInizio AND (collisione.dataOra < utilizza1.dataOraFine OR utilizza1.dataOraFine IS NULL)) 
AND (collisione.dataOra > utilizza2.dataOraInizio AND (collisione.dataOra < utilizza2.dataOraFine OR utilizza2.dataOraFine IS NULL))
```
