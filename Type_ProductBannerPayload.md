# Dátový typ: ProductBannerPayload

____

**ProductBannerPayload** slúži na zabalenie informácií potrebných pre generovanie produktového banneru.

#### Príklad

```json
{
  "goodsAndServicesPrice": 123.45,
  "calculatedProduct": {
    "instalment": {
      "amount": 1.23,
      "amountWithInsurance": 123.45,
      "insuranceAmount": 0
    },
    "instalmentCount": 3
  }
}
```

#### Parametre

| Názov                   | Dátový typ                                  | Popis                         |
|-------------------------|---------------------------------------------|-------------------------------|
| `goodsAndServicesPrice` | `number`                                    | Konečná cena produktu.        |
| `calculatedProduct`     | [`CalculatedProduct`](Type_CalculatedProduct) | Výsledok kalkulácie produktu. |
