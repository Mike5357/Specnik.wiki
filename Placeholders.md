The following placeholders will work in any `name` under the `force-nicknames` section of the config:

> Any placeholders that would return a "default" value (ie "none" or "base" pallets or forms) are automatically filtered to return nothing. In these cases, the plugin will also remove a single whitespace after the placeholder if one exists.

> Ex. `name: '%palette% %form% %species%'` on a default palette and default form Abomasnow will result in just "Abomasnow" if the palette and form are both default.

| Placeholder  | Description |
| ----- | ----- |
|`%palette%`|Replaced with the Pokemon's localized Palette name|
|`%form%`|Replaced with the Pokemon's localized Form name|
|`%species%`|Replaced with the Pokemon's localized Species name|
|`%type1%`|Replaced with the Pokemon's localized Main Type|
|`%type2%`|Replaced with the Pokemon's localized Secondary Type|
|`%nickname%`|Replaced with what the player has typed into the Pixelmon renaming UI|

The following placeholders work in the `lang-settings` section of the config:

| Placeholder  | Description |
| ----- | ----- |
|`%nickname%`|Replaced with the Pokemons current nickname.|