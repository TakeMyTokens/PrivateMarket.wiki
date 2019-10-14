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
| /advertisements | GET | Accept: (application/json - text/plain - text/html - text/xml) | filters={active: true, ...} |  | List\<Advertisement\> | Restituisce l'elenco di tutti gli annunci (opportunamente filtrati) |
| /advertisements | POST | Accept: (application/json - text/plain - text/html - text/xml) |  | NewAdvertisement | Advertisement | Crea un nuovo annuncio |
| /advertisements/:id | GET | Accept: (application/json - text/plain - text/html - text/xml) |  |  | Advertisement | Restituisce un singolo specifico annuncio |
| /advertisements/:id | PUT | Accept: (application/json - text/plain - text/html - text/xml) |  | Advertisement | Advertisement | Aggiorna un singolo specifico annuncio |


**NewAdvertisement**: DTO per creazione di un nuovo annuncio

**Advertisement**: DTO per lettura e/o aggiornamento di annuncio esistente

