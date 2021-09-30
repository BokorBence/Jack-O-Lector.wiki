### 1.	Starting the program	
              * GIVEN	The program is installed.
              * WHEN	Starting the program.
              * THEN	A window will pop up, and the main menu will be visible.

### 2a	Closing the program	
              * GIVEN	The application is active.
              * WHEN	We click on the closing X at the right up corner.
              * THEN	The application will close.

### 2b	Closing the program
              * GIVEN	The application is active, the main menu is visible.
              * WHEN	We choose the „Quit” option from the menu.
              * THEN	The application will close.

### 3a	Level select sub-menu	
              * GIVEN	The application is active, the main menu is visible.
              * WHEN	We choose the „Level select” option.
              * THEN	A new menu will be visible.

### 3b	Level select sub-menu
              * GIVEN	The application is active, the Level Select menu is visible.
              * WHEN	We choose one of the available levels.
              * THEN	The chosen level loads, and will be playable.

### 3c	Level select sub-menu
	      * GIVEN	The application is active, the Level Select menu is visible.
              * WHEN	We choose one of the unavailable levels.
              * THEN	A message box will pop up, and tells us that we have to beat the previous level.

### 3d	Level select sub-menu	
              * GIVEN	The application is active, the Level Select menu is visible.
              * WHEN	We choose the „Back” option.
              * THEN	The main menu will be visible.

### 4a	Level loaded	
              * GIVEN	The level is visible, the game is running.
              * WHEN	Pressing the „d” key on the keyboard.
              * THEN	Our controllable character moves right if there isn’t an obstacle.

### 4b	Level loaded	
              * GIVEN	The level is visible, the game is running.
              * WHEN	Pressing the „a” key on the keyboard.
              * THEN	Our controllable character moves left if there isn’t an obstacle.

### 4c	Level loaded	
              * GIVEN	The level is visible, the game is running.
              * WHEN	Pressing the „w” key on the keyboard.
              * THEN	Our controllable character moves up if there isn’t an obstacle.

### 4d	Level loaded	
              * GIVEN	The level is visible, the game is running.
              * WHEN	Pressing the „s” key on the keyboard.
              * THEN	Our controllable character moves down if there isn’t an obstacle.

### 4e	Level loaded	
              * GIVEN	The level is visible, the game is running.
              * WHEN	Pressing the „p” key on the keyboard.
              * THEN	The game is paused.

### 4f	Level loaded	
              * GIVEN	The level is visible, the game is paused.
              * WHEN	Pressing the „p” key on the keyboard.
              * THEN	The game is running.
