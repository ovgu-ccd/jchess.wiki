## Packages in DoUC JChess

The source files of the DoUC JChess application are grouped into a number of
packages according to the functionality they provide. This page gives you an
overview of where each functionality is located.


### jchess Root Package

This package contains all other packages. The only class it holds directly is
the __Application__ class. This class contains the main function, which starts
the game.


### jchess.eventbus Messaging Framework

This package contains the classes required by the mbassador event system. This
includes the __Controller__ class, which is used to register event receivers,
as well as the events subpackage. The latter contains all custom event types
used by the application.

[[images/package-eventbus.png]]


### jchess.game Game Backend

This package contains the essential classes required to keep track of the game:
__Game__, and __Player__, as well as the subpackages __board__ and
__pieces__.

[[images/package-game.png]]


### jchess.gui Graphical Frontend

This packages contains the classes which make up the graphical user interface.
__GUI__ is the main window and __BoardView__ is the view which actually renders
the game.

[[images/package-gui.png]]


### jchess.util Utility Classes
This package contains utility classes which provide simple access to frequently
used functionality. This includes logging, access to translated string
resources as well as coordinate conversion.

[[images/package-util.png]]


### jchess.images.org & jchess.resources
These packages contain graphics and string resources.


### jchess.tests Tests
This package contains all unit tests.


### jchess.logs Logs

This package contains jchess' log4j log files.
