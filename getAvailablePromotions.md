# Metóda: getAvailablePromotions
____
`Ahoj.getAvailablePromotions()`

Metóda na získanie zoznamu dostupných produktových akcií e-shopu.

#### Použitie
```javascript
const availablePromotions = ahoj.getAvailablePromotions();

availablePromotions.forEach(availablePromotion => {
  // do something
});
```

#### Návratová hodnota
[`Promotion[]`](../types/Promotion.md): zoznam dostupných produktových akcií

_Pozn.: Metóda vracia všetky dostupné produktové akcie dostupné pre e-shop, bezohľadu na to, či sú k dispozozícii pre určitú konečnú sumu produktu._
