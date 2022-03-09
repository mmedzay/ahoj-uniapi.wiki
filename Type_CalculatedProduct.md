# Dátový typ: CalculatedProduct
____

**CalculatedProduct** Vypočítaný finančný produkt 

Objekt obsahuje nasledujúce vypočítané parametre finančného produktu:
#### Parametre

| Názov           |          Dátový typ           | Popis           |
|-----------------|:-----------------------------:|:----------------|
| amount |           `number`            | Výška úveru v € |
| totalAmount |           `number`            | 	Celková čiastka v €   |
| totalCosts |           `number`            | Celkové náklady v €   |
| depositAmount |           `number`            | Výška akontácie v €  |
| instalmentCount |           `number`            | Počet mesačných splátok  |
| instalment.amount |           `number`            | Výška mesačnej splátky v €   |
| lastInstalment.amount |           `number`            | Výška poslednej mesačnej splátky v €   |
| interest |           `number`            | 	Ročná úroková sadzba v % (v desatinnom vyjadrení 0.1 = 10%)     |
| rpmn |           `number`            | RPMN v % (v desatinnom vyjadrení 0.1 = 10%)     |
| promotion |           Objekt [Promotion](Type_Promotion)             | Údaje produktovej akcie (objekt)   |
| firstInstalmentDate |           `string`            | dátum prvej splátky   |
| finalMaturityDate |           `string`            | dátum splatenia úveru   |

#### Príklad

```json
{
    "amount": 210,
    "depositAmount": 0,
    "depositPercent": 0.0000,
    "instalmentCount": 3,
    "promotion": {
        "code": "SP_SPLIT_IT",
        "name": "Kúp teraz, zaplať v 3 platbách",
        "description": "Nakúp teraz, zaplať v 3 bezúročných platbách",
        "instalmentIntervalDays": 15,
        "minGoodsPrice": 50.0,
        "minGoodsItemPrice": 20.0,
        "maxGoodsPrice": 300.0,
        "maxGoodsPriceProspect": 300.0,
        "productType": {
            "code": "GOODS_SPLIT_PAYMENT",
            "name": "Rozlož to",
            "instalmentDayOfMonth": 20
        }
    },
    "goods": [
        {
            "price": 200,
            "totalPrice": 200
        }
    ],
    "instalment": {
        "amount": 70.00,
        "amountWithInsurance": 70.00,
        "insuranceAmount": 0
    },
    "goodsDeliveryCosts": 10,
    "averageRpmn": 0,
    "interest": 0.0000,
    "maxReward": 0,
    "reward": 0.0000,
    "rpmn": 0.0000,
    "totalAmount": 210.00,
    "totalAmountWithInsurance": 210.00,
    "totalCosts": 0.00
}
```




