Pre účel získania dostupných platobných metód spolu s popisom ku konkrétnej platobnej metóde služby KTZo30d na
strane integrátora sa realizujú nasledovné kroky:
* [Inicializácia JavaScript objekt Ahoj](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania#inštalácia-a-inicializácia-ahojjs)
* Realizácia HTTP volania typu POST na prístupový bod [/calculation](Ahoj-API-Endpointy#Calculation) API Ahoj, ktorého odpoveďou je sada finančných parametrov pôžičky (`CalculatedProduct`) pre sumu jednotkovej ceny za tovar a všetkých zvolených doplnkových služieb produktu (Suma je uvádzaná v EUR s DPH). Tento objekt neskôr používame pri vykreslení opisu platobnej metódy pomocou Ahoj.js metódy [Ahoj.renderPaymentMethodDescription](renderPaymentMethodDescription)
* Volanie Ahoj.js metódy [Ahoj.getAvailablePromotions](getAvailablePromotions), ktorá vráti zoznam dostupných produktových akcií pre obchodné miesto - array of `Promotion`. Metóda vracia všetky dostupné produktové akcie pre obchodné miesto, bezohľadu na to, či sú k dispozozícii pre určitú konečnú sumu produktu. 
* Volanie Ahoj.js metódy [Ahoj.getPromotionAvailability](getPromotionAvailability), ktorá vypočíta dostupnosť produktovej akcie pre celkovú sumu objednaných tovarov. Vstupnými parametrami metódy je: objekt `Promotion` z výstupu predošlej metódy a celková suma objednaných tovarov (vrátane doplnkových služieb bez ceny nákladov na prepravu tovaru v EUR s DPH).
* Pre vykreslenie alebo prekreslenie popisu produktovej akcie použijeme Ahoj.js metódu [Ahoj.renderPaymentMethodDescription](renderPaymentMethodDescription). 
* Pre vykreslenie názvu platobnej metódy použijeme Ahoj.js metódu [Ahoj.renderPaymentMethodTitle](renderPaymentMethodTitle). 


#### Príklad: Generovanie názvu a popisu produktovej akcie

```html
<div class="checkout">
    <div class="form-control">
        <input type="radio" name="paymentMethod" value="card" checked>
    </div>
    <div class="form-control" data-ahoj-payment-method="DP_DEFER_IT">
        <span class="ahoj-title"></span>
        <input type="radio" name="paymentMethod" value="DP_DEFER_IT">
        <div class="ahoj-description"></div>
    </div>
    <div class="form-control" data-ahoj-payment-method="SP_SPLIT_IT">
        <span class="ahoj-title"></span>
        <input type="radio" name="paymentMethod" value="SP_SPLIT_IT">
        <div class="ahoj-description"></div>
    </div>
</div>

<script>
    const cart = {finalPrice: 123.45};

    // objekt potrebný na vygenerovanie popisu platobnej metódy
    const checkoutPayload = {
        fullPrice: cart.finalPrice,
        calculatedProduct: {
            /** tu bude výsledok kalkulácie produktu **/
        }
    };

    // získame si pole dostupných platobných metód (bezohľadu na cenu)
    const availablePromotions = ahoj.getAvailablePromotions();
    
    // pre každú dostupnú platobnú metódu (produktovú akciu) vygeneruj popis platobnej metódy
    availablePromotions.forEach(promotion => {
        const $formControl = $(`[data-ahoj-payment-method="${promotion.code}"]`);

        // ak platobná metóda nie je k dispozícii pre danú cenu, deaktivuj ju vo formulári
        const {disabled} = ahoj.getPromotionAvailability(promotion, cart.finalPrice);
        if (disabled) {
            $formControl.querySelector("input[name='paymentMethod']").setAttribute("disabled", "disabled");
        }
        
        // vygeneruj nadpis platobnej metody vnutri .ahoj-title
        const $paymentMethodTitle = $formControl.querySelector('.ahoj-title');
        ahoj.renderPaymentMethodTitle($paymentMethodTitle, promotion.code);
        
        // vygeneruj popis platobnej metódy vnútri .ahoj-description
        const $description = $formControl.querySelector(".ahoj-description");
        ahoj.renderPaymentMethodDescription($description, checkoutPayload, promotion.code);
    });
</script>
```


#### Príklad zobrazenia platobných metód na stránke košíka/podkladne
![](https://github.com/TomasJendek/ahoj-uniapi/blob/main/payment-methods-boxes.png)
