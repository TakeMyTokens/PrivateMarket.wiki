| Name | Type | Default value |
| ---- | ---- | ---- |
| ID | UUID| |
| DateUpdate | DateTime | DateTime.MinValue |
| Current | Boolean | False |
| DateStartAdv | DateTime | DateTime.MinValue |
| DateEndAdv | DateTime | DateTime.MinValue |
| DateChangeCoin | DateTime | DateTime.MinValue |
| WalletID | String | "" |
| OfferedItem | list(of [Item](https://github.com/TakeMyTokens/PrivateCoinChange/wiki/API---Struttura-:-Item)) | |
| RequestedItems | list(of [Item](https://github.com/TakeMyTokens/PrivateCoinChange/wiki/API---Struttura-:-Item)) |  |
| ChangeWith | [Item](https://github.com/TakeMyTokens/PrivateCoinChange/wiki/API---Struttura-:-Item) | |
| State | Enum | Visible, Deleted, Closed |
| TransferWithThis | Boolean | False |
| AcceptOtherItems | Boolean | False |
| Negotiable | Boolean | False |
| OnlyEntireAmount | Boolean | False |
| ExchangeArea | String | "" |
| CurrentNumberQueue | Integer | 0 |