## echo
* Command: /echo
* Response: "Echo!"
* Purpose: Quick way to check response time

## repeat
* Command: /repeat foobar
* Response: "foobar"
* Purpose: None intended

## deck
* Command: /deck subcommand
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
  * Response: "Deck changed to (a regular deck of playing cards. / the harrow deck! / the Deck of Many Things!)
  * Purpose: To exchange the current deck for a different deck of cards
* Subcommand: draw (param)
  * Acceptable Parameters: Any numeric value
    * Error: Unexpected parameter
    * Response: "Invalid input."
  * Response: List of returned cards. If number of cards drawn exceeds deck size, responds with entire remaining deck and adds "... Ran out of cards!"
  * Purpose: To draw cards from the current deck
* Subcommand: left
  * Response: "This deck has (number) of cards left."
  * Purpose: Provide information

## choose
* Command: /choose (param)
  * Alternative: /ch (param)
* Acceptable Parameters: List of comma separated values
* Response: A random selection of one of the comma separated values.

## quote
* Command: /quote (param)

## eightball
* Command: /eightball
  * Alternative: /8ball
## remember
* Command: /remember
## pfsrd
* Command: /pfsrd (param)
## nethys
* Command: /nethys (param)
## roll
* Command: /roll (param)
  * Alternative: (param)