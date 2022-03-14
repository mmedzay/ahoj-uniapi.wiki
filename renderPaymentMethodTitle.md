# Metóda: renderPaymentMethodTitle
____
`Ahoj.renderPaymentMethodTitle(selector, paymentMethodCode)`

Metóda na vykreslenie názvu metódy platby.

Objekt `Ahoj` obsahuje statické premenné:  - `Ahoj.PAYMENT_METHOD_CODE.ODLOZ_TO` a `Ahoj.PAYMENT_METHOD_CODE.ROZLOZ_TO`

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

| Poradie |                                                                    Dátový typ                                                                    |                                                                              Popis                                                                              | Povinné |
| :-----: | :----------------------------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------: | :-----: |
|    1    | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) |                                                      Selektor, do ktorého sa vloží nadpis platobnej metódy                                                      |   Áno   |
|    2    |                                                                     `string`                                                                     | Kód platobnej metódy, dostupný napríklad ako statická premenná (uvedené v príklade), alebo ako atribút `code` v štruktúre [`PaymentMethod`](Type_PaymentMethod) |   Áno   |

#### Výstupné argumenty
`boolean`: `true` ak bol nadpis úspešne vygenerovaný, inak `false`
