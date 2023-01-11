While the default config doesn't generate with any comments, the one attached below is loaded with them!
Please read below for more information on all of the config options.

After making any changes, **/specnik reload** can be used to reload your config file without needing to reboot your server.

# config.yml
```yaml
notify-modified: true # Notify the player when their pokemons name has been modified.
debug: false # Send a message to the pokemons owner any time one of the above events is fired.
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
    name: ''
    specs-to-match:
      - type:fire shiny # To match a combination of specs, they should be listed on one line.
    player-editing-allowed: false
  # The following example will add the pokemons type(s) next to its name if it is a fire-type Pokemon.
  # If the player tries to edit the nickname it will be allowed, but reformatted to match '%nickname%', including their custom nick.
  # Example: "[Fire Flying] Charizard (Big Guy)"
  fire-pokemon: 
    name: §f[§6%type1% %type2%§f] §a%form% %species% §e(§f%nickname%§e) # Section signs ("§") allow you to use color codes where you would normally put "&" in-game
    specs-to-match:
      - type:fire
    player-editing-allowed: true
  # The following example will simply update the name of the pokemon to "Christmas <species>" if the player tries to edit it or click "Reset", regardless of what they type.
  # Example: "Christmas Abomasnow"
  christmas-pokemon:
    name: Christmas %species%
    specs-to-match:
      - ribbon:christmas
    player-editing-allowed: true
lang-settings:
  editing-not-allowed-message: §cYou cannot edit the nickname of this Pokemon.
  notify-modified-message: '§eYour Pokemon''s name has been changed to: %nickname%'
  nickname-blacklist-triggered: §cThe name you entered (%nickname%) is not allowed.
```