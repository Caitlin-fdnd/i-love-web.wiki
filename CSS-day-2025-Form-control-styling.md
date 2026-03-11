Ik heb gekeken naar de CSS day talk over form control styling, hieronder zijn mijn aantekeningen.

Deze talk is gegeven door Tim Nguyen, een webkit engineer bij Apple.

Als eerste voorbeeld gebruikt hij checkboxes, het stylen van checkboxes is in het algemeen best wel lastig, zoals je bijvoorbeeld bij een H1 gewoon een background-color kan gebruiken om de kleur te veranderen is dat bij een checkbox iets ingewikkelder, dit is omdat form controls een native uiterlijk hebben, standaard styling die globaal wordt gebruikt om de forms herkenbaar en uniform te houden. Dit was vroeger handig zodat mensen niet verward raakten toen het web nog vrij nieuw was, maar nu willen bedrijven eigenlijk altijd styling en branding in hun website hebben, dus nu zijn er wat trucjes en specifieke code om ze te stylen.

Er wordt bij apple gewerkt aan oplossingen voor hoe form control styling makkelijker kan, en er zijn al een paar ideeen:

-Appearance: base

Appearance base is een stukje CSS die bedoelt is om simpele default styling op een form control te zetten, niet de standaard statische styling, maar een dynamische styling die zich aanpast aan de content en parent styling zonder dat je veel code hoeft te schrijven.

-Field-sizing: content

Form velden automatisch aanpassen aan de content, daardoor kunnen developers dus controls makkelijker stylen aan de hand van de inhoud.

-Control-value()

Zo kun je via CSS direct de waarde van de input aanhalen zonder dat je hiervoor Javascript hoeft te gebruiken.



