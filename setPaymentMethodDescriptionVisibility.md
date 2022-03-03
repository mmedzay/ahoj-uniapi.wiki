# Metóda: setPaymentMethodDescriptionVisibility
____
`Ahoj.setPaymentMethodDescriptionVisibility(selector, visible)`

Metóda na nastavenie viditeľnosti popisu platobnej metódy, ktorý je vyrenderovaný pomocou Ahoj.js metódy [`renderPaymentMethodDescription`](renderPaymentMethodDescription.md).

#### Použitie
```html
<div class="payment-method-description">
    <!-- Tu sa nachádza vyrenderovaný popis platobnej metódy, ktorú chceme napr. schovať -->
</div>

<script>
    const $paymentMethodDescription = document.querySelector('.payment-method-description');
    
    // Schováme popis platobnej metódy
    ahoj.setPaymentMethodDescriptionVisibility($paymentMethodDescription, false);
</script>
```

#### Vstupné argumenty
| Poradie |                                                                    Dátový typ                                                                    | Popis                                                                                |
|:-------:|:------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------|
|    1    | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) | Element, ktorý obsahuje popis platobnej metódy, ktorému chceme nastaviť viditeľnosť. |
|    2    |                      [`boolean`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean)                       | Má sa popis platobnej metódy zobraziť? (True = áno, zobraziť)                                              |

#### Návratová hodnota
`void`: Metóda nevracia žiadnu hodnotu.
