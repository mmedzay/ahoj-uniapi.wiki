# Dátový typ: 	ValueRuleOfBigDecimal
____

**	ValueRuleOfBigDecimal** Zapúzdrenie pravidla pre možné hodnoty definovaných parametrov akcie.



#### Parametre

| Názov    | Dátový typ        | Popis                                                                                            |
| -------- | ----------------- | ------------------------------------------------------------------------------------------------ |
| `from`   | `number`          | Spodná hranica povoleného rozsahu.                                                               |
| `to`     | `number`          | Horná hranica povoleného rozsahu.                                                                |
| `values` | `array of number` | Povolené špecifické hodnoty, definované ich vymenovaním.                                         |
| `step`   | `number`          | Krok povolených diskrétnych hodnôt v rámci povoleného rozsahu, počítaný od jeho spodnej hranice. |

#### Príklad
```json
{
  "from" : 12345.0,
  "to" : 12345.0,
  "values" : [ 12345.0, 12345.0 ],
  "step" : 12345.0
}
```


