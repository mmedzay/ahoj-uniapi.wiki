# Dátový typ: Promotion
____

**Promotion** Akcia ako bližšia špecifikácia parametrov produktu.

#### Parametre

| Názov                   | Dátový typ                                  | Popis                         |
|-------------------------|---------------------------------------------|-------------------------------|
| `code` | `string`        | Kód akcie.       |
| `name` | `string`        | 	Názov akcie.       |
| `description` | `string`        | Popis akcie.       |
| `instalmentIntervalDays ` | `number`        | Interval medzi plánovanými splátkami definované v dňoch. Ak nie je uvedené, interval je definovaný stanoveným dňom splatnosti v mesiaci, dvoch po sebe nasledujúcich mesiacov (20. deň v mesiaci).       |
| `minGoodsPrice ` | `number`        | Minimálna cena financovaného tovaru.       |
| `minGoodsItemPrice ` | `number`        | Minimálna cena tovarovej položky       |
| `maxGoodsPrice ` | `number`        | Maximálna cena tovaru pre existujúceho klienta       |
| `maxGoodsPriceProspect ` | `number`        | Maximálna cena tovaru pre nového klienta      |
| `instalmentCount ` | `Integer`        | Rozsah hodnot pre počet splátok       |
| `instalmentAmount ` | `Decimal`        | Rozsah hodnot pre výšku úveru       |
| `productType ` | Objekt `Type`- code, name        | Typ produktu       |

#### Príklad
```json
{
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
```


