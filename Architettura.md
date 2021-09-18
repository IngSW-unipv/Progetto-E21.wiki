Per l’implementazione del progetto è stata scelta un’architettura MVC

## Model
La maggior parte delle classi sono di questo tipo, in particolare quelle che si occupano della definizione di oggetti del dominio e `AuctionHouse` a cui è affidato il compito di effettuare la maggior parte delle interrogazioni al DB. 

`AuctionHouse` si occupa di effettuare tutte le operazioni cruciali sui dati, tra cui inserimento ed eliminazione di aste o utenti, gestione delle puntate, pagamenti e aggiornamento dei dati personali degli utenti 

## View
La parte di view è stata realizzata in html sfruttando in parte l’applicativo Nicepage e il tutto viene implementato usando l’engine di Rythm. L’interazione con quest'ultimo tuttavia ha reso difficile l’implementazione di alcuni file `css` e `js `e pertanto , per una corretto funzionamento, tali file sono stati aggiunti su google drive e implementati sulle pagine html come link.
All’interno delle pagine `web` possiamo trovare:
* Pagina di Login e registrazione
* Home page con tutte le aste aperte
* Profili utente
* Pagina per la modifica informazioni personali
* Pagina con una lista delle conversazioni aperte e relativa conversazione
* Pagina con lista dei pagamenti in entrata e in uscita 
* Pagina dedicata al pagamento/conferma ricezione e successiva recensione

Inoltre vi esiste la `view` del moderatore, più semplificata, dove è possibile trovare:
* Pagina di Login
* Home page con aste in attesa di approvazione
* Pagina con dettagli di un'asta e possibilità di approvarla o rifiutarla

## Controller
A fare le veci del controller sono le classi `WelcomeServlet` e `WelcomServletModerator` che si occupano rispettivamente di soddisfare le richieste get e post ricevute dagli utenti tramite thread.
Si è preferito dividere l’applicativo in due per garantire una sicurezza maggiore agli account con un ruolo più critico. I moderatori dovranno collegarsi quindi ad una pagina diversa per potersi autenticare e idealmente potranno fare ciò soltanto tramite la rete locale dell’azienda.
La gestione della sessione è effettuata tramite degli identificativi che vengono assegnati al momento del login (cookie) che vengono scambiati tra client e client e server durante ogni interazione.


