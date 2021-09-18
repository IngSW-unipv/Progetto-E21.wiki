Le verifiche sul progetto sono state effettuate tramite diverse procedure:

-Fix in time: 
Durante la durata della realizzazione del progetto sono stati fatti più test visivi e sui singoli metodi. Per ogni pagina implementata veniva fatto un test sulla pagina stessa e sul codice java con cui interagiva per verificare la sua integrità e il suo corretto funzionamento.
Si sono verificati, inizialmente, degli errori con il caricamento del CSS e JavaScript se venivano iniettati nelle pagine HTML tramite Rythm data la grande dimensione dei file. Il problema è stato risolto con il caricamento di questi file su drive e inserendone il riferimento nelle pagine HTML.

Per l’esecuzione del test di unità è stato utilizzato il Framework JUnit. La classe sulla quale sono stati effettuati i test è AuctionHouse:

. placeBidTest() 
Questo test realizza un’offerta ad un’asta


. userDeleteTest() verifica la corretta creazione e successiva cancellazione di un utente 
