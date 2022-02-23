Notifikácie zasielané zo strany Ahoj API sa týkajú zmeny stavu žiadosti. Notifikácie sú realizované volaním notificationCallbackUrl odkazu, ktorý je definovaný pri volaní metódy [/application](Ahoj-API-Endpointy#Application) Ahoj UNI API rozhrania. Technicky je nevyhnutné aby integrátor
implementoval notifikačné rozhranie ako REST službu na uvedenom endpointe (notificationCallbackUrl), ktorá je volaná cez POST metódu. Vstupné parametre budú posielané v JSON formáte v body HTTP POST volania. 

| Názov  | Popis | Vždy mapovaný |
|:-------|:------|:------|
| contractNumber  | pridelené číslo žiadosti/budúcej zmluvy (string) |  Áno |
| orderNumber  | číslo objednávky z obchodného miesta (string) |  Áno |
| businessPlace  | identifikátor obchodného miesta v rámci služieb produktov Ahoj platby pridelený v priebehu integrácie (string) |  Áno |
| state  | notifikovaný stav žiadosti |  Áno |


#### Príklad tela volania zo strany Ahoj UNI API:
```json
{
  "businessPlace" : "...",
  "contractNumber" : "...",
  "orderNumber" : "...",
  "product" : {
    "amount" : 12345.0,
    "depositAmount" : 12345.0,
    "depositPercent" : 12345.0,
    "instalmentCount" : 12345,
    "promotion" : {
      "code" : "...",
      "name" : "...",
      "description" : "...",
      "instalmentIntervalDays" : 12345,
      "minGoodsPrice" : 12345.0,
      "minGoodsItemPrice" : 12345.0,
      "maxGoodsPrice" : 12345.0,
      "maxGoodsPriceProspect" : 12345.0,
      "deposit" : { },
      "depositPercent" : { },
      "instalmentAmount" : { },
      "instalmentCount" : { },
      "loanAmount" : { },
      "allowedPaymentDeferments" : [ { }, { } ],
      "allowedInsuranceProducts" : [ { }, { } ],
      "allowedBonuses" : [ { }, { } ],
      "allowedCashBacks" : [ { }, { } ],
      "mandatoryPaymentDeferment" : { },
      "mandatoryCashBack" : { },
      "productType" : { }
    },
    "bonusType" : {
      "code" : "...",
      "name" : "..."
    },
    "insuranceType" : {
      "code" : "...",
      "name" : "..."
    },
    "paymentDeferment" : {
      "code" : "...",
      "name" : "...",
      "months" : 12345
    },
    "cashBack" : {
      "code" : "...",
      "name" : "...",
      "amountPercent" : 12345.0,
      "amountFixed" : 12345.0,
      "base" : "LOAN_AMOUNT"
    },
    "cashBackAmount" : 12345.0,
    "goods" : [ {
      "id" : "...",
      "count" : 12345,
      "name" : "...",
      "price" : 12345.0,
      "additionalServices" : [ { }, { } ],
      "typeText" : "...",
      "nonMaterial" : true,
      "commodityText" : "...",
      "codeText" : "..."
    }, {
      "id" : "...",
      "count" : 12345,
      "name" : "...",
      "price" : 12345.0,
      "additionalServices" : [ { }, { } ],
      "typeText" : "...",
      "nonMaterial" : true,
      "commodityText" : "...",
      "codeText" : "..."
    } ],
    "instalment" : {
      "amount" : 12345.0,
      "amountWithInsurance" : 12345.0,
      "insuranceAmount" : 12345.0
    },
    "goodsDeliveryCosts" : 12345.0,
    "goodsDeliveryAddress" : {
      "name" : "...",
      "city" : "...",
      "referenceNumber" : "...",
      "registerNumber" : "...",
      "street" : "...",
      "zipCode" : "...",
      "country" : { }
    },
    "goodsDeliveryTypeText" : "..."
  },
  "state" : "SENT_ZE",
  "drawdownPaymentInfo" : {
    "messageForPaymentRecipient" : "...",
    "specificSymbol" : "...",
    "variableSymbol" : "..."
  },
  "rentalContracts" : [ "...", "..." ],
  "customer" : {
    "firstName" : "...",
    "lastName" : "...",
    "contactInfo" : {
      "email" : "...",
      "mobile" : "..."
    },
    "permanentAddress" : {
      "city" : "...",
      "referenceNumber" : "...",
      "registerNumber" : "...",
      "street" : "...",
      "zipCode" : "...",
      "country" : { }
    },
    "titles" : [ {
      "code" : "...",
      "name" : "..."
    }, {
      "code" : "...",
      "name" : "..."
    } ],
    "pin" : "...",
    "citizenship" : {
      "code" : "...",
      "name" : "..."
    },
    "personalCard" : {
      "number" : "...",
      "cardType" : { }
    },
    "incomeSource" : {
      "code" : "...",
      "name" : "..."
    }
  }
}

```

Zoznam notifikácií:

| Hodnota `contractState`  | Popis |  Ukončenie procesu | Akcia integrátora |
|:-------|:------|:------|:------|
| REJECTED  | žiadosť zamietnutá na základe interných procesov Poskytovateľa. V prípade zamietnutia žiadosti bude zároveň integrujúcemu sa  partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj | áno | Ponuka iného spôsobu platby klientovi |
| SIGNED  | žiadosť bola podpísaná klientom a zároveň bude integrujúcemu sa partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Expedovať tovar |
| CANCELLED  | žiadosť bola zrušená. V prípade zrušenia žiadosti bude zároveň integrujúcemu sa partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Ponuka iného spôsobu platby klientovi |
| DELETED  | žiadosť zmazaná na základe interných procesov Poskytovateľa. Zároveň bude integrujúcemu sa  partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Ponuka iného spôsobu platby klientovi |



Výstupné parametre metódy: N/A
Metóda neposkytuje žiadne výstupné parametre. Potvrdenie prijatia notifikácie je technicky realizované odoslaním HTTP kódu 200.