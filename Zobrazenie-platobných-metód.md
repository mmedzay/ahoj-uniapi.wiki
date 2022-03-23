Pre účel zobrazenia obsahu pre platobné metódy na strane integrátora je nutné realizovať nasledovné kroky:


#### Na strane servera (server-side):
1. Ak obchodné miesto má k dispozícii produkt Ahoj platby „v 3 platbách bez navýšenia“, realizáciu HTTP volania typu POST na prístupový bod [calculation (POST)](Ahoj-API-Endpointy#Calculation) API Ahoj, ktorého odpoveďou je sada finančných parametrov bezúročného úveru ([CalculatedProduct](Type_CalculatedProduct)) pre sumu objednávky vrátane doručovacích nákladov (Suma je uvádzaná v EUR s DPH, mala by byť mapovaná v zaplatiteľnej forme - tzn. zaokrúhlená na € centy - maximálne na 2 desatinné miesta). Tento objekt neskôr používame na client-side pri vykreslení opisu platobnej metódy pomocou Ahoj.js metódy [`Ahoj.renderPaymentMethodDescription`](renderPaymentMethodDescription)

#### Na strane klienta (client-side):
2. [Inicializáciu JavaScript objektu Ahoj](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania#inštalácia-a-inicializácia-ahojjs)
3. Volanie Ahoj.js metódy [`Ahoj.getPaymentMethodAvailability`](getPaymentMethodAvailability), ktorá vypočíta dostupnosť platobnej metódy pre celkovú sumu objednaných tovarov bez doručovacích nákladov. Vstupnými parametrami metódy je: kód platobnej metódy, dostupný v objekte [PaymentMethod](Type_PaymentMethod) z výstupu predošlej metódy [payment-methods (POST)](Ahoj-API-Endpointy#Payment-methods) a celková suma objednávky bez doručovacích nákladov v EUR s DPH zaokrúhlená na € centy.
4. Pre vykreslenie alebo prekreslenie obsahu popisu platobnej metódy integrátor použije Ahoj.js metódu [`Ahoj.renderPaymentMethodDescription`](renderPaymentMethodDescription), kde vstupmi sú: selektor do ktorého sa vloží popis platobnej metódy, Objekt [`CheckoutPayload`](Type_CheckoutPayload) obsahujúci údaje potrebné na vygenerovanie obsahu platobnej metódy, a  kód platobnej metódy z výstupu volania predošlej metódy [`payment-methods (POST)`](Ahoj-API-Endpointy#Payment-methods). V prípade zobrazenia popisu Ahoj platba platobnej metódy pre cenu objednávky bez doručovacích nákladov, ktorá nie je financovateľná daným Ahoj platba produktom bude tento zobrazený v sivom (disabled) vizuálne.  
5. Pre vykreslenie názvu platobnej metódy integrátor použije Ahoj.js metódu [`Ahoj.renderPaymentMethodTitle`](renderPaymentMethodTitle), kde vstupmi sú selektor do ktorého sa vloží nadpis platobnej metódy a kód platobnej metódy z výstupu volania predošlej metódy [`payment-methods (POST)`](Ahoj-API-Endpointy#Payment-methods).
6. Pre riadenie zobrazenia popisu platobnej metódy Ahoj.js poskytuje metódu [`Ahoj. setPaymentMethodDescriptionVisibility`](setPaymentMethodDescriptionVisibility). Vstupmi sú: DOM Element, ktorý obsahuje popis platobnej metódy, ktorému chceme nastaviť viditeľnosť a  boolean parameter, ktorý určuje či sa popis platobnej metódy má zobraziť.

_V nižšie uvedenom príklade je ukázaný spôsob kontrolovania zobrazenia popisu platobnej metódy iba vtedy, keď je vybratá._

#### Príklad: Generovanie názvu a popisu platobnej metódy.

Príklad v šablónovacom jazyku [EJS](https://ejs.co/):
```html
<div class="checkout">
    <!-- Vygenerujeme e-shop platobné metódy -->
    <div class="payment-method" data-payment-method="CREDIT_CARD">
        <label>
            <input type="radio" name="payment-method" value="CREDIT_CARD" checked>
            <span class="payment-method-title">Platobná karta</span>
        </label>
    </div>

    <!-- Vygenerujeme Ahoj platobné metódy -->
    <% ahojPaymentMethods.forEach(ahojPaymentMethod => { %>
        <div class="payment-method" data-payment-method="<%= ahojPaymentMethod.code %>">
            <label>
                <input type="radio" name="payment-method" value="<%= ahojPaymentMethod.code %>">
                <span class="payment-method-title"><%= ahojPaymentMethod.title %></span>
            </label>
            <div class="payment-method-description"></div>
        </div>
    <% }) %>
</div>

<script>
    // Objekt potrebný na vygenerovanie popisu platobnej metódy
    const checkoutPayload = {
        goodsAndServicesPrice: 123.45,
        goodsDeliveryCosts: 4.90,
        calculatedProduct: {
            /** Tu bude výsledok kalkulácie produktu **/
        }
    };

    // Získame si pole dostupných Ahoj platobných metód (bezohľadu na sumu košíka)
    const availablePaymentMethods = ahoj.getAvailablePaymentMethods();
    
    // Pre každú dostupnú platobnú metódu vyrenderujeme nadpis a popis platobnej metódy
    availablePaymentMethods.forEach(paymentMethod => {
        const $currentPaymentMethod = document.querySelector(`[data-payment-method="${paymentMethod.code}"]`);
        const $currentPaymentMethodTitle = $currentPaymentMethod.querySelector('.payment-method-title');
        const $currentPaymentMethodDescription = $currentPaymentMethod.querySelector('.payment-method-description');

        // Získame si dostupnosť platobnej metódy pre danú sumu košíka
        const {disabled} = ahoj.getPaymentMethodAvailability(paymentMethod.code, checkoutPayload.goodsAndServicesPrice);
        
        // Vyrenderujeme nadpis platobnej metódy
        ahoj.renderPaymentMethodTitle($currentPaymentMethodTitle, paymentMethod.code);
        
        // Vyrenderujeme popis platobnej metódy
        ahoj.renderPaymentMethodDescription($currentPaymentMethodDescription, checkoutPayload, paymentMethod.code);
        
        // (nepovinné) Schováme popis platobnej metódy - ak ju chceme napríklad zobraziť iba pri jej vybraní
        ahoj.setPaymentMethodDescriptionVisibility($currentPaymentMethodDescription, false);

        // Ak je platobná metóda neaktívna (napr. je vysoká cena), zakážeme jej výber deaktivovaním input-u typu radio
        disabled && ($currentPaymentMethod.querySelector("input").disabled = true);
    });

    // (nepovinné) Nasledujúcu logiku použijeme ak chceme zobraziť popis platobnej metódy len pri jej vybraní:
    // Keď použivateľ vyberie platobnú metódu, zobrazíme jej popis (ak je k dispozícii)
    const $allPaymentMethods = document.querySelectorAll('.payment-method');
    $allPaymentMethods.forEach($paymentMethod => { // iterujeme cez všetky platobné metódy
        const $paymentMethodInput = $paymentMethod.querySelector("input");
        const $currentPaymentMethodDescription = $paymentMethod.querySelector('.payment-method-description');

        // Budeme počúvať na zmenu výberu platobnej metódy
        $paymentMethodInput.addEventListener('change', () => {

            // Schováme všetky popisy platobných metód (ak je popis k dispozícii)
            $allPaymentMethods.forEach($paymentMethod => {
                const $paymentMethodDescription = $paymentMethod.querySelector('.payment-method-description');
                $paymentMethodDescription && ahoj.setPaymentMethodDescriptionVisibility($paymentMethodDescription, false);
            });

            // Zobrazíme popis platobnej metódy, ktorá je vybraná
            $currentPaymentMethodDescription && ahoj.setPaymentMethodDescriptionVisibility($currentPaymentMethodDescription, true);
        });
    });
</script>
```

#### Sekvenčný diagmam pre zobrazenie platobných metód na stránke košíka/pokladne
[[show-payment-methods.png]]


#### Príklad zobrazenia platobných metód na stránke košíka/pokladne
[[payment-methods-boxes.png]]
