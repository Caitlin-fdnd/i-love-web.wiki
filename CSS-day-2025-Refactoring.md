Ik heb gekeken naar de CSS day talk over refactoring, hieronder zijn mijn aantekeningen.

Ten eerste, wat is refactoring? Refactoring betekent dat je CSS code alleen inhoudelijk verbetert, er verandert dus niks visueel, geen kleuren of posities of animaties, alleen de manier hoe de code zelf is geschreven.

In de talk, gegeven door Ana Rodrigues, een front-ender die al 12 jaar ervaring heeft en op het moment van opname werkte bij een agency genaamd Hactar, ze schrijft ook haar eigen blog genaamd Oh Hello Ana.

De aanleiding van haar talk was ontstaan doordat ze een jaar met zwangerschapsverlof pauze had genomen, toen ze eenmaal terug kwam waren er weer allemaal nieuwe css features die zij nog niet kende, voorheen werd zij enthousiast van een leeg canvas, iets nieuws wat zij helemaal zelf op kon bouwen, maar nu gaf het haar alleen maar keuzestress en angst om de "verkeerde" keuze te maken.

Ze vergelijkt dit concept met het nieuwe huis dat zij destijds had gekocht, de woonkamer was helemaal leeg, geen kleur, geen interieur, helemaal niks, en daar kreeg ze keuzestress van, daar in tegen was de keuken al ingericht, daar hoefde ze alleen kleine aanpassingen te maken in plaats van een heel nieuw project te beginnen. Wat zij hiermee dus wilt zeggen in codetaal is dat voor haar, werken met een al bestaand database en concept soms prettiger is dan helemaal van 0 te beginnen met een project.

Refactoring draait dus om het verbeteren van al bestaande code en niet nieuwe dingen toevoegen.

Refactoring wordt gedaan om oude code te verbeteren/moderniseren en om eventuele toekomstige storingen en fouten te vermijden, maar wanneer je dan een css audit doet om naar die stukjes te zoeken die je wilt verbeteren in code die je niet zelf hebt geschreven raak je al snel verdwaald en ga je "fouten" al snel over het hoofd zien, hier zijn een paar puntjes om te verbeteren die Ana snel ziet:

-Selectors die heel algemeen maar ook heel specifiek worden gebruikt waardoor styling steeds weer overschreven wordt.

-@supports die niet meer relevant zijn, @supports queries die worden gebruikt wanneer de browser een css feature support, in haar voorbeeld gebruikt ze @supports display:grid, grid wordt door elke moderne browser ondersteunt dus als Ana deze code ziet heeft ze al snel door dat de code redelijk oud is.

-Heel veel geneste margin & padding resets, er is dus ergens een algemene margin of padding aangeroepen en er worden allemaal selectors genest waarin die margin en/of padding weer op 0 wordt gezet.

-Code die in het algemeen lastig te vinden is, in Ana's voorbeeld worden class namen in de css in variabelen gestopt waardoor je ze in de css file niet op class name kon vinden, dit kan in bepaalde scenario's misschien werken maar in algemene zin is dit lastig voor andere developers om mee te werken.

Zo zijn er veel meer puntjes die je kunt verbeteren zoals bijvoorbeeld toegankelijkheids problemen en layout keuzes die met nieuwere css veel efficienter gedaan kunnen worden, maar wat iedereen moet onthouden is dat perfectie eigenlijk niet mogelijk is, het gaat om verbetering, niet perfectioneren.

Ana vertelt over een tool genaamd Project Wallace, een tool die automatisch voor jou je css audit, dit is een hele handige tool om een overview van je code te krijgen, maar wat je wel moet onthouden is dat wat de auditor misschien als error ziet, misschien specifiek voor jouw project wel werkt, je moet je dus niet blindelings laten sturen door de feedback van de tool.

Verder vertelt ze ook hoe dit toegepast kan worden in de praktijk, specifiek wanneer zij dit werk doet voor product owners, "Ik wil de code mooier maken" is voor hun geen reden om jou langer te laten werken en meer te betalen, je moet erbij vertellen hoe refactoring de performance van het product kan verbeteren en eventuele bugs kan vermijden.

Als voorbeeld gebruikt zij een carousel, de oude versie was een carousel van een third party library, maar dat wilt de developer dan veranderen naar standaard CSS, de reden daarvoor zou zijn minder afhankelijkheid op die third party en betere toegankelijkheid, zulke dingen zijn wat product owners aanspreken.

