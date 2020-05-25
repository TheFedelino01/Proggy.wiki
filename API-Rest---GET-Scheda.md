## GET /api/devices

Informazione sulla scheda

## Descrizione
Consente di avere l’elenco dei clienti che hanno utilizzato una determinata scheda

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
<pre>
`<xs:element name=“clienti”>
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
</xs:element>`
</pre>
</td>
</tr>