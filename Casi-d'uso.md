L'utente si registra tramite email, password e dati anagrafici.
Per poter creare e partecipare alle aste è necessaria un’ulteriore verifica dell’identità.
Prerequisito per caso d'uso 1 e 2.



# **Caso d'uso 1: Venditore**

**Portata:** Casa d’aste

**Livello:** Obiettivo utente

**Attore primario:** Venditore

**Parti interessate e interessi:**

* Venditore: vuole creare un annuncio per mettere in asta uno o più lotti. Vuole essere tutelato durante la durata dell’asta e conservare lo storico di tutte le vendite.

**Precondizioni:** L'utente si deve essere registrato tramite email, password e dati anagrafici.
Per poter creare le aste è necessaria un’ulteriore verifica dell’identità.



**Scenario principale di successo:**

1. Il venditore si interfaccia al sistema 
2. Il venditore crea un’asta definendo data e ora inizio/fine, prezzo base, prezzo di riserva e descrizione lotto
3. L’annuncio viene approvato dai moderatori e pubblicato
4. Il venditore attende la fine dell’asta
5. Il pagamento viene verificato dal venditore
6. Il venditore attende la conferma di ricezione del lotto
7. Il venditore valuta il compratore (opzionale) 
 
**Estensioni:**

Gli utenti possono segnalare un compratore ai moderatori
 
**Requisiti speciali:**

* possibilità di visualizzare il testo in 2 lingue
* vendita immobili
 
 
 
# Caso d'uso 2: Compratore

**Portata:** Casa d’aste

**Livello:** Obiettivo utente

**Attore primario:** Compratore

**Parti interessate e interessi:**

* Compratore: vuole acquistare uno o più lotti. Vuole un rendiconto dei sugli acquisti. Vuole una visualizzazione degli articoli acquistabili e dei loro prezzi e del tempo mancante per la fine dell’asta.

**Precondizioni:** L'utente si deve essere registrato tramite email, password e dati anagrafici.
Per poter partecipare alle aste è necessaria un’ulteriore verifica dell’identità.

**Scenario principale di successo:**

1. Il compratore si interfaccia al sistema
2. Il compratore sceglie un’asta a cui partecipare e fa un’offerta con deposito
3. Il compratore si aggiudica il lotto
4. Il compratore procede al pagamento a seconda del metodo di pagamento accettato dal venditore.
5. Il compratore conferma la ricezione del lotto
6. Il compratore valuta il venditore(opzionale)
 
**Estensioni:**
* Gli utenti possono segnalare un venditore ai moderatori
* Gli utenti possono incorrere in sanzioni se si rifiutano di pagare ad asta vinta
Possibilità di pagare con criptovalute collegando il proprio wallet ( blockchain , metamask ..) 




**Eccezioni** 
# Caso d’uso 2: Pagamento non effettuato

Un utente accede all’applicazione e cerca una determinata asta a cui partecipare. Una volta scelto un lotto, se l’asta è già aperta può fare un’offerta.
Se l’offerta fatta dall’utente risulta essere la più alta allo scadere del tempo si aggiudica il lotto. Se l’utente non soddisfa il pagamento perde il deposito fatto ad inizio asta.


# Caso d’uso 3: Asta non approvata

Un utente accede all’applicazione e crea un asta per mettere in vendita un lotto scegliendo data e ora di inizio asta, l’annuncio non viene approvato dai moderatori. 
