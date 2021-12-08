Pre zobrazenie a prekreslenie produktového mini banneru služby KTZo30d na strane integrátora na stránkach detail produktu je nutné:
* Inicializovať JavaScript objekt Ahoj
* Realizovať volanie API Ahoj metódy [/calculation](Ahoj-API-Endpointy#Calculation), ktorá pre konečnú cenu produktu vráti sadu finančných parametrov pôžičky v objekte `CalculatedProduct`.
* Pre vykreslenie produktového mini banneru použijeme metódu [Ahoj.renderProductBanner](https://github.com/TomasJendek/ahoj-uniapi/wiki/renderProductBanner), kde na vstupe vložíme výsledok kalkulácie produktu z predošlého volania - objekt `CalculatedProduct`.

##### Príklad: Generovanie banneru produktu

```html
<div class="product-banner"></div>

<script>
    const productBannerPayload = {
        fullPrice: /** konečná suma produktu **/,
        calculatedProduct: {
            /** sem je potrebné vložiť výsledok kalkulácie produktu **/
        }
    }
    const productBannerRendered = ahoj.renderProductBanner(".product-banner", productBannerPayload);
</script>
```



#### Sekvenčný diagram zobrazenia produktového banneru:
![](https://github.com/TomasJendek/ahoj-uniapi/blob/main/product-banner-sequence-diagram.png?raw=true)

