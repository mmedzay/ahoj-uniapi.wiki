# Dátový typ: CheckoutPayload
____

**CheckoutPayload** slúži na zapúzdrenie informácií o objednávke, potrebných napríklad pre vyrenderovanie popisu platobnej metódy.

#### Príklad
```json
{
  "goodsAndServicesPrice": 123.45,
  "calculatedProduct": {
    ...
  },
  "disabled": true
}
```

#### Parametre

| Názov                   | Dátový typ                                  | Popis                                               | Povinný |
| ----------------------- | ------------------------------------------- | --------------------------------------------------- |  ------ |
| `goodsAndServicesPrice` | `number`                                    | Konečná cena produktu.                              | áno     |
| `calculatedProduct`     | [CalculatedProduct](Type_CalculatedProduct) | Výsledok kalkulácie produktu.                       | nie     |
| `disabled`              | `boolean`                                   | Je platobná metóda deaktivovaná?                    | nie     |
