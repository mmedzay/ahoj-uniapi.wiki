Na odoslanie žiadosti zo strany integrátora pre zaplatenie tovaru z objednávky
prostredníctvom služby Ahoj platby je nutné vykonať nasledujúci postup krokov:
* [Inicializáciu JavaScript objektu Ahoj](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania#inštalácia-a-inicializácia-ahojjs)
* Po vytvorení objednávky Zákazníkom integrátor validuje vstupy neskôr použité pre volanie metódy [/application](Ahoj-API-Endpointy#Application). Určenie momentu volania nasledovných metód je ponechané na zvážení integrátora (napr. stlačenie tlačidla - Dokončiť nákup s povinnosťou platby).
* Integrátor zavolá API Ahoj metódu [/application](Ahoj-API-Endpointy#Application) so vstupmi z objednávky doplnené o konfiguračné údaje potrebné pre spracovanie požiadavky na strane API Ahoj. 
* Integrátor zavolá API Ahoj metódu [/application/{applicationInfo.contractNumber}/application-url](Ahoj-API-Endpointy#Application-url). Kde na vstupe vloží výsledok predošlého volania - `ApplicationInfo.contractNumber` (pridelené číslo žiadosti/budúcej zmluvy)  Súčasťou výstupných parametrov volania [/application/{applicationInfo.contractNumber}/application-url](Ahoj-API-Endpointy#Application-url) je `applicationUrl` - URL odkaz, prostredníctvom ktorého sa zobrazuje iframe s obrazovkou obsahujúcou formulár žiadosti o úver s predvyplnenými fakturačnými údajmi Zákazníka z objednávky uskutočnenej na strane integrátora.
* Integrátor realizuje volanie metódy [Ahoj.openApplicationIframe](openApplicationIframe), ktorá ako vstup použije parameter `applicationUrl` z predošlého volania. Metóda vykreslí iframe s obrazovkou obsahujúcou formulár. Zákazník v závislosti od toho ako skončí proces poskytnutia služby Ahoj platby, buď pokračuje ďalej v kontexte stránky integrátora, alebo bude presmerovaný na príslušnú stránku integrátora
definovanú vo vstupných parametroch metódy [/application-url](Ahoj-API-Endpointy#Application-url) (completionUrl alebo terminationUrl).


#### Sekvenčný diagram zobrazenia platobných metód, vytvorenia objednávky a Ahoj žiadosti:
![](https://github.com/mmedzay/ahoj-uniapi/blob/main/checkout-sequence-diagram.png)


#### Ukážka shoppingového formulára žiadosti o úver - zobrazí sa po volaní openApplicationIframe:
![](https://github.com/mmedzay/ahoj-uniapi/blob/main/ahoj.shopping-form.png)