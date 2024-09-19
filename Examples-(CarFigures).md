## Examples (CarFigures)

> [!WARNING]
> BallsDex uses different field names for their models. The examples below will not work with BallsDex. If you would like to see examples of DexScript used for BallsDex, visit the **Examples (BallsDex)** page.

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

Changing a Roman Empire ball's image credits:<br>
```sql
UPDATE > BALL > Roman Empire > IMAGE_CREDITS > dotzz (Spawn & Card)
```

Changing a Troy ball's spawn art:<br>
```sql
UPDATE > BALL > Troy > SPAWN_PICTURE
```
> The spawn art should be attached to the message. As of right now, DexScript does not support links.

Changing an Ancient Sparta ball's horsepower:<br>
```sql
UPDATE > BALL > Ancient Sparta > HORSEPOWER > 150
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

Displaying an Ancient Greece ball's weight:<br>
```sql
DISPLAY > BALL > Ancient Greece > WEIGHT
```

Displaying a Cyprus ball's spawn art:<br>
```sql
DISPLAY > BALL > Cyprus > SPAWN_PICTURE
```

Displaying a Kingdom of Cyrene ball's card art:<br>
```sql
DISPLAY > BALL > Kingdom of Cyrene > COLLECTION_PICTURE
```

Displaying a Macedonia ball's suggester:<br>
```sql
DISPLAY > BALL > Macedonia > CAR_SUGGESTER
```

-----------

### LIST

Displaying a list of fields a car model has:<br>
```sql
LIST > BALL
```
