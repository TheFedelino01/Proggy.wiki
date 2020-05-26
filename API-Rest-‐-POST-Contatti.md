## POST /api/contatti

Memorizza un contatto avvenuto tra due persone

## Descrizione
Consente di aggiungere un contatto avvenuto tra due persone, nel caso si fossero trovate troppo vicine

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* produces: `application/xml`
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
      <td>contatto</td>
      <td>body</td>
      <td>Informazioni sul contatto da inserire</td>
      <td>Sì</td>
      <td>

```xml
<xs:element name=“contatto”>
   <xs:complexType>
      <xs:sequence>
         <xs:element name=“idScheda” type=“xs:int” />
         <xs:element name=“idEstraneo” type=“xs:int” />
         <xs:element name=“dataOra” type=“xs:dateTime” />
         <xs:element name=“latitudine” type=“xs:decimal” />
         <xs:element name=“longitudine” type=“xs:decimal” />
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
  <td>Contatto aggiunto correttamente</td>
  <td>

```xml
<xs:element name=“idContatto” type=“xs:integer” />
```
</td>
</tr>
<tr>
  <td>403</td>
  <td>Non autorizzato alla richiesta</td>
  <td></td>
</tr>
<tr>
  <td>400</td>
  <td>Parametri non validi</td>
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
INSERT INTO collisione( idScheda, idEstraneo, dataOra, latitudine, longitudine ) 
   VALUES ([idScheda], [idEstraneo], [dataOra], [latitudine], [longitudine] )
```
