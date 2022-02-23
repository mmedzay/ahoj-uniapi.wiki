### Application
`[POST] /eshop/application`

Metóda slúži na vytvorenie žiadosti o bezúročný úver zo strany integrátora pre financovanie objednávky
prostredníctvom služby Ahoj platby. Integrátor volá službu následne po potvrdení objednávky Zákazníkom na obrazovke „Výber platby v E-shope“.

Vstupom do metódy sú fakturačné údaje Zákazníka, zoznam objednaných tovarov a služieb vrátane počtu kusov a jednotkových cien, cien prípadných
doplnkových služieb k tovarom a poplatkami spojenými s doručením tovaru. Služba Ahoj platby vyžaduje aby objednaný tovar bol doručený jednorázovo (t.j. nesmie byť rozdelený do viacerých dodávok).

#### Vstupné parametre

| Názov | Typ | Popis | Povinný |
|:-------:|:---------:|:------|:------|
| API_KEY  | header | Autorizačný kľúč predajného miesta   |  Áno |
| businessPlace | path | Identifikátor pre predajné miesto služby Ahoj platby | Áno |

#### Telo volania

| Názov | Popis | Typ | Povinný |
|:-------|:---------|:---------|:---------|
| orderNumber  | číslo objednávky E-shopu  | string  | áno | 
| completionUrl  | URL odkaz definovaný E-shopom, na ktorý má byť Zákazník presmerovaný v prípade úspešného  poskytnutia služby Ahoj platby.  napr.: https://eshop.com/application/complete/  | string  | nie | 
| terminationUrl  | URL odkaz definovaný E-shopom, na ktorý má byť Zákazník presmerovaný v prípade neposkytnutia  služby Ahoj platby. napr.: https://eshop.com/application/terminated/ | string  | nie | 
| product.promotion  | Zákazníkom zvolená Produktová akcia  | `Promotion`  | áno | 
| eshopRegisteredCustomer  | informácia o tom, či je klient na E-shope registrovaný | (boolean - hodnota „true“ ak je klient registrovaný, inak „false“)  | áno | 
| customer  | komplexný dátový typ zahŕňajúci informácie o zákazníkovi (rozdelený do jednotlivých polí) | Customer  | áno | 
| customer.firstName  | meno zákazníka | string  | áno | 
| customer.lastName  | priezvisko zákazníka | string  | áno | 
| customer.contactInfo.email  | kontaktný e-mail zákazníka | string  | áno | 
| customer.contactInfo.mobile  | kontaktné mobilné číslo zákazníka | string  | áno | 
| customer.permanentAddress.street  | názov ulice z fakturačnej adresy. V prípade ak E- shop neparsuje čísla ulice, je možné ich uviesť v tomto parametri | string  | áno | 
| customer.permanentAddress.registerNumber  | súpisné číslo domu z fakturačnej adresy | string  | áno | 
| customer.permanentAddress.referenceNumber  | orientačné číslo domu z fakturačnej adresy | string  | áno | 
| customer.permanentAddress.city  | názov obce z fakturačnej adresy | string  | áno | 
| customer.permanentAddress.zipCode  | poštové smerovacie číslo z fakturačnej adresy | string  | áno | 
| product.goodsDeliveryTypeText  | kód, prípadne názov e-shop spôsobu doručenia objednávky | string  | áno | 
| product.goodsDeliveryAddress  | komplexný dátový typ zahŕňajúci informácie o doručovacej adrese (rozdelený do jednotlivých polí). V prípade, že nie je tento parameter vyplnený použije  sa fakturačná adresa | string  | nie | 
| product.goodsDeliveryAddress.name  | pomenovanie miesta doručenia | string  | áno | 
| product.goodsDeliveryAddress.street  | názov ulice z doručovacej adresy. V prípade ak E-shop neparsuje čísla ulice, je možné ich uviesť v tomto parametri | string  | nie | 
| product.goodsDeliveryAddress.registerNumber  | súpisné číslo domu doručovacej adresy | string  | nie | 
| product.goodsDeliveryAddress.referenceNumber  | orientačné číslo domu doručovacej adresy | string  | nie | 
| product.goodsDeliveryAddress.city  | názov obce doručovacej adresy | string  | nie | 
| product.goodsDeliveryAddress.zipCode  | poštové smerovacie číslo doručovacej adresy | string  | nie | 
| product.goodsDeliveryAddress.country  | kód krajiny doručovacej adresy | string  | nie | 
| product.goods[]  | komplexný dátový typ zahŕňajúci informácie o tovare rozdelený do jednotlivých polí) | Product  | áno | 
| product.goods[].name  | názov tovaru | string  | áno | 
| product.goods[].price  | jednotková cena tovaru v EUR s DPH, v ktorej sú zohľadnené všetky poskytnuté zľavy vrátane zľavových  kupónov na danú položku | decimal number  | áno | 
| product.goods[].id  | jednoznačný identifikátor tovaru na E-shope | string  | áno | 
| product.goods[].codeText[]  | kód alebo viaceré kódy tovaru - EAN, ISBN, ISSN | string []  | nie | 
| product.goods[].typeText  | zrozumiteľný kód, názov, prípadne identifikátor typu tovarovej položky - tovar, služba, prepravné náklady,  darčeková poukážka, zľavový kupón, objemová zľava,  nešpecifikovaná položka a pod. | string  | nie | 
| product.goods[].commodityText[]  | kategórie tovaru | string []  | nie | 
| product.goods[].nonMaterial  | informácia o tom či je produkt nehmotný/virtuálny napr. nákupná poukážka, SW licencia a iné | (boolean - hodnota „true“ ak je produkt nehmotný/virtuálny, inak „false“)  | nie | 
| product.goods[].count  | počet objednaných kusov toho istého typu tovaru | integer number  | áno | 
| product.goods[].additionalServices[]  | komplexný dátový typ zahŕňajúci informácie o doplnkových službách k tovaru (rozdelený do jednotlivých polí) |   | nie | 
| product.goods[].additionalServices[].id  | jednoznačný identifikátor doplnkovej služby | string  | áno | 
| product.goods[].additionalServices[].name  | názov doplnkovej služby | string  | áno | 
| product.goods[].additionalServices[].price  | cena doplnkovej služby v EUR s DPH, v ktorej sú zohľadnené všetky poskytnuté zľavy vrátane zľavových  kupónov na danú položku | string  | áno | 
| product.goods[].additionalServices[].typeText  | zrozumiteľný kód, názov, prípadne identifikátor typu doplnkovej služby – poistenie, predĺžená záruka, montáž a pod. | string  | nie |
| product.goodsDeliveryCosts  | cena nákladov na dopravu tovaru v EUR s DPH, v ktorej sú zohľadnené všetky poskytnuté zľavy vrátane  zľavových kupónov | decimal number  | áno |
| state  | "DRAFT" - defaultný stav | string  | áno | 
| salesChannel  | "ESHOP" - defaultný stav | string  | áno | 
| eshopRegisteredCustomer  | Príznak registrovaného klienta e-shopu, nastavený na hodnotu „true“ ak eshop objednávku vypĺňal prihlásený registrovaný zákazník. | boolean  | áno | 
| notificationCallbackUrl  | URL adresa notifikačného endpointu na strane partnera/predajne určená na notifikáciu pri zmene stavov žiadosti. | string  | áno | 