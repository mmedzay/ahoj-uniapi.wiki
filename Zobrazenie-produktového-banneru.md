Pre zobrazenie a prekreslenie produktového mini baneru služby Ahoj platby na strane integrátora (stránky detail produktu), ktorý obsahuje základné informácie o ponuke na nákup tovaru s možnosťou odkladu platieb za tovar o počet dní a v počte splátok definovaných obchodnými podmienkami Poskytovateľa je nutné vykonať nižšie uvedené kroky:

* Ak obchodné miesto má k dispozícii produkt Ahoj platby „v 3 platbách bez navýšenia“, integrátor realizuje HTTP volanie typu POST na prístupový bod [/calculation](Ahoj-API-Endpointy#Calculation) API Ahoj, ktorého odpoveďou je sada finančných parametrov bezúčelového úveru (`CalculatedProduct`) pre sumu jednotkovej ceny za tovar a všetkých zvolených doplnkových služieb produktu _(Suma je uvádzaná v EUR s DPH, mala by byť mapovaná v zaplatiteľnej forme - tzn. zaokrúhlená na € centy - maximálne na 2 desatinné miesta)_. 
* [Inicializáciu JavaScript objektu Ahoj](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania#inštalácia-a-inicializácia-ahojjs)
* Ak eshop má k dispozícii produkt Ahoj platby „v 3 platbách bez navýšenia“, toto volanie nie je potrebné. 
* Pre vykreslenie alebo prekreslenie (pri aktualizácii ceny, aktualizácii počtu kusov, alebo pridaní doplnkových služieb) produktového mini banneru integrátor použije metódu [Ahoj.renderProductBanner](renderProductBanner), kde na vstupe vloží výsledok kalkulácie produktu z predošlého volania - objekt `CalculatedProduct`, sumu jednotkovej ceny za tovar a všetkých doplnkových služieb
zvolených Zákazníkom `goodsAndServicesPrice` a selector pozície v HTML stránke integrátora pre zobrazenie obsahu produktového mini baneru.  V prípade ak sa parametre CalculatedProduct nepodarí vypočítať, napr. kvôli nesplneniu limitov, metóda nenaplní selector.  

##### Príklad: Generovanie banneru produktu

```html
<div class="product-banner"></div>

<script>
    const productBannerPayload = {
        goodsAndServicesPrice: /** Suma jednotkovej ceny za tovar a všetkých doplnkových služieb
zvolených Zákazníkom.  **/,
        calculatedProduct: {
            /** sem je potrebné vložiť výsledok kalkulácie produktu **/
        }
    }
    const productBannerRendered = ahoj.renderProductBanner(".product-banner", productBannerPayload);
</script>
```

#### Ukážka produktového mini banneru:
![](https://github.com/TomasJendek/ahoj-uniapi/blob/main/broduct-banner.png)


#### Sekvenčný diagram zobrazenia produktového banneru:
![](https://github.com/mmedzay/ahoj-uniapi/blob/main/product-banner-sequence-diagram-2.png)

