# Metóda: renderPaymentMethodTitle
____
`Ahoj.renderPaymentMethodTitle(selector, paymentMethodCode)`

Metóda na vykreslenie názvu metódy platby.

Objekt `Ahoj` - je dostupný po [inicializácii](https://github.com/mmedzay/ahoj-uniapi/wiki/In%C5%A1tal%C3%A1cia-a-inicializ%C3%A1cia-Ahoj-UNI-API-rozhrania) 

#### Použitie
```html
<h5 class="payment-method-odloz-to"></h5>
<h5 class="payment-method-rozloz-to"></h5>

<script>;
    ahoj.renderPaymentMethodTitle('.payment-method-odloz-to', Ahoj.PAYMENT_METHOD_CODE.ODLOZ_TO);
    ahoj.renderPaymentMethodTitle('.payment-method-rozloz-to', Ahoj.PAYMENT_METHOD_CODE.ROZLOZ_TO);
</script>
```

#### Vstupné argumenty

| Poradie |    Dátový typ            |          Popis       | Povinné |
|:-------:|:-------------------------:|:-------------------:|:-----------------:|
|    1    | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) | Selektor, do ktorého sa vloží nadpis platobnej metódy | Áno |
|    3    |                                                                     `string`                                                                     |                 Kód produktovej akcie získaný z volania `[GET] /eshop/{businessPlace}/product/payment-methods`             | Áno |

#### Výstupné argumenty
`boolean`: `true` ak bol nadpis úspešne vygenerovaný, inak `false`
