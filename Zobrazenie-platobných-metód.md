Pre účel získania dostupných platobných metód spolu s popisom ku konkrétnej platobnej metóde služby KTZo30d na
strane integrátora sa realizujú nasledovné kroky:
* [Inicializácia JavaScript objektu Ahoj](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania#inštalácia-a-inicializácia-ahojjs)
* Volanie metódy [Ahoj.getAvailablePromotions](getAvailablePromotions), ktorá vráti zoznam dostupných produktových akcií e-shopu - array of `Promotion`. Metóda vracia všetky dostupné produktové akcie dostupné pre e-shop, bezohľadu na to, či sú k dispozozícii pre určitú konečnú sumu produktu. 
* Volanie metódy [Ahoj.getPromotionAvailability](getPromotionAvailability), ktorá vypočíta dostupnosť produktovej akcie pre celkovú sumu objednaných tovarov. Vstupnými parametrami metódy je: objekt `Promotion` z výstupu predošlej metódy a celková suma objednaných tovarov (vrátane doplnkových služieb bez ceny nákladov na prepravu tovaru v EUR s DPH).
* Pre vykreslenie/prekreslenie opisu pratobnej metódy použijeme metódu [Ahoj.renderPaymentMethodDescription](renderPaymentMethodDescription). 


#### Príklad zobrazenia platobných metód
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

#### Príklad zobrazenia platobných metód na stránke košíka/podkladne
![](https://github.com/TomasJendek/ahoj-uniapi/blob/main/payment-methods-boxes.png)
