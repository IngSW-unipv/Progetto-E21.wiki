Per l’implementazione del progetto è stata scelta un’architettura MVC

## Model
La maggior parte delle classi sono di questo tipo, in particolare quelle che si occupano della definizione di oggetti del dominio e `AuctionHouse` a cui è affidato il compito di effettuare la maggior parte delle interrogazioni al DB. 

`AuctionHouse` si occupa di effettuare tutte le operazioni cruciali sui dati, tra cui inserimento ed eliminazione di aste o utenti, gestione delle puntate, pagamenti e aggiornamento dei dati personali degli utenti 

## View
La parte di view è stata realizzata in html sfruttando in parte l’applicativo Nicepage e il tutto viene implementato usando l’engine di Rythm. L’interazione con quest'ultimo tuttavia ha reso difficile l’implementazione di alcuni file `css` e `js `e pertanto , per una corretto funzionamento, tali file sono stati aggiunti su google drive e implementati sulle pagine html come link.  
Viene usata l’architettura del tipo client-server. 
All’interno delle pagine `web` possiamo trovare:
* campi per l’inserimento dei dati
* possibilità di poter scrivere una recensione
* chat tra più utenti
* creazione di una o più aste  

Inoltre vi esiste la `view` del moderatore, più semplificata, dove è possibile trovare:
* login
* Possibilità di approvare o rifiutare l’asta creata da un utente

## Controller
A fare le veci del controller sono le classi `WelcomeServlet` e `WelcomServletModerator` che si occupano rispettivamente di soddisfare le richieste get e post ricevute dagli utenti
Si è preferito dividere l’applicativo in due per garantire una sicurezza maggiore agli account con un ruolo più critico. I moderatori dovranno collegarsi quindi ad una pagina diversa per potersi autenticare e idealmente potranno fare ciò soltanto tramite la rete locale dell’azienda.
La gestione della sessione è effettuata tramite degli identificativi che vengono assegnati al momento del login (cookie) che vengono scambiati tra client e client e server durante ogni interazione.


