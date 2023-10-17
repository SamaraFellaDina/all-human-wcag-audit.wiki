# Wat doet de lighthouse test?
Dit is een tool die je kan vinden onder het "Google Chrome inspecteren". Je hebt hier de optie om naar het lighthouse menu te gaan. Maar wat doet deze tool nou eigenlijk? Met deze tool word er naar verschillende factoren gekeken en beoordeeld. Met deze tool kan je onder andere kijken naar de accessibility. Er word dan gekeken of de site goed functioneerd voor mensen die het web anders ervaren en gebruiken. Denk aan mensen die blink of doof zijn, of zijn armen niet gemakkelijk kan gebruiken. 

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/aFA0TIG.png">

Google heeft dus een tool genaamd [Lighthouse](https://developer.chrome.com/docs/lighthouse/accessibility/), zij hebben verder ook haarfijn uitgelegd op welke factoren er word gechecked. Deze zal ik hieronder ook normeren en uitleggen

> HIER MOET WAT

# Wat gebeurd er met de site wanneer je deze test uitvoerd? 

Ik ga de site [Speeleiland.nl](https://www.speeleiland.nl/) testen op de lighthouse methode, hieronder kan je zien welke desbetreffende site word getest.

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/Qx1L88I.png">

> Jaaja... heel veel toeters en bellen op deze site


Als allereerst had ik de test uitgevoerd via chrome, alleen had ik deze niet goed toegepast omdat ik alle opties nog aan had staan naast de accessibility. Het was overbodig, alleen kon ik in een keer zien dat deze site allerlei problemen heeft. Echter hoef ik op dit moment niet te kijken naar preformance, best practices, SEO & PWA. Ondanks dat het ook erg problematisch eruit ziet (yikes). Ik ga me verder verdiepen in het kopje Accessibility.

<img width="300" alt="Screenshot Lighthouse compleet" src="https://i.imgur.com/0aOIfNn.png">

> Op deze afbeelding kan je dus alle resultaten zien. Echter focussen we nu op het kopje accessibility, die in dit geval een 77/100 scoort

# Accessibility
<img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/95v9UPw.png">

Nadat ik een complete test had gedaan heb ik nu alleen gekeken naar de accessibility. Als je naar deze afbeelding kijkt zie je al dat er tijdens het scannen veel problemen worden geanalyseerd (rechts bovenin). 

<img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/RdfPBKk.png">

Echter nadat deze scan was afgerond had de accessibility een score van 90/100, wat mij nogal verbaasde. Ik had verwacht dat de site minder toegankelijk zou zijn. Toch is het opmerkelijk dat de twee scans van elkaar verschillen. Dus de eerste scan waarbij alles door Lighthouse word geanalyseerd, kreeg de accessibility een score van 77/100. maar wanneer ik alleen test op accessibility, ineens een score van 90/100. Opmerkelijk, echter zijn er desondanks dat een aantal dingen mis. 


## Wat kan er beter?

Tijdens het scannen met de Lighthouse komen er ook punten naar voren waaruit je kan zien welke problemen zich voortdoen, hiernaast krijg je er van Lighthouse ook een uitleg bij. Er komen in deze scan uiteindelijk 3 problemen voor


<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/9nXiG5Q.png">

* Wat houd het probleem in?
  Wat hier eigenlijk gebeurd is dat de knop in dit geval geen alternatieve tekst heeft, dit kan er voor 
  zorgen dat onder andere blinde of slechtziende gebruikers niet geinformeerd worden over de functie van 
  de afbeelding

  * Hoe kan je het oplossen?
    Het zou helpen om in de code de afbeelding een logische alternatieve tekst te geven, 
    aan de teskt 
    hierboven blijkt al dat deze helemaal niet bestaat. 

<img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/SxwIrtI.png">

Dit is het desbetreffende element waarover het gaat, deze afbeelding word dus gebruikt om je zoekresultaten te vinden. Wat zou een logische term zijn om dit te beschrijven? Denk aan termen als: Zoek, zoeken, zoek op of in het engels search. 

***
<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/sCD3l59.png">

* Wat houd het probleem in?
  Er zijn verschillende elementen die een laag contrast blijken te hebben, dat betekend dat het kleurverschil tussen twee elementen niet erg duidelijk 
  overeen komen. Dit zijn een aantal voorbeelden die Lighthouse heeft geanalyseerd op de speeleiland website

  <img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/b4CjTT0.png">

  In de genoemde voorbeelden zie je dat de kleuren niet duidelijk overeen komen, sommige woorden vallen dan ook moeilijk te zien. 
  **Waarom is dit niet handig?** Het is niet fijn voor mensen die slechtzien of blind zijn, omdat voor deze groep woorden en/of elementen slecht te 
  onderscheiden zijn met de achtergrond en/of andere elementen. In het voorbeeld zie je ook de term "cookiewet" dit is voor iemand die slechtziend is 
  lastig te lezen, waardoor informatie krijgen moeilijker word omdat deze informatie moeilijker te vinden is.



  * Hoe kan je het oplossen?
    Het is handig om te kijken wanneer de ratio goed is. daarvoor kan je ook google chrome gebruiken om dit te checken. Wanneer je veel witte typografie 
    gebruikt is het handig om duidelijke felle en/of donkere kleuren te gebruiken om dit onderscheid groot te maken.

    * Hoe je het **wel** wilt


      <img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/SfgpOOm.png">



    * Hoe je het **niet** wilt

      <img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/r9D1QYr.png">

      of

      <img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/sQyTbXz.png">


***

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/HE1pfch.png">

* Wat houd het probleem in?
  Wat hier eigenlijk gebeurd is dat de knop in dit geval geen alternatieve tekst heeft, dit kan er voor 
  zorgen dat onder andere blinde of slechtziende gebruikers niet geinformeerd worden over de functie van 
  de afbeelding

  * Hoe kan je het oplossen?
    Het zou helpen om in de code de afbeelding een logische alternatieve tekst te geven, 
    aan de teskt 
    hierboven blijkt al dat deze helemaal niet bestaat. 

> HIER MOET WAT



## accessibility van mijn eigen portfolio site
Naast dat ik nu speeleiland heb geanalyseerd, leek het me goed om naar een andere site te kijken. Ik wil graag kijken hoe het resultaat eruit ziet bij een site die waarschijnlijk nog minder goed verzorgd is in het gebied van accessibility, dus waarom niet kijken naar [mijn eigen portfolio site](https://samarafelladina.com/). Goed voor mijn eigen feedback en dan kan ik mezelf roasten. 

<img width="500" alt="site Samarafelladina" src="https://i.imgur.com/ycKq3F8.png">

> Tijdens het bouwen van deze site heb ik gebruik gemaakt van Elementor, met heel weinig voorkennis. Waardoor nu te zien valt dat ik veel dingen niet goed heb hanteerd aan deze site. Als grafisch vormgever denk je alleen maar "mooi" en niet wat is handig

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/pgjUchj.png">

Uiteindelijk na het scannen is (verbazingwekkend genoeg) de accessibility erg goed. Na het bekijken van de punten, zag ik dat het beetje hetzelfde overeenkwam als bij [Speeleiland.nl](https://www.speeleiland.nl/), toch wou ik nog aantal puntjes achterna.

### Wat kan er beter?

> HIER MOET WAT

## accessibility van een echt problematische site
Ik had gedacht dat mijn eigen portfolio site problematisch genoeg zou zijn, maar toch wil ik naar een site kijken die echt slecht functioneel is wat betreft accessibility. Ik ben daarom naar een site gaan kijken die gefocused is op een kleinere doelgroep, namelijk de site [tvdehoogkamp](https://www.tvdehoogkamp.nl). Het zegt waarschijnlijk ook helemaal niks, dit is namelijk een site die is bedoeld voor mensen die in de wijk hoogkamp wonen. Er is daarom een grotere kans dat dit minder professioneel is verzorgd. Zou dan de accessibility goed zijn?

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/ABt6zo3.png">

> Yikes...

Nadat ik deze site heb gevonden ben ik natuurlijk even gaan kijken hoe goed de accessibility is. 

<img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/P5SD2vc.png">

Een score van 53/100?! Dat kan overduidelijk beter?

### Wat kan er beter?

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/Bmp8SGa.png">

Zoals je ziet is er weer een probleem bij de alt atributten. Dit onderdeel is ook eerder besproken bij het analyseren van speeleiland. Dat kan je [hier](https://github.com/SamaraFellaDina/all-human-wcag-audit/wiki/%F0%9F%95%AF%EF%B8%8FLighthouse-test#wat-kan-er-beter) snel terugvinden. Het is belangrijk dat verschillende elementen en afbeeldingen een alternative tekst krijgen zodat mensen die slechtziend of blind zijn kunnen begrijpen over welke informatie/functies de desbetreffende atributten gaan. Wanneer je bijvoorbeeld een afbeelding geen alternatieve tekst geeft, kan iemand die een alternatieve tekst nodig heeft geen verduidelijking krijgen. 

  * Hoe kan je het oplossen?
   Het probleem is simpelweg dus op te lossen door een alternatieve tekst in elementen te implenmenteren. Zorg daarnaast voor dat dit logische benamingen 
   zijn die het dus daadwerkelijk verduidelijken voor iemand. Het tweede kopje in de afbeelding verteld eigenlijk hetzelfde, alleen word er meer verteld 
   over de knoppen op de site. Deze hebben namelijk ook geen alternatieve tekst, waardoor mensen niet begrijpen waar ze naartoe navigeren. Hiervoor moet 
   je dus ook een logische alternatieve tekst implementeren.


***

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/o29X7ti.png">

* Wat houd het probleem in?
  Hier word eigenlijk verteld dat je het scherm niet doet aan "magnification". Dat houd dus in dat je geen vergrootglas kan gebruiken op een site. Je kan 
  overgens de site wel vergroten, maar toch door deze functie te blokkkeren maakt het voor sommige mensen lastig. Denk aan mensen die slechtzien zijn.

  * Hoe kan je het oplossen?
    simpel, je kan de code zo maken dat deze functie niet word geblokkeerd. Nu staat er in de code *[user-scalable="no"]*. Dit moet eigenlijk veranderd 
    worden naar `[user-scalable="yes"]`, om dit weer toegankelijk te maken

***

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/5ApX6ys.png">

* Wat houd het probleem in?
  Wat er eigenlijk word gezegd is dat er nooit een taal is aangegeven aan de tekst. De site staat in het Nederlands, maar in de HTML is dat nooit 
  aangegeven. Dit kan ervoor zorgen dat iemand die doof, blind of geestelijke problemenen heeft het niet goed gaat begrijpen. Sommige gebruikers maken 
  namelijk gebruik van een screen reader, dat is kortgezegd een functie die teksten voorleest en elementen beschrijft. Wanneer je geen taal hebt 
  gespecificeerd zal de screen reader dit mogelijk op een verkeerde manier articuleren. 

  * Hoe kan je het oplossen?
    Het is erg belangrijk om de HTML te specificeren naar Nederlands. `<html lang="nl">`

***

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/ZxXiGCL.png">

Dit probleem hebben we eerder geconstateerd op de site van [Speeleiland.nl](https://www.speeleiland.nl/). Wat er eigenlijk gebeurd is dat sommige onderdelen niet goed contrast hebben met de achtergrond, waardoor mensen die blind of slechtziend zijn dit niet goed kunnen onderscheiden met andere elementen. 

 * Hoe kan je het oplossen?
    Het is handig om te kijken wanneer de ratio goed is. daarvoor kan je ook google chrome gebruiken om dit te checken. Hierin kan je kijken naar of het 
    contract tussen objecten daadwerkelijk goed is. Ook in Lighthouse word er precies geaceerd over welke objecten het gaat

    * Hoe je het **wel** wilt


      <img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/SfgpOOm.png">



    * Hoe je het **niet** wilt

      <img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/r9D1QYr.png">

      of

      <img width="300" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/sQyTbXz.png">


***

<img width="500" alt="Screenshot Lighthouse loading" src="https://i.imgur.com/HE1pfch.png">



