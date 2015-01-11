[Padlink](http://pad.handels-gilde.org/JChess)

Project Commitment:
* We want to create a 3 player chess. That is modular, extendable and clean.
* The game logic should be abstracted and not related to the actual UI implementation
* Thus we want to use a MVC like pattern, that divides the game logik, the different interfaces, only glued by a controller/event machinery

Requirement Analysis:
  * SOLID:
     - Apply the single responsible principle to all class
     - Apply the liskov substituion principle in any class
     - Apply the open-close pirnciple
     - Apply the interface segregation principle
     - Apply the the dependency inversion principle
  * Documentation:
    - Document semantic of every class in at least a single sentence (short description) 
  * MVC:
    - Separate GUI and GL
      * Implement GL in own package
      * Implement GUI in own package
      * Implement Controller in own package
  * GL
    - The logik should maintain a game
      * with 3 players 
      * on a 8-hexagon board
      * and 6 different pieces
        * Rook (R)
          - Moves on straigt lines forward and backward
        * Bishop (B)
          - Moves on straigt edges forward and backward
        * Knight (N)
          - moves two tiles on straight line and one tile adjacent 
        * King (K)
          - moves on tile in any straight line
          - can do a castling with a rook
            - if neither the king nor the rook was moved during this game
        * Queen (Q)
          - combines all possible tiles of rook and bishop
        * Pawn (P)
          - moves one tile on straight line
          - can move two tiles if was never moved during this game
    - The GL should be responsible for any state maintainment    
    - setup a board with a configuration for each player
        * first rank: R B N K Q N B R
        * second rank: B B B B L B B B B
        * third rank: B B
    - The player take clockwise turns
      * by selecting an own figure and move it
        - it should be denied that a player can select or move a figure of another player
        - it should be denied that a figure can move not according to its movement pattern
        - it should be enforced that a figure can be moved 
          * to an empty tile 
          * or a tile occupied by an opponent figure
          * when an opponent figure is captured the opponent figure should be remove from the game
      * if a pawn reachs its other end and should be possible to promote the unit
    - A game is a tie if
      * a player cannot do a valid move and his king is not given check
    - A player looses the game
      * if he cannot do a move keeping his king given check
  * GUI
    * The user should be available to create a game with 3 players
      * playing via same GUI 
      * or via network
    * the GUI should be resposible for displaying a game board
    * its is responsible for being the bridge between the human and the GL via the controller by
      - allowing to create games
      - select pieces
      - and move pieces
      - reacting to errors
      - and moves from other UIs 
    * It should be possible that more than one game can be played in a single session
    
    
    
    
    
       
    
    
