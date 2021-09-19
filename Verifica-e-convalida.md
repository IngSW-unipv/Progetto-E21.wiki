Le verifiche sul progetto sono state effettuate tramite diverse procedure:
 
Durante la durata della realizzazione del progetto sono stati fatti frequenti test funzionali sui singoli metodi. Per ogni pagina implementata veniva fatto un test sulla pagina stessa e sul codice java con cui interagiva per verificare la sua integrità e il suo corretto funzionamento.
All'aumentare della complessità e del numero di funzionalità sono stati introdotti i primi test di integrazione per verificare la corretta interazione delle varie parti del progetto.
Si sono verificati, inizialmente, degli errori con il caricamento del CSS e JavaScript se venivano iniettati nelle pagine HTML tramite Rythm data la grande dimensione dei file. Il problema è stato risolto con il caricamento di questi file su drive e inserendone il riferimento nelle pagine HTML.

Per l’esecuzione di alcuni test di unità è stato utilizzato il Framework JUnit. La classe sulla quale sono stati effettuati i test è AuctionHouse:

. placeBidTest() 
Questo si assicura del corretto funzionamento delle puntate su un asta


. userDeleteTest() verifica la corretta creazione e successiva cancellazione di un utente 
