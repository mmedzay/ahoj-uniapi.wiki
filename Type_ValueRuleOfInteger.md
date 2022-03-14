# Dátový typ: ValueRuleOfInteger
____

**ValueRuleOfInteger** Zapúzdrenie pravidla pre možné hodnoty definovaných parametrov akcie.



#### Parametre

| Názov    | Dátový typ        | Popis                                                                                            |
| -------- | ----------------- | ------------------------------------------------------------------------------------------------ |
| `to`     | `number`          | Horná hranica povoleného rozsahu.                                                                |
| `from`   | `number`          | Spodná hranica povoleného rozsahu.                                                               |
| `step`   | `number`          | Krok povolených diskrétnych hodnôt v rámci povoleného rozsahu, počítaný od jeho spodnej hranice. |
| `values` | `array of number` | Povolené špecifické hodnoty, definované ich vymenovaním.                                         |

#### Príklad
```json
{
  "to" : 12345.0,
  "from" : 12345.0,
  "step" : 12345.0,
  "values" : [ 12345.0, 12345.0 ]
}
```


