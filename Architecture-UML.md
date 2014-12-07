![UML Diagram](http://yuml.me/4693f33e.png)

```uml
[Application]1-1>[Chat|handlePostMessage(ChatMessage: chatMessage)]
[Application]1-n>[Game]
[Application]1-1>[GUI]

[Game]1-1>[Board|filterTiles(Filter: filter);handleMove(Move: move)]
[Game]1-3>[IOSystem|handleUpdate(Board: board);handleNextPlayer();handlePostMessage(ChatMessage: chatMessage)]

[IOSystem]<-0..1[GUIConnector]
[IOSystem]<-0..1[CLIConnector]
[IOSystem]<-0..1[NIConnector]

[GUIConnector]-.-^[GameTab]

[GUI]<1-1[JChessTabbedPane]

[JChessTabbedPane]<0-n[GameTab]

[GameTab]<1-1[BoardView]
[GUI]<1-1[ChooseThemeWindow]
[GUI]<1-1[ChooseLanguageWindow]
[GUI]<1-1[GameWindow]
[GUI]<1-1[UpdatePawnWindow]

[Board]1-n>[Tile|filterAdjacentTiles(Filter: filter)]
[Tile]1-0..1>[Figure|Filter: getTileFilterFunction()]

[Figure]<-[Bishop] 
[Figure]<-[Pawn|handleUpdatePawn(Pawn: pawn);]
[Figure]<-[Queen]
[Figure]<-[King]
[Figure]<-[Rook]
[Figure]<-[Knight]
```