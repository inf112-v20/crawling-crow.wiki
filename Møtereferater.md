# Gruppetime 29.01.20 - uke 5
_Alle tilstede_
- Vi begynte på **Obligatorisk Oppgave 1**.
- Avtalte røfflig når vi kunne møtes, men ettersom noen av oss hadde en litt anerledes uke denne uka så ble vi enige om å lage en ordentlig plan på det neste uke (6).
- Svarte på _Deloppgave_ _1_ og _2_.

# Gruppetime 05.02.20 - uke 6
_Alle tilstede_
- Diskuterte prosjektmetodikk og ble enig om elementer av XP
- Ble enig om å bruke norsk på user stories, akseptansekrav og arbeidsoppgaver/issues (beskrivelse). Engelsk som overskrift i issues og engelsk på tester og koding.
- Ett planleggingsmøte minst en gang i uken. Felles gruppetime. 
- Kodemøte eventuelt mer planlegging hvis det trengs. 
- Arbeidsfordeling - alle plukker fra Issues.
- Bruker slack og wiki på git som dumping av dokumenter og bilder osv. 
- Være aktiv på slack, tommel opp hvis du har sett noe. 

# Gruppetime 12.02.20 - uke 7
_Thomas, Tim og Sigmund tilstede; Sol og Lise ikke tilstede pga eksamen_
- Ingen ny oblig.
- Prøvde å spille det fysiske brettspillet, men det var ikke det samme.
- Vi ble enige om hvordan vi skal skille UI og "foretningslogikk". Se issue #21.
    - Skiller det i _packages_ [**roborally.ui**](https://github.com/inf112-v20/crawling-crow/tree/master/src/main/java/roborally/ui) og [**roborally.game**](https://github.com/inf112-v20/crawling-crow/tree/master/src/main/java/roborally/game).
- Gikk gjennom hva [@buzzdead](https://github.com/buzzhead) hadde gjort i branchen [`progress`](https://github.com/inf112-v20/crawling-crow/tree/progress)

# Gruppetime 19.02.20 - uke 8
_Alle tilstede_
- Gått gjennom det som har skjedd så langt i prosjektet. 
- Fått tilbakemelding på forrige oblig (118/125). 
- Begynte på **oblig 2**.
- Enige om å dele opp i mindre grupper for å jobbe sammen, kommuniser bedre, mer konstruktiv kritikk. 
- Akseptansekriterier til User stories. 
- Fått bedre felles forståelse for reglene i spillet.

# Gruppetime 26.02.20 - uke 9
_Alle tilstede_
- Gått gjennom alle punktene i obligatorisk oppgave 2.
- Til nå mangler vi bare klassediagram og bruksanvisning i readme file og det som skal kodes
- Blitt enig om endringer i prosjekttavle
- Omorganisert issues

# Gruppetime 04.03.20 - uke 10
_Alle tilstede_
- Ble enige om GUI
- [Bilde til det vi hadde på tavlen](https://imgur.com/a/R0fY7Xg)

# Gruppetime 11.03.20 - uke 11
_Alle tilstede_
- Tilbakemelding på innlevering:
    - Release: aldri ha todos, men kan ha fix me??
    - Flere tester
    - Tips til tester:
        - should do something? moveplayerleft. 
        - Deskriptive navn
    - 120/125 poeng
- Forrige uke:
    - Lagde translator for tilesID
    - Refaktorering
- Menu; ligger over spillet (spillet er i bakgrunnen)
- Refaktorere:
    - Robotklasser 
    - Endre dx og dy til getneighbour som blir lagt i direction enum
    - ILayers kanskje ikke alt som trengs i interface, gjøres privat i layers --> map
    - Assetmanager: robotene initaliserer seg selv (ikke prioritet)
- Nye navn på robotklassene 
    - robot, robotUI = robotview, robotstate = robotlogic
- Conveyorbelt: 
    - Blir du flyttet av conveyorbelt så skjer roteringen av seg selv på feltet før 
    - Går du oppå conveyorbelt vil du ikke roteres eller flyttes før neste fase

# Gruppemøte 16.03.20 (ikke obligatorisk) - uke 12
_Sigmund sen, resten tilstede_
- Begynte på oblig 3, vente med det resten til neste uke.
- Fortsatt bli bedre kommunikasjon
- Lagt til mvp tag på brukerhistorier som ikke er nice to have
- Gikk gjennom branchen testmenu og merget den med refactoring
### Cleanup plan:
- Game klassen
    - Markér følgende klasser med kommentarer, så det er tydelig at dem bare blir brukt ved bugtest/piltaster. Eventuelt vurdér å fjerne fra koden: (A) Game.firelaser(). (B) Game.getRobot() 
    - robots er lagret i både Game og GameOptions. Velg én plass å lagre dette.
    - Game.removeOutOfBoundsRobots() - refactor method
    - playNextCard() - refactor?
    - moveRobots() - blir bare brukt til funMode? Deprecate?
    - Refaktorer ut noen metoder til egne klasser "Round" og "Fase"
    - getCards() - refaktorere for bedre lesbarhet
- RobotLogic
    - Refactor name of method: backToCheckPoint() (returns to start pos)
- Robot
    - Robot.moveRobot() - vurdér refaktorering av dx dy til enkel verdi (evt Direction)
    - Fikse interfaces etc.
- ProgramCards
    - Refactor -> refactor "DeckOfCards" e.l.
- MakeCards
    - Bruke samme notasjon ved robot? View, Logic etc?

# Gruppemøte 17.03.20 (ikke obligatorisk) - uke 12
_Sigmund ikke her, resten tilstede_
- Begynte på cleanup plan og refactorering

# Gruppetime 18.03.20 - uke 12
_Alle tilstede_
- Fortsatte å gå gjennom clean-up
- Programmerte kort kalles registers, 1 programmert kort er en register.

# Gruppemøte 23.03.20 (ikke obligatorisk) - uke 13

# Gruppemøte 24.03.20 (ikke obligatorisk) - uke 13

# Gruppetime 25.03.20 - uke 13
- Frist for å levere oblig 3

# Gruppetime 01.04.20 - uke 14

# Gruppetime 08.04.20 - uke 15
- Påskeferie 

# Gruppetime 15.04.20 - uke 16

# Gruppetime 22.04.20 - uke 17

# Gruppetime 29.04.20 - uke 18

# Gruppetime 06.05.20 - uke 19
- Fremføringer
- Siste gruppetime?
- Frist for å levere oblig 4 på fredag

# UKE 23
EKSAMEN - lykke til 💯 🤞 🍀 😆 