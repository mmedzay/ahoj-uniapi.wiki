# Dátový typ: Promotion
____

**Promotion** Akcia ako bližšia špecifikácia parametrov produktu.

#### Parametre

| Názov                   | Dátový typ                                  | Popis                         |
|-------------------------|---------------------------------------------|-------------------------------|
| `code` | `string`        | Kód akcie.       |
| `name` | `string`        | 	Názov akcie.       |
| `description` | `string`        | Popis akcie.       |
| `instalmentIntervalDays ` | `number`        | Doba predpisu prvej splátky úveru od momentu prevzatia objednávky klientom v dňoch.     |
| `minGoodsPrice ` | `number`        | Minimálna cena financovania objednávky bez doručovacích nákladov v €       |
| `minGoodsItemPrice ` | `number`        | Minimálna cena tovarovej položky       |
| `maxGoodsPrice ` | `number`        | Maximálna cena financovania objednávky bez doručovacích nákladov v € pre existujúceho klienta       |
| `maxGoodsPriceProspect ` | `number`        | Maximálna cena financovania objednávky bez doručovacích nákladov v € pre nového klienta      |
| `instalmentCount ` | `Integer`        | Rozsah hodnot pre počet splátok  (od, do, krok)    |
| `deposit ` | `Decimal`        | Rozsah hodnôt pre výšku akontácie v € (od, do, krok)      |
| `depositPercent ` | `Decimal`        | Rozsah hodnôt pre výšku akontácie v % (od, do, krok)      |
| `productType ` | Objekt typu  `ProductType`     | (code - kód, name - názov, instalmentDayOfMonth - deň mesiaca predpisu druhej a ďalšej splátky úveru)     |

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


