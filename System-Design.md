# System Design
## Use Cases  
![2022-06-01 (4)](https://user-images.githubusercontent.com/106529209/171418262-9f13abb5-f36d-470e-9768-532ffc11238b.png)


- Seleziona stato del servizio  
   - `include` Visualizza lista stati del servizio
- Deseleziona stato del servizio
   - `include` Visualizza lista stati del servizio
- Selezione provider  
   - `include` Visualizza lista providers
- Deseleziona provider
   - `include` Visualizza lista providers
- Seleziona nazione  
   - `include` Visualizza lista nazioni
- Deseleziona nazione
   - `include` Visualizza lista nazioni
- Seleziona tipo di servizio  
   - `include` Visualizza lista tipi
- Deseleziona tipo di servizio
   - `include` Visualizza lista tipi
> Le varie *Selezioni* e *Deselezioni* sono collegate tramite `include` al *Filtra liste* e tramite `extend` al *Esegui query servizi*  

L'utente può decidere cosa selezionare o deselezionare tra le quattro opzioni e quando eseguire il *query servizi*

## Domain Model
![2022-06-01 (1)](https://steemitimages.com/700x700/https://user-images.githubusercontent.com/106529209/171359923-2f09ec64-1caf-4ac5-9d9e-1ff7de2ea053.png)  

- Tutti i filtri si occupano di mostrare all'utente la lista delle rispettive entità. 
- L'utente tramite il filtro vede le entità e seleziona quelle da aggiungere/rimuovere dal filtro. 
- L'aggiunta/rimozione di un entità a un filtro viene vista dal Service Filter, che è a conoscenza di tutti i filtri delle singole entità. 
- Il Service Filter si occupa, ad ogni aggiunta/rimozione di entità dai filtri sottostanti, di avvisare gli altri filtri in modo che le entità selezionabili siano filtrate a loro volta. 
> Ad esempio, se scelgo Italia dal Country Filter, il Service Filter si occupa di avvisare i restanti filtri in modo che questi selezionino le loro liste di entità per mostrare solo quelle compatibili con la country Italia.
- Tramite il Service Filter, l'utente può richiedere la lista dei servizi.  

## Sequence Diagram

![2022-06-01 (2)](https://user-images.githubusercontent.com/106529209/171364397-05595b7a-8d95-44a6-aa8a-7e673f1cf4b6.png)


