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
Roborally sin "gameloop" er bygget opp av runder. Hver runde igjennomgår 5 faser, etterfulgt av en oppryddning.

**For å starte en runde manuelt** trykker man på <kbd>ENTER</kbd>. 
- Dette vil dele ut programkort og starte timer. Spillet kjører da som ellers ville gjort fram til alle handlinger i runden er utført. 

**For å tvinge en fase, uten bevegelse,** til kjøre trykk: <kbd>T</kbd>. 
- Beveger samlebånd
- Roterer tannhjul
- "Pushers" skubber
- Lasere skytes
- Registrerer reparasjonsfelt og flagg
- **OBS: utfører IKKE cleanup** Spillet er da i en state som muligens ikke er lovlig

**For å tvinge en cleanup**: <kbd>C</kbd>.
- Setter ødelagte roboter tilbake på kartet dersom dem har flere reboots
- Fjerner kort fra registeret, og eventuelt låser kort
- Dette vil sette spillet tilbake i en lovlig tilstand, dersom noe man gjør i debug bryter med spillets regler. 

**For å tvinge en full runde, uten bevegelse** trykk <kbd>E</kbd>
- Kjører 5 faser raskt etter hverandre. 
- Utfører cleanup etter alle fasene er utført. 

**For å tvinge en enkel fase, uten bevegelse, etterfulgt av cleanup** trykk på <kbd>SPACE</kbd>
- Cleanup blir kjørt 2 sekunder etter fasen for å sørge for at alle animasjoner er ferdig.

### Manuelt bevege robot
-   Framover: <kbd>&#8593;</kbd> eller <kbd>W</kbd>
-   Bakover: <kbd>&#8595;</kbd> eller <kbd>S</kbd>
-   Roter til venstre: <kbd>&#8592;</kbd> eller <kbd>A</kbd>
-   Roter til høyre: <kbd>&#8594;</kbd> eller <kbd>D</kbd>

### Skyte lasere
-   Skyte bare din egen laser: <kbd>F</kbd>
-   Skyte alle roboter sin laser: <kbd>G</kbd>
