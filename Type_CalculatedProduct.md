# Dátový typ: CalculatedProduct
____

**CalculatedProduct** Vypočítaný finančný produkt 

Objekt obsahuje nasledujúce vypočítané parametre finančného produktu:
#### Parametre

| Názov           |          Dátový typ           | Popis           |
|-----------------|:-----------------------------:|:----------------|
| amount |           `number`            | Vypočítaná výška úveru (v prípade že sa nejedná o splátkový produkt tak požadovaná výška úveru) |
| totalAmount |           `number`            | 	Celkové náklady úveru v €   |
| totalCosts |           `number`            | Celkové náklady v €   |
| depositAmount |           `number`            | Výška akontácie v €. povinné je jedno z depositAmount, depositPercent, v prípade že sú vyplnené oba, pre výpočet sa použije depositAmount   |
| instalmentCount |           `number`            | Počet mesačných splátok. povinné v pripade že sa nejedna o pevnú splátku   |
| instalment.Amount |           `number`            | Výška mesačnej splátky v €   |
| lastInstalment.amount |           `number`            | Výška mesačnej splátky v €   |
| interest |           `number`            | 	Vypočítaný úrok v %   |
| rpmn |           `number`            | RPMN v %   |
| promotion |           Objekt `Promotion`            | Zvolená akcia, povinné vždy. pri posielaní stačí vyplnit code   |
| firstInstalmentDate |           `string`            | dátum prvej splátky   |
| finalMaturityDate |           `string`            | dátum splatenia úveru   |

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




