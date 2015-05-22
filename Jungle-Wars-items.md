## Items memory layout

| Offset     | Bytes | Meaning  |
|:----------:|:-----:| -------- |
| ``0x0000`` | 1     | Item type |
| ``0x0001`` | 1     | Item target ? |
| ``0x0002`` | 1     | Effect magnitude |
| ``0x0003`` | 1     | Purchase price (selling price is `floor(purchase_price * 0.75)`) |
| ``0x0004`` | 1     | ? |
| ``0x0005`` | N     | Item name |

## Item types values

| Value     | Meaning  |
|:----------:| -------- |
| ``0x41``   | ? Armour (Body) for Mio |
| ``0x79``   | ? Use on someone |
| ``0x80``   | ? Weapon |
| ``0x81``   | Armour (Body) for Boy |
| ``0x8C``   | Armour (Other) for Boy |

There is probably a value for each slot of equipment, for both Mio and Boy (Sasuke cannot be equipped with anything):
Head, Body, Arm, Foot, Other