# Dátový typ: PaymentMethodAvailability
____
**PaymentMethodAvailability** predstavuje dostupnosť platobnej metódy.

#### Príklad 1
Obchodné miesto má platobnú metódu k dispozícii (available = true), pričom pre danú cenu objednávky bez doručovacích nákladov: A je k dispozícii (disabled = false), B nie je k dispozícii (disabled = true)

```json
{
  "available": true,
  "disabled": true
}
```

#### Príklad 2 
Obchodné miesto nemá platobnú metódu k dispozícii

```json
{
  "available": false,
  "disabled": null
}
```

#### Parametre

| Názov         |    Dátový typ     | Popis                                                                            |
| ------------- | :---------------: | :------------------------------------------------------------------------------- |
| **available** |     `boolean`     | Dostupnosť platobnej metódy pre daný e-shop.                                     |
| **disabled**  | `boolean`, `null` | Dostupnosť platobnej metódy pre danú sumu; alebo `null`, ak nie je možné zistiť. |
