While the default config doesn't generate with any comments, the one attached below is loaded with them!
Please read below for more information on all of the config options.

After making any changes, **/specnik reload** can be used to reload your config file without needing to reboot your server.

# config.yml
```yaml
notify-modified: true # Notify the player when their pokemons name has been modified.
notify-modified-on-received: false # If `update-on-received` is true for any setting, should the player immediately be notified that the nickname was modified?
debug: false # Send a message to the pokemons owner any time a relevant event is fired.
# Nickname Blacklist uses regex to filter out words or phrases.
# If you don't know how to use regex, you can just include simple strings in this list.
# Regex tip: If you want a string to be case-insensitive (ignore caps), simply add (?i) before the word.
nickname-blacklist: 
  - (?i)badword
  - supports_regex
  - (?i).*(b[i1]a?tch(es)?).* 
force-nicknames:
  # Important note: This list is prioritized from the top down. If more than one setting can match a pokemon, it will only consider the first match in this list so the order you enter things here does matter if you have any kind of overlapping.
  # ie. the "type:fire shiny" example needs to be before the "type:fire" setting, or else the latter would be the only setting to apply to both.
  # The following example prevents editing the nickname of any shiny fire-type pokemon.
  dont-modify:
    name: '' # If any events are triggered to force this nickname, the nickname will essentially be removed/reset as it is blank.
    specs-to-match:
      - type:fire shiny # To match a combination of specs, they should be listed on one line.
    player-editing-allowed: false
    update-on-evolve: false # Forcefully re-applies the configured nickname setting to any spec-matching Pokémon when it evolves, refreshing the %species% placeholder if it exists
    update-on-received: false # Forcefully apply the configured nickname setting immediately when a player receives the Pokémon
  # The following example will add the pokemons type(s) next to its name if it is a fire-type Pokemon.
  # If the player tries to edit the nickname it will be allowed, but reformatted to match '%nickname%', including their custom nick.
  # Example: "[Fire Flying] Charizard (Big Guy)"
  fire-pokemon: 
    name: §f[§6%type1% %type2%§f] §a%form% %species% §e(§f%nickname%§e) # Section signs ("§") allow you to use color codes where you would normally put "&" in-game
    specs-to-match:
      - type:fire
    player-editing-allowed: true
    update-on-evolve: true
    update-on-received: false
  # The following example will simply update the name of the pokemon to "Christmas <species>" if the player tries to edit it or click "Reset", regardless of what they type.
  # Example: "Christmas Abomasnow"
  christmas-pokemon:
    name: Christmas %species%
    specs-to-match:
      - ribbon:christmas
    player-editing-allowed: true
    update-on-evolve: true
    update-on-received: false
replacement-list: # If *any* placeholder returns what you specify in `find`, replace it with what you specify in `replace-with`. This can be used for example to fix custom palette, form, and species names not parsing correctly, or to use custom icons or text in place of types (ie "🔥" instead of "Fire" (if the smooth font in the game actually supports displaying the unicode symbol that is)), etc.
-   find: Fire
    replace-with: Spicy
-   find: Charmander
    replace-with: Charry Boi
-   find: pixelmon.palette.prestige
    replace-with: Prestige
lang-settings:
  editing-not-allowed-message: §cYou cannot edit the nickname of this Pokemon.
  notify-modified-message: '§eYour Pokemon''s name has been changed to: %nickname%'
  nickname-blacklist-triggered: §cThe name you entered (%nickname%) is not allowed.
```