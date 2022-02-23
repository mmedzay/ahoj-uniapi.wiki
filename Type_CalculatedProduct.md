# Dátový typ: CalculatedProduct
____

**CalculatedProduct** predstavuje výsledok kalkulácie produktu.

Vypočítaný finančný produkt (CalculatedProduct). Príslušná trieda obsahuje

nasledujúce vypočítané parametre finančného produktu:
• Celková cena položiek objednávky (goodsPrice) – vypočítaná celková suma
tovarových položiek, so započítanými prepravnými nákladmi
(goodsDeliveryCosts)
• Výška úveru (amount)
• Výška splátky (instalment.amount)
• Výška poslednej splátky (lastInstalment.amount)
• Celková suma úveru aj nákladmi (totalAmount)
• Celkové náklady úveru (totalCosts)
• Dátum prvej splátky (firstInstalmentDate)
• Dátum poslednej splátky (finalMaturity)
• Úroková sadzba (interest)
• Priemerná hodnota RPMN (averageRpmn)
• RPMN (rpmn)
• Maximálna výška odplaty (maxReward)
• Výška odplaty (reward)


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
