# Caso d’uso 0: Registrazione

Registrazione tramite email, password e metodo di pagamento.
Per poter creare aste è necessaria un’ulteriore verifica dell’identità.


# Caso d'uso 1: Elabora acquisto
###  Portata: Casa d’aste

###  Livello: Obiettivo utente

### Attore primario: Compratore, Venditore

### Parti interessate e interessi:

* **Compratore:** vuole acquistare uno o più lotti. Vuole un rendiconto degli acquisti. Vuole una visualizzazione degli articoli acquistabili e dei loro prezzi e del tempo mancante per la fine dell’asta.

* **Venditore:** vuole creare un annuncio per mettere in asta uno o più lotti mobili o immobili. Vuole essere tutelato durante la durata dell’asta e conservare lo storico di tutte le vendite.

### Scenario principale di successo:
**1.** Il venditore si interfaccia al sistema

**2.** Il venditore crea un’asta definendo data e ora inizio, prezzo base e descrizione lotto

**3.** L’annuncio viene approvato dai moderatori e pubblicato

**4.** Il compratore si interfaccia al sistema

**5.** Il compratore sceglie un’asta a cui partecipare e fa un’offerta

**6.** Il compratore si aggiudica il lotto

**7.** Il compratore procede al pagamento a secondo del metodo di pagamento accettato dal venditore

**8.** Il pagamento viene verificato dai moderatori

**9.** Il venditore spedisce il lotto

**10.** Il compratore conferma la ricezione del lotto

**11.** Il compratore valuta il venditore(opzionale)

### Estensioni:
* Gli utenti possono segnalare un venditore ai moderatori

* Gli utenti possono incorrere in sanzioni se si rifiutano di pagare ad asta vinta

* Possibilità di pagare con criptovalute collegando il proprio wallet ( blockchain , metamask .. ) 