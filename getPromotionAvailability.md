# Metóda: getPromotionAvailability
____
`Ahoj.getPromotionAvailability(promotion, finalPrice)`

Metóda pre získanie dostupnosti konkrétnej produktovej akcie pre konečnú sumu.

Metóda overuje či suma objednávky (spolu s doplnkovými službami k tovaru -
poistenie, predĺžená záruka a pod.) vyhovuje intervalu medzi minimálnou a maximálnou
sumou objednávky, ktorý definujú parametre minGoodsPrice a maxGoodsPrice nasledovne:
`minGoodsPrice <= suma objednávky <= maxGoodsPrice`
Do sumy objednávky sa nezapočítavajú náklady spojené s prepravou tovaru (poštovné, balné
a pod.).

#### Použitie
```javascript
const productFinalPrice = 123.45;
const availablePromotions = ahoj.getAvailablePromotions(); // list of all available promotions

availablePromotions.forEach(availablePromotion => {
    const {disabled} = ahoj.getPromotionAvailability(promotion, productFinalPrice);
    
    // if promotion is not available for given price, disable it
    if (disabled) {
        const promotionCode = availablePromotion.code;
        const promotionRadioInput = document.querySelector(`input[name="payment-option-${promotionCode}"]`);
        promotionRadioInput.setAttribute('disabled', true);
    }
});
```

#### Vstupné parametre

| Poradie | Dátový typ | Popis |
|:-------:|:---------:|:------|
| 1. | [`Promotion`](../types/Promotion.md) | Produktová akcia |
| 2. | [`Number`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) | Končná cena produktu |


#### Návratová hodnota
[`PromotionAvailability`](../types/PromotionAvailability.md): Objekt dostupnosti produktovej akcie pre danú sumu.
