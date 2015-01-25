Project Commitment:
* We want to create a 3 player chess. That is modular, extendible and clean.
* The game logic should be abstracted and not related to the actual UI implementation
* Thus we want to use a MVC like pattern, that divides the game logic, the different interfaces, only glued by a controller/event machinery

Requirement Analysis:
  * SOLID:
     - [$REQ01] Apply the single responsible principle to all class
     - [$REQ02] Apply the liskov substituion principle in any class
     - [$REQ03] Apply the open-close principle
     - [$REQ04] Apply the interface segregation principle
     - [$REQ05] Apply the the dependency inversion principle
  * Documentation:
     - [$REQ06] Document semantic of every class in at least a single sentence (short description) 
  * MVC:
     - [$REQ07] Separate GUI and GL
      * [$REQ08] Implement GL in own package
      * [$REQ09] Implement GUI in own package
      * [$REQ10] Implement Controller in own package
  * GL
    - The logic should maintain a game
      * [$REQ11] with 3 players 
      * [$REQ12] on a 8-hexagon board
      * [$REQ13] and 6 different pieces
        * [$REQ13a] Rook (R)
          - [$REQ14] Moves on straight lines forward and backward
        * [$REQ13b] Bishop (B)
          - [$REQ15] Moves on straight edges forward and backward
        * [$REQ13c] Knight (N)
          - [$REQ16] moves two tiles on straight line and one tile adjacent 
        * [$REQ13d] King (K)
          - [$REQ17] moves on tile in any straight line
          - [$REQ18] can do a castling with a rook
            - [$REQ18a] if neither the king nor the rook was moved during this game
        * [$REQ13e] Queen (Q)
          - [$REQ19] combines all possible tiles of rook and bishop
        * [$REQ13f] Pawn (P)
          - [$REQ20] moves one tile on straight line
          - [$REQ21] can move two tiles if was never moved during this game
    - [$REQ42] allow to easily add more figures
    - [$REQ22] the GL should be responsible for any state maintainment
    - [$REQ23] setup a board with a configuration for each player
        * [$REQ23a] first rank: R B N K Q N B R
        * [$REQ23b] second rank: B B B B L B B B B
        * [$REQ23c] third rank: B B
    - [$REQ24] The player take clockwise turns
      * [$REQ25] by selecting an own figure and move it
        - [$REQ26] it should be denied that a player can select or move a figure of another player
        - [$REQ27] it should be denied that a figure can move not according to its movement pattern
        - [$REQ28] it should be enforced that a figure can be moved 
          * [$REQ28a] to an empty tile 
          * [$REQ28b] or a tile occupied by an opponent figure
          * [$REQ28c] when an opponent figure is captured the opponent figure should be remove from the game
      * [$REQ29] if a pawn reaches its other end and should be possible to promote the unit
    - [$REQ39] A game is a tie if
      * [$REQ39a] _Obsolete_
      * [$REQ39b] a player cannot do a valid move
    - [$REQ40] A player looses the game
      * [$REQ40a] _Obsolete_
      * [$REQ40b] if his king is captured by an opponent
  * GUI
    * [$REQ30] The user should be available to create a game with 3 players
      * [$REQ30a] playing via same GUI 
      * [$REQ30b] or via network
    * [$REQ31] the GUI should be responsible for displaying a game board
    * [$REQ32] its is responsible for being the bridge between the human and the GL via the controller by
      - [$REQ33] allowing to create games
      - [$REQ34] select pieces
      - [$REQ35] and move pieces
      - [$REQ36] reacting to errors
      - [$REQ37] and moves from other UIs 
    * [$REQ38] It should be possible that more than one game can be played in a single session
    * [$REQ41] Support different languages
    
    
    
    
    
       
    
    
    
    
    
    
    
       
    
    