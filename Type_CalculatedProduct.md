# Dátový typ: CalculatedProduct
____

**CalculatedProduct** predstavuje výsledok kalkulácie produktu.

#### Príklad

```json
{
  "instalment": {
    "amount": 123.45,
    "amountWithInsurance": 123.45,
    "insuranceAmount": 0
  },
  "instalmentCount": 3
}
```

#### Parametre

| Názov           |          Dátový typ           | Popis           |
|-----------------|:-----------------------------:|:----------------|
| instalmentCount |           `number`            | Počet splátok.  |
| instalment      | [`Instalment`](Type_Instalment) | Objekt splátky. |
