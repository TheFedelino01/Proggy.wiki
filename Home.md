# Pagina di Presentazione Progetto Personal Safety
## Di cosa stiamo parlando?
Il dispositivo che stiamo sviluppando é un Badge Intelligente chiamato Personal Safety.
Il Badge é personale ed integra la tecnologia NFC. L'NFC é utile per permettere all'utente che sta utilizzando la scheda di accedere ad ambienti specifici come stanze, tornelli e, di conseguenza, dialogare con placche a muro NFC.

## Di che cosa si occupa?
La particolaritá che, appunto, caratterizza il nome del nostro progetto é che la scheda é personale. Quindi, é in grado di memorizzare le informazioni della persona che la sta utilizzando.
* Nome
* Cognome
* Codice Fiscale
* Gruppo Sanguigno
* Farmaci Assunti (opzionali)
* Malattie (opzionali)
* Allergie (opzionali)
* Note (opzionali)
Questo perché risultano essere informazioni utili quando, all'interno di un edificio, si presenta una situazione di emergenza.

## Quali sono le sue caratteristiche?
Le caratteristiche che lo contraddistinguono dagli altri badge e lo rendono "intelligente" sono 3:
* Geolocalizzazione Indoor
* Rilevazione Cadute 
* Punti di raccolta Smart/Intelligenti

É possibile, mediante l'utilizzo di una tecnica chiamata Trillaterarion che fa uso degli Access Point presenti in un ambiente, geolocalizzare le schede senza ricorrere al GPS, spesso impossibile da utilizzare negli spazi chiusi.
É in grado, inoltre, di rilevare le cadute e chiamare le persone che, avvisate dall'accaduto, possano agire di conseguenza per soccorrere l'utilizzatore.
Nel cado di evaquazione o per una situazione di emergenza, entrerá in gioco la feature dei punti di raccolta smart: il responsabile della sicurezza dell'edificio potrá sapere immediatamente le persone presenti ai punti di raccolta e, in caso qualcuno non fosse presente, andarlo ad individuare e soccorerlo.
Qual'é il risultato? Tempi per il controllo della sicurezza e l'integritá delle persone drasticamente ridotti.

# Implementazione per situazione emergenza COVID-19 e Ambiti di Utilizzo
Per adattare il progetto alla situazione di emergenza del COVID-19 abbiamo pensato che alcuni Enti come: Supermercati, Centri commerciali, negozi abbastanza grandi, etc. possano utilizzare le schede per far accedere le persone nelle loro infrastrutture. 
Il sito permetterá, da un lato agli amministratori degli enti di gestire la pagina virtuale dell'ente e dall'altro, permetterá agli utenti (una volta registrati) di prenotare una visita presso l'Ente (con fasce orarie). Di conseguenza, una volta prenotato, riceveranno un QR Code online che dovranno esibire una volta arrivati all'Ente. Con il QR personale potranno riscattare la scheda la quale sará associata con le informazioni dell'utente e utilizzabile presso l'intera struttura dell'Ente.
Per rendere piú chiara l'idea, il principio di funzionamento (attivazione/associazione) é simile a quello dei terminali messi a disposizione dall'Esselunga (in allegato la foto):

![https://www.caveri.it/sites/default/files/u4/esselunga_presto_spesa.jpg](https://www.caveri.it/sites/default/files/u4/esselunga_presto_spesa.jpg)

# Come funziona?
Il progetto presenta un'architettura divisa in tre parti:
* [un server centrale](https://github.com/TheFedelino01/Proggy/wiki/Server)
* [schede intelligenti](https://github.com/TheFedelino01/Proggy/wiki/Schede)
* [sito web](https://github.com/TheFedelino01/Proggy/wiki/Sito-web)
