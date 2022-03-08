# Metóda: getPaymentMethodAvailability
____
`Ahoj.getPaymentMethodAvailability(paymentMethodCode, goodsAndServicesPrice)`

Metóda pre získanie dostupnosti konkrétnej platobnej metódy.

#### Použitie
```javascript
const goodsAndServicesPrice = 123.45;
const availablePaymentMethods = ahoj.getAvailablePaymentMethods();

availablePaymentMethods.forEach(availablePaymentMethod => {
    const {disabled} = ahoj.getPaymentMethodAvailability(availablePaymentMethod.code, goodsAndServicesPrice);
    
    // Ak platobná metóda nie je k dispozícii pre danú sumu, deaktivujeme input typu radio
    if (disabled) {
        const paymentMethodCode = availablePaymentMethod.code;
        const $paymentMethodRadioInput = document.querySelector(`input[value="${paymentMethodCode}"]`);
        $paymentMethodRadioInput.disabled = true;
    }
});
```

#### Vstupné parametre

| Poradie |                                             Dátový typ                                              | Popis                              | Povinný |
| :-----: | :-------------------------------------------------------------------------------------------------: | :--------------------------------- | ------- |
|   1.    | [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | Kód platobnej metódy               | áno     |
|   2.    | [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Končná cena objednávky bez dopravy | nie     |


#### Návratová hodnota
[`PaymentMethodAvailability`](Type_PaymentMethodAvailability): Objekt dostupnosti platobnej metódy.
