# Comunication Protocol
## Initialization
1. When the arduino is connected, it add the command "PING" to the sCMD.
2. When the game is launch, it send to the port referenced, the string "PING".
3. When the arduino receives "PING", it send the string "PONG".
4. The two programs are now connected and ready to exchange.

## Commands
* "PING" : Correspond to "I'm here, waiting for response".
* "PONG" : The response to "PING".
* "/\<cmd\>" : Correspond to a command.
  * the \<cmd\> can be : "rouge" : Ask for the value of red color.