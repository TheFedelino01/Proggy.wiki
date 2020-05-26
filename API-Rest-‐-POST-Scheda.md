## POST /api/devices

Registra una scheda

## Descrizione
Consente registrare una nuova scheda presso un determinato ente

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* consumes: `application/xml`

## Parametri
<table>
<thead>
  <tr>
    <th>Nome</th>
    <th>Collocato in</th>
    <th>Descrizione</th>
    <th>Richiesto</th>
    <th>Schema</th>
  </tr>
</thead>
<tbody>
  <tr>
      <td>Scheda</td>
      <td>body</td>
      <td>Informazioni della scheda da registrare</td>
      <td>Sì</td>
      <td>

```xml
<xs:element name=“clienti”>
   <xs:complexType>
       <xs:sequence>
	    <xs:element name=“idScheda” type=“xs:integer” />
	    <xs:element name=“idEnte” type=“xs:integer” />
       </xs:sequence>
   </xs:complexType>
</xs:element>
```
</td>
  </tr>
</tbody>
</table>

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
