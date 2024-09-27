## Installing

> [!NOTE]
> Using the same command to install DexScript will update if DexScript is detected in your Discord bot.

Installing and updating DexScript to your Discord bot is easy. All you need is permission to use the `eval` command.
To install and update DexScript for your Discord bot, copy the code below and run it using the `eval` command:

```py
import base64, requests
r = requests.get("https://api.github.com/repos/Dotsian/DexScript/contents/installer.py")

if r.status_code == requests.codes.ok:
  content = base64.b64decode(r.json()["content"])
  await ctx.invoke(bot.get_command("eval"), body=content.decode("UTF-8"))
else:
  await ctx.send("Failed to install DexScript.\nReport this issue to `dot_zz` on Discord.")
  print(f"ERROR CODE: {r.status_code}")
```

You don't need to restart your Discord bot to use DexScript unless you are on an older version.
DexScript should be up and running when you're finished!

## Uninstalling

Uninstalling is the same as installing DexScript. All you need is permission to use the `eval` command.
To uninstall DexScript, copy the code below and run it using the `eval` command:

```py
import base64, requests
r = requests.get("https://api.github.com/repos/Dotsian/DexScript/contents/uninstaller.py")

if r.status_code == requests.codes.ok:
  content = base64.b64decode(r.json()["content"])
  await ctx.invoke(bot.get_command("eval"), body=content.decode("UTF-8"))
else:
  await ctx.send("Failed to uninstall DexScript.\nReport this issue to `dot_zz` on Discord.")
  print(f"ERROR CODE: {r.status_code}")
```

## Beta Installation

If you want to test beta features, you can install a beta version of DexScript to your Discord bot.
To install a beta version of DexScript for your Discord bot, copy the code below and run it using the `eval` command:

```py
import base64, requests
r = requests.get(
  "https://api.github.com/repos/Dotsian/DexScript/contents/installer.py",
  {"ref": "beta"}
)

if r.status_code == requests.codes.ok:
  content = base64.b64decode(r.json()["content"])
  await ctx.invoke(bot.get_command("eval"), body=content.decode("UTF-8"))
else:
  await ctx.send("Failed to install DexScript BETA.\nReport this issue to `dot_zz` on Discord.")
  print(f"ERROR CODE: {r.status_code}")
```

## Rewrite Installation

If you want to test the rewrite version, you can install that version of DexScript to your Discord bot.
To install the rewrite version of DexScript for your Discord bot, copy the code below and run it using the `eval` command:

```py
import base64, requests
r = requests.get(
  "https://api.github.com/repos/Dotsian/DexScript/contents/installer.py",
  {"ref": "rewrite"}
)

if r.status_code == requests.codes.ok:
  content = base64.b64decode(r.json()["content"])
  await ctx.invoke(bot.get_command("eval"), body=content.decode("UTF-8"))
else:
  await ctx.send("Failed to install DexScript BETA.\nReport this issue to `dot_zz` on Discord.")
  print(f"ERROR CODE: {r.status_code}")
```