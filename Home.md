# IDE

# Oversikt

Dette er en implmentasjon av et utviklingsmiljø for eget bruk, i første omgang for utvikling av systemsoftware og fullstack-applikasjoner. Det er ment å kunnes støtte så mange programmeringsspråk og teknologier som en ønsker, men i første omgang Java, Javascript, HTML og CSS.

## Ordforklaringer
 - cross reference er kryssreferanser i kildekoden, slik og slik metode kaller på sånn og sånn, denne variabelen er referert til her og der, disse tre klassene arver fra denne osv.

## Motivasjon

Dagens IDEer er fullspekka med funksjonalitet men er
 - distribuert som store programmer. 
 - lang oppstartstid.
 - gjør en masse indeksering og mellomlagring på disk, noen ganger like mye plass som selve kildekoden og byggefiler.
 - bruker mye minne, har en tendens til å kjøre tregere over tid.
 - generelt "sluggish" kjøring, dvs at den ikke oppdaterer like fort som en taster.
 - har en egen modell/egne filer for prosjektene i stedet for kun å benytte de fra byggesystemet (f.eks maven).
 - må ofte installere en del tilleggsprogrammer (extensions) for å kunne støtte det en ønsker.
 - har mange begreper og menyer som er forvirrende eller bare virker som er i veien.
 - masse opsjoner som en ikke benytter.
 - flere måter å gjøre det samme på, hvor brukeren ville være tilfreds med hvilken som helst av dem om kun var denne som var tilgjengelig.
 - tar opp mye skjermplass på funksjonalitet som en ikke benytter.
 - dårlig integrasjon med byggesystem, IDEen sin kompilator blir forvirret om en bygger fra kommandolinja.
 
 I stedet kan en skrive sin egen som ikke har disse problemene, det er verdt bryet siden man da får noe som er tilpasset ens behov og ønsker.
 

## Målsetninger

Som overordna mål, være en IDE som fungerer uten noe ekstra extensions eller fjimsfjams, man åpner et prosjekt like raskt og enkelt som å åpne notepad for å editere en tekstfil. IDEen skal være en enkelt eksekverbar fil, ikke nødvendig med noe installasjonsprogram eller installasjonskatalog.

Ellers stort sett å unngå problemene nevnt over
 - fokus på editering av kildekodefiler.
 - keyboard-drevet (men med menyer på toppen av vinduet der en kan se hvilke keyboard shortcuts som gjelder)
 - kun benytte seg av prosjektfilene, kan starte IDEen fra kommandolinja med _ide katalognavn_ som vil da laste inn hele prosjektet fra scratch uten noe caching.
 - evt bruker-spesifikk lagring (åpne filer f.eks) skjer i vanlig .settings katalog for applikasjonen, med referanse til katalogen det gjelder for, litt slik som vi-editoren.
 - ingen indeksering på disk, å scanne nødvendige filer for cross referencing av koden tar bare sekunder for det meste av funksjonalitet (jar-filer er zip-filer så kan finne klassenavn bare ved å lese indeksen i zip-fila, trenger å lese bytekoden bare for enkelte typer refaktorering og dette tar også bare et minutt ca og kan gjøres etter oppstart)
 - lavt minneforbruk
 - syntax highlghting, cross referencing, refactoring, kodegenerering og de andre ofte bruke funksjonalitetene.
 - gjenbruke kode fra kompilatoren.
 - native look&feel i UIet.

## Kanskje-målsetninger
 - debugger. Bruker stort sett aldri debugger, ser i stedet på logger.

## Ikke-målsetninger
 - extensions. IDEen skal støtte det man trenger uten egen installasjonskatalog.
 - støtte for mange forskjellige programmeringsspråk, dette er for eget bruk. Det skal likevel være enkelt å legge til støtte for nye språk.
 - er ikke ment å lage noe som andre kan bruke, men lager det som om så var tilfelle.
 - mulighet for å flytte rundt om på del-vinduer i IDEn. Den vil i stedet ha en enkelt praktisk måte å organisere informasjon på i UIet som alle kan kjenne seg igjen i.

# Status

Ikke helt klart til bruk men nærmer seg, har støtte for syntax highlighting og søking og mye er gjort på cross reference av kode (som danner grunnlag for mye av refaktorerering og code completion funksjonene)

Den kan lese inn sitt eget prosjekt og åpne nødvendig vindu på rundt ett sekund, som er nesten like raskt som å starte en teksteditor. Dette kan muligens optimaliseres ytterligere ved å lese inn prosjekt-filene fra byggesystemet etter at en viser UI og oppdatere UI dynamisk.

Oppstart vil da være:
 1. synkront lese inn fil fra settings-fila og se etter om er noe lagret unna for denne prosjektkatalogen.
 2. synkront lese inn fila som evt. var under editering tidligere.
 3. vise hovedvindu med tabs med alle filnavnene og vise fila som var under editering tidligere.
 4. asynkron parsing av åpne filer, og generere cross referene indeks for disse i minne.
 5. asynkron innlesing av projektfilene (pom.xml for maven)
 6. asynkron innlesing av alle klassenavn fra allerede bygde kildefiler (i target-katalogen som maven bygger i f.eks)
 7. asynkron parsing av åpne kildefiler, for syntaks highlighting
 8. asynkron start av kompilering for å vise feilmeldinger i "Build issues", bruker her offisielle kompilatoren fra JDKen.
 9. asynkront lese inn alle klassenavn fra eksterne biblioteker og legge til i cross reference.
 10. asynkront scanne hele bytekoden i eksterne biblioteker og legge til i cross reference.

Alt som skjer asynkront vil knapt merkes for en anvender sjelden avansert cross reference funksjonalitet første minuttet etter IDEen har startet. I så tilfelle kan man bare vise en melding om at "The cross reference is not completely scanned yet so this information may be incomplete"

# Design

## Generelle design-målsetninger
 - native look&feel.
 - SWT for brukergresesnitt men skille denne koden mest mulig ut så kunne porte til Swing eller JavaFX om ønskelig,
 - ikke noe avansert container- eller IoC rammeverk teknologi som f.eks OSGI (Eclipse) eller Spring. Her er det rask kjøring som gjelder og da bruker en bare vanlig instansiering av objekter.
 - mest mulig kode er uavhengig av språk som editeres slik at enkelt å legge til nye språk, gjennom gode abstraksjoner.
 - generisk byggesystem-motor så enkelt kan støtte flere (maven/gradle/make).
 - maks gjenbruk av kode fra andre prosjekter, spesielt fra kompilatoren.
 
## Moduler

En IDE består av flere deler som man kan implementere noenlunde modulært.
 - byggesystem
 - oppstart
 - inkrementell kompilator
 - prosjektview
 - tekst editor
 - cross reference
 - filsøk
 - syntax highlighting
 
### Byggesystem

Bare for Java eksisterer det mange byggesystemer: maven, gradle, ivy, ant og sikkert flere. Av disse er det maven som er mest brukt så første pri var å støtte dette.

For maven og tilsvarende prosjekter lastes byggefilene inn i en modell som har et generisk API for å hente ut informasjon.

Videre så har alle byggesystemer en basis i bunn som er generisk og delt mellom de, de kan uttrykkes som avhengigheter slik de er gjort i make (byggesystemet for C programmer)

```
target : prerequiste1 prerequisite2 prerequisite3 ... prerequisiten
      kommandolinje for å bygge target
```

For å bygge en exe-fil så kan da dette være

```
test.exe : test.c
   gcc -o test.exe test.c
```
   
Så kan en skrive make test.exe for å bygge. Enkelt og greit.

Hver prerequisite i en makefil kan også være et target, så om en ville legge til linking som separat steg over så fikk en

```
test.o : test.c
   gcc -c -o test.c

test.exe : test.o
   gcc -o test.exe test.o
```

Det interne byggesystemet er designet for å generere en datamodell i minne lignende make sin over ut av avhengighetene hentet ut fra byggefilene. Man har da denne enkle target/prerequisite/action modellen å operere på, i stedet for de noe komplekse byggefilene til maven med flere.

Så en har da en høynivå modell som tilsvarer f.eks pom-filene i maven, ut fra dette genereres ved bygg make-lignende avhengighetsmodell som beskrevet over (kan caches men må da finne avhengighetsmodell igjen om en endrer i noen av pom-filene)

Denne modellen er enkel å parallellisere ut til et antall tråder. For hver action spesifiserer man hva som er constraint
 - CPU-bound - kompilering kildefiler, de er oftest i disk-cache og dette kan parallelliserers ut til antall CPU cores.
 - IO-bound - scanning av biblioteker, bør ikke parallelliseres (disken kan bare lese ett sted av gangen, mulig SSDer kan lese fra flere).
 - network-bound - nedlasting av biblioteker fra ekterne repositories. Kan parallelliseres så mye man vil innenfor sunn fornuft.

Ut fra dette kan man kjøre en ganske enkel algoritme for parallelle bygg:
 1. man starter med en flat liste over alle targets (men alle targets har liste over sine prerequiesites igjen som igjen fungerer som targets, med mindre de er kildefiler)
 2. gå gjennom alle targets og sjekk hvert av dem rekursivt om alle prerequisites er bygd, i så fall ta target ut av listen og kjøre action som bygger. Om noen av prerequisites har feilet så markerer man dette target som feilet også.
 3. gjør punktet ovenfor igjen inntil alt som kan bygges er bygd eller feilet, dvs listen over targets som skal bygges er tom.
 
Koden for dette blir noe mere kompleks enn en vanlig for-løkke siden det skjer asynkront. Litt som for Javascript callbacks til REST-kall så må man kalle på denen byggerutinen igjen når ethvert asynkront (subtråd) kall er ferdig.
Internt benyttes enkle køer for å sende events om når actions eksekvert på subtråder er ferdig tilbake til hovedtråden. Hovedtråden vil så gå gjennom alle targets igjen. Dette bidrar til å holde koden enkel ved at all synkronisering mellom trådene som parallelliserer skjer på køene og ikke i selve algoritmen, sistnevnte kjører kun i hoved-tråden for bygget (som gjerne kunne være samme tråden som UI kjører på).

## Oppstart

Oppstarten benytter seg av byggesystemet siden oppstarten også kan uttrykkes som avhengigheter, og byggesystemet allerede implementerer parallellisering. I gamle dager fantes det oppstarts-system for operativsystemer som benyttet seg av make for å parallellisere, så dette er ikke en ny tanke. Dagens systemd på Linux som erstatter init-scriptene er også basert på en slik avhengighets-modell men er noe mere avansert på å sjekke status på oppgavene som er startet, må også kunne gjøre shutdown i motsatt rekkefølge osv.

## Inkrementell kompilator

Siden byggesystemet er modellert etter make så støtter det inkrementell kompilering slik som det er. Om en kjøre make på et C-prosjekt og kjører bygget igjen så tar det nesten ikke noe tid. Største issue med make er at nøstede prosjekter ikke fungerer så bra, dette er ikke noe problem i IDEen siden en har hele prosjektmodellen fra alle byggefilene i minne på en gang og kan finne alle avhengigheter på tvers av moduler.

## Prosjektview

Alle filer i prosjektet har en egen ResourcePath som benyttes til å vise project view (treeviewer i UIet). Denne hentes fra modellen til byggesystemet. ResourcePathen fungerer som en URL path til hver enkelt ressurs som kan editeres eller bygges via byggesystemet.
Om en velger en fil for editering vil en da sende ResourcePathen for denne til editor-modulen for visning.

## Tekst editor
Tekst editoren benytter seg av SWT sin StyledText widget som er samme som Eclipse bruker, denne gir mulighet for å vise farger og font-styles slik som er vanlig i IDEer.
StyledText gir mulighet for å separere modellen for teksten som editeres ut av widgeten.
Her er det flere modeller jeg har jobbet på:
 - en enkel som bare lagrer teksten i en String
 - en som er lagd for editering av større filer, denne lagrer alle endringer som diff-er (inntil en lagrer til disk) slik at en ikke behøver flytte store mengder data i minne ved editering om det er ei stor fil. Diffene kan også fungere som undo/redo buffer.
 
## Cross reference

Cross reference er hentet fra kompilator-prosjektet der den benyttes i resolve-fasen. Om en tenker etter så er det samme informasjon som trengs der: hvilke klasser arver fra hvilke, hva som kaller på hva, hvor er variabler definert osv.

Modellen for dette er utelukkende i minne og lagrer det meste i int og long arrays for å spare plass og ungå mye minneallokering. Enkelt fortalt blir hver type (klasse, interface, enum), metodesignatur, medlemssvariabel osv. allokert et sekvensnummer. Dette gjør at en kan stort sett gjøre direkte indeks-oppslag for å finne informasjon, en behøver hashmaps mest for å slå opp tekststrenger som metodenavn. Hashmaps er kjappe de også men direkte indekser gir raskere oppslag.
Indeksene vil kunne oppdateres etterhvert som en gjør endringer i kildefilene ved å bare allokere nye sekvensnummer (om en legger til en metode eller variabel). Dette kan virke som noe som tar mye minne men for et mellomstort prosjekt burde det kun være noen få MB, ikke noen grunn til å skrive til disk.

VM-prosjektet vil også benytte seg av samme type allokering av sekvensnummer og codemap siden den trengs der også. Dette er noe av grunnen også til at den bruker numeriske sekvensnummer, for å raske oppslag og flere treff i CPU-cachen.

## Filsøk

Filsøk er ganske rett frem, en bare laster inn og søker i tekstfilene etter å ha matchet med et glob-pattern (*.java, *.xml).

## Syntax highlighting

Syntax highlighting kan gjøres både ved enkle regular expressions og ved å titte i parse-treet.
Begge deler støttes men sistnevnte er mest praktisk siden en ønsker syntax highlighting av medlemsvariable og dette er ikke noe en kan gjøre kun ved å benytte seg av regular expresions.

## Minnebruk

Minnebruk kan reduseres på flere måter.
 - benytte seg av kompilatorens binære parse-tree modell.
 - evt. kun holde i minne parse-treet for fila som en editerer på. Om switcher til en annen fil så kan man re-parse denne raskt nok.
 
 ## Brukergrensesnitt
 
I et vanlig brukergresesnitt og spesielt i en IDE er det mange menyvalg som er kontekst-spesifikke, f.eks "Cut" gjør bare mening om en har valgt en blokk med tekst i editoren. Det er også flere måter å gjøre operasjoner på.

Dette løses ved tre entiteter i modellen, Action, Context og View.
Et View er en del av UIet, ProjectView eller en teksteditor for en fil er eksempler på views.

Alle views implementerer en metode for å hente ut hvilke contexts som er aktive til en hver tid (SourceFileContext, SelectedTextBlockContext, ...) og vil også kalle på en listener ved oppdateringer av disse og sende med en liste av aktive Contexts.

Alle actions slik som CutAction implementerer en isAppliccable(List<Context> contexts) for å sjekke om menyvalg skal være aktivt eller ikke. I tillegg har de en perform(List<Context> contexts) for å utføre action.
Ved hvert kall fra noen av listenerene på View typene så oppdaterer man menyvalgene med tanke på om de skal være aktivert eller ikke.

## Oversettelser

Siden er kun ment for eget bruk så er det ikke så aktuelt men legger inn støtte uansett for oversettelser hvor en har enum-er for hver tekst og så et enkelt API for å hente teksten for disse.
