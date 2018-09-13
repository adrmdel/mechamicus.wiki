## echo
* Command: /echo
* Response: "Echo!"
* Purpose: Quick way to check response time

## repeat
* Command: /repeat (param)
* Response: "(param)"
* Purpose: None intended

## deck
* Command: /deck (param)
* Purpose: Manage deck subsystem
* Subcommand: help
  * Response: "Available commands: new, shuffle, change, draw, left"
  * Purpose: List all available subcommands
* Subcommand: new
  * Response: "Deck remade!"
  * Purpose: To regenerate a used deck
* Subcommand: shuffle
  * Response: "Shuffle completed!"
  * Purpose: To shuffle a deck in its current state
* Subcommand: change (param)
  * Acceptable Parameters: normal, harrow, domt
    * Error: Unexpected parameter
    * Response: "Deck not recognized."
  * Response: "Deck changed to (a regular deck of playing cards. / the harrow deck! / the Deck of Many Things!)"
  * Purpose: To exchange the current deck for a different deck of cards
* Subcommand: draw (param)
  * Acceptable Parameters: Any numeric value
    * Error: Unexpected parameter
    * Response: "Invalid input."
  * Response: List of returned cards. If number of cards drawn exceeds deck size, responds with entire remaining deck and adds "... Ran out of cards!"
  * Purpose: To draw cards from the current deck
* Subcommand: left
  * Response: "This deck has (number) of cards left."
  * Purpose: Provide information on the current deck status

## choose
* Command: /choose (param)
  * Alternative: /ch (param)
* Acceptable Parameters: List of comma separated values, i.e. "a, b, c"
* Response: A random selection of one of the comma separated values
* Purpose: Assist with decision-making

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
  * Purpose: Query quote database for desired quote
* Subcommand: add
  * Response: "Quote added!"
  * Purpose: Populate database with desired quote

## eightball
* Command: /eightball (optional_param)
  * Alternative: /8ball (optional_param)
  * Response: A random selection out of a text table of 8ball responses
  * Purpose: Assist with decision-making
## remember
* Command: /remember (param)
  * Response: A previously saved block of text
  * Error: Parameter does not match any existing keyword
    * Response: "I don't recall that."
* Subcommand: add (param)
  *
* Subcommand: update (param) (param)
  * 
## google
* Command: /google (param)
## youtube
* Command: /youtube (param)
## pfsrd
* Command: /pfsrd (param)
## nethys
* Command: /nethys (param)
## roll
* Command: /roll (param)
  * Alternative: (param)