# Sprievodca integráciou Ahoj UNI API rozhrania
Tento dokument slúži ako podklad pre platformovo nezávislú integráciu registrovaných partnerov spoločnosti Ahoj, a.s., ktorí prevádzkujú obchodné miesto.

## Definícia pojmov a skratiek ##
| Skratka | Popis |
|:-------:|:---------|
| Poskytovateľ  | Poskytovateľ je spoločnosť Ahoj, a.s., ktorá prevádzkuje Ahoj platby a zabezpečuje financovanie klientov pre spolupracujúce e-shopy. | 
| Ahoj platby “Kúp teraz, zaplať neskôr”  | Portfólio odložených bezúročných platieb v Ahoj nazývaných „Kúp teraz, zaplať neskôr“, kde klient platí až po doručení tovaru podľa toho, aký produkt si zvolí. | 
| Ahoj platby „o 30 dní bez navýšenia“  |  Jeden z produktov portfólia | 
| Ahoj platby „v 3 platbách bez navýšenia“  |  Jeden z produktov portfólia | 
| API Ahoj  | Application Programming Interface – aplikačné programové REST rozhranie back-endových služieb Ahoj|
| Integrátor  | Prevádzkovateľ e-shopu, alebo IT firma, ktorá realizuje integráciu s Ahoj UNI API rozhraním |
| Klient / Zákazník  | Osoba, ktorá pri nakúpe v e-shope využila Ahoj platbu |
| Obchodné miesto | E-shop, ktorý ponúka na svojom webe Ahoj platby |
| Ahoj.js  | Ahoj JavaScript-ová knižnica |

Pod integráciou Ahoj UNI API rozhrania rozumieme definovanie technických prostriedkov na výmenu informácií medzi Ahoj API, Ahoj.js knižnicou a obchodným miestom za účelom realizácie poskytnutia služby Ahoj platby “Kúp teraz, zaplať neskôr”. Technicky je integrácia realizovaná kombináciou volaní na API Ahoj a použitím JavaScript knižnice Ahoj.js na client site strane integrátora.


## Obsah:
1. [Úvod](home)
1. [Inštalácia a inicializácia](Inštalácia-a-inicializácia-Ahoj-UNI-API-rozhrania)
1. [Zobrazenie produktového banneru](Zobrazenie-produktového-banneru)
1. [Zobrazenie platobných metód](Zobrazenie-platobných-metód)
1. [Vytvorenie objednávky a Ahoj žiadosti](Vytvorenie-objednávky-a-Ahoj-žiadosti)
1. [Notifikačné rozhranie notificationCallbackUrl](Notifikačné-rozhranie-notificationCallbackUrl)
1. [Získanie informácií o stave žiadosti](Získanie-informácií-o-stave-žiadosti)
1. [Ahoj API Endpointy](Ahoj-API-Endpointy)
    * [payment-methods (GET)](Ahoj-API-Endpointy#Payment-methods)
    * [calculation (POST)](Ahoj-API-Endpointy#Calculation)
    * [application (POST)](Ahoj-API-Endpointy#Application)
    * [application-url (GET)](Ahoj-API-Endpointy#Application-url)
    * [application-info (GET)](Ahoj-API-Endpointy#Application-info)
    * [application-info eshopOrderNumber (GET)](Ahoj-API-Endpointy#Application-info-podľa-eshopOrderNumber)
1. Ahoj.js metódy
    * [renderProductBanner](renderProductBanner)
    * [renderPaymentMethodTitle](renderPaymentMethodTitle)
    * [renderPaymentMethodDescription](renderPaymentMethodDescription)
    * [setPaymentMethodDescriptionVisibility](setPaymentMethodDescriptionVisibility)
    * [getAvailablePaymentMethods](getAvailablePaymentMethods)
    * [getPaymentMethodAvailability](getPaymentMethodAvailability)
    * [openApplicationIframe](openApplicationIframe)
1. Dátové typy
    * [ProductBannerPayload](Type_ProductBannerPayload)
    * [CalculatedProduct](Type_CalculatedProduct)
    * [Instalment](Type_Instalment)
    * [CheckoutPayload](Type_CheckoutPayload)
    * [PaymentMethod](Type_PaymentMethod)     
    * [ApplicationInfo](Type_-ApplicationInfo) 
    * [PaymentMethodAvailability](Type_PaymentMethodAvailability) 
    * [Promotion](Type_Promotion) 
    * [ValueRuleOfInteger](Type_ValueRuleOfInteger) 
    * [ValueRuleOfBigDecimal](Type_ValueRuleOfBigDecimal) 
1. Validačné pravidlá
    * [Mobilné telefónne číslo klienta](Validation_mobile)
    * [Email klienta](Validation_email)






























