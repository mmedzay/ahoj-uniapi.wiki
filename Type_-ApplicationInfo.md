# Dátový typ: ApplicationInfo

Skrátené vybrané informácie o žiadosti.
____

#### Príklad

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

#### Parametre

| Názov          |    Dátový typ    | Popis                                                                                                                                                   |
| -------------- | :--------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| businessPlace  |    `string `     | Kód predajného miesta podľa Ahoj konvencie.                                                                                                             |
| contractNumber |    `string `     | Číslo zmluvy resp. žiadosti, v skoršej fáze spracovania.                                                                                                |
| orderNumber    |    `string `     | Číslo eshop objednávky.                                                                                                                                 |
| product        |    `Product`     | Obsahuje produktové nastavenia akcie, vypočítané parametre úveru (výška splátky, počet splátok, ...), predmet financovania (tovary, služby, doručenie). |
| state          | `ContractState ` | Vymenovaný zoznam stavovzmluvy resp. žiadosti, v skoršej fáze spracovania žiadostí .                                                                    |
| customer       |    `Customer`    | Obsahuje vybrané údaje (osobné, kontaktné, adresné, ...) klienta.                                                                                       |

| Hodnota `contractState` | Popis                                                                                    | Ukončenie procesu | Akcia integrátora                                                                                  |
| :---------------------- | :--------------------------------------------------------------------------------------- | :---------------- | :------------------------------------------------------------------------------------------------- |
| DRAFT                   | Rozpracovaná - Spracováva sa Ahoj platba                                                 | Nie               | Počkať na dokončenie procesu poskytnutia Ahoj platby klientovi                                     |
| SENT                    | Odoslaná - Spracováva sa Ahoj platba                                                     | Nie               | Počkať na dokončenie procesu poskytnutia Ahoj platby klientovi                                     |
| APPROVED                | Schválená žiadosť - Spracováva sa Ahoj platba (klientom ešte nepodpísaná zmluva o úvere) | Nie               | Počkať na dokončenie procesu poskytnutia Ahoj platby klientovi (tovar nie je možné ešte expedovať) |
| REJECTED                | Zamietnutá - Ahoj platba                                                                 | Áno               | Ponuka iného spôsobu platby klientovi                                                              |
| DELETED                 | Zmazaná - Ahoj platba                                                                    | Áno               | Ponuka iného spôsobu platby klientovi                                                              |
| CANCELLED               | Zrušená - Ahoj platba                                                                    | Áno               | Ponuka iného spôsobu platby klientovi                                                              |
| SIGNED                  | Podpísaná - Potvrdená Ahoj platba                                                        | Áno               | Expedovať tovar                                                                                    |


