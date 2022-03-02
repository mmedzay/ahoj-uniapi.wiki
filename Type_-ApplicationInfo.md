# Dátový typ: ApplicationInfo

Skrátené vybrané informácie o žiadosti.
____

#### Príklad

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

#### Parametre

| Názov               | Dátový typ | Popis             |
|---------------------|:----------:|:------------------|
| businessPlace              |  `string `  | Kód predajného miesta podľa Ahoj konvencie.             |
| contractNumber |  `string `  | Číslo zmluvy resp. žiadosti, v skoršej fáze spracovania. |
| orderNumber     |  `string `  | Číslo eshop objednávky.    |
| product              |  `Product`  | Trieda reprezentuje základné údaje finančného produktu. Ide primárne o vstupné údaje potrebné pre výpočet ďalších parametrov produktu.             |
| state              |  `ContractState `  | Vymenovaný zoznam stavov žiadostí.          |

| Hodnota pre objekt typu`ContractState`  | Popis |
|:-------|:------|
| DRAFT  | Rozpracovaná - Spracováva sa Ahoj platba |
| SENT  | Odoslaná - Spracováva sa Ahoj platba |
| APPROVED  | Schválená | 
| REJECTED  | Zamietnutá  | 
| DELETED  | Zmazaná | 
| CANCELLED  | Zrušená | 
| SIGNED  | Podpísaná - Schválená Ahoj platba | 
