Na odoslanie žiadosti zo strany integrátora pre zaplatenie tovaru z objednávky
prostredníctvom služby Ahoj platby je nutné vykonať nasledujúci postup krokov:

#### Na strane servera (server-side):
1. Po vytvorení objednávky Zákazníkom integrátor validuje vstupy neskôr použité pre volanie metódy [/application](Ahoj-API-Endpointy#Application). _Určenie momentu volania nasledovných metód je ponechané na zvážení integrátora (napr. stlačenie tlačidla - Dokončiť nákup s povinnosťou platby)_.
1. Realizovanie volania API Ahoj metódy [/application](Ahoj-API-Endpointy#Application) so vstupmi z objednávky, ktorá vytvorí žiadosť  pre zaplatenie tovaru prostredníctvom produktov Ahoj platby. 
1. Realizovanie volania API Ahoj metódy [/application/{applicationInfo.contractNumber}/application-url](Ahoj-API-Endpointy#Application-url). Kde vstupom je výsledok predošlého volania - `ApplicationInfo.contractNumber` (pridelené číslo žiadosti/budúcej zmluvy)  Súčasťou výstupných parametrov volania [/application/{applicationInfo.contractNumber}/application-url](Ahoj-API-Endpointy#Application-url) je `applicationUrl` - URL odkaz, prostredníctvom ktorého sa zobrazuje iframe s obrazovkou obsahujúcou formulár žiadosti o úver s predvyplnenými fakturačnými údajmi Zákazníka z objednávky uskutočnenej na strane integrátora.

#### Na strane klienta (client-side):
4. [Inicializáciu JavaScript objektu Ahoj](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania#inštalácia-a-inicializácia-ahojjs)
5. Realizovanie volania metódy [Ahoj.openApplicationIframe](openApplicationIframe), ktorej vstupom je parameter `applicationUrl` z predošlého volania. Metóda vykreslí iframe s obrazovkou obsahujúcou formulár. Zákazník v závislosti od toho ako skončí proces poskytnutia služby Ahoj platby, buď pokračuje ďalej v kontexte stránky obchodného miesta, alebo bude presmerovaný na príslušnú stránku obchodného miesta
definovanú vo vstupných parametroch metódy [/application-url](Ahoj-API-Endpointy#Application-url) (completionUrl alebo terminationUrl).


#### Sekvenčný diagram zobrazenia platobných metód, vytvorenia objednávky a Ahoj žiadosti:
![](https://github.com/mmedzay/ahoj-uniapi/blob/main/checkout-sequence-diagram.png)


#### Ukážka shoppingového formulára žiadosti o úver - zobrazí sa po volaní openApplicationIframe:
![](https://github.com/mmedzay/ahoj-uniapi/blob/main/ahoj.shopping-form.png)