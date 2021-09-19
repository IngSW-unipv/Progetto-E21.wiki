Per l’implementazione del progetto è stata adottata un’architettura Client/Server con la scomposizione del server tramite un'architettura a strati.
Sono inoltre stati implementati due server distinti: uno per gli utenti ed uno esclusivamente per i moderatori.


## Presentazione
Lo strato di presentazione è stato realizzato in html sfruttando in parte l’applicativo Nicepage e il tutto viene implementato usando l’engine di Rythm. L’interazione con quest'ultimo tuttavia ha reso difficile l’implementazione di alcuni file `css` e `js` e pertanto , per una corretto funzionamento, tali file sono stati aggiunti su google drive e implementati sulle pagine html come link.
All’interno delle pagine web gli utenti possono trovare:
* Pagina di Login e registrazione
* Home page con tutte le aste aperte
* Profili utente
* Pagina per la modifica informazioni personali
* Pagina con una lista delle conversazioni aperte e relativa conversazione
* Pagina con lista dei pagamenti in entrata e in uscita 
* Pagina dedicata al pagamento/conferma ricezione e successiva recensione
* Pagina per la review degli utenti

Inoltre è stato realizzato un portale web dedicato esclusivamente ai moderatori che comprende:
* Pagina di Login
* Home page con aste in attesa di approvazione
* Pagina con dettagli di un'asta e possibilità di approvarla o rifiutarla



## Gestione della sessione
Ad occuparsi della gestione della sessione sono le classi `WelcomeServlet` e `WelcomServletModerator` che si occupano rispettivamente di soddisfare le richieste get e post ricevute dagli utenti tramite thread.
Si è preferito dividere l’applicativo in due per garantire una sicurezza maggiore agli account con un ruolo più critico. I moderatori dovranno collegarsi quindi ad una pagina diversa per potersi autenticare e idealmente potranno fare ciò soltanto tramite la rete locale dell’azienda.
La gestione della sessione è effettuata tramite degli identificativi che vengono assegnati al momento del login (cookie) che vengono scambiati tra client e client e server durante ogni interazione.



## Strato di gestione dati
La classe alla quale è stato affidato questo compito è `AuctionHouse` che si occupa di effettuare tutte le interrogazioni al DB e operazioni cruciali sui dati, tra cui l'inserimento ed eliminazione di aste o utenti, gestione delle puntate, pagamenti e aggiornamento dei dati personali degli utenti.
`AuctionHouse` inoltre si appoggia a classi ed oggetti legati al dominio di riferimento che vengono usati per modellizzarla:
Auction, Lot, Item, ChatMessage, Review, User, Participant, CreditCard, Address.  


## Base di dati
Per la memorizzazione dei dati si è scelto di utilizzare un Database MySQL ospitato in cloud.

