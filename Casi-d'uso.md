# **Caso d'uso 1: Venditore**

**Portata:** Casa d’aste

**Livello:** Obiettivo utente

**Attore primario:** Venditore

**Parti interessate e interessi:**

* Venditore: vuole creare un annuncio per mettere in asta uno o più lotti. Vuole essere tutelato durante la durata dell’asta e conservare lo storico di tutte le vendite.

**Precondizioni:** L'utente si deve essere registrato tramite email, password e dati anagrafici.

**Scenario principale di successo:**

1. Il venditore si interfaccia al sistema 
2. Il venditore crea un’asta definendo data e ora inizio/fine, prezzo base, rialzo, descrizione lotto ed oggetti 
3. L’annuncio viene approvato dai moderatori e pubblicato
4. Il venditore attende la fine dell’asta
5. Il pagamento viene verificato dal venditore
6. Il venditore attende la conferma di ricezione del lotto 
 
**Estensioni:**

* Se il compratore si rifiuta di pagare entro il tempo limite verrà accreditato il deposito cautelare al venditore mentre l'annuncio dovrà essere pubblicato di nuovo.
 
 
 
# Caso d'uso 2: Compratore

**Portata:** Casa d’aste

**Livello:** Obiettivo utente

**Attore primario:** Compratore

**Parti interessate e interessi:**

* Compratore: vuole acquistare uno o più lotti. Vuole un rendiconto dei sugli acquisti. Vuole una visualizzazione degli articoli acquistabili e dei loro prezzi e del tempo mancante per la fine dell’asta.

**Precondizioni:** L'utente si deve essere registrato tramite email, password e dati anagrafici.

**Scenario principale di successo:**

1. Il compratore si interfaccia al sistema
2. Il compratore sceglie un’asta a cui partecipare e fa un’offerta
3. Il compratore si aggiudica il lotto
4. Il compratore procede al pagamento a seconda del metodo di pagamento accettato dal venditore.
5. Il compratore conferma la ricezione del lotto
6. Il compratore valuta il venditore(opzionale)
 
**Estensioni:** 

* Se l'annuncio contiene testi o immagini non consentite può essere scartato in fase di revisione, il venditore verrà notificato e dovrà crearne uno nuovo.
* Il compratore si rifiuta di pagare entro il tempo limite e incorre in una sanzione
* Se vengono effettuate due puntate in contemporanea sulla stessa asta, l'utente che ha effettuato la seconda verrà notificato e dovrà ripetere la procedura a prezzo aggiornato



# Caso d'uso 3: Moderatore
Il moderatore dopo essersi autenticato viene indirizzato alla home page dove vedrà la lista di aste in attesa di approvazione, cliccando su di esse potrà vederle in dettaglio e decidere se approvarle o respingerle se contengono testi o immagini non appropriati.


