# Lighthouse test #

Hier heb ik alle errors van de lighthouse test neergezet. Voor deze opdracht heb ik de website van Amac gekozen aangezien ik hier werk. Ik heb dan ook de desktop versie van de website gekozen aangezien ik deze veel gebruik. De site kreeg op accessibility een score van 66 met 8 verschillende fouten, hieronder leg ik ze uit.

1: Geen alt teksten
   De site mist enkele alt teksten bij verschillende plaatjes, zoals die bij sommige winkels en de 'premium reseller' image. Dit is op te lossen door deze er bij te zetten. 

2: Het missen van link-namen
   Ook mist deze website namen van de links dus mensen die een screenreader gebruiken weten niet wat er staat. Dit is te voorkomen door de naam er bij te zetten van de productgroep.

3: iframe heeft geen titel
   Net als de vorige 2 mist er weer een titel, deze keer van het iframe. Dus mensen hebben geen idee wat er staat als ze het niet kunnen zien.

4: Niet mogelijk om in te zoomen:
   De website maakt het in het meta element niet mogelijk om in te zoomen door: ```user-scalable="no" of [maximum-scale] kleiner dan 5 ```
   Dit is op te lossen door dit of aan te zetten of de scale in grootte aan te passen/

5: Contrast is niet goed:
   Het contrast op de website is ook niet helemaal goed. Dit komt omdat er veel gebruik gemaakt wordt van dunne zwarte lijnen en het gebruik van een lichtgrijze kleur. Dit is ook aan te passen door dit te veranderen naar iets duidelijkere kleuren.

6: ID elementen niet uniek

Ook is er nog een probleem met de ID's. Zo gebruiken veel verschillende divjes en frames hetzelfde id dit kan problemen opleveren bij verschillende technologieën die dit niet ondersteunen. 

7: Kopelementen staan niet in de goede volgorde:
Dit zorgt ervoor dat website niet volledig semantisch is en kan net zoals de vorige issue problemen opleveren bij verschillende technologieën die dit niet ondersteunen.

8: Sommige lijsten gebruiken geen li
   de site vergeet soms het gebruik van de li en gebruikt aLleen een UL.
   Dit kan problemen opleveren voor mensen met een screenreader die geen idee hebben wat er staat. 
 




