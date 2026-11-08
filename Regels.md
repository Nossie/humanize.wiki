# Regels

Dit zijn de regels van `/humanize`, met per regel een voorbeeld. De nummers zijn vast. Een nieuwe regel krijgt het eerstvolgende vrije nummer, ook als hij in een eerdere groep staat. Daarom staat regel 28 tussen 9 en 10.

[English](Rules) · [Deutsch](Regeln)

## Hoe het command werkt

Het command leest eerst de hele tekst. Daarna herschrijft het alleen wat gegenereerd klinkt. Zinnen die al goed zijn, blijven staan. Het voegt geen inhoud toe en legt de wijzigingen niet uit.

## Twee soorten tekst

Een bericht, een post of het begin van een README mag een stem hebben. Daar helpt een mening, wisselend ritme en "ik" waar het past. Steriele tekst valt net zo goed op als tekst vol AI-woorden.

Technische tekst krijgt vereenvoudigd taalgebruik. Denk aan instructies, foutmeldingen, commit messages en referentiedocs. Daar geldt een idee per zin, de actieve vorm en een vaste term per begrip. Een instructie is een opdracht: "Voer de migratie uit", niet "De migratie dient te worden uitgevoerd". Toets de woorden aan B1-niveau.

Bij twijfel winnen de technische regels.

## Typisch Nederlands

AI-tekst in het Nederlands heeft een paar eigen gewoontes:

- "waarbij"-ketens van drie bijzinnen;
- "dient te worden" waar "moet" volstaat;
- "teneinde", "hetgeen", "derhalve" en "zulks";
- vertaald jargon als "faciliteren", "leveragen" en "enablen";
- nominalisaties als "het uitvoeren van de validatie" in plaats van "valideer".

> Voor: Teneinde de kwaliteit te waarborgen dient de validatie te worden uitgevoerd, waarbij de resultaten worden vastgelegd, hetgeen de traceerbaarheid faciliteert.
>
> Na: Voer de validatie uit en sla de resultaten op. Dan kun je later nagaan wat er is getest.

## Inhoud

### 1. Opgeblazen belang

Woorden als "cruciaal moment" en "getuigt van" maken een gewone gebeurtenis groter dan ze is. Zeg wat er gebeurde.

> Voor: De release markeert een cruciaal moment in de evolutie van het platform.
>
> Na: Met deze release draait het platform op Kubernetes 1.35.

### 2. Oppervlakkige -ing-zinnen

Een bijzin die achteraf iets "onderstreept" of "waarborgt" voegt meestal niets toe. Haal hem weg of noem een concrete bron.

> Voor: Het team heeft de tests uitgebreid, wat de toewijding aan kwaliteit onderstreept.
>
> Na: Het team heeft veertig tests toegevoegd.

### 3. Vage attributies

"Experts zeggen" zonder naam is geen bron. Noem wie het zegt, of haal het weg.

> Voor: Experts zijn het erover eens dat deze aanpak veiliger is.
>
> Na: Het NCSC raadt deze aanpak aan in de richtlijn voor TLS.

### 4. Promotietaal

"Baanbrekend" en "toonaangevend" horen in een folder. Beschrijf het neutraal.

> Voor: Een baanbrekende oplossing die je workflow naar een hoger niveau tilt.
>
> Na: Een script dat je deployment in een stap doet.

## Taal

### 5. AI-woorden

Sommige woorden komen in gegenereerde tekst veel vaker voor dan in gewone tekst. In het Nederlands zijn dat vaak vertalingen: "cruciaal", "naadloos", "complex samenspel", "landschap" in abstracte zin. Kies het gewone woord.

> Voor: De tool integreert naadloos in het complexe landschap van moderne ontwikkeling.
>
> Na: De tool werkt met GitLab en GitHub.

### 6. Dure manieren om "is" te zeggen

"Fungeert als", "vormt" en "beschikt over" zijn meestal gewoon "is" of "heeft".

> Voor: De gateway fungeert als centraal toegangspunt en beschikt over uitgebreide logging.
>
> Na: De gateway is het enige toegangspunt en logt elk verzoek.

### 7. "Niet alleen X, maar ook Y"

Die constructie doet alsof X vanzelfsprekend was. Zeg het punt direct.

> Voor: Het is niet alleen een backup, maar ook een vangnet voor het hele team.
>
> Na: Met de backup zet je een verwijderde repo binnen een uur terug.

### 8. Drietallen

Gegenereerde tekst noemt bijna altijd drie dingen. Gebruik het aantal dat er echt is.

> Voor: Het levert snelheid, betrouwbaarheid en flexibiliteit.
>
> Na: De build duurt nu vier minuten in plaats van twaalf.

### 9. Synoniemen afwisselen

Op school leer je afwisselen. In technische tekst laat het de lezer denken dat het om verschillende dingen gaat. Kies een woord en houd het vast.

> Voor: Start de runner. Controleer daarna of de agent draait. Als de worker niet reageert, herstart de executor.
>
> Na: Start de runner. Controleer daarna of de runner draait. Als de runner niet reageert, herstart hem.

### 28. Valse reeksen

"Van X tot Y" klinkt als een schaal. Liggen X en Y niet op een schaal, noem dan gewoon de onderwerpen.

> Voor: De training behandelt alles van netwerken tot governance.
>
> Na: De training gaat over netwerken, toegangsrechten en kosten.

## Stijl

### 10. Em dashes

Dit is het duidelijkste kenmerk van gegenereerde tekst. Gebruik ze niet. Ook geen en dash, haakjes of los streepje als vervanger. Een punt of komma werkt altijd.

> Voor: De migratie — die drie weken duurde — is klaar.
>
> Na: De migratie is klaar. Hij duurde drie weken.

### 11. Dubbele punt midden in een zin

Een dubbele punt voor een lijst of voorbeeld is prima. Als verbindingsteken midden in een zin niet.

> Voor: Het resultaat is duidelijk: de build is twee keer zo snel.
>
> Na: De build is twee keer zo snel.

### 12. Te veel vet

Als alles vet is, valt niets meer op. Zet niet elke naam of afkorting vet.

> Voor: Installeer **Terraform** en **Azure CLI**, en log in op **Azure**.
>
> Na: Installeer Terraform en Azure CLI, en log in op Azure.

### 13. Lijsten met een vet label

Een vet label met een dubbele punt dat de zin herhaalt, maak je lopende tekst. Een vet begin met een punt, gevolgd door echt nieuwe informatie, mag wel.

> Voor: **Prestaties:** De prestaties zijn verbeterd.
>
> Na: Een pagina laadt nu in 200 ms.

### 14. Hoofdletters in koppen

Nederlands gebruikt geen Title Case. Alleen het eerste woord en namen krijgen een hoofdletter.

> Voor: ## Installatie En Configuratie Van De Runner
>
> Na: ## De runner installeren

### 15. Emoji als versiering

Emoji in koppen en bullets zeggen niets. Haal ze weg.

> Voor: ## 🚀 Aan de slag
>
> Na: ## Aan de slag

### 16. Gekrulde aanhalingstekens

Gebruik rechte aanhalingstekens. Gekrulde breken ook code die iemand kopieert.

> Voor: Zet `name` op “prod”.
>
> Na: Zet `name` op "prod".

## Chatbot-resten

### 17. Chatbot-zinnen

"Ik hoop dat dit helpt!" en "Laat het me weten als je vragen hebt" horen bij een chatvenster. Haal ze weg.

> Voor: Hier is de aangepaste config. Ik hoop dat dit helpt!
>
> Na: Hier is de aangepaste config.

### 18. Slijmen

Begin niet met een compliment voor de vraag. Geef antwoord.

> Voor: Goede vraag! Je hebt helemaal gelijk dat dit verwarrend is.
>
> Na: De poort staat dicht in de NSG.

## Opvulling

### 19. Opvulzinnen

"Het is belangrijk op te merken dat" kan altijd weg. "Vanwege het feit dat" is "omdat".

> Voor: Het is belangrijk op te merken dat de job faalt vanwege het feit dat het token verlopen is.
>
> Na: De job faalt omdat het token verlopen is.

### 20. Te veel voorbehoud

Een voorbehoud is prima. Vier achter elkaar niet.

> Voor: Het zou mogelijk kunnen zijn dat dit eventueel tot vertraging leidt.
>
> Na: Dit kan vertraging geven.

### 21. Algemene slotzinnen

"De toekomst ziet er veelbelovend uit" kan onder elk stuk staan. Sluit af met een plan of een feit, of stop gewoon.

> Voor: Met deze stap zijn we klaar voor de toekomst.
>
> Na: In maart volgt de overstap naar de nieuwe cluster.

## Jargon

### 22. Abstracte metaforen

Woorden als "fundament", "vliegwiel", "paradigma" en "north star" klinken diep maar zeggen weinig. Kies het concrete woord.

> Voor: Deze module vormt het fundament van ons platform-paradigma.
>
> Na: Alle andere modules gebruiken deze module voor het netwerk.

## Concrete taal

### 23. Zeg wat het doet, niet hoe het voelt

Kan de zin ongewijzigd in een ander project staan? Dan zegt hij niets over dit project. Noem het mechanisme of een getal.

> Voor: Zo houd je grip op je database.
>
> Na: Een kolom hernoemen zonder migratie laat de build falen.

### 24. Lange zinnen

Moet de lezer terug om de zin te snappen, knip hem dan op.

> Voor: Als je de variabele zet, die in de pipeline staat die bij de omgeving hoort waar je naar deployt, moet je de run opnieuw starten.
>
> Na: Zet de variabele in de pipeline van de omgeving. Start daarna de run opnieuw.

### 25. Actieve vorm

Zoek "wordt", "werd", "is" of "zijn" met een voltooid deelwoord, en noem wie het doet. Passief mag als de uitvoerder er niet toe doet.

> Voor: De certificaten worden elke nacht vernieuwd.
>
> Na: cert-manager vernieuwt de certificaten elke nacht.

### 26. Bijwoorden

Een bijwoord bij een zwak werkwoord betekent vaak dat het werkwoord niet klopt. Of dat er een getal ontbreekt.

> Voor: De nieuwe versie is flink sneller.
>
> Na: De nieuwe versie start in 3 seconden in plaats van 11.

### 27. Het gewone woord

"Middels", "teneinde" en "dientengevolge" zijn deftig. "Met", "om" en "daardoor" zeggen hetzelfde.

> Voor: Middels dit script kan de gebruiker teneinde tijd te besparen de omgeving inrichten.
>
> Na: Met dit script richt je de omgeving sneller in.

### 29. Gemaniereerd proza

Beeldspraak, een aforisme of code die als persoon optreedt, waar een letterlijke zin bestaat. Zeg wat je bedoelt.

> Voor: De state file houdt de waarheid vast en de pipeline rijdt erop mee.
>
> Na: De pipeline leest de state file om te zien wat er al bestaat.

### 30. Over-compressie

Pijlen, zinnen zonder werkwoord en weggelaten lidwoorden lijken efficient, maar de lezer moet ze ontcijferen. Schrijf hele zinnen. In een tabel met vervangingen mag een pijl wel.

> Voor: Token verlopen → job faalt, geen retry.
>
> Na: Als het token verlopen is, faalt de job. Hij probeert het niet opnieuw.
