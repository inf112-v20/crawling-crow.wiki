## Starte spillet i Debug Mode
Debug Mode er ment for utviklere. For å starte spillet i Debug Mode må man inn i kildekoden og utføre følgende endring:
- Åpne main/java/roborally/utilities/SettingsUtil.java
- Endre `DEBUG_MODE` fra `false` til `true`

## Hva er annerledes i Debug Mode?
Det er et par ting som er annerledes når Debug Mode blir kjørt
- Det blir printet ut en grov rapport av hva som skjer i konsollen
- Runder går ikke videre automatisk, så de må startes manuelt 

## Kontrollere spillet i Debug Mode

### Manipulere faser og runder
Roborally sin "gameloop" er bygget opp av runder. Hver runde igjennomgår 

For å starte en runde manuelt trykker man på <kbd>ENTER</kbd>. Dette vil dele ut programkort og starte timer. Spillet kjører da som ellers ville gjort fram til alle handlinger i runden er utført. 

### Manuelt bevege robot
-   Framover: <kbd>&#8593;</kbd> eller <kbd>W</kbd>
-   Bakover: <kbd>&#8595;</kbd> eller <kbd>S</kbd>
-   Roter til venstre: <kbd>&#8592;</kbd> eller <kbd>A</kbd>
-   Roter til høyre: <kbd>&#8594;</kbd> eller <kbd>D</kbd>

### Skyte lasere
-   Skyte bare din egen laser: <kbd>F</kbd>
-   Skyte alle roboter sin laser: <kbd>G</kbd>

### Other
-   Force one phase to run, expect programming your robot and movement: <kbd>T</kbd>
-   Force five phases to run in quick succesion <kbd> E </kbd>
-   Simulate full round <kbd> SPACE </SPACE>
-   Force cleanup after a round: <kbd> C </kbd>
