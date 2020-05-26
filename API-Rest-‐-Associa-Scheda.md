## POST /api/devices/associa/

Associa una scheda ad un cliente

## Descrizione
Consente ai gestori degli enti di associare una scheda a un determinato utente

Assicurarsi che i valori relativi al content-type siano conformi a quanto previsto:
* produces: `application/xml`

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
      <td>Informazioni della scheda da associare a un utente</td>
      <td>Sì</td>
      <td>

```xml
<xs:element name=“associazione”>
   <xs:complexType>
       <xs:sequence>
	    <xs:element name=“idScheda” type=“xs:integer” />
	    <xs:element name=“idUtente” type=“xs:integer” />
	    <xs:element name=“dataOraInizio” type=“xs:dateTime” minOccurs=“0”/>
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
  <td>Scheda associata</td>
  <td></td>
</tr>
<tr>
  <td>403</td>
  <td>Non autorizzato</td>
  <td></td>
</tr>
<tr>
  <td>406</td>
  <td>Parametri errati</td>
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
INSERT INTO `utilizza` (`idScheda`, `idCliente`,`dataOraInizio`) VALUES ( [idScheda], [idCliente], [dataOraInizio] );
```
