Notifikácie zasielané zo strany Ahoj API sa týkajú zmeny stavu žiadosti. Notifikácie sú realizované volaním notificationCallbackUrl odkazu, ktorý je definovaný pri volaní metódy [/application](Ahoj-API-Endpointy#Application) Ahoj UNI API rozhrania. Technicky je nevyhnutné aby integrátor
implementoval notifikačné rozhranie ako REST službu na uvedenom endpointe (notificationCallbackUrl), ktorá je volaná cez POST metódu. Vstupné parametre budú posielané v JSON formáte v body HTTP POST volania. 

| Názov  | Popis | Vždy mapovaný |
|:-------|:------|:------|
| contractNumber  | pridelené číslo žiadosti/budúcej zmluvy (string) |  Áno |
| orderNumber  | číslo objednávky z obchodného miesta (string) |  Áno |
| businessPlace  | identifikátor obchodného miesta v rámci služieb produktov Ahoj platby pridelený v priebehu integrácie (string) |  Áno |
| state  | notifikovaný stav žiadosti |  Áno |


#### Príklad tela volania zo strany Ahoj UNI API:
```json
{
    "businessPlace": "TEST_ESHOP",
    "contractNumber": "2203000028",
    "orderNumber": "6691703e-74b2-4b5e-9619-38d81931d7af",
    "product": {
        "amount": 42.0,
        "depositAmount": 0,
        "depositPercent": 0.0000,
        "instalmentCount": 1,
        "promotion": {
            "code": "DP_DEFER_IT",
            "name": "Zaplať o 30 dní",
            "description": "Nakúp teraz, splať o 30 dní",
            "instalmentIntervalDays": 30,
            "minGoodsPrice": 10.0,
            "minGoodsItemPrice": 2.0,
            "maxGoodsPrice": 300.0,
            "maxGoodsPriceProspect": 300.0,
            "deposit": {
                "from": 0.0,
                "to": 0.0,
                "step": 0.0
            },
            "depositPercent": {
                "from": 0.0,
                "to": 0.0,
                "step": 0.0
            },
            "instalmentCount": {
                "from": 1,
                "to": 1,
                "step": 1
            },
            "loanAmount": {
                "from": 10.0,
                "to": 350.0
            },
            "productType": {
                "code": "GOODS_DEFERRED_PAYMENT",
                "name": "Kúp teraz, zaplať neskôr"
            }
        },
        "goods": [
            {
                "name": "Rustic Steel Car",
                "price": 10.5,
                "totalPrice": 42.0,
                "id": "2",
                "count": 4,
                "displayValue": "Rustic Steel Car"
            }
        ],
        "instalment": {
            "amount": 42.00,
            "amountWithInsurance": 42.00,
            "insuranceAmount": 0
        },
        "goodsDeliveryCosts": 0,
        "goodsDeliveryAddress": {
            "name": "Home",
            "city": "Senica",
            "referenceNumber": "56",
            "registerNumber": "1234",
            "street": "Hviezdoslavova",
            "zipCode": "90501",
            "country": {
                "code": "SK",
                "name": "Slovenská republika"
            }
        },
        "goodsDeliveryTypeText": "local_pickup"
    },
    "state": "DRAFT",
    "customer": {
        "firstName": "John",
        "lastName": "Doe",
        "contactInfo": {
            "email": "dev1638366509@ahoj.shopping",
            "mobile": "421 123 456 789"
        },
        "permanentAddress": {
            "city": "Bratislava",
            "referenceNumber": "56",
            "registerNumber": "12345",
            "street": "Hviezdoslavova",
            "zipCode": "81103",
            "country": {
                "code": "SK",
                "name": "Slovenská republika"
            }
        }
    }
}
```

Zoznam notifikácií:

| Hodnota `contractState`  | Popis |  Ukončenie procesu | Akcia integrátora |
|:-------|:------|:------|:------|
| DRAFT  | Rozpracovaná - Spracováva sa Ahoj platba | nie | Počkať na dokončenie procesu poskytnutia Ahoj platby klientovi |
| SENT  | Odoslaná - Spracováva sa Ahoj platba | nie | Počkať na dokončenie procesu poskytnutia Ahoj platby klientovi |
| APPROVED  | Schválená žiadosť - Spracováva sa Ahoj platba (klientom ešte nepodpísaná zmluva o úvere) | nie |  Počkať na dokončenie procesu poskytnutia Ahoj platby klientovi (tovar nie je možné ešte expedovať) |
| REJECTED  | Zamietnutá - Ahoj platba  | áno | Ponuka iného spôsobu platby klientovi |
| DELETED  | Zmazaná - Ahoj platba | áno | Ponuka iného spôsobu platby klientovi |
| CANCELLED  | Zrušená - Ahoj platba | áno | Ponuka iného spôsobu platby klientovi |
| SIGNED  | Podpísaná - Potvrdená Ahoj platba | áno | Expedovať tovar |




Výstupné parametre metódy: N/A
Metóda neposkytuje žiadne výstupné parametre. Potvrdenie prijatia notifikácie je technicky realizované odoslaním HTTP kódu 200.Predmetné volanie sa realizuje iba raz - neopakuje sa. 