## Inštalácia a inicializácia Ahoj UNI API rozhrania
Ahoj UNI API rozhranie je realizované pomocou serverovej HTTP komunikácie s **API Ahoj** (REST-ové API v json formáte), a klientských volaní metód JavaScript knižnice **Ahoj.js**. 
Ahoj UNI API rozhranie umožňuje napríklad:
* [Zobrazenie produktového banneru](Zobrazenie-produktového-banneru)
* [Zobrazenie platobných metód](Zobrazenie-platobných-metód)
* [Vytvorenie Ahoj žiadosti](Vytvorenie-objednávky-a-Ahoj-žiadosti)

## Používanie Ahoj API (Server-side)
Pri používaní volaní na **Ahoj API** je potrebné:
* Prístup k autorizačnému kľúču (`API_KEY`), ktorý má pridelený unikátny kód predajného miesta (`business_place`). *Zodpovednosť nad týmto kľúčom je na strane integrátora*.
* API Ahoj volania sa skladajú z `BASE_URL` napr. `https://api.test.psws.xyz` a špecifického endpointu napr. `/eshop/{businessPlace}/calculation`
* API Ahoj využíva nasledovné vývojárske režimy: 
    * **Developerské prostredie** - `BASE_URL = https://api.test.psws.xyz `
    * **Testovacie prostredie** - `BASE_URL = https://api.pilot.ahojsplatky.sk `
    * **Produkčné prostredie** - `BASE_URL = https://api.ahojsplatky.sk`
* Implementácia na strane integrátora musí byť realizovaná primárne na testovacom prostredí 
* Pre účely developmentu a testovania prosím použite nasledujúce hodnoty pre parametre
    * **Developerské prostredie** - `BASE_URL = https://api.test.psws.xyz ` 
      *  `businessPlace` => `TEST_ESHOP`
      *  `eshopKey` => `1111111111aaaaaaaaaa2222`
    * **Testovacie prostredie** - `BASE_URL = https://api.pilot.ahojsplatky.sk `
      *  `businessPlace` => `TEST_ESHOP`
      *  `eshopKey` => `1111111111aaaaaaaaaa2222`

* Každé HTTP volanie na Ahoj API musí obsahovať HTTP hlavičku (header) `API_KEY` s hodnotou daného autorizačneho kľúča.

_Zoznam všetkých dostupných [Ahoj API Endpointov](Ahoj-API-Endpointy)._

## Inštalácia a inicializácia Ahoj.js 

### Inštalácia **Ahoj.js**
Pre nainštalovanie Ahoj.js je potrebné:
* Vloženie zdrojových súborov Ahoj.js :
  * JavaScript skriptu ahoj.min.js (Dostupného na produkcii https://eshop.ahojsplatky.sk/merchant/uniplugin/ahoj.min.js alebo na teste https://eshop.pilot.ahojsplatky.sk/merchant/uniplugin/ahoj.min.js ) do kódu hlavičky stránky. Tento súbor obsahuje JavaScript knižnicu, ktorá je potrebná na používanie Ahoj.js.
  * CSS súboru ahoj.min.css (Dostupného na produkcii https://eshop.ahojsplatky.sk/merchant/uniplugin/ahoj.min.css alebo na teste https://eshop.pilot.ahojsplatky.sk/merchant/uniplugin/ahoj.min.css ) do kódu hlavičky stránky. Tento súbor obsahuje štýly potrebné na vykreslenie komponentov Ahoj.js, ako je napríklad produktový banner.
  * Zdrojové súbory odporúčame vložiť na koniec hlavičky HTML dokumentu (`<HEAD>`), pred inicializáciou

### Inicializácia Ahoj.js
Pre inicializáciu Ahoj.js je potrebné
* Realizovať HTTP volanie typu GET na prístupový bod [/payment-methods](Ahoj-API-Endpointy#Payment-methods) backendových služieb API Ahoj, ktorého odpoveďou je zoznam dostupných platobných metód, ako aj ich parametrov. **Je dôležité, aby si integrátor implementoval cache-ovanie tohto volania (Odporúčame aspoň každú hodinu)**. 
* Inicializovať JavaScript objekt Ahoj pomocou konfigurácie, ktorá obsahuje:
  * zoznam dostupných platobných metód z predošlého volania API Ahoj.
  * mód prostredia: môže byť vývojárske (`mode: 'development'`), testovacie (`mode: 'test'`), alebo produkčné (`mode: 'production'`). Inicializačný JS mód prostredia nemení používané prostredie ako také, ale slúži iba pre účel označenia Google Analytics trackingu.

#### Diagram znázorňujúci inicializáciu Ahoj UNI API rozhrania
[[/initialization.png]]

#### Príklad inicializácie Ahoj.js
```html
<head>
    <!-- Zdrojové súbory knižnice -->
    <script src="./ahoj.min.js"></script>
    <link rel="stylesheet" href="ahoj.min.css">

    <!--- Inicializácia Ahoj rozhrania -->
    <script>
        const configuration = {
            mode: "test", // môže byť: "development", "test", "production"
            paymentMethods: [
                /** Sem je potrebné vložiť pole objektov typu PaymentMethod z volania [GET] /eshop/{businessPlace}/product/payment-methods **/
            ]
        }
        const ahoj = new Ahoj(configuration);
        window.ahoj = ahoj;
    </script>
</head>
```
#### Diagram komponentov pre AHOJ UNI API rozhranie
[[/component-diagram.png]]