# Dátový typ: PaymentMethodAvailability
____
**PaymentMethodAvailability** predstavuje dostupnosť platobnej metódy.

#### Príklad (platobná metóda dostupná pre e-shop, ale nie pre danú sumu)

```json
{
  "available": true,
  "disabled": true
}
```

#### Príklad (platobná metóda nedostupná pre e-shop)

```json
{
  "available": false,
  "disabled": null
}
```

#### Parametre

| Názov         |    Dátový typ     | Popis                                                                                        |
| ------------- | :---------------: | :------------------------------------------------------------------------------------------- |
| **available** |     `boolean`     | Dostupnosť platobnej metódy pre daný e-shop.                                                 |
| **disabled**  | `boolean`, `null` | Dostupnosť platobnej metódy pre danú sumu; alebo `null`, ak platobná metóda nie je dostupná |
