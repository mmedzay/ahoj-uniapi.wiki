Notifikácie zasielané zo strany Ahoj API sa týkajú zmeny stavu žiadosti. Notifikácie sú realizované volaním notificationCallbackUrl odkazu, ktorý je definovaný pri volaní metódy [/application](Ahoj-API-Endpointy#Application) Ahoj UNI API rozhrania. Technicky je nevyhnutné aby integrátor
implementoval notifikačné rozhranie ako REST službu na uvedenom endpointe (notificationCallbackUrl), ktorá je volaná cez POST metódu. Vstupné parametre budú posielané v JSON formáte v body HTTP POST volania. 

| Názov  | Popis | Vždy mapovaný |
|:-------|:------|:------|
| contractNumber  | pridelené číslo žiadosti/budúcej zmluvy (string) |  Áno |
| orderNumber  | číslo objednávky z obchodného miesta (string) |  Áno |
| businessPlace  | identifikátor obchodného miesta v rámci služieb produktov Ahoj platby pridelený v priebehu integrácie (string) |  Áno |
| contractState  | notifikovaný stav žiadosti |  Áno |

Zoznam notifikácií:

| Hodnota `contractState`  | Popis |  Ukončenie procesu | Akcia integrátora |
|:-------|:------|:------|:------|
| REJECTED  | žiadosť zamietnutá na základe interných procesov Poskytovateľa. V prípade zamietnutia žiadosti bude zároveň integrujúcemu sa  partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj | áno | Ponuka iného spôsobu platby klientovi |
| SIGNED  | žiadosť bola podpísaná klientom a zároveň bude integrujúcemu sa partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Expedovať tovar |
| CANCELLED  | žiadosť bola zrušená. V prípade zrušenia žiadosti bude zároveň integrujúcemu sa partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Ponuka iného spôsobu platby klientovi |
| DELETED  | žiadosť zmazaná na základe interných procesov Poskytovateľa. Zároveň bude integrujúcemu sa  partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Ponuka iného spôsobu platby klientovi |



Výstupné parametre metódy: N/A
Metóda neposkytuje žiadne výstupné parametre. Potvrdenie prijatia notifikácie je technicky realizované odoslaním HTTP kódu 200.