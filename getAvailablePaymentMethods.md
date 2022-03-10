# Metóda: getAvailablePaymentMethods
____
`Ahoj.getAvailablePaymentMethods()`

Metóda na získanie zoznamu dostupných platobných metód e-shopu.

#### Použitie
```javascript
const availablePaymentMethods = ahoj.getAvailablePaymentMethods();

availablePaymentMethods.forEach(availablePaymentMethod => {
  // do something
});
```

#### Návratová hodnota
[`[PaymentMethod](Type_PaymentMethod) []`](../types/PaymentMethod.md): zoznam dostupných platobných metód

_Pozn.: Metóda vracia všetky dostupné platobné metódy dostupné pre e-shop, bezohľadu na to, či sú k dispozozícii pre určitú konečnú sumu produktu, resp. objednávky._
