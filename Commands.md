## Commands

There are three commands DexScript has at the moment.

1. **UPDATE**
2. **REMOVE**
3. **DISPLAY**

To run a command, you must put `b.run`, swapping `b.` with your bot's prefix. <br>
If you'd like to see examples of these commands being used, you can check out the **example** page.

-----------

### UPDATE

The `UPDATE` command updates a ball depending on the field given. The function is structured like this:<br>
```sql
UPDATE > BALL > ball_name > FIELD > value
```

- `ball_name` has to be replaced with the country of the ball you are trying to edit.
- `FIELD` has to be replaced with the field you are trying to edit. (EXAMPLE: CREDITS)
- `value` has to be replaced with the new value you want that field to be.

-----------

### REMOVE

The `REMOVE` command deletes a ball depending on the name given:<br>
```sql
REMOVE > BALL > ball_name
```

- `ball_name` has to be replaced with the country of the ball you are trying to delete.

-----------

### DISPLAY

The `DISPLAY` command displays the value of a specified field for a ball:<br>
```sql
DISPLAY > BALL > ball_name > FIELD
```

- `ball_name` has to be replaced with the country of the ball you are trying to access.
- `FIELD` has to be replaced with the field you are trying to view. (EXAMPLE: ATTACK)
