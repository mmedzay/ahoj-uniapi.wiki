### Payment-methods
`[GET] /eshop/{businessPlace}/product/payment-methods`

Metóda sa volá pri inicializácii Ahoj.js JavaScript knižnice. Volanie metódy vráti zoznam platobných metód dostupných pre E-shop. Výstupný objekt obsahuje parametre služby ktoré definujú obchodné podmienky.

#### Vstupné parametre

| Názov | Typ | Popis | Povinný |
|:-------|:---------:|:------|:------|
| API_KEY  | header | Autorizačný kľúč predajného miesta   |  Áno |
| businessPlace | path | Identifikátor pre predajné miesto služby KTZo30d | Áno |


#### Návratová hodnota
Array of [`PaymentMethod`]: Objekt reprezentuje platobnú metódu dostupnú pre E-shop v rámci KTZo30d.



#### Príklad volania:

```
GET /eshop/TEST_SHOP/product/payment-methods
Content-Type: */*
Accept: application/json
API_KEY: example123apikey
```


#### Príklad návratovej hodnoty:

```json
[
  {
    "code": "DEFERRED_PAYMENT",
    "name": "Odlož.to",
    "title": "Ahoj - platba o 30 dní bez navýšenia",
    "promotions": [
      {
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
      }
    ]
  },
  {
    "code": "SPLIT_PAYMENT",
    "name": "Rozlož.to",
    "title": "Ahoj - v 3 platbách bez navýšenia",
    "promotions": [
      {
        "code": "SP_SPLIT_IT",
        "name": "rozlož to",
        "description": "3 bezúročné platby",
        "instalmentIntervalDays": 1,
        "minGoodsPrice": 50.0,
        "minGoodsItemPrice": 20.0,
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
          "from": 3,
          "to": 3,
          "step": 1
        },
        "loanAmount": {
          "from": 20.0,
          "to": 350.0
        },
        "productType": {
          "code": "GOODS_SPLIT_PAYMENT",
          "name": "Rozlož to",
          "instalmentDayOfMonth": 20
        }
      }
    ]
  }
]
```
Detailný opis metódy nájdete v [API dokumentácii](/).


<a name="api-calculation"></a>
### Calculation
`[POST] /eshop/{businessPlace}/calculation`

Metóda slúži na výpočet plnej sady finančných parametrov pôžičky na základe zvolených vstupných parametrov. Používa sa pre zobrazenie splátok metódy RT.
#### Vstupné parametre

| Názov | Typ | Popis | Povinný |
|:-------:|:---------:|:------|:------|
| API_KEY  | header | Autorizačný kľúč predajného miesta   |  Áno |
| businessPlace | path | Identifikátor pre predajné miesto služby KTZo30d | Áno |

#### Telo volania

| Typ | Objekt | Popis |  
|:-------:|:---------:|:------|
| application/json  | `Product` | Vstupné parametre pre výpočet parametrov pôžičky  | 


#### Návratová hodnota
Array of [`CalculatedProduct`]: Objekt reprezentuje finančné parametre pre produkty na vstupe.



#### Príklad volania:

```
POST /eshop/TEST_SHOP/calculation
Content-Type: application/json
Accept: application/json
API_KEY: example123apikey
```


```json        
{
  {
  "depositAmount" : 0,
  "instalmentCount" : 3,
  "promotion" : {
    "code" : "SP_SPLIT_IT"
  },
  "goods" : [ {
    "price" : 1000
  } ]
}
}
```

#### Príklad návratovej hodnoty:

```json
[
  {
    "amount": 70.89,
    "depositAmount": 0,
    "depositPercent": 0,
    "instalmentCount": 3,
    "promotion": {
      "code": "SP_SPLIT_IT",
      "name": "rozlož to",
      "description": "3 bezúročné platby",
      "instalmentIntervalDays": 1,
      "minGoodsPrice": 50,
      "minGoodsItemPrice": 20,
      "maxGoodsPrice": 300,
      "maxGoodsPriceProspect": 300,
      "productType": {
        "code": "GOODS_SPLIT_PAYMENT",
        "name": "Rozlož to",
        "instalmentDayOfMonth": 20
      }
    },
    "goods": [
      {
        "price": 70.89,
        "totalPrice": 70.89
      }
    ],
    "instalment": {
      "amount": 23.63,
      "amountWithInsurance": 23.63,
      "insuranceAmount": 0
    },
    "averageRpmn": 0,
    "interest": 0,
    "maxReward": 0,
    "reward": 0,
    "rpmn": 0,
    "totalAmount": 70.89,
    "totalAmountWithInsurance": 70.89,
    "totalCosts": 0
  }
]
```
Detailný opis metódy nájdete v [API dokumentácii](/).


### Aplication
`[POST] /eshop/application`

Vytvorenie žiadosti podľa vyplnených údajov na vstupe metódy. Vracia skrátené info o identifikácii a stave žiadosti.

#### Vstupné parametre

| Názov | Typ | Popis | Povinný |
|:-------:|:---------:|:------|:------|
| API_KEY  | header | Autorizačný kľúč predajného miesta   |  Áno |
| businessPlace | path | Identifikátor pre predajné miesto služby KTZo30d | Áno |

#### Telo volania

| Typ | Objekt | Popis |  
|:-------:|:---------:|:------|
| application/json  | `Product` | Vstupné parametre pre výpočet parametrov pôžičky  | 


#### Návratová hodnota
Array of [`CalculatedProduct`]: Objekt reprezentuje finančné parametre pre produkty na vstupe.



#### Príklad volania:

```
POST /eshop/application
Content-Type: application/json
Accept: application/json
API_KEY: example123apikey
```


```json        
{
  "product": {
    "promotion": {
      "code": "DP_DEFER_IT",
      "name": "Zaplať o 30 dní",
      "description": "Nakúp teraz, splať o 30 dní",
      "instalmentIntervalDays": 30,
      "minGoodsPrice": 10,
      "minGoodsItemPrice": 2,
      "maxGoodsPrice": 300,
      "maxGoodsPriceProspect": 300,
      "deposit": {
        "from": 0,
        "to": 0,
        "step": 0
      },
      "depositPercent": {
        "from": 0,
        "to": 0,
        "step": 0
      },
      "instalmentCount": {
        "from": 1,
        "to": 1,
        "step": 1
      },
      "loanAmount": {
        "from": 10,
        "to": 350
      },
      "productType": {
        "code": "GOODS_DEFERRED_PAYMENT",
        "name": "Kúp teraz, zaplať neskôr"
      }
    },
    "goods": [
      {
        "id": "5",
        "name": "Incredible Steel Towels",
        "count": "1",
        "price": "24.31",
        "additionalServices": []
      }
    ],
    "goodsDeliveryAddress": {
      "city": "Bratislava",
      "country": {
        "code": "SK",
        "name": "Slovakia"
      },
      "name": "Home",
      "referenceNumber": "123/45",
      "registerNumber": "1",
      "street": "Bottova",
      "zipCode": "81109"
    },
    "goodsDeliveryCosts": 123.45,
    "goodsDeliveryTypeText": "local_pickup"
  },
  "customer": {
    "contactInfo": {
      "email": "example@example.com",
      "mobile": "421912345678"
    },
    "firstName": "Test",
    "lastName": "Customer",
    "permanentAddress": {
      "city": "Bratislava",
      "country": {
        "code": "SK",
        "name": "Slovakia"
      },
      "name": "Home",
      "referenceNumber": "123/45",
      "registerNumber": "1",
      "street": "Bottova",
      "zipCode": "81109"
    }
  },
  "businessPlace": "TEST_ESHOP",
  "allowedProducts": [
    {
      "code": "DP_DEFER_IT",
      "name": "Zaplať o 30 dní",
      "description": "Nakúp teraz, splať o 30 dní",
      "instalmentIntervalDays": 30,
      "minGoodsPrice": 10,
      "minGoodsItemPrice": 2,
      "maxGoodsPrice": 300,
      "maxGoodsPriceProspect": 300,
      "deposit": {
        "from": 0,
        "to": 0,
        "step": 0
      },
      "depositPercent": {
        "from": 0,
        "to": 0,
        "step": 0
      },
      "instalmentCount": {
        "from": 1,
        "to": 1,
        "step": 1
      },
      "loanAmount": {
        "from": 10,
        "to": 350
      },
      "productType": {
        "code": "GOODS_DEFERRED_PAYMENT",
        "name": "Kúp teraz, zaplať neskôr"
      }
    }
  ],
  "completionUrl": "/",
  "terminationUrl": "/",
  "eshopRegisteredCustomer": false,
  "orderNumber": "e5873cef-fbc7-4d47-a0ca-9dd86b875a6e",
  "notificationCallbackUrl": "/",
  "salesChannel": "ESHOP",
  "state": "DRAFT",
  "eshopWeb": "TEST_ESHOP"
}
```

#### Príklad návratovej hodnoty:

```json

```
Detailný opis metódy nájdete v [API dokumentácii](/).