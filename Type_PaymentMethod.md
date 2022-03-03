# Dátový typ: PaymentMethod
____

**PaymentMethod** slúži na zapúzdrenie informácií o platobnej metóde.

#### Príklad
```json
{
  "code" : "...",
  "name" : "...",
  "title" : "...",
  "promotions" : [ {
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
      "base" : "LOAN_AMOUNT"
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
      "base" : "LOAN_AMOUNT"
    },
    "productType" : {
      "code" : "...",
      "name" : "...",
      "instalmentDayOfMonth" : 12345
    }
  }, {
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
      "base" : "LOAN_AMOUNT"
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
  } ]
}
```

#### Parametre

| Názov                   | Dátový typ                                  | Popis                         |
|-------------------------|---------------------------------------------|-------------------------------|
| `code` | `string`                                    | Kód platobnej metódy       |
| `name`     | `string`    | Názov platobnej metódy |
| `title`     | `string`    | Nadpis platobnej metódy zobrazovaný v eshop košíku |
| `promotions`     | Array of [Promotion](Type_Promotion)  | Zoznam všetkých produktov/akcií platobnej metódy |
| `description`     | `string`  | F popis platobnej metódy |
| `descriptionHtml`     | `string`  | Formátovaný - HTML popis platobnej metódy |
