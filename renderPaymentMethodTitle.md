# Metóda: renderPaymentMethodTitle
____
`Ahoj.renderPaymentMethodTitle(selector, promotionCode)`

Metóda slúži na vykreslenie názvu platobnej metódy.

#### Použitie
```html
<h5 class="payment-method-odloz-to"></h5>
<h5 class="payment-method-rozloz-to"></h5>

<script>;
    ahoj.renderPaymentMethodTitle('.payment-method-odloz-to', Ahoj.PROMOTION_CODES.ODLOZ_TO);
    ahoj.renderPaymentMethodTitle('.payment-method-rozloz-to', Ahoj.PROMOTION_CODES.ROZLOZ_TO);
</script>
```

#### Vstupné argumenty

| Poradie | Dátový typ | Popis |
|:-------:|:---------:|:-----:|
| 1 | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) | Selektor, do ktorého sa vloží nadpis platobnej metódy |
| 3 | `string` | Kód produktovej akcie |

#### Výstupné argumenty
`boolean`: `true` ak bol nadpis úspešne vygenerovaný, inak `false`
