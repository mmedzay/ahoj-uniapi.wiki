## Inštalácia a inicializácia Ahoj UNI API rozhrania
Ahoj UNI API rozhranie je realizované pomocou kombinácie volaní **API Ahoj** (REST-ové API) a **Ahoj.js** JavaSkript-ovou knižnicou. 
Ahoj UNI API rozhranie umožňuje napríklad:
* [Zobrazenie produktového banneru](Zobrazenie-produktového-banneru)
* [Zobrazenie platobných metód](Zobrazenie-platobných-metód)
* [Vytvorenie objednávky a Ahoj žiadosti](Vytvorenie-objednávky-a-Ahoj-žiadosti)

## Používania Ahoj API
Pri používaní volaní na **Ahoj API** je potrebné:
* Prístup k API_KEY - autorizačný kľúč predajného miesta
* API Ahoj volania sa skladajú z `BASE_URL` napr. `https://api.test.psws.xyz` a špecifického endpointu napr. `/calculation`
* Pre testovacie prostredie sa nastaví na `BASE_URL = https://api.test.psws.xyz `
* Pre produkčné prostredie sa nastaví na `BASE_URL = https://api.ahojsplatky.sk`
* Každé HTTPS volanie Ahoj API musí obsahovať hlavičku (header) a v nej parameter API_KEY. Zodpovednosť pri používaní API_KEY je na strane integrátora. 

## Inštalácia a inicializácia Ahoj.js
Pre inicializáciu knižnice **Ahoj.js** je potrebné :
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