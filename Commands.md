# Commands v0.5

> [!NOTE]
> A `model` is a collectible, regime, economy, or special.

Commands are the most important aspect of DexScript, as they provide the fundamentals for using DexScript. You cannot view these commands without checking the documentation inside the `commands.py` file. This page will provide proper documentation for commands.

To run a command, you must put `b.run`, swapping `b.` with your bot's prefix.

## CREATE

The `CREATE` command creates a model depending on the field given. The function is structured like this:<br>
```sql
CREATE > MODEL > IDENTIFIER
```

- `MODEL` should be replaced with the model you are trying to edit, such as `BALL`, `REGIME`, `SPECIAL`, etc.
- `IDENTIFIER` should be replaced with the name of the model you are trying to create.

-----------

### DELETE

The `DELETE` command deletes a model depending on the identifier given:<br>
```sql
DELETE > MODEL > IDENTIFIER
```

- `MODEL` should be replaced with the model you are trying to delete.
- `IDENTIFIER` has to be replaced with the model's identifier you are trying to delete.

-----------

### UPDATE

The `UPDATE` command updates a model depending on the field given. The function is structured like this:<br>
```sql
UPDATE > MODEL > IDENTIFIER > FIELD > VALUE(?)
```

- `MODEL` should be replaced with the model you are trying to update.
- `IDENTIFIER` has to be replaced with the model's identifier you are trying to edit.
- `ATTRIBUTE` has to be replaced with the attribute you are trying to edit. (EXAMPLE: CREDITS)
- `VALUE` (OPTIONAL) has to be replaced with the new value you want that field to be.

If the `VALUE` parameter is omitted and you supply an attachment (image), the attachment will be used as the value.

-----------

### VIEW

The `VIEW` command displays the value of a specified field for a model:<br>
```sql
VIEW > MODEL > IDENTIFIER > ATTRIBUTE(?)
```

- `MODEL` should be replaced with the model you want to view.
- `IDENTIFIER` has to be replaced with the model's identifier you are trying to view.
- `ATTRIBUTE` (OPTIONAL) has to be replaced with the attribute you are trying to view. (EXAMPLE: ATTACK)

If the `ATTRIBUTE` parameter is omitted, all the attributes of that model will be displayed.

-----------

### ATTRIBUTES

The `ATTRIBUTES` command displays a list of changeable attributes for a specified model:<br>
```sql
ATTRIBUTES > MODEL > FILTER(?)
```

- `MODEL` should be replaced with the model you are trying to view the attributes of.
- `FILTER` (OPTIONAL) is the filter you wanna use when listing the attributes. (Null / Valid)
