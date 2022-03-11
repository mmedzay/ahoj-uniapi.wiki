**Validačné pravidlá pre atribút - mobilné telefónne číslo klienta**

- zadávaná hodnota automaticky upravovaná na medzinárodný 12 miestny formát MSISDN (+421XXXYYYYYY), hodnoty bez medzinárodnej predvoľby su automaticky dopĺňané SK predvoľbou 421

- je validovaná a tiež formátovaná podľa patternov:
  - 421(2)(4 číslice)(4 číslice)
  - 421(3,4,5,6 alebo 7)(3 číslice)(4 číslice)
  - 421(9{2 číslice})(3 číslice)(3 číslice)