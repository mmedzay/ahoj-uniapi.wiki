**Validačné pravidlá pre atribút - mobilné telefónne číslo klienta**

- hodnoty sa úvádzajú v medzinárodnom 12 miestom formáte MSISDN (421XXXYYYYYY) bez znaku „+“ a medzier 
- hodnoty bez medzinárodnej predvoľby sú automaticky na strane Ahoj dopĺňané SK predvoľbou 421
- hodnota je validovaná a tiež formátovaná podľa patternov:
1. 421(2)(4 číslice)(4 číslice)
2. 421(3,4,5,6 alebo 7)(3 číslice)(4 číslice)
3. 421(9{2 číslice})(3 číslice)(3 číslice)
