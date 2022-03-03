# Dátový typ: CalculatedProduct
____

**CalculatedProduct** Vypočítaný finančný produkt 

Objekt obsahuje nasledujúce vypočítané parametre finančného produktu:
- Celková cena položiek objednávky (goodsPrice) – vypočítaná celková suma
tovarových položiek, so započítanými prepravnými nákladmi
(goodsDeliveryCosts)
- Výška úveru (amount)
- Výška splátky (instalment.amount)
- Výška poslednej splátky (lastInstalment.amount)
- Celková suma úveru aj nákladmi (totalAmount)
- Celkové náklady úveru (totalCosts)
- Dátum prvej splátky (firstInstalmentDate)
- Dátum poslednej splátky (finalMaturity)
- Úroková sadzba (interest)
- Priemerná hodnota RPMN (averageRpmn)
- RPMN (rpmn)
- Maximálna výška odplaty (maxReward)
- Výška odplaty (reward)


#### Príklad

```json
{
  "averageRpmn" : 12345.0,
  "interest" : 12345.0,
  "maxReward" : 12345.0,
  "reward" : 12345.0,
  "rpmn" : 12345.0,
  "totalAmount" : 12345.0,
  "totalAmountWithInsurance" : 12345.0,
  "totalCosts" : 12345.0,
  "lastInstalment" : {
    "amount" : 12345.0,
    "amountWithInsurance" : 12345.0,
    "insuranceAmount" : 12345.0
  },
  "finalMaturityDate" : "...",
  "firstInstalmentDate" : "...",
  "normalizedProduct" : {
    "averageRpmn" : 12345.0,
    "interest" : 12345.0,
    "maxReward" : 12345.0,
    "reward" : 12345.0,
    "rpmn" : 12345.0,
    "totalAmount" : 12345.0,
    "totalAmountWithInsurance" : 12345.0,
    "totalCosts" : 12345.0,
    "lastInstalment" : {
      "amount" : 12345.0,
      "amountWithInsurance" : 12345.0,
      "insuranceAmount" : 12345.0
    },
    "finalMaturityDate" : "...",
    "firstInstalmentDate" : "...",
    "normalizedProduct" : { },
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
      "base" : "GOODS_PRICE"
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
    "deposit" : {
      "to" : 12345.0,
      "from" : 12345.0,
      "step" : 12345.0,
      "values" : [ 12345.0, 12345.0 ]
    },
    "depositPercent" : {
      "to" : 12345.0,
      "from" : 12345.0,
      "step" : 12345.0,
      "values" : [ 12345.0, 12345.0 ]
    },
    "instalmentAmount" : {
      "to" : 12345.0,
      "from" : 12345.0,
      "step" : 12345.0,
      "values" : [ 12345.0, 12345.0 ]
    },
    "instalmentCount" : {
      "to" : 12345.0,
      "from" : 12345.0,
      "values" : [ 12345.0, 12345.0 ],
      "step" : 12345.0
    },
    "loanAmount" : {
      "to" : 12345.0,
      "from" : 12345.0,
      "step" : 12345.0,
      "values" : [ 12345.0, 12345.0 ]
    },
    "allowedPaymentDeferments" : [ {
      "code" : "...",
      "name" : "...",
      "months" : 12345
    }, {
      "code" : "...",
      "name" : "...",
      "months" : 12345
    } ],
    "allowedInsuranceProducts" : [ {
      "code" : "...",
      "name" : "..."
    }, {
      "code" : "...",
      "name" : "..."
    } ],
    "allowedBonuses" : [ {
      "code" : "...",
      "name" : "..."
    }, {
      "code" : "...",
      "name" : "..."
    } ],
    "allowedCashBacks" : [ {
      "code" : "...",
      "name" : "...",
      "amountPercent" : 12345.0,
      "amountFixed" : 12345.0,
      "base" : "GOODS_PRICE"
    }, {
      "code" : "...",
      "name" : "...",
      "amountPercent" : 12345.0,
      "amountFixed" : 12345.0,
      "base" : "LOAN_AMOUNT"
    } ],
    "mandatoryPaymentDeferment" : {
      "code" : "...",
      "name" : "...",
      "months" : 12345
    },
    "mandatoryCashBack" : {
      "code" : "...",
      "name" : "...",
      "amountPercent" : 12345.0,
      "amountFixed" : 12345.0,
      "base" : "GOODS_PRICE"
    },
    "productType" : {
      "code" : "...",
      "name" : "...",
      "instalmentDayOfMonth" : 12345
    }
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
    "base" : "GOODS_PRICE"
  },
  "cashBackAmount" : 12345.0,
  "goods" : [ {
    "id" : "...",
    "count" : 12345,
    "name" : "...",
    "price" : 12345.0,
    "additionalServices" : [ {
      "id" : "...",
      "name" : "...",
      "price" : 12345.0,
      "typeText" : "..."
    }, {
      "id" : "...",
      "name" : "...",
      "price" : 12345.0,
      "typeText" : "..."
    } ],
    "typeText" : "...",
    "nonMaterial" : true,
    "commodityText" : "...",
    "codeText" : "..."
  }, {
    "id" : "...",
    "count" : 12345,
    "name" : "...",
    "price" : 12345.0,
    "additionalServices" : [ {
      "id" : "...",
      "name" : "...",
      "price" : 12345.0,
      "typeText" : "..."
    }, {
      "id" : "...",
      "name" : "...",
      "price" : 12345.0,
      "typeText" : "..."
    } ],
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
    "country" : {
      "code" : "...",
      "name" : "..."
    }
  },
  "goodsDeliveryTypeText" : "..."
}
```

#### Parametre

| Názov           |          Dátový typ           | Popis           |
|-----------------|:-----------------------------:|:----------------|
| instalmentCount |           `number`            | Počet splátok.  |
| instalment      | [`Instalment`](Type_Instalment) | Objekt splátky. |
