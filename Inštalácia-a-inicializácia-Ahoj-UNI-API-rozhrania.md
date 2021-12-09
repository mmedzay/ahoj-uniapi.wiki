## Inštalácia a inicializácia Ahoj UNI API rozhrania
Ahoj UNI API rozhranie je realizované pomocou serverovej HTTP komunikácie s **API Ahoj** (REST-ové API), a klientských volaní metód **Ahoj.js** JavaScript knižnice. 
Ahoj UNI API rozhranie umožňuje napríklad:
* [Zobrazenie produktového banneru](Zobrazenie-produktového-banneru)
* [Zobrazenie platobných metód](Zobrazenie-platobných-metód)
* [Vytvorenie Ahoj žiadosti](Vytvorenie-objednávky-a-Ahoj-žiadosti)

## Používania Ahoj API
Pri používaní volaní na **Ahoj API** je potrebné:
* Prístup k autorizačnému kľúču predajného miesta (`API_KEY`). *Zodpovednosť nad týmto kľúčom je na strane integrátora*.
* API Ahoj volania sa skladajú z `BASE_URL` napr. `https://api.test.psws.xyz` a špecifického endpointu napr. `/calculation`
* Pre testovacie prostredie sa nastaví na `BASE_URL = https://api.test.psws.xyz `
* Pre produkčné prostredie sa nastaví na `BASE_URL = https://api.ahojsplatky.sk`
* Každé HTTP volanie na Ahoj API musí obsahovať HTTP hlavičku (header) `API_KEY` s hodnotou daného autorizačneho kľúča.

## Inštalácia a inicializácia Ahoj.js
Pre inicializáciu knižnice **Ahoj.js** je potrebné:
* Vloženie JavaScript skriptu ahoj.min.js do kódu hlavičky stránky. Tento súbor obsahuje JavaScript knižnicu, ktorá je potrebná na používanie Ahoj.js.
* Vloženie CSS súboru ahoj.min.css do kódu hlavičky stránky. Tento súbor obsahuje štýly potrebné na vykreslenie komponentov Ahoj.js, ako je napríklad produktový banner.
* Realizovať volania na prístupový bod [/payment-methods](Ahoj-API-Endpointy#Payment-methods) API Ahoj, ktorého odpoveďou je zoznam dostupných platobných metód.
* Vytvoriť JavaScript-ový objekt Ahoj pomocou konfigurácie, ktorá obsahuje zoznam dostupných platobných metód z predošlého volania API Ahoj.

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