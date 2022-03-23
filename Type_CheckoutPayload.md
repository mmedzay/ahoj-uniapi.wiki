# Dátový typ: CheckoutPayload
____

**CheckoutPayload** slúži na zapúzdrenie informácií o objednávke, potrebných napríklad pre vyrenderovanie popisu platobnej metódy.

#### Príklad
```json
{
  "goodsAndServicesPrice": 123.45,
  "goodsDeliveryPrice": 4.90,
  "calculatedProduct": {
    ...
  },
  "disabled": true
}
```

#### Parametre

| Názov                   | Dátový typ                                  | Popis                                                                          | Povinný                                                    |
| ----------------------- | ------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| `goodsAndServicesPrice` | `number`                                    | Celková cena objednávky (s DPH) bez dopravných nákladov, zaokrúhlená na centy. | áno      
| `goodsDeliveryPrice` | `number`                                    | Cena nákladov na dopravu tovarov v EUR s DPH, v ktorej sú zohľadnené všetky poskytnuté zľavy vrátane zľavových kupónov | nie                                                   |
| `calculatedProduct`     | [CalculatedProduct](Type_CalculatedProduct) | Výsledok kalkulácie parametrov Ahoj platby.                                    | nie (Pre Ahoj platby „v 3 platbách bez navýšenia“ povinný) |
| `disabled`              | `boolean`                                   | Má byť popis platobnej metódy deaktivovaný? (true = Áno, deaktivovaný)         | nie                                                        |
 