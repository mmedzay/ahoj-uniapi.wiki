# Dátový typ: PaymentMethod
____

**PaymentMethod** slúži na zapúzdrenie informácií o platobnej metóde.

#### Príklad
```json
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
        ],
        "description": "- bez úrokov a poplatkov\n- na nákup od ${minGoodsPrice} € do ${maxGoodsPrice} €\n- mesačné platby\n\n<#if productsCount != 0>\n${instalment.amount} € - zaplatíš na ${instalmentIntervalDays}. deň po prevzatí tovaru\n${instalment.amount} € - zaplatíš k ${productType.instalmentDayOfMonth}. dňu nasledujúceho mesiaca\n<#if lastInstalment??>${lastInstalment.amount}<#else>${instalment.amount}</#if> € - zaplatíš k ${productType.instalmentDayOfMonth}. dňu ďalšieho mesiaca\n</#if>\nPo odoslaní objednávky ťa presmerujeme na Ahoj, kde\nprejdeš rýchlym overením a podpíšeš zmluvu online.\n\nChcem využiť službu Zaplatiť v ${instalmentCountFrom} splátkach bez navýšenia, ktorú\nposkytuje Ahoj, a. s.",
        "descriptionHtml": "<div class=\"ahojpay-description-SP_SPLIT_IT\">\n<div id=\"payment-info\" class=\"payment-info\">\n<ul class=\"payment-info__list\"><li>bez úrokov a poplatkov</li>\n<li>na nákup od ${minGoodsPrice} € do ${maxGoodsPrice} €</li>\n<li>mesačné platby</li></ul>\n<#if productsCount != 0><ul class=\"payment-info__ammount-payment\"><li><span>1</span><strong>${instalment.amount}&nbsp;€</strong><small>Zaplatíš na ${instalmentIntervalDays}. deň po prevzatí tovaru</small></li>\n<li><span>2</span><strong>${instalment.amount}&nbsp;€</strong><small>Zaplatíš k ${productType.instalmentDayOfMonth}. dňu nasledujúceho mesiaca</small></li>\n<li><span>3</span><strong><#if lastInstalment??>${lastInstalment.amount}<#else>${instalment.amount}</#if> &nbsp;€</strong><small>Zaplatíš k ${productType.instalmentDayOfMonth}. dňu ďalšieho mesiaca</small></li></ul></#if>\n<p class=\"payment-info__description\">Po odoslaní objednávky ťa presmerujeme na Ahoj, kde <br> prejdeš rýchlym overením a podpíšeš zmluvu online.</p>\n<p class=\"payment-info__additional-info\">Chcem využiť službu Zaplatiť v ${instalmentCountFrom} splátkach bez navýšenia, ktorú <br> poskytuje Ahoj, a. s. <a href=\"https://ahoj.shopping/podmienky-3platby\" target=\"_blank\">Viac informácií.</a></p></div></div>"
    }
```

#### Parametre

| Názov                   | Dátový typ                                  | Popis                         |
|-------------------------|---------------------------------------------|-------------------------------|
| `code` | `string`                                    | Kód platobnej metódy       |
| `name`     | `string`    | Názov platobnej metódy |
| `title`     | `string`    | Nadpis platobnej metódy zobrazovaný v eshop košíku |
| `promotions`     | Array of [Promotion](Type_Promotion)  | Zoznam všetkých produktov/akcií platobnej metódy |
| `description`     | `string`  | Jednoduchý textový popis platobnej metódy |
| `descriptionHtml`     | `string`  | Formátovaný - HTML popis platobnej metódy |
