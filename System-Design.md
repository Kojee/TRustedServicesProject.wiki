# Use Cases  
![2022-06-01 (5)](https://user-images.githubusercontent.com/106529209/171426538-ff04a837-9ede-417f-8a80-97df06409493.png)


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

# Domain Model
![2022-06-01 (1)](https://steemitimages.com/700x700/https://user-images.githubusercontent.com/106529209/171359923-2f09ec64-1caf-4ac5-9d9e-1ff7de2ea053.png)  

- Tutti i filtri si occupano di mostrare all'utente la lista delle rispettive entità. 
- L'utente tramite il filtro vede le entità e seleziona quelle da aggiungere/rimuovere dal filtro. 
- L'aggiunta/rimozione di un entità a un filtro viene vista dal Service Filter, che è a conoscenza di tutti i filtri delle singole entità. 
- Il Service Filter si occupa, ad ogni aggiunta/rimozione di entità dai filtri sottostanti, di avvisare gli altri filtri in modo che le entità selezionabili siano filtrate a loro volta. 
> Ad esempio, se scelgo Italia dal Country Filter, il Service Filter si occupa di avvisare i restanti filtri in modo che questi selezionino le loro liste di entità per mostrare solo quelle compatibili con la country Italia.
- Tramite il Service Filter, l'utente può richiedere la lista dei servizi.  

# Sequence Diagram
## CLI
![CLI Sequence Diagram](https://user-images.githubusercontent.com/11331116/172041118-c846dc55-b8e2-406b-9c08-61dd6671a84b.svg)
Si divide in tre parti:
- AppCLI: Inizalizza i filtri, gestisce gli input dell'utente e mostra i risultati in output.
- Filters: ricevono le richieste da AppCLI e provvedono a richiamare l'interfaccia dell'API per recuperare le entità richieste, fornendo eventuali filtri impostati dall'utente e provvedendo a notificare i subscriber agli eventi di modifica. ServiceFilter esegue il subscribe agli eventi di modifica dei vari Filter in modo che quando uno di questi subisce una modifica alle sue entità selezionate, le entità selezionabili degli altri filtri vengano filtrate di conseguenza. 
- TrustedServiceAPI: interfaccia al servizio API delle Trusted List. Riceve in input un filtro e ritorna le entità selezionate.


## GUI
![SWENG_Exam_GUI_Sequence_Diagram drawio (2)](https://user-images.githubusercontent.com/11331116/172041345-d14f9416-ac11-4d7c-babe-2dccfd01da09.svg)

Si divide in tre parti principali:
- View
- Controller
- Filter
> Collegati al TrustedServiceAPI

1. Lo User può scegliere di selezionare una o più `Country`, uno o più `Provider`, uno o più `Tipi` e uno o più `Stati`.  
2. Ogni entità chiamerà il proprio `Controller` che, emetterà un evento al proprio `Filtro` e quest'ultimo analizzerà le scelte selezionate e quelle selezionabili e le rimanderà nella *View*, tramite il `Controller`.  
3. Nel frattempo il *Filtro* emetterà un evento verso il `Service Filter` che avrà il compito di aggiornare i *Filtri* rimanenti e collegarsi a ciascun *Controller* per poi aggiornare ciascuna *View*.
4. Dopo aver ripetuto i primi tre punti finché vuole lo User, si seleziona il `ServiceView`. Esso si collegherà al proprio *Controller* che a sua volta chiama il proprio *Filtro* e che infine chiamerà la `TrustedServiceAPI`. 
   - In base alle scelte fatte, la API mostrerà i servizi compatibili, chiamando il *Controller* che a sua volta emetterà un evento al `ServiceView`.


# Design Model  

![2022-06-03 (1)](https://user-images.githubusercontent.com/106529209/171884554-4a8d1efa-2980-4433-885d-56d312d23690.png)

> Per il design model è stato scelto di applicare il pattern MVC per dividere le responsabilità di UI, gestione eventi (utente/modello) e business logic. 
- La business logic è gestita nei models, in questo caso le varie classi Filter. 
- Le azioni dell'utente e eventuali eventi scatenati dai models sono gestiti dai controllers. 
- Le view gestiscono la UI, e vengono mantenute, aggiornate dal controller in caso di modifiche e fatte partire dalla business logic.  

> La logica relativa alle query sull'API è incapsulata nell'interfaccia ITrustedServiceAPI, di cui esiste una classe implementante, ovvero HttpTrustedServiceAPI. 
- Ogni Model contiene al suo interno un riferimento all'interfaccia in modo da poter richiamare il relativo metodo per ottenere le proprie entità. 
- I vari metodi di ITrustedServiceAPI accettano un'interfaccia IFilter per poter eseguire le varie query filtrate.  

> Esiste una gerarchia tra models, ovvero i filtri "minori" sono visibili al ServiceFilter per facilitare l'aggiornamento delle entità selezionabili quando in un filtro viene selezionata una data entità.  
> Ad esempio, se seleziono una specifica country, CountryFilter lancia l'evento SelectionUpdated. Tale evento è gestito da ServiceFilter che notificherà gli altri Filter di aggiornare le proprie liste di entità selezionabili.


