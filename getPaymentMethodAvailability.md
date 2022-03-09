# Metóda: getPaymentMethodAvailability
____
`Ahoj.getPaymentMethodAvailability(paymentMethodCode, goodsAndServicesPrice)`

Metóda pre získanie dostupnosti konkrétnej platobnej metódy pre kúpnu cenu objednávky s DPH bez doručovacích nákladov. 

#### Použitie
```javascript
const goodsAndServicesPrice = 123.45;
const availablePaymentMethods = ahoj.getAvailablePaymentMethods();

availablePaymentMethods.forEach(availablePaymentMethod => {
    const availablePaymentMethodCode = availablePaymentMethod.code;
    const {disabled} = ahoj.getPaymentMethodAvailability(availablePaymentMethodCode, goodsAndServicesPrice);
    
    // Ak platobná metóda nie je k dispozícii pre danú sumu, deaktivujeme input typu radio
    if (disabled) {
        const $paymentMethodRadioInput = document.querySelector(`input[value="${availablePaymentMethodCode}"]`);
        $paymentMethodRadioInput.disabled = true;
    }
});
```

#### Vstupné parametre

| Poradie |                                             Dátový typ                                              | Popis                              | Povinný |
| :-----: | :-------------------------------------------------------------------------------------------------: | :--------------------------------- | ------- |
|   1.    | [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) | Kód platobnej metódy               | áno     |
|   2.    | [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Kúpna cena objednávky s DPH bez doručovacích nákladov zaokrúhlená na € centy | nie     |


#### Návratová hodnota
[`PaymentMethodAvailability`](Type_PaymentMethodAvailability): Objekt dostupnosti platobnej metódy.
