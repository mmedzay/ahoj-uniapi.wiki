Notifikácie zasielané zo strany Ahoj API sa týkajú zmeny stavu žiadosti. Notifikácie sú realizované volaním notificationCallbackUrl odkazu, ktorý je definovaný pri volaní metódy [/application](Ahoj-API-Endpointy#Application) Ahoj UNI API rozhrania. Technicky je nevyhnutné aby integrátor
implementoval notifikačné rozhranie ako REST službu na uvedenom endpointe (notificationCallbackUrl), ktorá je volaná cez POST metódu. Vstupné parametre budú posielané v JSON formáte v body HTTP POST volania. 

**Overenie autenticity volania**

Volanie notificationCallback je zabezpečené formou bezpečnostného podpisu pridaného do jeho hlavičky formou parametra x-signature. 

Hodnotu parametra x-signature hlavičky predmetného volania je potrebné overiť na strane integrátora voči ním lokálne vypočítanej sign hodnote v zmysle nasledovného algoritmu: 

1. Vytvorenie základu podpisu spojením hodnôt podpisovaných údajov orderNumber + contractNumber + state z notificationCallback volania, 
1. zo základu popisu sa vytvorí HASH algoritmom SHA1, 
1. prvých 8 bajtov predmetného HASHu sa zašifruje algoritmom DES (špecifikácia 3DES/ECB/NoPadding) s použitím prideleného autorizačného kľúča  obchodnému miestu (API_KEY), čím vznikne binárny podpis, 
1. transformáciou binárneho podpisu do zápisu v hexadecimálnej podobe vznikne cieľový 16 znakový podpis - sign. 

Pre potvrdenie autenticity volania sa hodnota x-signature hlavičky predmetného volania musí zhodovať s uvedeným spôsobom vypočítanou sign hodnotou. 

#### Príklad programového zápisu algoritmu v jazyku PHP: 

```php
// podpisové údaje 

$orderNumber='123'; 

$contractNumber='2111003513'; 

$state='SIGNED'; 

// autorizačný kľuč obchodného miesta 

$key='1111111111aaaaaaaaaa2222'; 

// výpočet bezpečnostného podpisu 

$base = $orderNumber . $contractNumber . $state; 

$hash = sha1($base); 

$cm = mcrypt_module_open(MCRYPT_3DES, '', 'ecb', ''); 

mcrypt_generic_init($cm, $key, 'wxyz6789'); 

$binary_sign = mcrypt_generic($cm, substr($hash, 0, 8)); 

mcrypt_generic_deinit($cm); 

$sign = StrToUpper(bin2hex($binary_sign)) 

```

#### Príklad programového zápisu algoritmu v jazyku Java: 

```java

// metóda na generovanie bezpečnostného podpisu

public static String generateSignature(String key, String[] fields) {

    StringBuffer base = new StringBuffer();

    for (int i = 0; i < fields.length; i++) {

        base.append(fields[i]);

    }

    String hash = String.valueOf(Hex.encodeHex(generateSha1(base.toString().getBytes()))).substring(0, 8);

    try {

        Cipher cipher = Cipher.getInstance("DESede/ECB/NoPadding");

        cipher.init(Cipher.ENCRYPT_MODE, SecretKeyFactory.getInstance("DESede").generateSecret(new DESedeKeySpec(generateKey(key))));

        return String.valueOf(Hex.encodeHex(cipher.doFinal(hash.getBytes()), false));

    } catch (Exception e) {

        logger.error("generateSignature() failed.", e);

    }

    return null;

}

// príklad volania metódy

String signature = generateSignature("1111111111aaaaaaaaaa2222", new String[] {url.getOrderNumber(), url.getContractNumber(), url.getState()});

```

#### Parametre volania

| Názov  | Popis | Vždy mapovaný |
|:-------|:------|:------|
| contractNumber  | pridelené číslo žiadosti/budúcej zmluvy (string) |  Áno |
| orderNumber  | číslo objednávky z obchodného miesta (string) |  Áno |
| businessPlace  | identifikátor obchodného miesta v rámci služieb produktov Ahoj platby pridelený v priebehu integrácie (string) |  Áno |
| state  | notifikovaný stav žiadosti (string) |  Áno |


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