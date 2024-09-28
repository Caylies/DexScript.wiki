## Commands

There are multiple commands DexScript has at the moment.

1. **CREATE**
2. **UPDATE**
3. **DELETE**
4. **DISPLAY**
5. **LIST**
6. **SHOW**
7. **PUSH**
8. **FILE**
9. **LOCAL**
10. **GLOBAL**

To run a command, you must put `b.run`, swapping `b.` with your bot's prefix. <br>
The example page provides examples of these commands being used.

-----------

## CREATE

> [!NOTE]
> You will need to use the update command to update the created ball.

The `CREATE` command creates a ball depending on the field given. The function is structured like this:<br>
```sql
CREATE > BALL > ball_name
```

- `ball_name` has to be replaced with the country of the ball you are trying to create.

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

### DELETE

The `DELETE` command deletes a ball depending on the name given:<br>
```sql
DELETE > BALL > ball_name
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

-----------

### LIST

The `LIST` command displays a list of fields for the specified model:<br>
```sql
LIST > BALL
```
