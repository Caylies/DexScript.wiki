## Common Errors

**ERROR: 'Object' does not exist.**
- This error will appear when the object you entered does not exist in the specified model.<br>
  An example would be searching for a ball called `Türkiye` even though `Türkiye` doesn't exist.<br>

**ERROR: 'Ball'**
- This error will appear when you forget to specify the type of model.<br>
  An example would be trying to edit a ball, but forgetting to specify the model.<br>
  **EXAMPLE:** `UPDATE > Ottoman Empire > COUNTRY > Greater Ottoman Empire` - `ERROR: 'Ball'`

**ERROR: 'Command' is not a valid command**
- This error will appear when you input a command that doesn't exist.<br>
  For a list of valid commands, check out the [Commands](https://github.com/Dotsian/DexScript/wiki/Commands) page.<br>
  **EXAMPLE:** b.run `VIEW > BALL > Byzantine Empire > COUNTRY` - `ERROR: 'VIEW' is not a valid command.`

----------

## Error Codes

**Error Code: 404**
- This error code will be displayed when the page you are looking for cannot be found.<br>
  If you receive this error, DexScript could not find the files necessary to install, uninstall, or update itself.<br>
  Please make a bug report if you encounter this error.

**Error Code: 403** 
- This error code will be displayed when you are blocked from receiving files from the DexScript GitHub page.<br>
  If you try to install, update, or uninstall DexScript too many times, GitHub will temporarily block you from doing those actions.