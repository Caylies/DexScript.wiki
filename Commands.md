## Commands

There are multiple commands DexScript has at the moment.

1. **CREATE**
2. **UPDATE**
3. **DELETE**
4. **VIEW**
5. **LIST**

To run a command, you must put `b.run`, swapping `b.` with your bot's prefix. <br>
The example page provides examples of these commands being used.

-----------

## CREATE

> [!NOTE]
> You must use the update command to update the created ball.

The `CREATE` command creates a ball depending on the field given. The function is structured like this:<br>
```sql
CREATE > BALL > ball_name
```

- `ball_name` has to be replaced with the name of the ball you are trying to create.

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

### VIEW

The `VIEW` command displays the value of a specified field for a ball:<br>
```sql
VIEW > BALL > ball_name > FIELD
```

You can also view a ball's attributes if you remove the `FIELD` parameter:<br>
```sql
VIEW > BALL > ball_name
```

- `ball_name` has to be replaced with the country of the ball you are trying to access.
- `FIELD` has to be replaced with the field you are trying to view. (EXAMPLE: ATTACK)

-----------

### LIST

The `LIST` command displays a list of fields for the specified model:<br>
```sql
LIST > BALL
```
