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

| Názov                   | Dátový typ                                    | Popis                                                                                                                                                             |
| ----------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `goodsAndServicesPrice` | `number`                                      | Suma jednotkovej ceny za tovar a všetkých doplnkových služieb zvolených Zákazníkom. Suma je uvádzaná v EUR s DPH. (Max 2 desatinné miesta - zaokrúhlené na centy) |
| `calculatedProduct`     | [`CalculatedProduct`](Type_CalculatedProduct) | Výsledok kalkulácie parametrov Ahoj platby.                                                                                                                       |
