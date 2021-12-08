# Sprievodca integráciou Ahoj UNI API rozhrania
Sprievodca integráciou je určený pre registrovaných partnerov spoločnosti Amico
Finance a.s., ktorí prevádzkujú elektronický obchod.

## Definícia pojmov a skratiek ##
| Skratka | Popis |
|:-------:|:---------|
| Služby Ahoj  | Komerčné služby Ahoj, poskytované spoločnosťou Amico Finance, a.s. | 
| Poskytovateľ  | Poskytovateľom Služby Ahoj „Kúp teraz, zaplať o 30 dní“ je Amico Finance, a.s. | 
| KTZo30d  | Služba Ahoj „Kúp teraz, zaplať o 30 dní“. | 
| API Ahoj  | Application Programming Interface – aplikačné programové REST rozhranie back-endových služieb Ahoj|
| Integrátor  | Osoba na strane obchodníka, ktorá implementuje integráciu Ahoj UNI API rozhrania |
| Ahoj.js  | Ahoj JavaScript-ová knižnica |

Pod integráciou Ahoj UNI API rozhrania rozumieme definovanie technických prostriedkov na výmenu informácií medzi Ahoj API, Ahoj.js knižnicou a online službou obchodníka za účelom realizácie poskytnutia služby KTZo30d. Technicky je integrácia realizovaná kombináciou volaní na API Ahoj a použitím JavaScript knižnice Ahoj.js na client site strane integrátora.



## Inštalácia a inicializácia Ahoj UNI API rozhrania
Pri používaní volaní na Ahoj API je potrebné:
* V testovacom prostredí nastaviť BASE_URL = https://api.test.psws.xyz
* V produkčnom prostredí nastaviť BASE_URL = https://api.ahojsplatky.sk
* Každé HTTPS volanie Ahoj API musí obsahovať hlavičku (header) a v nej parameter API_KEY. Zodpovednosť pri používaní API_KEY je na strane integrátora. API_KEY bude dodaný zo strany Ahoj TBD.

Pre inicializáciu knižnice Ahoj.js je potrebné :
* Importovanie JavaScript skriptu ahoj.min.js do kódu hlavičky stránky.
* Importovanie CSS súboru ahoj.min.css do kódu hlavičky stránky.
* Realizovať volanie API Ahoj metódy [/payment-methods](Ahoj-API-Endpointy#Payment-methods) ktorej výstupom je zoznam dostupných platobných metód `paymentMethods`.
* Vytvoriť JavaScript-ový objekt Ahoj pomocou konfigurácie, ktorá obsahuje zoznam dostupných platobných metód z predošlého volania API Ahoj .

#### Príklad inicializácie Ahoj.js
```html
<head>
    <!-- Zdrojové súbory knižnice -->
    <script src="./ahoj.min.js"></script>
    <link rel="stylesheet" href="ahoj.min.css">

    <!--- Inicializácia Ahoj rozrania -->
    <script>
        const configuration = {
            paymentMethods: [
                /** sem je potrebné vložiť platobné metódy **/
            ]
        }
        const ahoj = new Ahoj(configuration);
        window.ahoj = ahoj;
    </script>
</head>
```

## Zobrazenie produktového banneru
Pre zobrazenie a prekreslenie produktového mini banneru služby KTZo30d na strane integrátora na stránkach detail produktu je nutné:
* Realizovať volanie API Ahoj metódy [/calculation](Ahoj-API-Endpointy#Calculation), ktorá pre konečnú cenu produktu vráti sadu finančných parametrov pôžičky v objekte `CalculatedProduct`.
* Pre vykreslenie produktového mini banneru použijeme metódu [Ahoj.renderProductBanner](https://github.com/TomasJendek/ahoj-uniapi/wiki/renderProductBanner), kde na vstupe vložíme výsledok kalkulácie produktu z predošlého volania - objekt `CalculatedProduct`.

#### Sekvenčný diagram zobrazenia produktového banneru:
![](https://github.com/TomasJendek/ahoj-uniapi/blob/main/product-banner-sequence-diagram.png?raw=true)



