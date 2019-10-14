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

| RESOURCE PATH | HTTP TYPE | HTTP HEADERS | QUERY PARAMS AND DEFAULT VALUE | BODY | RETURNS | DESCRIPTION |
| ------ | ---- |---- | ------ | ------ | ------ | ------ |
| /adverts | GET | Accept: (application/json - text/plain - text/html - text/xml) | filters={active: true, ...} |  | List\<Advert\> | Restituisce l'elenco di tutti gli annunci (opportunamente filtrati) |
| /adverts | POST | Accept: (application/json - text/plain - text/html - text/xml) |  | NewAdvert | Advert | Crea un nuovo annuncio |
| /adverts/:id | GET | Accept: (application/json - text/plain - text/html - text/xml) |  |  | Advert | Restituisce un singolo specifico annuncio |
| /adverts/:id | PUT | Accept: (application/json - text/plain - text/html - text/xml) |  | Advert | Advert | Aggiorna un singolo specifico annuncio |


**NewAdvert**: DTO per creazione di un nuovo annuncio

**Advert**: DTO per lettura e/o aggiornamento di annuncio esistente

