# De Afstandsladder

Hoe ver weg staan de maan, de zon, de sterren en de verste sterrenstelsels? Niemand kan er met een meetlint naartoe. Toch weten we het, dankzij een ladder van meetmethoden die op elkaar voortbouwen. In **De Afstandsladder** beklim je die ladder zelf: van een stok en een schaduw in de oudheid tot de wet van Hubble.

**Speel het spel:** https://koetsenruijter.github.io/afstandsladder/

## Zo werkt het

- **Waarnemen.** Elk level is een echte historische meting. Je doet de waarneming zelf in een simulatie: een schaduw meten, een maansverduistering timen, een telescoop op de echte sterrenhemel richten, of een veranderlijke ster volgen.
- **Meten en rekenen.** Je leest af wat je ziet en rekent de afstand uit. Bij elk level staat een stappenplan.
- **Elke trede leunt op de vorige.** Je rekent steeds met je eigen eerdere uitkomsten. Een fout onderin de ladder werkt dus door tot bovenaan.
- **Credits en instrumenten.** Elke meting krijgt een oordeel, van slechte tot uitstekende meting, en levert credits op. Daarmee koop je betere instrumenten, zoals een nonius, een heliometer of een CCD-camera.
- **Tijdmachine.** Heb je bij elk level van een tijdperk minstens één goede meting, dan reis je door naar het volgende tijdperk.
- **Eindrapport.** Aan het eind zie je hoe ver jouw ladder naast de werkelijkheid zit en waar je grootste fout ontstond. Het rapport kun je printen of als pdf bewaren.

Daarnaast is er een **kaart** waarop je traploos inzoomt, van de aarde en de maan tot de rand van het heelal. Op de kaart staat alles wat je zelf hebt gemeten.

## De tijdperken

| Tijdperk | Levels |
|---|---|
| I · Oudheid (300–150 v.Chr.) | Eratosthenes meet de aarde · de maan in de aardschaduw · Hipparchus en de dioptra |
| II · Wetenschappelijke revolutie (1543–1769) | Kepler zet het zonnestelsel op schaal · de AE via Mars (Cassini en Richer) óf via de Venusovergang (Cook) |
| III · Sterren op afstand (1837–1911) | Bessel en 61 Cygni · zijn alle sterren zonnen? · hoofdreeks passen bij de Hyaden |
| IV · Begin twintigste eeuw (1908–1923) | Henrietta Leavitt en de Cepheïden · δ Cephei ijkt de ladder · Hubble vindt een ster in Andromeda |
| V · Modern (1961–1998) | Radar naar Venus (en herijk je ladder) · supernova’s als standaardkaars · de wet van Hubble |

## Vier niveaus

Bij de start kies je een niveau. Dat geldt voor het hele spel. Wil je later wisselen, dan begin je opnieuw.

| Niveau | Rekenen | Credits |
|---|---|---|
| ★ Verkenner | Het spel rekent voor je en laat zien hoe | Ruim, als je goed meet |
| ★★ Waarnemer | Het spel rekent voor je en laat zien hoe | Krap: kies slim wat je koopt |
| ★★★ Astronoom | Je rekent alles zelf, met het stappenplan als hulp | Ruim, als je goed meet |
| ★★★★ Meester-astronoom | Je rekent alles zelf | Krap, en de beoordeling is strenger |

## Een eigen universum

Iedereen speelt in een eigen universum. De afstanden en maten wijken per speler net iets af: jouw maan staat bijvoorbeeld net iets verder weg of dichterbij, en jouw sterren hebben een iets andere parallax. Speel je samen met anderen? Vergelijk dan je methode, niet je getal.

## Voortgang bewaren

Je voortgang wordt automatisch bewaard in je browser. Wil je op een andere computer verder? Bij elke tijdreis krijg je een **reiswachtwoord**. Schrijf het op en vul het op de andere computer in bij de tijdmachine.

## Voor docenten

Het spel is gemaakt voor natuurkunde in de bovenbouw van havo en vwo, en sluit aan bij de onderwerpen parallax, de wetten van Kepler, lichtkracht en stralingsintensiteit, het Hertzsprung-Russelldiagram, Cepheïden en de wet van Hubble. Er is een docentmodus waarmee je alle levels opent en de antwoorden ziet. Neem contact op met de maker voor de code.

## Technisch

- Eén zelfstandig HTML-bestand (`index.html`), zonder server en zonder installatie. Het werkt in elke moderne browser.
- Voortgang staat in de `localStorage` van de browser; er wordt niets naar een server gestuurd.
- Sterrenhemel: sterposities en sterrenbeelden uit [d3-celestial](https://github.com/ofrohn/d3-celestial) (BSD-3-Clause).

## Maker

Gemaakt door Gijs Koetsenruijter, natuurkundedocent, met hulp van Claude (Anthropic). Geïnspireerd door [Distance Ladder van The Lab Games](https://thelabgames.org/games/topic/distance-ladder/index.html).
