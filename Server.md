Lo scopo del server è quello di memorizzare le informazioni e permettere la comunicazione tra le schede intelligenti e il sito web. Utilizziamo quindi un [Database](https://github.com/TheFedelino01/Proggy/wiki/Database) mysql e un server Java.

La comunicazione tra il sito web e il server è realizzata in due modalità:
* Tramite query in **PHP**
* Tramite richieste al **[Web Service](https://github.com/TheFedelino01/Proggy/wiki/Api-REST)**

La comunicazione tra il server e le schede invece è realizzata tramite **socket**, in quanto è necessaria una comunicazione bidirezionale (che risulterebbe complicata utilizzando il web service).

