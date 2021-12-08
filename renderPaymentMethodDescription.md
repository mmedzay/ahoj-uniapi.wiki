# Metóda: renderPaymentMethodDescription
____
`Ahoj.renderPaymentMethodDescription(selector, checkoutPayload, promotionCode)`

Metóda na generovanie popisu platobnej metódy.

#### Použitie
```html
<div class="payment-method-description-odlozto"></div>
<div class="payment-method-description-rozlozto"></div>

<script>
    
    // Získame si kódy produktových akcii
    const rozlozToPromotionCode = Ahoj.PROMOTION_CODES.ROZLOZ_TO;
    const odlozToPromotionCode = Ahoj.PROMOTION_CODES.ODLOZ_TO;

    // Selektory v ktorých vygenerujeme popisy platobných metód
    const $rozlozToSelector = document.querySelector('.payment-method-description-rozlozto');
    const $odlozToSelector = document.querySelector('.payment-method-description-odlozto');

    // Objekt obsahujúci údaje o generovaní platobnej metódy
    const rozlozToCheckoutPayload = {
        fullPrice: 123.45,
        calculatedProduct: {
            /** tu bude výsledok kalkulácie produktu pre rozložto **/
        }
    }

    const odlozToCheckoutPayload = {
        fullPrice: 123.45,
        calculatedProduct: {
            /** tu bude výsledok kalkulácie produktu pre odložto **/
        }
    }

    ahoj.renderPaymentMethodDescription($rozlozToSelector, rozlozToCheckoutPayload, rozlozToPromotionCode);
    ahoj.renderPaymentMethodDescription($odlozToSelector, odlozToCheckoutPayload, odlozToPromotionCode);
</script>
```

#### Vstupné argumenty

| Poradie | Dátový typ | Popis |
|:-------:|:---------:|:-----:|
| 1 | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) | Selektor, do ktorého sa vloží popis platobnej metódy |
| 2 | [`CheckoutPayload`](../types/CheckoutPayload.md) | Objekt obsahujúci údaje o generovaní platobnej metódy |
| 3 | `string` | Kód produktovej akcie |

#### Výstupné argumenty
`boolean`: `true` ak bol popis úspešne vygenerovaný, inak `false`
