For [_manuelle tester_](../wiki/Tester), se egen wikiside.

For [_generelle kontroller_](../wiki/Hvordan-spille-spillet), se egen wikiside.

## Starte spillet i Debug Mode
Debug Mode er ment for utviklere. For å starte spillet i Debug Mode må man inn i kildekoden og utføre følgende endring:
- Åpne [main/java/roborally/utilities/SettingsUtil.java](https://github.com/inf112-v20/crawling-crow/blob/master/src/main/java/roborally/utilities/SettingsUtil.java)
- Endre `DEBUG_MODE` fra `false` til `true`

## Hva er annerledes i Debug Mode?
Det er et par ting som er annerledes når Debug Mode blir kjørt
- Det blir printet ut en grov rapport av hva som skjer i konsollen
- Runder går ikke videre automatisk, så de må startes manuelt 

## Kontrollere spillet i Debug Mode

### Manipulere faser og runder
Roborally sin "gameloop" er bygget opp av runder. Hver runde igjennomgår 5 faser, etterfulgt av en oppryddning.

> #### TIPS
> 
> Den mest brukte og trygge debug strategien er som følger:
> - Trykk **alltid** på <kbd>C</kbd> for cleanup. Hindrer mange ulovlige tilstander og exceptions.
> - Bruk piltaster eller WASD for å beveg roboten som ønsket
> - <kbd>T</kbd> for å tvinge fram en hendelser fra elementene på spillbrettet (etterfulgt av <kbd>C</kbd>)
> - <kbd>ENTER</kbd> for simulering av full runde

#### <kbd>ENTER</kbd> For å starte en runde manuelt
- Dette vil dele ut programkort og starte timer. Spillet kjører da som ellers ville gjort fram til alle handlinger i runden er utført. 

#### <kbd>T</kbd> For å tvinge en fase, uten bevegelse
- Beveger samlebånd
- Roterer tannhjul
- "Pushers" skubber
- Lasere skytes
- Registrerer reparasjonsfelt og flagg
- **OBS: utfører IKKE cleanup** Spillet er da i en state som muligens ikke er lovlig

#### <kbd>C</kbd> For å tvinge en cleanup
- Setter ødelagte roboter tilbake på kartet dersom dem har flere reboots
- Fjerner kort fra registeret, og eventuelt låser kort
- Dette vil sette spillet tilbake i en lovlig tilstand, dersom noe man gjør i debug bryter med spillets regler. 

#### <kbd>E</kbd> For å tvinge en full runde, uten bevegelse
- Kjører 5 faser raskt etter hverandre. 
- Utfører cleanup etter alle fasene er utført. 

#### <kbd>SPACE</kbd> For å tvinge en enkel fase, uten bevegelse, etterfulgt av cleanup
- Cleanup blir kjørt 2 sekunder etter fasen for å sørge for at alle animasjoner er ferdig.

### Manuelt bevege robot
-   Framover: <kbd>&#8593;</kbd> eller <kbd>W</kbd>
-   Bakover: <kbd>&#8595;</kbd> eller <kbd>S</kbd>
-   Roter til venstre: <kbd>&#8592;</kbd> eller <kbd>A</kbd>
-   Roter til høyre: <kbd>&#8594;</kbd> eller <kbd>D</kbd>

### Skyte lasere
-   Skyte bare din egen laser: <kbd>F</kbd>
-   Skyte alle roboter sin laser: <kbd>G</kbd>
