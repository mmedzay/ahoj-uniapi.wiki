Na odoslanie žiadosti zo strany integrátora pre zaplatenie tovaru z objednávky
prostredníctvom služby KTZo30d je nutné vykonať nasledovné kroky:
* [Inicializovať JavaScript objekt Ahoj](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania#inštalácia-a-inicializácia-ahojjs)
* Po vytvorení objednávky Zákazníkom integrátor validuje vstupy od Klienta 
* Integrátor zavolá API Ahoj metódu [/application](Ahoj-API-Endpointy#Application) so vstupmi z objednávky doplnené o konfiguračné údaje potrebné pre spracovanie požiadavky na strane API Ahoj. 
* Integrátor zavolá API Ahoj metódu [/application/{applicationInfo.contractNumber}/application-url](Ahoj-API-Endpointy#Application-url). Kde na vstupe vloží výsledok predošlého volania - `ApplicationInfo.contractNumber` (pridelené číslo žiadosti/budúcej zmluvy)  Súčasťou výstupných parametrov volania [/application/{applicationInfo.contractNumber}/application-url](Ahoj-API-Endpointy#Application-url) je `applicationUrl` - URL odkaz, prostredníctvom ktorého sa zobrazuje iframe s obrazovkou obsahujúcou formulár s predvyplnenými fakturačnými údajmi Zákazníka z objednávky uskutočnenej na strane integrátora.
* Realizovať volanie metódy [Ahoj.openApplicationIframe](openApplicationIframe), ktorá ako vstup použije parameter `applicationUrl` z predošlého volania. Metóda vykreslí iframe s obrazovkou obsahujúcou formulár.  

#### Sekvenčný diagram vytvorenia objednávky a Ahoj žiadosti:
![](https://github.com/TomasJendek/ahoj-uniapi/blob/main/checkout-sequence-diagram.png)