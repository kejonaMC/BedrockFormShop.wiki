### Common settings for all main menu's.

```yaml
menu:
  title: "Bedrock Shops"
  content: "Select which shop you want to buy/sell from"
  buttons:
    Ores:
      permission: PLAYER
      image: "default/coal_ore"
```

`Ores:` Will be the Key/Link to the ItemShopList Menu. This is case sensitive!<br />

The example above is the default codeblock. Main menu buttons can have optionals.

```yaml
isExit: true
```
isExit will make the button close the main menu form. this option only works for main menu! ItemListMenu has its own back/cancel type.

```yaml
commands:
  - "console; say hello, %player_name%. this is a command"
```