Need help setting up some more advanced options for the `nickname-blacklist` feature via regex?

I recommend playing around with <https://regexr.com/>; its a great tool to practice writing regular expressions, and has a "cheatsheet" to teach you what different characters do or mean.

Some quick examples of regular expressions:
* `hello|hey` will match if the input contains "hello" or "hey"
* `gr(a|e)y` will match if the input contains "grey" or "gray"
* `colou?r` will match if the input contains "color" or "colour"
* `(?i)capitals` will match if the input contains the word "capitals" in any form of capitalization ("CAPITALS", "Capitals", "cApiTaLS")

Some more examples are available here: https://cs.lmu.edu/~ray/notes/regex/