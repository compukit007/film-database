# Film database

Handleiding met plaatjes: zie de bestanden bij de nieuwste versie (Releases): Handleiding.Film.database.pdf

Klopt er iets niet, of heb je een vraag of een idee? Mail naar compukitprive@gmail.com

```nFilm database
Film database
=============
(c) 2026 Compukit. Alle rechten voorbehouden. Gratis voor eigen gebruik; niet aanpassen, verkopen of
als eigen werk verspreiden.

Er is ook een handleiding met plaatjes: "Handleiding Film database.pdf" (en als Word-bestand).
Je opent hem ook met de knop Handleiding, rechtsonder in het hoofdmenu.
Daarin staan ook "Hoe doe ik...?" en "Problemen oplossen". Vanaf versie 2026.12.3 staat elk onderdeel
erin, met uitleg en plaatjes (ook downloads, dubbele films en series, Alles op zijn plek, Films die ik
mis, Lijst vergelijken, Bewerken, Reeksen bij elkaar, Genres beheren en 18+).

Klopt er iets niet, of heb je een vraag of een idee? Mail naar: compukitprive@gmail.com
Zet er zo mogelijk bij wat je deed, een schermafbeelding van de melding en welke versie je hebt
(hoofdmenu > Info, rechtsonder). Stuur nooit je wachtwoorden of sleutels mee.

Starten: dubbelklik op "Database.exe".
(Het programma heette eerst "Film database.exe". Heet het bij jou nog zo, dan krijgt het bij een
volgende update vanzelf de nieuwe naam. Maak je snelkoppeling daarna opnieuw.)
Laat "Database.exe.config" ernaast staan: daardoor kan het programma ook bij bestanden
met een heel lange naam of in heel diepe mappen (meer dan 260 tekens).

De eerste keer starten kan even duren (soms een halve minuut of langer): je virusscanner
controleert het programma eerst. Even geduld dus, en niet steeds opnieuw dubbelklikken.
Krijg je in die tijd deze melding:
  "Het besturingssysteem heeft momenteel niet de juiste configuratie om deze toepassing uit te voeren."
dan is de virusscanner nog bezig. Klik op OK, wacht een minuutje en start het programma opnieuw.
Blijft het gebeuren, of zegt de virusscanner dat het programma verdacht is? Zie onderaan
(Let op: sommige virusscanners ...).

Is er nog geen database (bij Films, Series, 18+ of Opera's), dan vraagt het programma wat het moet doen:
  Ja = op de plek die bij Instellingen staat een nieuwe, lege database maken
  Nee = Bladeren: kies een database die je al hebt, of typ in het venster een nieuwe naam
        (bijv. Opera.mdb); dan maakt het programma die in de map waar je staat.
De plek die je kiest wordt onthouden (zie ook Instellingen).


Wat doet het programma?
-----------------------
Film database houdt je hele film- en seriesverzameling bij: welke films en afleveringen je hebt,
waar ze staan, in welke kwaliteit, en met de gegevens en posters van TMDb erbij. Daarnaast helpt
het bij het binnenhalen en opruimen van downloads.

Het hoofdmenu:
- NZB-wachtwoorden uitlezen: haalt de wachtwoorden uit nieuwe NZB-bestanden en bewaart ze.
- Rar's uitpakken: pakt downloads uit met die bewaarde wachtwoorden.
- Films sorteren (bij Films en series, Goed zetten): zet nieuwe films in genremappen (Actie, Komedie, ...). Heb je de film al,
  dan zegt hij dat (en of de nieuwe beter is). Een verzameling wordt per film bekeken.
  Een map met meerdere bestanden zonder S01E01 erin: elk bestand wordt bij TMDb nagekeken. Zijn het
  geen films, dan zoekt hij de map bij de series van TMDb op. Passen de bestanden bij die serie (de
  serienaam, een nummer of de naam van een aflevering staat erin), dan wordt het als serie gesorteerd
  (vanaf versie 2026.12.3). Kent TMDb de serie niet, kies hem dan zelf bij "Gevonden film".
  Bij "Sorteren naar" kies je waar de genremappen komen (leeg = in de map met films zelf).
- Afspeelbaar controleren: kijkt of de Chromecast/Kodi de films in een map kan afspelen.
  Zo niet, dan kun je ze apart zetten om om te zetten. Na het verplaatsen gaan de restjes van het
  downloaden (rar, par2, _brokenlog.txt) naar de prullenbak en gaat de lege oude map weg.
- Rommelbestanden repareren: geeft downloads met rommelnamen hun echte naam terug en
  repareert kapotte downloads (met par2). Als alles klaar is, krijg je een melding.
  Na het herstellen gaan alleen de par2-bestanden en bestanden met een echte rommelnaam (zonder
  extensie) naar de prullenbak. (Vanaf versie 2026.12.4: eerder konden ook gewone bestanden die niet in
  de par2 stonden, zoals .vob of .m2v, mee weggegooid worden.)
- Converter: alles wat omzet, in vier groepen (DVD / ISO maken, MKV maken, MP4 maken, AVI maken),
  zonder kwaliteitsverlies (er wordt niets opnieuw gecodeerd), behalve
  de drie knoppen naar DVD-ISO (bij DVD / ISO maken). Bij MKV, MP4, AVI, Blu-ray en DVD-ISO kun je bij Toevoegen...
  ook een los bestand kiezen (knop Bestand...): dan wordt alleen dat ene bestand omgezet. Daarin:
  Dvd naar ISO: maakt van dvd-mappen (VIDEO_TS) losse ISO-bestanden.
    Met het vinkje gaat de dvd-map daarna naar de prullenbak, alleen als de ISO nagekeken is (dat werkt ook
    op een netwerkschijf). Staat de ISO er al ("Bestaat al"), vink hem dan aan: de ISO wordt alleen
    nagekeken en klopt hij, dan gaat de dvd-map alsnog naar de prullenbak.
  ISO naar DVD: maakt van ISO-bestanden weer gewone dvd-mappen (VIDEO_TS, AUDIO_TS; bij een blu-ray
    BDMV). Windows opent de ISO zelf en alles wordt gekopieerd en gecontroleerd; geen extra programma
    nodig. De map komt in "Dvd-map in" (leeg = naast de ISO). Met het vinkje gaat de ISO daarna naar de
    prullenbak. Daarna: Films en series > Database bijwerken.
  MP4/AVI/M2TS naar MKV: zet mp4's, avi's en m2ts's (losse blu-ray- of camerabestanden, ook .mts) in een mkv;
  beeld en geluid blijven precies hetzelfde, ondertitels naast de film gaan mee
  (vinkje weg = zonder). Vink zelf aan wat je wilt, of klik op Alles aan.
  De mkv komt in de map bij "MKV opslaan in" (leeg = naast de film).
  (Een avi die de Chromecast niet afspeelt, speelt hij als mkv meestal ook niet af: het beeld blijft hetzelfde.)
  Staat MKVToolNix (gratis) er nog niet op, dan vraagt het programma
  of het geinstalleerd mag worden (via winget van Windows; staat winget nog uit, dan zet het programma
  het eerst aan). Met het vinkje gaat de mp4 daarna naar de
  prullenbak (alleen als de mkv gecontroleerd is) en staat de film als mkv in de database.
  MKV naar MP4: het omgekeerde, met het gratis programma FFmpeg (het programma vraagt of het geinstalleerd
    mag worden, net als MKVToolNix). Ondertitels als tekst (srt) gaan mee; ondertitels als plaatje (van
    een dvd of blu-ray) kunnen niet in een mp4 en vallen weg. Met het vinkje gaat de mkv daarna naar de
    prullenbak (alleen als de mp4 gecontroleerd is) en staat de film als mp4 in de database.
  MKV naar AVI: zet een mkv weer in een avi (met FFmpeg). Alleen als beeld en geluid in een avi passen,
    zoals DivX/XviD met mp3 of ac3; anders wordt die mkv overgeslagen (bijv. HEVC/x265). Ondertitels als
    tekst komen als .srt naast de avi. Met het vinkje gaat de mkv daarna naar de prullenbak (alleen als de
    avi gecontroleerd is) en staat de film als avi in de database.
  MP4 naar AVI en AVI naar MP4: hetzelfde idee, met FFmpeg. MP4 naar AVI alleen als beeld en geluid in
    een avi passen (ondertitels als tekst komen als .srt ernaast). Bij AVI naar MP4 gaan losse
    ondertitels naast de avi mee in de mp4. Met het vinkje gaat het origineel daarna naar de prullenbak
    (alleen als het nieuwe bestand gecontroleerd is).
  Blu-ray naar MKV: maakt van een blu-ray-map (BDMV) of blu-ray-ISO een mkv met MKVToolNix. Het
    programma kiest zelf de hoofdfilm (de afspeellijst met de meeste filmdata); alle geluidssporen,
    ondertitels en hoofdstukken gaan mee, en losse srt's naast de blu-ray ook. Heet de map een rij losse
    letters, dan komt de naam uit bdinfo.txt (als die er is). Alleen voor blu-rays
    die niet beveiligd zijn. De mkv komt in de map van de film (bij een ISO: naast de ISO).
    Met het vinkje gaat de map BDMV of de ISO daarna naar de prullenbak.
  Ondertitels in MKV zetten (bij MKV maken): zet losse ondertitels (Film.srt, Film.nl.srt ...) in de
    mkv zelf, met MKVToolNix. Beeld en geluid blijven hetzelfde. Ondertitels met een andere naam kies
    je zelf met Ondertitels kiezen... (ook meer tegelijk, met Ctrl). Is de nieuwe mkv gecontroleerd,
    dan gaat de oude naar de prullenbak en krijgt de nieuwe dezelfde naam. Met het vinkje gaan de
    losse ondertitels daarna ook naar de prullenbak.
  Blu-ray naar MP4: hetzelfde, maar in een keer naar een mp4 (met MKVToolNix en FFmpeg). Geluid dat niet
    goed in een mp4 past (TrueHD/Atmos, PCM) wordt overgeslagen; het gewone Dolby Digital-spoor gaat
    wel mee. Ondertitels van de blu-ray (plaatjes) kunnen niet mee, losse srt's wel. Eerst komt er een
    tijdelijke mkv naast de mp4: zorg voor ongeveer twee keer de film aan vrije ruimte.
  AVI, MP4 en MKV naar DVD-ISO: maakt van een film een echte dvd als ISO (map VIDEO_TS met VOB-, IFO- en
    BUP-bestanden) voor een gewone dvd-speler, met een menu: Film afspelen, Hoofdstukken (elke 5 minuten,
    met plaatjes), en Ondertitels en Geluid als die er zijn. Titel en poster komen uit de database.
    Ondertitels (los of in de film, alle talen) zijn echte dvd-ondertitels: aan en uit met de
    afstandsbediening; Nederlands staat bij het starten aan. Geluid wordt AC3 (hoogstens 8 sporen, NL en EN eerst).
    Het beeld wordt WEL opnieuw gemaakt (dvd-kwaliteit, PAL), dus een HD-film wordt minder scherp, en
    het duurt ongeveer zo lang als de film. Tot ongeveer 2,5 uur past het op een gewone dvd (4,7 GB),
    langer = dubbellaags (8,5 GB). Nodig: FFmpeg en DVDStyler (gratis; het programma vraagt of ze
    geinstalleerd mogen worden). Vrije ruimte: ongeveer twee keer de dvd.
    Met het vinkje "naar de prullenbak" gaat het origineel weg, alleen als de ISO gecontroleerd is.
  Bij alle omzetters naar mkv, mp4, avi of dvd-ISO krijg je een melding als alles klaar is.
- Films en series: je hele verzameling bekijken, per genre, zoeken, series met seizoenen,
  verzamelingen (bijv. alle Harry Potter-films). Hier zitten ook:
    Alle films          - alleen de films; de series staan bij Series (bij Soort kun je Alles kiezen)
                          (bij Soort Films: Locatie is de hele map, zonder Aflevering, Bestand en Map)
                          (kolommen verslepen = andere volgorde; rechtsklik op de kopjes = kiezen
                          welke kolommen je ziet; per soort lijst onthouden, bij 18+ apart)
                          (Laten zien als..., Films uit een collectie los: alle films los in de lijst
                          in plaats van samen op een regel. Alleen je collecties zien: Zoeken,
                          Filmcollecties.)
                          Andere film of serie kiezen... (de knop heette eerst Andere film kiezen):
                          kies met Ctrl of Shift meer films tegelijk, dan zoek je maar een keer en worden
                          ze allemaal aan die film gekoppeld (of afleveringen van die serie).
    Database bijwerken  - je mappen doorzoeken en alles bijwerken (doe dit na elke verandering)
                          (kleiner dan 10 MB, samples en trailers slaat hij over; extra's in de map
                          Extras van een seizoen komen wel mee, ook als ze klein zijn)
                          Daarna zie je wat er nieuw bij is gekomen en wat er bij TMDb bij gevonden is:
                          oranje = twijfel (naam lijkt niet op TMDb), grijs = niet gevonden.
                          Klopt het niet: Andere film of serie kiezen...
                          Ongeveer een keer per half jaar vraagt het of het de gegevens van TMDb mag
                          nakijken (verplicht: volgens de regels van TMDb mag je ze niet langer dan 6
                          maanden bewaren zonder ze opnieuw op te halen). Wat je zelf hebt ingevuld
                          blijft staan. Stoppen mag, de volgende keer gaat het verder.
    Locaties            - de mappen waar je films staan
    Dubbele  >          - een menu met Dubbele films en Dubbele series (zie hieronder)
    Dubbele films       - films die je vaker hebt, met welke versie de beste is
                          (Andere film...: is een versie eigenlijk een andere film of een ander jaar?
                          Koppel hem aan de goede film; daarna kan het bestand ook die naam krijgen)
    Dubbele series      - afleveringen die je vaker hebt, per seizoen
                          (Ander nummer...: heeft een aflevering het verkeerde nummer in de naam? Kies het
                          goede seizoen en nummer; het bestand krijgt de nieuwe naam en gaat naar de map
                          van dat seizoen. Kijk bij twijfel eerst met Afspelen of het echt dezelfde is.)
                          (Alle seizoenen opruimen...: eerst een lijst met de dubbele afleveringen van alle
                          seizoenen van die serie. Kijk na, verander wat je wilt, en klik op Opruimen...)
    Goed zetten         - een menu met Alles op zijn plek (films en series netjes in de
                          goede map zetten; je kiest zelf films, series of allebei),
                          Afleveringen goede naam en Titels in de bestanden
                          en Films sorteren (nieuwe films in genremappen zetten)
                          (Een film uit een groep houdt zijn eigen map, in de map van de groep.)
                          (Geen genremappen, bijv. een downloadmap? Dan krijgt elke film een eigen
                          map met de nette naam, of zijn eigen map krijgt de nette naam.)
    Bewerken            - zelf titel, jaar, genre, reeks en omschrijving invullen
    Samen in een groep  - gekozen films (Ctrl of Shift) samen in een eigen groep zetten, bijv.
                          alle films van Bud Spencer. In de lijst een regel; dubbelklik = de films
    Uit groep halen     - de gekozen films uit de groep halen (alleen te zien bij een film in een
                          groep). Er wordt niets verplaatst
    Afspelen / Afspelen op Kodi / Map openen
  Sorteren: klik in de lijst met films (en in de lijst met series) bovenaan op de naam van een
  kolom, bijv. Titel, Jaar, Grootte of Map. De lijst staat dan op volgorde van die kolom.
  Klik nog een keer op dezelfde kolom voor de omgekeerde volgorde (oplopend / aflopend).
  (In sommige lijsten, zoals Herkennen en Dubbele uitzoeken, kan dat niet: daar moeten de
  regels die bij elkaar horen bij elkaar blijven staan.)
- Laten zien als...: je films niet als lijst, maar als Boekenkast (hoesjes op planken), Posterwand,
  Kaartjes, Tijdlijn, Videotheek (een plank per genre) of Bioscoop. De knop zit onder de films, en
  rechtsboven bij series, opera's en concerten. Elk onthoudt zijn eigen keuze. Alles bij elkaar
  instellen: Instellingen, tabblad Algemeen, onder Weergave. Lijst = weer de gewone lijst.
- 18+ films: dezelfde mogelijkheden, maar in een eigen, aparte database (eventueel met wachtwoord).
  Bij 18+ Sorteren: Negeren = die film komt bij Bekijken niet meer in de lijst, tot je hem
  weghaalt bij Genegeerd... (Niet meer negeren). Er wordt niets verplaatst of verwijderd.
- Reeksen bij elkaar: films en series die bij elkaar horen samen in een map zetten.
- Lijst maken: een lijst van je films (Excel, webpagina of tekst). Je keuzes worden onthouden.
- Instellingen: mappen, programma's, sleutels, Kodi's, de taal en een tabblad Donatie.
- Gezien: klik op een film of aflevering en dan rechts op Gezien... Kies vandaag of een andere datum.
  De datum staat in de kolom Gezien. Een heel seizoen: open het, druk op Ctrl+A en klik op Gezien...
  Gebruik je Kodi of Plex? Kies bij Gezien... voor Overnemen van Kodi of Plex...
  Bij de seizoenen en in de lijst Series zie je hoeveel je er gezien hebt (bijv. "4 van 6"), en in de
  kolom Volgende welke aflevering je nu kunt kijken.
- Acteurs: klik op een film, aflevering of serie en dan rechts op Acteurs... Je ziet wie erin spelen
  en wie de regie deed, hoe oud ze toen waren, waar ze geboren zijn, en welke films en series je nog
  meer van die persoon hebt. Zelf iemand zoeken: Films en series, Zoeken,
  Acteurs en regisseurs... Bij 18+ zit in dat menu Acteurs... (uit je eigen database).
  Of klik in het vak rechts op een van de blauwe namen achter Met: en je bent meteen bij die persoon.
- Kijklijst: Films en series, knop Kijklijst... Zet er films en series op die je nog wilt zien. Je ziet
  wanneer ze uitkomen, of wanneer het nieuwe seizoen begint. Met Nieuwe seizoenen van mijn series kijkt
  het programma bij al je series of er iets nieuws komt.
- Gezien, niet bewaard: Films en series, knop Gezien, niet bewaard... Films en series die je gezien
  hebt maar niet (meer) hebt. Gooi je iets weg dat op gezien staat, dan komt het hier vanzelf bij.
- Genre: een kolom in de lijsten. Staat een film in een genremap, dan is dat zijn genre. Gebruik je geen
  genremappen, dan is het het genre van TMDb. Per genre werkt nu ook zonder genremappen.
- Zoeken in de lijst: kies naast het zoekvak Overal, Op titel of Op acteur. Het programma onthoudt het.
- Vakjes TMDb, Trailer en MovieMeter (rechts, onder de titel): meteen naar die bladzijde, of naar de
  trailer op YouTube. De slogan staat boven de omschrijving, het land eronder.
- Kolommen Land en Geluid (talen van het geluid, bijv. NL, EN): zet je aan met rechtsklik op de kopjes.
  Ze worden gevuld bij Database bijwerken. Geluid staat in het bestand zelf; niet bij avi en ISO.
  Klopt het niet of is het leeg? Kies de films (Ctrl of Shift), klik erop met de rechtermuisknop en kies
  Geluid (of de knop Geluid... aan de rechterkant) om zelf NL, EN of andere talen te kiezen. In het bestand zelf verandert er niets.
- Kolom Ondertitels (bijv. NL, EN): ook aan te zetten met rechtsklik op de kopjes. Telt losse bestanden
  naast de film mee (Film.nl.srt) en ondertitels in het bestand zelf. Een ? = de taal staat er niet bij.
  Wordt gevuld bij Database bijwerken; de eerste keer duurt dat wat langer.
- Genre...: rechts bij een film. Kies meer films met Ctrl of Shift om ze in een keer hetzelfde genre te geven.
  Kan ook door met de rechtermuisknop op een film te klikken.
- Verwijderen: klik met rechts op een film, aflevering of serie en kies Verwijderen... Je ziet eerst welke
  bestanden weggaan. Ze gaan naar de prullenbak; heeft een netwerkschijf, NAS of usb-stick geen prullenbak,
  dan zijn ze echt weg.
- Meer info...: rechts bij een film of serie. Opent de bladzijde bij TMDb, of zoekt hem op bij
  MovieMeter. De score van TMDb staat er ook, bijv. TMDb 78%. Klik op een poster om hem groot te zien.
- Score van MovieMeter: met een eigen (gratis) sleutel staat het cijfer van MovieMeter naast dat van
  TMDb, bij films en series. Zie "MovieMeter-sleutel" hieronder.
- Database inpakken: gaat vanzelf bij het openen, als er veel lege ruimte in zit (er wordt eerst een
  reservekopie gemaakt). Zo loopt hij niet vol: een Access-database kan niet groter worden dan 2 GB.
  Wordt hij toch bijna vol, dan krijg je een melding.
  Dit geldt ook voor de databases van 18+, opera's en concerten.
- Titels van afleveringen in het Nederlands of het Engels: Instellingen, tabblad Films en series.
  Herkennen gebruikt dezelfde keuze, ook voor de naam van de serie. Heb je van een serie al
  afleveringen overgenomen, dan blijft de naam zoals hij was.
  Je bestanden veranderen daardoor niet vanzelf van naam. Daar kies je ook hoe je de nummers ziet:
  S01E02, of 1x02 (alleen in het programma, of ook in de namen die het programma aan je
  bestanden geeft: "Snowfall (2017) - 1x02 - Titel").
- Speelduur: een kolom in de filmlijst, bijv. 1u 48m.
- Klik je in een seizoen op een aflevering, dan zie je rechts waar die aflevering over gaat (in het
  Nederlands; heeft TMDb die tekst niet, dan in het Engels). Hiervoor is internet nodig.
  Menu's voor Access... (tabblad Films en series, en bij 18+): zoekschermen in het databasebestand
  voor als je het in Access opent. Films zoeken: op titel, genre (map en TMDb, bijv. Horror) en acteur.
  Hiervoor moet Microsoft Access zelf (van Office) erop staan; de Access Database Engine is niet genoeg.
  Series zoeken: op naam, genre en acteur. 18+: op titel, categorie en acteur (van ThePornDB).
  Al eerder gemaakt? Klik nog een keer op de knop, dan komen de nieuwe zoekvakken erin.
  Weergave (Instellingen, tabblad Algemeen): Licht of Donker. Werkt na opnieuw starten. (De meldingen
  van Windows zelf, zoals de vragen met Ja/Nee, blijven licht.) Bij Donker is alle tekst wit,
  ook de grijze uitleg (vanaf versie 2026.12.3); alleen in de lijsten blijft grijs grijs.
  Tabblad Algemeen (het eerste): de lettergrootte van het hele programma (Klein tot Extra groot), de
  feestversiering in de balk aan of uit (in de paasweek liggen er ook elke dag 10 paaseieren verstopt in
  de menu's: klik erop), het vinkje "De instellingen van dit programma apart bewaren",
  de Weergave, de Taal / Language, en waar UnRAR, MKVToolNix en par2 staan (sinds versie 2026.12.7; dat stond
  eerst op een eigen tabblad Programma's, en Taal en Weergave onderaan het venster).
  Opstarten met (tabblad Algemeen): waar het programma mee opent: het hoofdmenu, Films en series, Alle
  films, Series, Opera's of Concerten. Met Terug kom je in het hoofdmenu.
  Tabblad Films en series: de database en de map voor de reservekopieen.
  Tabblad Downloads: ook de map met de nieuwe NZB's en de map waar ze daarna heen gaan. Werkt na opnieuw starten (het programma vraagt dat meteen).
  (Bij OK schrijft het programma de sleutels en de taal alleen naar de database als je daar iets
  veranderd hebt. Bestaat de map van de database niet, dan zegt het dat in het Nederlands.)
- Genres beheren (bij Films en series, Goed zetten): je eigen genres (mappen bij Films sorteren).
- Bewerken..., knop Andere naam...: een film of serie zijn Engelse, Nederlandse of originele naam geven.
  De omschrijving, de poster en de acteurs blijven dan staan.
Je opera's: in het hoofdmenu staat de knop "Opera's >" (onderaan
links). Die opent het operamenu (met Terug kom je weer in het hoofdmenu). Kies de eerste keer bij
Instellingen > Opera (achter 18+) waar de opera-database staat, en bij Opera's sorteren > Doelmappen...
waar beeld en audio heen moeten.

Het programma verplaatst of hernoemt nooit zomaar iets: je ziet altijd eerst wat er gaat gebeuren,
en pas als je op de knop klikt (Verplaatsen, Uitvoeren, ...) gebeurt het.


Verkeerde serie, of bestanden in de verkeerde map
--------------------------------------------------
Klik in de lijst op een serie of aflevering en klik op "Andere serie kiezen...". Je kiest dan wat je
aan een andere serie (of film) wilt koppelen:
- Een of meer losse bestanden: voor bestanden die in de verkeerde map staan. Je krijgt een lijst met
  alle bestanden van de serie (het bestand waar je op stond is al aangevinkt). Vink aan wat bij een
  andere serie hoort, klik op "Verder..." en zoek de goede serie. De rest van de map blijft gewoon
  bij de oude serie. Horen de bestanden bij verschillende series? Doe ze dan een voor een.
- Alleen deze map: als een serie uit meer mappen bestaat en een van die mappen verkeerd is.
- De hele serie: als de hele serie verkeerd gekoppeld is.
Kies je bij het zoeken links een film (bijv. "Serenity" tussen de specials van Firefly), dan wordt
het een film. De bestanden blijven waar ze staan. Terugzetten: Bewerken... en het vak
"Hoort bij serie" leegmaken.

Herkennen (afleveringen van een serie)
- Delen in woorden worden ook herkend: "Inferno, Episode Two" of "Invasion of the Dinosaurs,
  Part Three" is deel 2 of deel 3 van dat verhaal.
- Meer afleveringen in een bestand (bijv. "S01E01-E03 - Air Extended"): kies bij "Wat is het?" de regel
  met alle delen samen (S01E01-E03). Staat het in de naam, dan kiest hij die vanzelf. In de database
  tellen dan alle drie de afleveringen als aanwezig.
- Twee (of meer) afleveringen in een bestand, ook een dvd of iso: typ in het vak naast "Zoek titel" bijv.
  s1 e2-3 of s1 e2 e3 e4 en druk op Enter. Kies dan de regel met S01E02-E03 en klik op "Dit is het".
  Staan er twee titels in de naam met " - " of " _ " ertussen ("S01E02 - The Big Face Off - Skeletons in
  the Closet"), dan ziet het programma dat meestal zelf.
  Bij drie of meer afleveringen krijgt het bestand alleen de nummers in de naam (S01E01-E05).
- Een dvd met afleveringen uit meer seizoenen: typ ze achter elkaar, bijv. s1 e1-5 s3 e5. Het bestand
  krijgt dan "S01E01-E05+S03E05" in de naam en telt mee bij beide seizoenen. Dat kan ook zonder
  Serie herkennen: zet het zo in de naam en doe Database bijwerken, of vul het in bij Zelf invullen.
- Een dvd-map (met VIDEO_TS of BDMV erin): met "Ook de naam goedzetten" krijgt de map zelf de goede
  naam, bijv. "Alfred J. Kwak (1989) - S01E01-E13". Wat erin staat blijft zoals het is.
  Staan VIDEO_TS en AUDIO_TS los tussen andere bestanden (zonder eigen map), dan maakt het programma
  een map met de goede naam en zet die twee erin.
- "Ook de titel in het bestand zelf": bij Overnemen krijgt een .mkv-bestand ook binnenin de goede
  titel (de titel van de aflevering). Bij Database bijwerken leest het programma die titel weer uit
  (ook uit mp4 en avi), zodat het bestand een volgende keer meteen herkend wordt.
  Alleen mkv, met MKVToolNix (gratis): het bestand wordt niet opnieuw gemaakt, dus het gaat snel.
  Mp4 en avi blijven zoals ze zijn. De datum blijft hetzelfde. Geen MKVToolNix? Dan is het vakje grijs.
  Een portable versie wijs je aan bij Instellingen, tabblad Algemeen (mkvmerge.exe).
- Weg met keuzes die nog niet overgenomen zijn? Dan vraagt het programma of ze overgenomen moeten
  worden. Nee = de vinkjes gaan eraf en hij vraagt het niet nog eens (ook niet bij het afsluiten).
- "Dit is het" zet de andere delen van hetzelfde verhaal in dezelfde map vanzelf goed, maar geeft
  nooit twee bestanden dezelfde aflevering.
- Na "Dit is het" en na "Als extra zetten" gaat het programma meteen naar de volgende regel, zodat
  je snel verder kunt (bijv. een rij extra's na elkaar: steeds alleen op "Als extra zetten" klikken).
- Staat een bestand in de map Extras van een seizoen ("Season 5\Extras"), of heet het "Deleted
  Scenes" of "Featurette"? Dan staat het al als extra bij dat seizoen klaar (geel).
- Klik je in de lijst op een losse aflevering, dan zie je rechts het plaatje van die aflevering
  (van TMDb) in plaats van de poster van de serie. Een zelf gekozen poster gaat voor.
- In de lijst Series staat in de kolom Goed gezet een v als de namen van alle afleveringen van die
  serie kloppen met TMDb (gezet met "Ook de naam goedzetten"; extra's tellen niet mee). Is nog niet
  alles goed, dan zie je hoeveel er goed zijn (bijv. "10 van 12"). Bij de
  seizoenen van een serie staat in de kolom Naam nog niet goed hoeveel afleveringen nog niet kloppen.
  Een overgenomen dvd of iso telt als goed, ook met zijn eigen naam ("ALFRED J. KWAK - DVD 1").
- In de lijst Series staat in de kolom Compleet of je alle afleveringen hebt (Ja of Nee, volgens TMDb,
  zonder specials). Houd de muis op Nee om te zien wat er ontbreekt.
- Opmerking: klik op een film, serie of groep en dan rechts op Opmerking... De kolom Opmerking zet je
  aan met rechtsklik op de kopjes. Zoeken kijkt ook in je opmerkingen.
- Kolommen in de lijst Series, bij de seizoenen en in Serie herkennen: rechtsklik op de kopjes = kiezen
  welke je ziet (zo zet je Goed gezet uit), verslepen = andere volgorde. Het programma onthoudt het (bij 18+ apart).
- Dubbelklik je op een seizoen, dan staat bij elke aflevering in de kolom Goed een v als de naam goed
  staat (leeg = nog niet goed, - = een extra). De kolom Locatie laat dan de hele map zien
  (de kolommen Bestand en Map staan er dan niet bij).
- Database bijwerken kijkt ook of afleveringen al precies de naam van TMDb hebben (bijv. goedgezet met
  een andere versie, of zo gedownload). Die staan dan meteen als overgenomen en krijgen de v; er wordt
  niets hernoemd. Een naam die maar een beetje anders is, telt niet: die zet je met Serie herkennen goed.
- Een aflevering die in delen is opgeknipt ("Live at Stanley Hotel (1)", "(2)", "pt3") krijgt bij
  "Ook de naam goedzetten" het deel achter de naam: "... - S00E03 - Live at Stanley Hotel - deel 1".
- Zoek TMDb-nummer (achter "Zoek titel"): typ het nummer van een serie bij TMDb (bijv. 22743) of plak
  de link van TMDb. Die serie komt bovenaan bij "Zoeken in deze series" en bij "Of als extra bij".
  Ook in de andere zoekvakken (Andere film/serie kiezen, Niet gevonden, Films sorteren) kun je
  "film 603", "tv 22743" of een link van TMDb typen.
- Niet gevonden bij TMDb, knop Negeren: die films worden niet meer gezocht en staan niet meer in de
  lijst. Terug: Laten zien: Genegeerd, dan Niet meer negeren.
- Tijdens "Aangevinkte overnemen..." wordt elk bestand dat klaar is meteen grijs (OVERGENOMEN).
- Hoort een bestand bij een andere serie dan de map waar het in staat (in de map Doctor Who (1963),
  maar het is Doctor Who (2005)), dan zet Overnemen het meteen in de map van die serie.
- Krijgen bij "Aangevinkte overnemen..." twee bestanden toch dezelfde aflevering, dan zie je eerst
  een waarschuwing. Ja = toch overnemen (bijv. twee versies van dezelfde aflevering),
  Nee = die overslaan.
- Is de nieuwe naam van een bestand al bezet (dezelfde aflevering, een andere versie), dan gaat het
  bestand met de goede naam naar de submap "Dubbel". Kijk daarna bij Dubbele series welke je houdt.
  (Vanaf versie 2026.12.3 van 23 uur; eerder bleef zo'n bestand bij een aflevering met een titel
  gewoon met zijn oude naam staan.)
  Ook als je twee versies van dezelfde aflevering tegelijk overneemt (vanaf 2026.12.20.2343; eerder
  bleef er een bestand staan met een naam die begint met "wissel-").
- Donkere weergave: de tabbladen (bijv. bij Instellingen) en de keuzelijsten (bijv. Taal en Weergave)
  zijn nu ook donker, zonder witte randen, en een vinkje dat uit staat (kan niet) heeft gewoon
  lichtgrijze tekst.
- Locaties > Andere map...: staan de films van een locatie nu in een andere map of op een andere schijf
  (of zet je de database op een andere computer)? Kies de nieuwe map; alle gegevens blijven bewaard.
  Daarna Database bijwerken. (Niet Verwijderen en opnieuw Toevoegen: dan ben je je gegevens kwijt.)
- Ga je na Serie herkennen terug naar het overzicht van de series, dan blijft de lijst staan waar hij
  stond (hij springt niet meer terug naar boven).
- Titels in de bestanden... (in het filmmenu onder Goed zetten): alle afleveringen die bij Serie
  herkennen zijn overgenomen krijgen ook binnenin het bestand de titel van de aflevering (TMDb), ook
  de afleveringen die je al eerder gedaan hebt. Alleen .mkv (snel, met MKVToolNix: het bestand wordt
  niet opnieuw gemaakt); mp4 en avi blijven zoals ze zijn. Eerst een lijst. Stoppen mag: de
  volgende keer staan alleen de bestanden die nog niet goed zijn erin. De datum blijft hetzelfde.
  Ook bij Afleveringen goede naam staat het vinkje "Ook de titel in het bestand zelf": dan komt dit
  venster na de lijst vanzelf, met de afleveringen uit die lijst.
- Afleveringen goede naam... (in het filmmenu onder Goed zetten): alle afleveringen die bij Serie
  herkennen zijn overgenomen in een keer de naam "Serie (Jaar) - S01E02 - Titel" geven, en als je wilt
  ook bij elkaar in de goede map zetten: "Cheers (1982)\Seizoen 09\Cheers (1982) - S09E24 - Home Malone.mkv"
  (per schijf; lege mappen gaan weg, extra's blijven staan). Heeft een seizoen bij TMDb een eigen
  naam, dan komt die erbij: "Bassie & Adriaan (1978)\Seizoen 01 - De Plaaggeest". Handig als je
  database verbeterd is (zelf of door een AI) maar de bestanden nog de oude naam hebben. Na een klik
  op de knop zie je eerst een venster met uitleg en een voorbeeld; daar kies je alleen de naam, of
  naam en map, en klik je op Lijst maken... Daarna zie je
  een lijst; afleveringen waar de oude naam een ander nummer of een heel andere titel heeft staan bij
  "Controleren" zonder vinkje (geen nummer in de oude naam maar wel dezelfde titel, zoals
  "9. De ontvoering", is genoeg: die staat gewoon bij Te doen). Ondertitels gaan mee, de database wordt meteen bijgewerkt, en terug kan
  met "Vorige keer terugzetten".
  Weet je zeker dat de database goed is? Kies dan de lijst "Controleren" en klik op Alles aan: dan
  worden die ook allemaal aangevinkt.
- Meer films op deze dvd... (rechts naast de lijst, bij een dvd, blu-ray of iso): staan er meer films op,
  zet ze er dan hier bij. Elke film krijgt een eigen regel met poster; binnenin de dvd verandert niets.
  Met Films in de naam zetten... krijgt de map of iso alle filmnamen erbij, bijvoorbeeld
  "Kerstpakket 2 - Red One (2024), If (2024), Twisters (2024)". Je ziet de naam eerst en kunt hem nog aanpassen.
  Staan de films al in de naam (bijvoorbeeld van een andere database), dan zoekt het programma ze zelf op:
  kijk de lijst na en klik op Aangevinkte koppelen.
  Wil je geen andere naam? Zet dan het vinkje Ook de naam goedzetten uit; dat wordt onthouden.
- Echte dvd's en blu-rays... (in het filmmenu, onder Series): dvd's en blu-rays die je in de kast hebt
  (niet op de computer) met de hand toevoegen. Kies DVD of Blu-ray, typ de titel (bij een serie ook de
  seizoenen, bijv. 3 of 1-3; leeg = alle) en kies bij TMDb de goede film of serie. Hij komt gewoon tussen
  je films en series, met de poster erbij; bij Formaat staat Echte DVD of Echte Blu-ray. Bij een serie
  tellen alle afleveringen van die seizoenen mee. Weghalen haalt hem alleen uit de lijst. Afspelen en
  Map openen kunnen niet (er is geen bestand), en Database bijwerken, Alles op zijn plek en Dubbele
  films/series slaan ze over. Werkt ook bij 18+. Bij Opera's en Concerten staat dezelfde knop in het menu:
  daar vul je componist, titel en uitvoering zelf in.


De eerste keer
--------------
- Mist de Microsoft Access Database Engine (64-bits), dan vraagt het programma of het die mag
  installeren (het installatiebestand staat in de map Reserve). Windows vraagt daarna om toestemming.
  Staat er 32-bits Office op en lukt het installeren niet? Start dan in een opdrachtvenster, in de
  map Reserve:  accessdatabaseengine_X64.exe /passive   (Office blijft gewoon werken)
- Het programma vraagt om een TMDb-sleutel (zie hieronder). Die vul je in bij Instellingen,
  tabblad API-sleutels. Zonder sleutel werkt het programma ook, maar dan zonder posters,
  omschrijvingen, genres, verzamelingen en series van TMDb, en werkt Films sorteren niet.
  Die vraag komt maar een keer (ook als je Nee kiest). De sleutel invullen of veranderen kan altijd
  bij Instellingen, tabblad API-sleutels.
- Start het programma niet vanuit een zip-bestand: pak de zip eerst uit (rechtsklik > Alles uitpakken)
  naar een vaste map. Anders worden je instellingen niet bewaard (het programma waarschuwt dan).
- De database (Filmdatabase.mdb) wordt vanzelf gemaakt, naast het programma.
- Kies daarna bij Films en series > Locaties de mappen waar je films staan, en klik op Database bijwerken.


Extra programma's (winget)
--------------------------
Voor sommige knoppen is een gratis programma van iemand anders nodig. Staat dat er nog niet op,
dan vraagt het programma eerst of het geinstalleerd mag worden.
- Bij Ja installeert het programma het met winget (zit in Windows 10 en 11; haalt het officiele
  programma op). De voorwaarden van winget accepteert het programma zelf. Je ziet even een zwart venster.
- Vraagt Windows "Wil je toestaan dat deze app wijzigingen aanbrengt?", klik dan op Ja.
- Staat winget nog uit, dan zet het programma het eerst aan.
- Lukt het niet: installeer of werk "App Installer" (Appinstallatieprogramma) bij in de Microsoft
  Store en probeer opnieuw. Of installeer het programma zelf (het programma opent dan de downloadpagina).
Welke programma's, en waar haal je ze:
  MKVToolNix   MKV maken, ondertitels in MKV zetten   mkvtoolnix.download     (kan via winget)
  FFmpeg       MKV naar MP4, MKV naar AVI             gyan.dev/ffmpeg/builds  (kan via winget)
  DVDStyler    DVD-ISO maken                          dvdstyler.org           (kan via winget)
  WinRAR       Rar's uitpakken                        win-rar.com             (zelf installeren)
  par2         Rommelbestanden repareren              zit bij SABnzbd: sabnzbd.org (zelf installeren)
  Access Database Engine  als de database niet opent  in de map Reserve (het programma vraagt zelf)


Nieuwe versies (zelf bijwerken)
-------------------------------
Bij het starten kijkt het programma op internet (github.com/compukit007/film-database) of er een
nieuwere versie is. Is die er, dan vraagt het: "Nu bijwerken?"
- Ja: het programma downloadt de nieuwe versie (en deze Lees mij.txt en de handleiding), sluit even af, zet de nieuwe op zijn plek (met
  dezelfde naam, ook als je hem hernoemd hebt) en start vanzelf opnieuw. Je database en
  instellingen blijven gewoon staan.
- Nee: nu niet. De volgende keer dat je het programma start, vraagt hij het weer.
- Start de nieuwe versie niet? Dan zet het programma de vorige versie vanzelf terug, met een melding.
  De kapotte versie wordt overgeslagen; bij een nieuwere vraagt het programma het weer.
- Staat het programma nog een keer open (18+ venster, tweede venster, MP4/AVI/M2TS naar MKV, Dvd naar ISO),
  dan wacht het bijwerken: dat venster kan nog bezig zijn (bijv. verplaatsen). Laat het afmaken,
  sluit het en klik op Opnieuw proberen (Annuleren = nu niet bijwerken).
Zonder internet merk je er niets van. Het programma moet wel in een gewone map staan (niet in
Program Files en niet in een zip), anders mag het zichzelf niet vervangen.
Start het programma helemaal niet meer, en komt de vorige versie niet vanzelf terug?
  1. Ga naar github.com/compukit007/film-database/releases/latest en download Database.exe en
     Database.exe.config (onder Assets).
  2. Zet ze in de map van het programma, over de oude heen.
  3. Start het programma weer. Je database en instellingen staan los van het programma en blijven staan.
  Doet de nieuwste het ook niet? Kies op github.com/compukit007/film-database/releases een oudere versie,
  klik bij de vraag om bij te werken op Nee, en mail naar compukitprive@gmail.com.
De nieuwste versie en deze uitleg kun je ook zelf downloaden op:
  https://github.com/compukit007/film-database/releases/latest


TMDb-sleutel aanvragen (gratis, voor de gegevens, posters en genres van films en series)
--------------------------------------------------------------------------------------
1. Ga naar www.themoviedb.org en klik rechtsboven op "Word lid" (Join TMDB).
   Maak een account en bevestig je e-mailadres (je krijgt een mail).
2. Log in. Klik rechtsboven op je profielplaatje > Instellingen (Settings) > API.
3. Klik op "Create" / "Request an API key" en kies "Developer" (persoonlijk gebruik).
4. Accepteer de voorwaarden en vul het formulier in:
   - Type of use: Personal / Desktop application
   - Application name: bijv. Film database
   - Application URL: mag bijv. http://localhost
   - Application summary: bijv. "Mijn eigen filmverzameling bijhouden"
   - en je naam en adresgegevens.
5. Daarna zie je op de API-pagina twee dingen: de "API Key" (kort) en het
   "API Read Access Token" (heel lang). Je mag een van de twee gebruiken.
6. In het programma: Instellingen > tabblad API-sleutels > plak de sleutel bij
   "TMDb API-sleutel" > klik op Testen > Opslaan.


ThePornDB-sleutel aanvragen (alleen nodig voor de 18+ films)
------------------------------------------------------------
1. Ga naar theporndb.net en maak een account (Register). Bevestig je e-mailadres.
2. Log in en ga naar theporndb.net/user/api-tokens
3. Maak een nieuwe token (geef hem een naam, bijv. Film database) en kopieer hem.
   Let op: bewaar hem meteen, hij is later niet meer te zien.
4. In het programma: open de 18+ films en klik in het 18+ menu op "ThePornDB-sleutel...".
   Plak de token en klik op OK. Het programma controleert of hij werkt.
   (De token staat alleen in de 18+ database, niet in de gewone.)


StashDB-sleutel (mag, voor 18+ Sorteren)
----------------------------------------
Vindt ThePornDB een film niet, dan zoekt het programma ook bij StashDB (stashdb.org):
18+ Sorteren, en bij 18+ ook Info ophalen en Database bijwerken (eerst ThePornDB, dan StashDB,
dan TMDb; alleen als de titel echt bijna hetzelfde is).
1. Je hebt een uitnodigingscode nodig. Die staat op guidelines.stashdb.org (Accessing StashDB),
   of vraag er een in de Discord van Stash (kanaal voor StashDB-uitnodigingen).
2. Maak met die code een account op stashdb.org/register en log in.
3. Klik bovenaan op je gebruikersnaam: daar staat je API-sleutel. Kopieer hem.
4. In het programma: Instellingen > tabblad API-sleutels > "StashDB API-sleutel" > plakken > Testen > OK.


MovieMeter-sleutel (mag, voor het cijfer van MovieMeter)
--------------------------------------------------------
1. Ga naar www.moviemeter.nl/api en vul onderaan een naam in (bijv. Film database) en je
   e-mailadres. De sleutel komt per e-mail.
2. In het programma: Instellingen > tabblad API-sleutels > "MovieMeter API-sleutel" > plakken > Testen > OK.

Deel je sleutels niet met anderen: iedereen maakt zijn eigen (gratis) sleutel.


Waar staat wat (te veranderen bij Instellingen, tabblad "Films en series")
----------------------------------------------------------------------
- Filmdatabase.mdb: de gewone database (films, series, NZB-wachtwoorden, je sleutels)
- Filmdatabase 18+.mdb: de aparte database voor de 18+ films
- Database backup: reservekopieen van de databases (de nieuwste 5 per database blijven)
Standaard staan ze allemaal naast het programma.

Een tweede, aparte verzameling bijhouden (bijv. om een stapel gekregen films uit te zoeken)?
Zet een kopie van Database.exe in een andere map. Die kopie maakt daar zijn eigen database.
Zet dan bij Instellingen (tabblad "Algemeen") het vinkje aan:
"De instellingen van dit programma apart bewaren". Start het programma opnieuw.
Vanaf dan heeft die kopie zijn eigen mappen, Kodi's en genres (in de map Instellingen naast het
programma) en verandert er niets aan de instellingen van je gewone programma.
Zonder dat vinkje delen alle kopieen op de computer dezelfde instellingen.
(Je sleutels staan niet in de instellingen maar in de database.)
Geef je het programma aan iemand anders, geef dan alleen Database.exe, Lees mij.txt en de map
Reserve (niet je database en niet de map Instellingen).

Opera's (knop "Opera's >" in het hoofdmenu)
===========================================
Het programma kan ook opera-opnames bijhouden en sorteren: beeld (dvd, iso, mkv, mp4) en muziek
(flac, mp3). Alles wordt per componist gesorteerd, in mappen met de achternaam in hoofdletters
(VERDI, MOZART, PUCCINI ...). De opera's hebben een eigen database; je films merken hier niets van.
(Vroeger was er ook een Opera-modus: een apart programma alleen voor opera's. Die is weg sinds
versie 2026.12.6, want alles zit nu in het operamenu. Had je zo'n aparte kopie, dan is dat nu een
gewoon programma met de knop "Opera's >".)

A. Instellen (een keer)
-----------------------
1. Ga naar Instellingen, tabblad "Opera" (achter 18+). Daar staat (mag leeg blijven):
       De opera-database: waar het databasebestand staat (standaard Operadatabase.mdb naast het programma).
       Typ je alleen een naam (bijv. opera database.mdb), dan komt hij naast het programma. Op een andere
       plek: typ de hele plek (bijv. F:\Opera\opera database.mdb) of gebruik Bladeren.
       Map voor de reservekopieen (standaard de map "Database backup" naast de database).
   Op het tabblad "Concerten" (ernaast):
       De concert-database (standaard Concertdatabase.mdb naast de opera-database) en de map voor
       zijn reservekopieen (standaard dezelfde als bij de opera's). Zet je de concert-database op een
       nieuwe plek, dan vraagt het programma of je huidige concerten mee moeten (kopieren). Is er nog
       geen concert-database, dan maakt het programma hem bij OK meteen op de gekozen plek.
       Ook bij de concert-database staat de knop "Menu's voor Access..." (zoeken en de hele lijst).
   Bestaat een map nog niet, dan vraagt het programma of het hem moet aanmaken.
   Heb je een plek ingevuld, dan maakt het programma de opera-database bij OK meteen daar. Had je al een
   opera-database op een andere plek, dan vraagt het of die mee moet (Ja = kopieren met al je opnames, Nee = nieuwe lege).
2. Klik in het hoofdmenu op "Opera's >" en kies waar de opnames heen moeten:
   Opera's sorteren > Doelmappen...
   - Map voor beeld: waar de opnames met beeld heen moeten (bijv. O:\BEELD).
     Daaronder komen vanzelf de mappen DVD, ISO, MKV, MP4 ... met daarin de componisten.
   - Map voor audio: waar de muziek heen moet (bijv. O:\AUDIO).
     Daaronder komen vanzelf de mappen FLAC, MP3 ... met daarin de componisten.
   - "Opnames verplaatsen naar de componistmappen":
       aan = het programma zet de opnames op hun plek, bijv. O:\BEELD\MKV\VERDI\... en O:\AUDIO\FLAC\VERDI\...
       uit = de bestanden blijven staan waar ze staan en komen alleen in de database.

B. Het menu
-----------
Het operamenu ziet eruit als het filmmenu (met Terug kom je weer in het hoofdmenu):
  links:  Opera's sorteren, Afspeelbaar controleren, Locaties (de mappen waar hij naar opnames zoekt),
          Concerten, Echte dvd's en blu-rays (een opname op een echte dvd of blu-ray met de hand toevoegen)
  rechts: Opera's (je opera's bekijken), Database bewerken, Dubbele (een menu met Dubbele opera's beeld en
          Dubbele opera's geluid),
          Lijst maken, Instellingen
  links onderaan: Titels in de bestanden (de titel ook binnenin de bestanden zetten:
          opnames in .mkv krijgen de titel 'Componist - Werk'. Eerst een lijst. Met MKVToolNix,
          het bestand wordt niet opnieuw gemaakt. Mp4, avi, muziek, dvd's en iso's blijven zoals ze zijn.)
          Bij Concerten staat dezelfde knop.
(NZB-wachtwoorden, Rar's uitpakken, Rommelbestanden en de Converter staan in het hoofdmenu.)

C. Opera's sorteren (opnames zoeken en in de database zetten)
-------------------------------------------------------------
1. Klik op Toevoegen... en kies de map waar opnames staan (bijv. O:\). Je kunt meer mappen toevoegen;
   het programma onthoudt ze. Weghalen haalt een map uit het lijstje (niet van de schijf).
2. Klik op Zoeken. Het programma vindt dvd-mappen (VIDEO_TS), iso's, mkv's, mp4's en mappen met
   flac of mp3. Een map met CD1, CD2 ... of een opera in delen (Act I, Act II ...) telt als een opname.
3. Het programma zoekt zelf de componist op, ook als alleen de opera in de naam staat (Aida = Verdi).
   Kolom "Herkend aan": naam = de componist stond in de naam, titel = gevonden via de opera,
   map = de map heet al naar de componist.
   Gele regels: de componist is niet gevonden. Klik op het vak Componist en typ hem zelf (bijv. VERDI).
   Klopt een componist of opera niet, dan verander je hem op dezelfde manier.
4. Vink aan wat je wilt en klik op "Aangevinkte verplaatsen..." (of "Aangevinkte in de lijst zetten..."
   als verplaatsen uit staat). Er gebeurt niets voordat je dat bevestigt.
   Wat waarheen verplaatst is, staat in "opera verplaatst.txt" in de map Instellingen.
Tip: probeer het de eerste keer op een map met verplaatsen uit, dan zie je of de componisten kloppen.
Let op: Johann Strauss en Richard Strauss komen allebei in de map STRAUSS.
Concerten, ballet en operette: elke opname heeft een Genre (Opera, Concert, Ballet, Operette, of typ
zelf iets). Een concert wordt herkend aan woorden als Neujahrskonzert, Nieuwjaarsconcert, concert,
symfonie, requiem en gala. Klopt het niet, klik dan op het vak Genre en typ het goede.
Een concert gaat naar MKV\CONCERTEN\<COMPONIST>\...; met verschillende componisten (Nieuwjaarsconcert)
naar een map met de naam van het concert: MKV\CONCERTEN\Neujahrskonzert 2020. Ballet gaat naar BALLET.
In de lijst Opera's kies je bovenaan het Genre (Alles, Opera, Concert ...).
Concerten apart: knop Concerten in het hoofdmenu (of het operamenu). Dezelfde knoppen als bij Opera (behalve
Instellingen: die staat in het hoofdmenu), met een eigen database (Concertdatabase.mdb, naast de
opera-database) en eigen doelmappen en zoekmappen.
De eerste keer vraagt het programma of de concerten uit de opera-database mee moeten verhuizen.
Lijst maken bij Concerten: de kolom Opera heet daar Titel, het bestand heet Concertlijst.
D. Opera's (je verzameling bekijken)
------------------------------------
Links de componisten (met het aantal opnames), rechts de opnames. Zoeken typ je bovenaan.
- Afspelen (of dubbelklik): speelt de opname af. Map openen: opent de map in de Verkenner.
- Bewerken...: kies een opname en klik op Bewerken... Dan kun je de componist, de opera, de naam van
  de opname en de plek veranderen. (Snel: klik op een vak in de lijst en typ.) Wordt meteen bewaard;
  het bestand zelf wordt niet verplaatst of hernoemd.
- Opname-info...: het jaar, de dirigent, het orkest, het koor, het label en wie welke rol zong, zoals
  in een catalogus. Met "Online zoeken..." zoek je de uitvoering op bij MusicBrainz (gratis, op
  internet): kies de goede uitgave en alles wordt ingevuld. Niet gevonden? Typ het zelf in.
  Klik op Opslaan. Verplaats of hernoem je de opname later, dan gaat de info mee.
  (Nog alleen voor opera's, niet voor concerten.)
  In Access: Instellingen > Opera > "Menu's voor Access..." geeft een hoofdmenu zoals een catalogus:
  Artiesten, Componisten, Dirigenten, Labels, Opera's (met personages, opnames en rollen), Orkesten,
  Gespeelde rollen per artiest, het rapport Opnames per artiest, en de bestanden (zoeken, hele lijst).
- Uit de lijst halen: de regel weghalen (het bestand zelf blijft staan).
- Opruimen: haalt opnames die niet meer op hun plek staan uit de lijst. Een schijf die niet
  aangesloten is, wordt overgeslagen.
- Sorteren: klik bovenaan op een kolom (nog een keer = andersom). Het programma onthoudt dat in de
  opera-database: de lijst staat de volgende keer weer zo, tot je op een andere kolom klikt.
- Kolommen: sleep een kolomkop naar een andere plek, of klik met rechts op de kopjes om te kiezen
  welke kolommen je ziet (ook bij Database bewerken; apart onthouden voor opera's en concerten).

E. Database bewerken (zoals Films en series > Database bijwerken)
-------------------------------------------------------
Bij het openen zoekt het programma meteen in je opera-mappen wat er nieuw is en zet dat erin (met Stoppen
kun je het afbreken; later opnieuw zoeken kan met de knop Bijwerken). Daarna kun je in de tabel zelf dingen
veranderen of weghalen.
Bijwerken werkt ook bij wat er veranderd is: een opname die verplaatst of hernoemd is (precies even groot)
krijgt in de lijst zijn nieuwe plek (wat je zelf had ingevuld blijft). Wat nergens meer te vinden is, mag na
een vraag uit de lijst (alleen als de schijf er wel is; een losgekoppelde schijf telt niet).
Daarna krijg je, net als bij films, een venster met wat er gebeurd is: per map hoeveel er gevonden, nieuw
en verplaatst zijn, en welke opnames nieuw in de database staan.
(Vanaf versie 2026.12.2 van 14 uur: de getallen per map kloppen; eerder telde de tweede map de eerste
mee. En de lijst toont meteen alle nieuwe opnames; eerder ontbrak soms de laatste tot de volgende keer.)
Bovenaan: Zoeken, en kiezen op Componist, Locatie en Soort (Beeld of Muziek).
In de lijst: componist, opera, opname, soort, formaat (DVD, ISO, MKV, FLAC ...), grootte, datum,
bestand, map en locatie. Klik bovenaan op een kolom om te sorteren (nog een keer = andersom); dat wordt
onthouden in de opera-database, tot je het verandert. Rechts staat de gekozen opname.
- Locaties...: de mappen waar je opnames staan (dezelfde als bij Opera's sorteren).
- Bijwerken: doorzoekt de locaties (en de mappen voor beeld en audio) en zet opnames die nog niet in de
  database staan erbij, met de herkende componist en opera. Er wordt niets verplaatst. Tijdens het
  zoeken heet de knop Stoppen. Onderaan zie je hoeveel er nieuw zijn, en hoeveel er niet meer op hun
  plek staan (die haal je weg met Opera's > Opruimen).
- Afspelen (of dubbelklik), Map openen.
- Bewerken...: componist, opera, opname en plek veranderen (alleen in de database; het bestand
  blijft waar het is).
- Uit de lijst halen...: de gekozen regels uit de database halen (met Ctrl of Shift meer tegelijk).
  De bestanden zelf blijven staan.
Is de database nog leeg, kies dan eerst Locaties... en klik op Bijwerken.

E1. Dubbele opera's
-------------------
Opnames die je vaker hebt, per groep onder elkaar (blauwe regel = de groep).
Klik in het operamenu op Dubbele. Daar zijn twee knoppen: Dubbele opera's beeld (dvd, iso, mkv, mp4 ...) en Dubbele opera's geluid
(flac, mp3 ...). Zo staan beeld en geluid niet door elkaar.
- Toon: "Zelfde opname" (dezelfde componist, opera en naam) of "Precies hetzelfde bestand" (even groot).
- De lijst is alleen een overzicht (net als bij Dubbele films). Groen = de opname die het liefst blijft
  (staat echt op de schijf, de grootste). "LET OP: andere grootte" = misschien een andere opname:
  kijk zelf met Afspelen.
- Bewerken...: is het eigenlijk een andere opera of opname? Verander de componist, opera of naam; dan
  staat hij niet meer bij deze groep. (Alleen in de database; het bestand blijft waar het is.)
- Negeren: niet echt dubbel (bijvoorbeeld twee uitvoeringen die je allebei houdt)? Klik op de opera en
  dan op Negeren: hij staat niet meer in de lijst. Met "Genegeerde tonen" zie je ze grijs terug, en met
  Niet meer negeren telt hij weer mee.
- Opruimen...: klik eerst op een opera (een regel of de blauwe regel). Net als bij Dubbele films krijg
  je een pagina met alle bestanden van die opera. Per bestand: Houden, Prullenbak (een kopie die precies
  even groot is staat daar al op), of Uit de lijst (voor een bestand dat er al niet meer is). Dan
  Uitvoeren... Eerst zie je de lijst. Van elke opname blijft er een die echt op de schijf staat.
  Terughalen: uit de prullenbak (op de diskstation uit #recycle).

E2. Lijst maken
--------------
Een lijst van wat je hebt, met de namen zoals ze in de database staan.
- Componist: alle componisten, of maar een.
- Bestandstype: vink aan welke je wilt (bijv. alleen MP3, of alleen ISO). Achter elk type staat hoeveel
  je ervan hebt. "alles aan" / "alles uit" zet ze in een keer aan of uit.
- Kolommen: opera, naam van de opname, bestandstype, grootte, plek.
- Per bestandstype apart: de lijst wordt opgedeeld (eerst alle DVD's, dan FLAC, ISO ...).
- Volgorde: op componist en opera, op opera, of op naam.
- Bestand: Excel, Word-document (.docx, met een nette tabel; opent ook in LibreOffice of WordPad),
  webpagina (om te printen) of tekst. Je kiest zelf waar hij wordt opgeslagen; daarna gaat hij meteen open.

F. Reservekopieen en de opera-lijst
-----------------------------------
- Voor elke keer verplaatsen, toevoegen, weghalen of bewaren maakt het programma een reservekopie van
  de opera-database in de map voor reservekopieen. De laatste 5 blijven bewaard, de oudste gaat naar
  de prullenbak.
- Instellingen, tabblad Opera, "Opera-lijst bijwerken": haalt de nieuwste lijst met opera's en hun
  componisten op bij Wikidata (gratis, duurt een paar minuten). Hoeft niet: er zit al een lijst in.
  Het programma haalt ook vanzelf om de 30 dagen de nieuwste lijst op (als je het operamenu opent),
  op de achtergrond. Lukt dat niet (geen internet), dan blijft de oude lijst en probeert hij
  het de volgende dag opnieuw.
- Gaat er iets mis, dan zegt de melding waar het gebeurde. Dat staat ook in "opera fouten.txt" in de
  map Instellingen; stuur dat bestand mee als je om hulp vraagt.


LET OP - de twee databases niet omwisselen!
  Bij Instellingen zijn er twee vakken: "Database met de films en de wachtwoorden" (tabblad
  Films en series) en "Database met de 18+ films" (tabblad 18+).
  Vul bij het gewone vak altijd het gewone bestand in (Filmdatabase.mdb) en bij het 18+ vak
  altijd het 18+ bestand (Filmdatabase 18+.mdb). Kies je per ongeluk het verkeerde bestand
  (of twee keer hetzelfde), dan komen je gewone films en je 18+ films door elkaar in een database
  terecht, en dat is lastig weer uit elkaar te halen. Kijk dus goed naar de bestandsnaam
  voordat je op OK klikt. Twijfel je? Laat het vak leeg: dan gebruikt hij de standaardplek.

Map voor de reservekopieen (backup):
  Je mag hier ook een map invullen die nog niet bestaat, bijv. D:\Film database\Backup.
  Het programma vraagt dan of het die map moet aanmaken.
  Tip: kies een plek op een andere schijf of de NAS, dan heb je een reserve als je pc kapot gaat.
  De 18+ database kan een eigen map krijgen: tabblad 18+, "Map voor de reservekopieen van de 18+
  database". Leeg = dezelfde map als bij films en series.

Mappen die nog niet bestaan:
  Typ of kies je ergens in het programma een map die nog niet bestaat, dan vraagt het programma altijd
  "Nu aanmaken?". Ja = de map wordt gemaakt, Nee = er gebeurt niets. Is de schijf of de netwerkmap
  zelf er niet, dan krijg je een melding.


Andere programma's
------------------
Voor het uitpakken en repareren van downloads gebruikt het programma:
- UnRAR.exe (zit bij WinRAR), normaal in C:\Program Files\WinRAR\
- par2.exe (zit bij SABnzbd), normaal in C:\Program Files\Spotnet\SABnzbd\win\par2\
Staan ze ergens anders, dan zoekt het programma ze eerst zelf op de bekende plekken.
Vindt hij ze niet, ga dan naar Instellingen, tabblad Algemeen:
- Zoeken... : zoekt het programma op de computer (eerst snel, daarna als je wilt de hele schijf)
- Bladeren... : zelf aanwijzen waar het staat
Zonder deze programma's werkt de filmdatabase gewoon, alleen uitpakken/repareren niet.


Map Reserve
-----------
- accessdatabaseengine_X64.exe: de Access Database Engine van Microsoft

Let op: sommige virusscanners vinden een exe die van een PowerShell-script gemaakt is verdacht.
Dan moet je hem in je virusscanner toestaan.
```
