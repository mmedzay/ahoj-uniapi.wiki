# Metóda: renderProductBanner

____
`Ahoj.renderProductBanner(selector, productBannerPayload)`

Metóda na vygenerovanie produktového banneru.

#### Použitie

```javascript
const selector = '.product-banner';
const calculatedProduct = {
    /**   tu bude výsledok kalkulácie produktu pre rozložto získaný prostredníctvom volania API metódy [POST] /eshop/{businessPlace}/calculation 
        } **/
};
const productBannerPayload = {
    goodsAndServicesPrice: 123.34,
    calculatedProduct: calculatedProduct /** Pre Ahoj platby “Kúp teraz, zaplať neskôr” nepovinné **/
}
const productBannerRendered = ahoj.renderProductBanner(selector, productBannerPayload);
```

#### Vstupné argumenty

| Poradie | Dátový typ | Popis | Povinné |
|---- |:-------|:-------|:-------|
| 1. | [`DOMString`](https://developer.mozilla.org/en-US/docs/Web/API/DOMString), [`Element`](https://developer.mozilla.org/en-US/docs/Web/API/Element) | CSS selektor, do ktorého sa má vložiť banner; Alebo element, do ktorého sa má vložiť banner. | Áno |
| 2. | [`ProductBannerPayload`](Type_ProductBannerPayload) | Objekt obsahujúci údaje, ktoré má banner vygenerovať. | Áno |

#### Návratová hodnota

`boolean`: `true` ak bol banner úspešne vygenerovaný, inak `false`
