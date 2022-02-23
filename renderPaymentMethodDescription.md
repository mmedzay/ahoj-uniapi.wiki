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
        goodsAndServicesPrice: 123.45,
        calculatedProduct: {
            /** tu bude výsledok kalkulácie produktu pre rozložto **/
        }
    }

    const odlozToCheckoutPayload = {
        goodsAndServicesPrice: 123.45,
        calculatedProduct: null // Odlož.to výsledok kalkulácie produktu nemá
    }

    ahoj.renderPaymentMethodDescription($rozlozToSelector, rozlozToCheckoutPayload, rozlozToPaymentMethodCode);
    ahoj.renderPaymentMethodDescription($odlozToSelector, odlozToCheckoutPayload, odlozToPaymentMethodCode);
</script>
```

#### Vstupné argumenty

| Poradie |                                                                    Dátový typ                                                                    |                         Popis                         |
|:-------:|:------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------:|
|    1    | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) | Selektor, do ktorého sa vloží popis platobnej metódy  |
|    2    |                                                 [`CheckoutPayload`](../types/CheckoutPayload.md)                                                 | Objekt obsahujúci údaje o generovaní platobnej metódy |
|    3    |                                                                     `string`                                                                     |                 Kód produktovej akcie                 |

#### Výstupné argumenty
`boolean`: `true` ak bol popis úspešne vygenerovaný, inak `false`
