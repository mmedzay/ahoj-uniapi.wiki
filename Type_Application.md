# Dátový typ: Application

Reprezentácia žiadosti o úver s plnou sadou údajov určenou pre rozhranie aplikačnej služby.

#### Parametre

| Názov               | Dátový typ | Popis             |
|---------------------|:----------:|:------------------|
| businessPlace              |  `string `  | Kód predajného miesta podľa Ahoj konvencie.             |
| contractNumber |  `string `  | Číslo zmluvy resp. žiadosti, v skoršej fáze spracovania. |
| orderNumber     |  `string `  | Číslo eshop objednávky.    |
| product              |  `Product`  | Trieda reprezentuje základné údaje finančného produktu. Ide primárne o vstupné údaje potrebné pre výpočet ďalších parametrov produktu. Obsahuje aj vypočítané údaje úveru (výška splátky, počet splátok..), predmet financovania (tovary, služby, doprava) a vybrané údaje klienta.            |
| state              |  `ContractState `  | Vymenovaný zoznam stavov žiadostí.          |
| salesChannel              |  `string `  | Default hodnota = 'ESHOP'         |
| notificationCallbackUrl              |  `string `  | URL adresa notifikačného endpointu na strane partnera/predajne určená na notifikáciu pri zmene stavov žiadosti.          |
