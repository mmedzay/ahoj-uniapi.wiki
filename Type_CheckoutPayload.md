# Dátový typ: CheckoutPayload
____

**CheckoutPayload** slúži na zapúzdrenie informácií o objednávke, potrebných napríklad pre vyrenderovanie popisu platobnej metódy.

#### Príklad
```json
{
  "goodsAndServicesPrice": 123.45,
  "calculatedProduct": {
    ...
  }
}
```

#### Parametre

| Názov                   | Dátový typ                                  | Popis                         |
|-------------------------|---------------------------------------------|-------------------------------|
| `goodsAndServicesPrice` | `number`                                    | Konečná cena produktu.        |
| `calculatedProduct`     | [CalculatedProduct](Type_CalculatedProduct) | Výsledok kalkulácie produktu. |
