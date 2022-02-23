# Metóda: getPaymentMethodAvailability
____
`Ahoj.getPaymentMethodAvailability(paymentMethod, finalPrice)`

Metóda pre získanie dostupnosti konkrétnej produktovej akcie pre konečnú sumu.

#### Použitie
```javascript
const goodsAndServicesPrice = 123.45;
const availablePaymentMethods = ahoj.getAvailablePaymentMethods();

availablePaymentMethods.forEach(availablePaymentMethod => {
    const {disabled} = ahoj.getPaymentMethodAvailability(paymentMethod, goodsAndServicesPrice);
    
    // Ak platobná metóda nie je k dispozícii pre danú sumu, deaktivujeme input typu radio
    if (disabled) {
        const paymentMethodCode = availablePaymentMethod.code;
        const $paymentMethodRadioInput = document.querySelector(`input[value="${paymentMethodCode}"]`);
        $paymentMethodRadioInput.disabled = true;
    }
});
```

#### Vstupné parametre

| Poradie |                                             Dátový typ                                              | Popis                |
|:-------:|:---------------------------------------------------------------------------------------------------:|:---------------------|
|   1.    |                            [`PaymentMethod`](../types/PaymentMethod.md)                             | Platobná metóda      |
|   2.    | [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Končná cena produktu |


#### Návratová hodnota
[`PaymentMethodAvailability`](../types/PaymentMethodAvailability.md): Objekt dostupnosti platobnej metódy pre danú sumu.
