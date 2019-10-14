Di seguito il percorso di root per l'accesso all'engine

(domainname)/api/v1/

Di seguito la raccolta di API utilizzata dal servizio PrivateCoinChange relative alle inserzioni:

| API| Tipo |Specifica | Breve descrizione |
| ------ | ---- |---- | ------ |
| AdvertArchive | GET | GetValues| Restituisce l'elenco completo di tutte le inserzioni presenti | 
|  | GET | GetValue | Restituisce i dati di una singola inserzione con chiave id | 
| Adverts | GET | GetValue | Restituisce l'elenco di tutte le inserzioni attive | 
|  | GET | GetValue | Restituisce i dati di una singola inserzione con chiave id | 
| NewAdvert | PUT | FromBody() | Aggiunge un inserzione avente la struttura NewAdvert | 
| UpdateAdvert | PUT | FromBody() | Modifica una precisa inserzione avente la struttura UpdateAdvert | 

| RESOURCE PATH | HTTP TYPE | QUERY PARAMS AND DEFAULT VALUE | BODY | RETURNS | DESCRIPTION |
| ------ | ---- |---- | ------ | ------ | ------ |
| /adverts | GET | filters={active: true, ...} |  | List\<Advert\> | Restituisce l'elenco di tutti gli annunci (opportunamente filtrati) |
| /adverts | POST |  | NewAdvert | Advert | Crea un nuovo annuncio |
| /adverts/:id | GET |  |  | Advert | Restituisce un singolo specifico annuncio |
| /adverts/:id | PUT |  | Advert | Advert | Aggiorna un singolo specifico annuncio |


**NewAdvert**: DTO per creazione di un nuovo annuncio

**Advert**: DTO per lettura e/o aggiornamento di annuncio esistente

