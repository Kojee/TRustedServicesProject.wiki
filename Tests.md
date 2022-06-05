# Unit Tests
![image](https://user-images.githubusercontent.com/11331116/172049746-1fedea1f-bef4-4aac-8cde-fa91839c6114.png)

# System Tests
## CLI
| Summary | Pre-condition | Post-condition |
|-|-|-|
| L'utente avvia il programma lanciando il comando `java -jar .\target\TrustedServiceProject.jar`| Il programma è spento, l'utente si trova nella cartella principale del progetto. | Il programma si avvia mostrando Loading... e infine printando la pagina di help|
|L'utente immette il comando `help`| Il programma è avviato | Il programma mostra la pagina di help |
|L'utente immette il comando `list-selectable country`| Il programma è avviato. Nessun filtro è impostato.| Il programma mostra l'intera lista delle countries|
|L'utente immette il comando `list-selected country`| Il programma è avviato. Nessun filtro è impostato.| Il programma non mostra nessuna country|
|L'utente immette il comando `list-selectable type`| Il programma è avviato. Nessun filtro è impostato.| Il programma mostra l'intera lista dei types|
|L'utente immette il comando `list-selected type`| Il programma è avviato. Nessun filtro è impostato.| Il programma non mostra nessun type|
|L'utente immette il comando `list-selectable provider`| Il programma è avviato. Nessun filtro è impostato.| Il programma mostra l'intera lista dei providers|
|L'utente immette il comando `list-selected provider`| Il programma è avviato. Nessun filtro è impostato.| Il programma non mostra nessun provider|
|L'utente immette il comando `list-selectable status`| Il programma è avviato. Nessun filtro è impostato.| Il programma mostra l'intera lista degli status|
|L'utente immette il comando `list-selected status`| Il programma è avviato. Nessun filtro è impostato.| Il programma non mostra nessuno status|
|L'utente immette il comando `add-filter country Italy`| Il programma è avviato. Nessun filtro è inserito| Il comando `list-selected country` mostra solo Italy. Il comando `list-selectable country` non mostra Italy. Se eseguo `list-selectable` su uno degli altri filtri, mi vengono mostrate solo le entità compatibili con la country Italy. Se eseguo `get-services` vengono mostrati solo servizi con country Italy|
|L'utente immette il comando `add-filter type Timestamp`| Il programma è avviato. Nessun filtro è inserito| Il comando `list-selected type` mostra solo Timestamp. Il comando `list-selectable type` non mostra Timestamp. Se eseguo `list-selectable` su uno degli altri filtri, mi vengono mostrate solo le entità compatibili con il type Timestamp. Se eseguo `get-services` vengono mostrati solo servizi con tipo Timestamp|
|L'utente immette il comando `add-filter provider Ministero della Difesa`| Il programma è avviato. Nessun filtro è inserito| Il comando `list-selected provider` mostra solo Ministero della Difesa. Il comando `list-selectable provider` non mostra Ministero della Difesa. Se eseguo `list-selectable` su uno degli altri filtri, mi vengono mostrate solo le entità compatibili con il provider Ministero della Difesa. Se eseguo `get-services` vengono mostrati solo servizi con provider Ministero della Difesa|
|L'utente immette il comando `add-filter status http://uri.etsi.org/TrstSvc/TrustedList/Svcstatus/recognisedatnationallevel`| Il programma è avviato. Nessun filtro è inserito| Il comando `list-selected status` mostra solo http://uri.etsi.org/TrstSvc/TrustedList/Svcstatus/recognisedatnationallevel. Il comando `list-selectable status` non mostra http://uri.etsi.org/TrstSvc/TrustedList/Svcstatus/recognisedatnationallevel. Se eseguo `list-selectable` su uno degli altri filtri, mi vengono mostrate solo le entità compatibili con lo status http://uri.etsi.org/TrstSvc/TrustedList/Svcstatus/recognisedatnationallevel. Se eseguo `get-services` vengono mostrati solo servizi con status http://uri.etsi.org/TrstSvc/TrustedList/Svcstatus/recognisedatnationallevel|