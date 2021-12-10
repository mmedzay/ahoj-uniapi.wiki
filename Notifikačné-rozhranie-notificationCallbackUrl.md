Notifikácie zasielané zo strany Ahoj API sa týkajú zmeny stavu žiadosti. Notifikácie sú realizované volaním notificationCallbackUrl odkazu, ktorý je definovaný pri inicializácii Ahoj UNI API rozhrania. Technicky je nevyhnutné aby integrátor
implementoval notifikačné rozhranie ako REST službu na uvedenom endpointe (notificationCallbackUrl), ktorá je volaná cez POST metódu. Vstupné parametre budú posielané v JSON formáte v body HTTP POST volania. 

| Názov  | Popis | Povinný |
|:-------|:------|:------|
| contractNumber  | pridelené číslo žiadosti/budúcej zmluvy (string) |  Áno |
| orderNumber  | číslo objednávky E-shopu (string) |  Áno |
| businessPlace  | identifikátor E-shopu v rámci služieb produktov Ahoj platby pridelený v priebehu integrácie E-shopu (string) |  Áno |
| contractNumber  | notifikovaný stav žiadosti (nadobúda hodnotu z Pluginu notifikácií uvedených nižšie) |  Áno |

Zoznam notifikácií:

| Názov  | Popis |  Ukončenie procesu | Akcia integrátora |
|:-------|:------|:------|:------|
| REJECTED  | žiadosť zamietnutá na základe interných procesov Poskytovateľa – proces Pluginu končí v tomto stave. V prípade zamietnutia žiadosti bude zároveň E-shop partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj | áno | Ponuka iného spôsobu platby klientovi |
| SIGNED  | žiadosť bola podpísaná klientom a zároveň bude Eshop partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Expedovať tovar |
| CANCELLED  | žiadosť bola zrušená. V prípade zrušenia žiadosti bude zároveň E-shop partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Ponuka iného spôsobu platby klientovi |
| DELETED  | žiadosť zmazaná na základe interných procesov Poskytovateľa - proces Pluginu končí v tomto stave a zároveň bude E-shop partnerovi zaslaná emailová notifikácia o tejto skutočnosti, ak má aktivované zasielanie notifikácií v Ahoj. | áno | Ponuka iného spôsobu platby klientovi |



Výstupné parametre metódy: N/A
Metóda neposkytuje žiadne výstupné parametre. Potvrdenie prijatia notifikácie je technicky realizované odoslaním HTTP kódu 200.