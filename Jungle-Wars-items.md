## Reference for items

Usable items - <http://www29.atwiki.jp/jwars/pages/17.html>

Equipment - <http://www29.atwiki.jp/jwars/pages/19.html>

## Items memory layout

Each item starts with a header of 5 bytes, then has its name, terminated by a ``0xFF`` termination byte.
The first identified item (the first pants, ぬののパンツ [Cloth pants]) can be found at offset ``0x10971`` in the original ROM.

| Offset     | Bytes | Meaning  |
|:----------:|:-----:| -------- |
| ``0x0000`` | 1     | Item type |
| ``0x0001`` | 1     | Item target ? |
| ``0x0002`` | 1     | Effect magnitude |
| ``0x0003`` | 2     | Purchase price stored in little endian (so flip the bytes to get actual price) (selling price is `floor(purchase_price * 0.75)`) |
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

## Items map

| Start | End | Bytes | Item | Pointer |
|:----------:|:----------:|:-----:|:-------- |:-------|
| ``0x10971`` | ``0x1097C`` |  ?   | ぬののパンツ | ``7149`` 
| ``0x1097D`` | ``0x10988`` |  ?   | かわのパンツ | ``7D49``
| ``0x1097D`` | ``0x10988`` |  ?   | かわのパンツ | ``7D49``
| ``0x1097D`` | ``0x10988`` |  ?   | かわのパンツ | ``7D49``

