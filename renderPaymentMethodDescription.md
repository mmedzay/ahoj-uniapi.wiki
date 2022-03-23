# Metóda: renderPaymentMethodDescription
____
`Ahoj.renderPaymentMethodDescription(selector, checkoutPayload, paymentMethodCode)`

Metóda na generovanie popisu platobnej metódy.

#### Použitie
```html
<div class="payment-method-description-odlozto"></div>
<div class="payment-method-description-rozlozto"></div>

<script>
    
    // Získame si kódy platobných metód
    const rozlozToPaymentMethodCode = Ahoj.PAYMENT_METHOD_CODE.ROZLOZ_TO;
    const odlozToPaymentMethodCode = Ahoj.PAYMENT_METHOD_CODE.ODLOZ_TO;

    // Selektory v ktorých vygenerujeme popisy platobných metód
    const $rozlozToSelector = document.querySelector('.payment-method-description-rozlozto');
    const $odlozToSelector = document.querySelector('.payment-method-description-odlozto');

    // Objekt obsahujúci údaje o generovaní platobnej metódy
    const rozlozToCheckoutPayload = {
        goodsAndServicesPrice: 123.45, /** cena tovarov a služieb bez doručovacích nákladov  **/
        goodsDeliveryCosts: 4.90, /** Cena nákladov na dopravu tovaru v EUR s DPH zaokrúhlená na € centy (najviac 2 desatinné miesta), v ktorej sú zohľadnené všetky poskytnuté zľavy vrátane zľavových kupónov **/
        calculatedProduct: {
            /** tu bude výsledok kalkulácie produktu Ahoj platby „v 3 platbách bez navýšenia“, získaný prostredníctvom volania API metódy [POST] /eshop/{businessPlace}/calculation  **/
        }
    }

    const odlozToCheckoutPayload = {
        goodsAndServicesPrice: 123.45,  /** cena tovarov a služieb bez doručovacích nákladov  **/
        goodsDeliveryCosts: 4.90, /** Cena nákladov na dopravu tovaru v EUR s DPH zaokrúhlená na € centy (najviac 2 desatinné miesta), v ktorej sú zohľadnené všetky poskytnuté zľavy vrátane zľavových kupónov **/
        calculatedProduct: null // produkt Ahoj platby „o 30 dní bez navýšenia výsledok kalkulácie nepoužíva,
    }

    ahoj.renderPaymentMethodDescription($rozlozToSelector, rozlozToCheckoutPayload, rozlozToPaymentMethodCode);
    ahoj.renderPaymentMethodDescription($odlozToSelector, odlozToCheckoutPayload, odlozToPaymentMethodCode);
</script>
```

#### Vstupné argumenty

| Poradie |                                                                    Dátový typ                                                                    |                                                                              Popis                                                                              | Povinné |
| :-----: | :----------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------: | :-----: |
|    1    | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) |                                                      Selektor, do ktorého sa vloží popis platobnej metódy                                                       |   Áno   |
|    2    |                                                    [`CheckoutPayload`](Type_CheckoutPayload)                                                     |                                                      Objekt obsahujúci údaje o generovaní platobnej metódy                                                      |   Áno   |
|    3    |                                                                     `string`                                                                     | Kód platobnej metódy, dostupný napríklad ako statická premenná (uvedené v príklade), alebo ako atribút `code` v štruktúre [`PaymentMethod`](Type_PaymentMethod) |   Áno   |

#### Výstupné argumenty
`boolean`: `true` ak bol popis úspešne vygenerovaný, inak `false`
