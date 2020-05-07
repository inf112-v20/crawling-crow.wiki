# Automatiske tester
Alle våre automatiske tester kan bli funnet i: [../src/test/java/roborally](../tree/master/src/test/java/roborally).

# Manuelle tester
Testene er nummerert.

***

### 1. Avslutt spillet
Dette kan testes med [Debug Mode](../wiki/Debug_Mode) satt til enten `true` eller `false`
-   Når du er i menyen til spillet, trykk `Exit Game` med musepekeren. 
    -   **1.1 Verifiser at spillet avsluttes**
-   Når du er i selve spillet, trykk <kbd>ESC</kbd>
    -   **1.2 Verifiser at spillet avsluttes**
***

### 2. Åpne menyen etter spillet har startet
Dette kan testes med [Debug Mode](../wiki/Debug_Mode) satt til enten `true` eller `false`
-   Når du er i selve spillet og _timeren teller ned_
    - trykk <kbd>M</kbd> for å åpne menyen. 
    - **2.1 Verifiser at menyen åpnes**
    - Trykk så `Continue` for å gå tilbake til spillet.
    - **2.2 Verifiser at timeren stopper opp når du er i menyen**
-   Når du er i selve spillet og _robotene er i ferd med å utføre en runde_
    - trykk <kbd>M</kbd> for å åpne menyen. 
    - **2.3 Verifiser at menyen åpnes**
    - Trykk så `Continue` for å gå tilbake til spillet.
    - **2.4 Verifiser at `Continue` bringer deg tilbake til spillet**
    - **2.5 Verifiser at robotene ikke har beveget seg siden du gikk inn i menyen**

***

### 3. Start et nytt spill
Dette kan testes med [Debug Mode](../wiki/Debug_Mode) satt til enten `true` eller `false`
-   Når du ser menyen første gang, trykk 'Start New Game'. 
    - **3.1 Verifiser at et nytt spillbrett med roboter er klar**
    - Dersom `Debug Mode = false`
        - **3.2 Verifiser at spiller automatisk få utdelt kort og timer starter**
    - Dersom `Debug Mode = true`
        - Da skjer ikke så mye mer. Se ev. [Debug Mode](../wiki/Debug_Mode)
-   Etter du har startet første spill
    -   La spillet utfører en halv runde
    -   Trykk <kbd>M</kbd> for å åpne menyen
    -   Trykk `Start New Game` for å starte et nytt spill
    -   **3.3 Verifiser at du får spørsmål om å avslutte eksisternde spill**
    -   **3.4 Verifiser at du får svaralternativ til foregående spørsmål, `Yes` og `No`**
    -   Trykk `Yes` for avslutte aktivt spill
    -   Trykk nok en gang på `Start New Game`. 
        - **3.5 Verifiser at da skal et nytt spill starte**
        - Trykk <kbd>ENTER</kbd> for å dele ut kort
        - Velg noen kort og trykk OK
        - **3.6 Verifiser at hele runden spiller med alle 5 faser**

***

### 4. Bytt kart
Dette kan testes med [Debug Mode](../wiki/Debug_Mode) satt til enten `true` eller `false`



#### Menu tests

-   Use cursor to click "Change Map" in the Menu, verify that "change map"-section is visible
-   Use cursor to click on arrows to look at different maps. Verify that visible map changes
-   In "Change map", decide a map, use cursor to click "Pick this map", and start the game. Verify that the selected map is used for the new game

#### Sound tests
-   In menu, press "Play a song", verify that a song plays
-   In menu, change volume, verify that game volume changes depending on your choice
-   Fire laser, verify laser sound
-   Move robots, verify movement sound

#### Optional settings tests
-   Change "Game Speed", verify that a round is played faster or slower, depending on your choice.
-   Change "Laser Speed", verify that lasers move faster or slower, depending on your choice.

#### FunMode tests
-   In the menu, Start New Game with "FunMode" set it to "On". Verify that board is filled with robots.
-   Start New Game with "FunMode" set it to "On", when already in a normal Game. Verify that board is filled with robots.
-   Start New Game with "FunMode" set it to "Off", when already in a FunMode Game. Verify that board has 8 robots.
-   A FunMode game should run as normal, only difference being many more robots. 

#### Movement test
Please see the [controls for movement](https://github.com/inf112-v20/crawling-crow/wiki/Hvordan-spille-spillet). 
-   Check that `Robot` moves as expected with arrow keys
-   Push other `Robot`s around.
-   Check that your `Robot` cannot go outside game board (This will be changed later, because of the game rules).
-   Move `Robot` into wall to see if collision works.
-   Move into a stationary laser and verify that laser stop on the `Robot`.
-   Move out of a stationary laser and verify that laser reappears if the `Robot` was blocking it.
-   Push `Robot`s into walls to see if collision works.
-   Push `Robot`s outside of game bord, to see if they go outside

#### Robot's State changes
-   Check that you can push another `Robot` out of the map, `Robot` should be destroyed.
-   Check that you can push another `Robot` into holes, `Robot` should be destroyed.
-   Check that you can push another `Robot` onto flags and force check flag positions, <kbd>SPACE</kbd>. The `Robot` 
should now have updated its number of visited flags.

#### Robot's Texture changes
-   Push other `Robot`s ontop of _flags_ to see if their texture changes.
-   When your `Robot` is ontop of _flags_, check  if their texture changes.
-   Push other `Robot`s ontop of _hole_ to see if their texture changes.
-   When your `Robot` is ontop of _hole_, check  if their texture changes.

#### Laser tests
Please see the [controls for combat](https://github.com/inf112-v20/crawling-crow/wiki/Hvordan-spille-spillet)
-   Check if lasers fire when looking in all four directions by pressing <kbd>F</kbd>. 
-   Check if laser stops on `Robot`s and walls.
-   Check that lasers cross each other fine.

#### Rebooting and archive marker test
-   When a `Robot` is destroyed, it should reboot to `archiveMarker`.
-   When a `Robot` have rebooted 3 times, it should be not able to reboot again. i.e. The robot must be destroyed four 
times for it to be out of the game.

#### Flags and winner tests
-   Move `Robot` to **flag 1**, press <kbd>SPACE</kbd>, check console print `A flag has been visited` appears.
    -   Continue for the other flags in ascending order, pressing <kbd>SPACE</kbd> on each visist. 
    -   When all flags has been visited as explained above, the console should write a sentence telling you have visisted all flags.

#### Conveyor belt tests
-   For each direction
    -   For both `Normal conveyor belt` and `Express conveoyer bolt` 
        -   Move a `Robot` onto on a `conveyor belt`, facing that direction
        -   Press <kbd>T</kbd> to force one round (with one single phase)
        -   Verify that the `conveyor belt` moves the `robot` in its direction
-   For each possible turn
    -   For both `Normal conveyor belt` and `Express conveoyer bolt` 
        -   Move a `Robot` onto on a `conveyor belt`, _next-to and before_ the turn we want to test.
        -   Press <kbd>T</kbd> to force one round (with one single phase)
        -   Verify that the `conveyor belt` moves the `Robot` onto the turn, and rotates the `Robot` 90 degrees in the 
        direction of the turn
-   For each possible turn
    -   For both `Normal conveyor belt` and `Express conveoyer bolt` 
        -   Move a `Robot` onto on a `conveyor belt`, _onto_ the turn we want to test
        -   Press <kbd>T</kbd> to force one round (with one single phase)
        -   Verify that the `conveyor belt` moves the `Robot` to next conveyor belt, but does _not_ rotates the `Robot`.

#### Cog tests
-   Move a `Robot` onto on a `Clockwise turning cog`
    -   Press <kbd>T</kbd> to force one round (with one single phase)
    -   Verify that the cog rotates the robot clockwise
-   Move a `Robot` onto on a `Counter-clockwise turning cog`
    -   Press <kbd>T</kbd> to force one round (with one single phase)
    -   Verify that the cog rotates the robot counter-clockwise

#### Programming cards tests
-   Press <kbd>ENTER</kbd> to verify that the `programming cards` becomes visible on the screen
-   Using the cursor, press a `programming card` and verify a visual indication for the cards position in the register
-   Try to select six `programming cards` and verify that this is not possible
-   Press "Done" to trigger the next round to play
    -   Do this test for several rounds, such that all cards are tested.
        -   Move 1
        -   Move 2
        -   Move 3
        -   Rotate Left
        -   Rotate Right
        -   U-Turn
        -   Move backwards 1 
    -   Verify that your robot moves and rotates according to the cards you selected, in order.
    -   Verify that the number of cards on your hand is dependant on your robots health.
    -   Verify that can only play a number of cards equal to the minimum of (5, 9-number of damage tokens)