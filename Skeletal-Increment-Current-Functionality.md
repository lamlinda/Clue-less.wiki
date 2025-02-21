### Current functionality:
* Able to run Server/client
* Capable of only 1 "player" at the moment
* Server sends the 3x3 gameboard to the client and it is printed out
* Client able to choose an index (0-8) to move character around the board (proper movement rules are not implemented yet)
* Youtube link below to demo the above
  * https://youtu.be/9IDV0Txk-IU

### Not yet implemented
* Game states - aside from drawing the position of the character on the 3x3 board, the server does not know where the character is or if that position is legal
* Board that gets printed isn't quite right yet, it doesn't have the hallways between each room
* No error handling to check the input from the client
* No game functionality