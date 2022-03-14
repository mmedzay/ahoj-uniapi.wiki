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

| Názov                   | Dátový typ                                  | Popis                                                                  | Povinný                     |
| ----------------------- | ------------------------------------------- | ---------------------------------------------------------------------- | --------------------------- |
| `goodsAndServicesPrice` | `number`                                    | Celková cena objednávky vrátane dopravy s DPH na centy zaokrúhlená.    | áno                         |
| `calculatedProduct`     | [CalculatedProduct](Type_CalculatedProduct) | Výsledok kalkulácie parametrov Ahoj platby.                            | nie (Pre Rozlož.to povinný) |
| `disabled`              | `boolean`                                   | Má byť popis platobnej metódy deaktivovaný? (true = Áno, deaktivovaný) | nie                         |
 