# Dátový typ: Promotion
____

**Promotion** Akcia ako bližšia špecifikácia parametrov produktu.

#### Parametre

| Názov                     | Dátový typ                 | Popis                                                                                                 |
| ------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------- |
| `code`                    | `string`                   | Kód akcie.                                                                                            |
| `name`                    | `string`                   | Názov akcie.                                                                                          |
| `description`             | `string`                   | Popis akcie.                                                                                          |
| `instalmentIntervalDays ` | `number`                   | Doba predpisu prvej splátky úveru od momentu prevzatia objednávky klientom v dňoch.                   |
| `minGoodsPrice `          | `number`                   | Minimálna cena financovania objednávky bez doručovacích nákladov v €                                  |
| `minGoodsItemPrice `      | `number`                   | Minimálna cena tovarovej položky v €                                                                  |
| `maxGoodsPrice `          | `number`                   | Maximálna cena financovania objednávky bez doručovacích nákladov v € pre existujúceho klienta         |
| `maxGoodsPriceProspect `  | `number`                   | Maximálna cena financovania objednávky bez doručovacích nákladov v € pre nového klienta               |
| `instalmentCount `        | [ValueRuleOfInteger](Type_ValueRuleOfInteger)                   | Rozsah hodnôt pre počet splátok  (od, do, krok)                                                       |
| `deposit `                | [ValueRuleOfBigDecimal](Type_ValueRuleOfBigDecimal)                   | Rozsah hodnôt pre výšku akontácie v € (od, do, krok)                                                  |
| `depositPercent `         | [ValueRuleOfBigDecimal](Type_ValueRuleOfBigDecimal)                   | Rozsah hodnôt pre výšku akontácie v % (od, do, krok)                                                  |
| `productType `            | Objekt typu  `ProductType` | (code - kód, name - názov, instalmentDayOfMonth - deň mesiaca predpisu druhej a ďalšej splátky úveru) |

#### Príklad
```json
{
    "code": "DEFERRED_PAYMENT",
    "name": "Odlož.to",
    "title": "Ahoj - platba o 30 dní bez navýšenia",
    "promotions": [
      {
        "code": "DP_DEFER_IT",
        "name": "Zaplať o 30 dní",
        "description": "Nakúp teraz, splať o 30 dní",
        "instalmentIntervalDays": 30,
        "minGoodsPrice": 10.0,
        "minGoodsItemPrice": 2.0,
        "maxGoodsPrice": 300.0,
        "maxGoodsPriceProspect": 300.0,
        "deposit": {
          "from": 0.0,
          "to": 0.0,
          "step": 0.0
        },
        "depositPercent": {
          "from": 0.0,
          "to": 0.0,
          "step": 0.0
        },
        "instalmentCount": {
          "from": 1,
          "to": 1,
          "step": 1
        },
        "loanAmount": {
          "from": 10.0,
          "to": 350.0
        },
        "productType": {
          "code": "GOODS_DEFERRED_PAYMENT",
          "name": "Kúp teraz, zaplať neskôr"
        }
      }
    ]
  }
```


