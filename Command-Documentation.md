## echo
* Command: /echo
* Response: "Echo!"

## repeat
* Command: /repeat (param)
* Response: "(param)"

## deck
* Command: /deck (subcommand)
* Subcommand: help
  * Response: "Available commands: new, shuffle, change, draw, left"
* Subcommand: new
  * Response: "Deck remade!"
* Subcommand: shuffle
  * Response: "Shuffle completed!"
* Subcommand: change (param)
  * Acceptable Parameters: normal, harrow, domt
    * Error: Unexpected parameter
    * Response: "Deck not recognized."
  * Response: "Deck changed to (a regular deck of playing cards. / the harrow deck! / the Deck of Many Things!)"
* Subcommand: draw (num_param)
  * Acceptable Parameters: Any numeric value
    * Error: Unexpected parameter
    * Response: "Invalid input."
  * Response: List of returned cards. If number of cards drawn exceeds deck size, responds with entire remaining deck and adds "... Ran out of cards!"
* Subcommand: left
  * Response: "This deck has (number) of cards left."

## choose
* Command: /choose (list_param)
  * Alternative: /ch (list_param)
* Acceptable Parameters: List of comma separated values, i.e. "a, b, c"
* Response: A random selection of one of the comma separated values

## quote
* Command: /quote (optional_param)
  * Response:
    * If parameter is not present, returns a random quote from all authors on the server.
    * If parameter is present and numeric, returns the quote with the ID specified by the parameter.
    * If parameter is present and non-numeric, returns a random quote from the author specified by the parameter.
    * If parameter is present and non-numeric, *and* is followed by a numeric parameter, returns the quote from the author specified in the non-numeric parameter with the ID specified by the numeric parameter.
  * Error: Server has no quotes
    * Response: "No quotes found for this server."
  * Error: Author does not exist
    * Response: "No quotes found for this server."
  * Error: Numeric parameter is larger than number of available quotes
    * Response: "There's not that many quotes available!"
* Subcommand: add
  * Response: "Quote added!"

## eightball
* Command: /eightball (optional_param)
  * Alternative: /8ball (optional_param)
  * Response: A random selection out of a text table of 8ball responses
## remember
* Command: /remember (param)
  * Response: A previously saved block of text
  * Error: Parameter does not match any existing keyword
    * Response: "I don't recall that."
* Subcommand: add (param1) (param2)
  * Parameters:
    * param1: Keyword used to identify block of text to be saved
    * param2: Block of text to be saved
  * Response: "I will remember that!"
* Subcommand: update (param1) (param2)
  * Parameters:
    * param1: Keyword used to identify block of text to be updated
    * param2: Block of text to be updated
  * Response: "I'll update my memory!"
## google
* Command: /google (param)
  * Alternative: /g (param)
  * Response: A link to the first result of searching for (param) on Google
## youtube
* Command: /youtube (param)
  * Alternative: /yt (param)
  * Response: A link to the first result of searching for (param) on YouTube
## pfsrd
* Command: /pfsrd (param)
  * Response: A link to the first result of searching for (param) on the Pathfinder SRD (www.d20pfsrd.com)
## nethys
* Command: /nethys (param)
  * Response: A link to the first result of searching for (param) on the Archives of Nethys (www.archivesofnethys.com)
## roll
* Command: /roll (param)
  * Alternative: (param)
  * Acceptable Parameters: Must start a specific pattern of (num)d(num). Can be appended to with (+/-)[(num)d(num) / (num)] indefinitely
  * Result: Individual dice rolls, then the final result with flat modifiers added