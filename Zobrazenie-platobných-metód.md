Pre účel získania dostupných platobných metód pre daný obsah nákupného košíka sa realizujú nasledovné kroky:
* Volanie metódy Ahoj.getAvailablePromotions, ktorá vráti zoznam dostupných produktových akcií e-shopu - array of `Promotion`. Metóda vracia všetky dostupné produktové akcie dostupné pre e-shop, bezohľadu na to, či sú k dispozozícii pre určitú konečnú sumu produktu. 
* Volanie metódy Ahoj.getPromotionAvailability, ktorá vypočíta dostupnosť produktovej akcie pre konečnú sumu.  Vstupnými parametrami metódy sú: array of `Promotion` z výstuppu ptedošlej metódy a konečná suma nákupného košíka. 




#### Sekvenčný diagram zobrazenia produktového banneru:
![](https://github.com/TomasJendek/ahoj-uniapi/blob/main/product-banner-sequence-diagram.png?raw=true)