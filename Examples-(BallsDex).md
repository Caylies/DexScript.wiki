## Examples (BallsDex)

> [!WARNING]
> CarFigures uses different field names for their models. The examples below will not work with CarFigures. To see examples of DexScript used for CarFigures, visit the **Examples (CarFigures)** page.

### CREATE

Creating a Northern Cyprus ball:<br>
```sql
CREATE > BALL > Northern Cyprus
```

Creating an Ancient Corinth ball:<br>
```sql
CREATE > BALL > Ancient Corinth
```

-----------

### UPDATE

Changing a Roman Empire ball's credits:<br>
```sql
UPDATE > BALL > Roman Empire > CREDITS > dotzz (Spawn & Card)
```

Changing a Troy ball's spawn art:<br>
```sql
UPDATE > BALL > Troy > WILD_CARD
```
> The spawn art should be attached to the message. As of right now, DexScript does not support links.

Changing an Ancient Sparta ball's attack:<br>
```sql
UPDATE > BALL > Ancient Sparta > ATTACK > 150
```

Enabling an Ancient Athens ball:<br>
```sql
UPDATE > BALL > Ancient Athens > ENABLED > True
```

-----------

### REMOVE

Deleting a Parthian Empire ball:<br>
```sql
REMOVE > BALL > Parthian Empire
```

Deleting a Latin Empire ball:<br>
```sql
REMOVE > BALL > Latin Empire
```

-----------

### DISPLAY

Displaying an Ancient Greece ball's health:<br>
```sql
DISPLAY > BALL > Ancient Greece > HEALTH
```

Displaying a Cyprus ball's spawn art:<br>
```sql
DISPLAY > BALL > Cyprus > WILD_CARD
```

Displaying a Kingdom of Cyrene ball's card art:<br>
```sql
DISPLAY > BALL > Kingdom of Cyrene > COLLECTION_CARD
```

-----------

### LIST

Displaying a list of fields a ball model has:<br>
```sql
LIST > BALL
```