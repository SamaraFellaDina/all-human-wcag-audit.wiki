# Wat houd de handmatige test in?
Naast de [Lighthouse test](https://github.com/SamaraFellaDina/all-human-wcag-audit/wiki/%F0%9F%95%AF%EF%B8%8FLighthouse-test) heb je ook een handmatige test die je kan uitvoeren, deze word ook in de Lighthouse check genoemd. Deze test is ook erg belangrijk om te doen, omdat de lighthouse test nog weleens dingen over het hoofd kan zien ondanks is het niet voldoende om een site te testen op toegankelijkheid. 

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/aiAWJOx.png">

## wat word er vernoemd in de Lighthouse test rapport?

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/tQI47Wq.png">

Wanneer je het artikel doorleest kom je een aantal onderdelen tegen die erg van belang zijn tijdens het testen. Wat is er allemaal van belang tijdens deze testen? Het is belangrijk om verschillende aspecten te testen van een site. Sommige mensen ervaren het internet namelijk anders dan jou. Denk aan mensen die zijn arm(en) missen, die ervaren het anders dan iemand die wel armen heeft. Of mensen die doof of blind zijn. Iemand die blind of slechtziend is vangt informatie waarschijnlijk anders op dan jij. Daarom komen hieronder een aantal testen te staan die testen op de toegankelijkheid. Is [Speeleiland](www.speeleiland.nl) daarwerkelijk een goede toegankelijke website?

## De handmatige test

### keyboard navigatie test

Met deze test word er gekeken of alles goed toegankelijk is wanneer je gebruik maakt van het toetsenbord.

#### Verken de site met de tabtoets.

Kijk of je met de tabtoets goed genavigeerd word door de site. is de volgorde logisch? Kom je langs alle elementen? Werkt alles met de tabtoets?

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/qpTudri.png">

Nadat ik de test heb uitgeprobeerd, vallen mij een aantal dingen op. Als allereerst word er niet geselecteerd op de header. Als je naar de afbeelding kijkt heb je erg veel opties. Je kan selecteren op genre, inloggen, taal selecteren, filteren en zoeken. Toch word deze hele selectie totaal genegeerd, wat erg zonde is. Als je erover nadenkt is het een van de grotere functies van deze site, het is gemakkelijk zoeken en het is niet toegankelijk met de tab toets. 

Echter krijg je eerst de optie om een advertentie weg te klikken met de tabtoets, waarna je meteen naar de footer gaat. 

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/yRDix8J.png">

Zoals je kan zien staan daar een aantal hyperlinks met de overige siteinfo. Lijkt dat een goede volgorde te zijn? Het word nog erger!

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/DROGU3G.png">

Waarna je de hele footer hebt doorgesnuffeld, ga je naar het middengedeelte van de pagina. Nu pas zie je eigenlijk een aantal spelletjes, maar je gaat alle spelletjes een voor een langs per categorie. Het was veel handiger geweest als je als allereerst de header kreeg waar alle spelletjes gecategoriseerd staat per genre, dan hoefde je niet de hele pagina door te tabben.

***
De volgorde gaat dus zo:
1. Eerst krijg je de optie om een advertentie onderaan de header weg te klikken
2. Waarna je naar de footer word gestuurd om meer te weten over de siteinfo
3. Met tot slot dat je naar de lijsten aan games gaat om die per categorie door te tabben

<img width="200" alt="Speeleiland site" src="https://media.giphy.com/media/1jkV16ysq9vAFN2hYN/giphy.gif">

> ja dat is niet echt toegankelijk


##### Wat kan er beter?

Alles. Als het aan mij lag mocht je (wat heel logisch is) beginnen met de header. Hierin kan je eigenlijk snel kiezen naar welke categorie games je wilt. Verder heeft de siteinfo ook niet een erg grote prioriteit, er staat alleen wat info in over contact, voor ouders, de cookiewet en meer. Daarom zou ik nadat je de header hebt gehad, naar de game lijsten gaan waarna je naar de footer gaat. 

Hij kan dus beter zo:
1. Header
2. Body
3. Footer



### screenreader check test
In deze test ga je kijken of de site wel op een goede manier is gelabeld. Tijdens de Lighthouse test is er ook meer verteld over een alternatieve tekst in een element. Dat is een tekst die een screenreader voorleest om een object te verduidelijken. Nu is de vraag of de objecten op deze site wellicht goed gelabeld zijn  

#### kijken naar de labels/alt teksten van de site

Door middel van de site te inspecteren heb ik even gekeken welke alt teksten er zijn. Veel van deze objecten hebben geen alt tekst nodig, omdat deze site veel teksten bevatten die dingen als "inloggen" gemakkelijk kan voorlezen aan de gebruiker. Echter zijn er wel een aantal gaatjes.

***

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/3NN54K9.png">

Hier zie je de zoekbalk van de site, in dit geval gaat het specifiek over de zoekknop. Hier kan je namelijk de volgende code zien die bij deze knop hoort

```<input alt=" " src="/static/speeleiland/images/blank.gif" type="image">```

`<input alt=" "` Dus ze hebben de moeite genomen om de code te plaatsen, maar de hebben de knop geen alternatieve tekst gegeven. Terwijl het eigenlijk een erg fijne functie is. Er zijn zoveel spelletjes, dan zou je er ook graag een willen opzoeken. Het is alleen nu niet duidelijk. 

***

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/G8xF3Gn.png">

Dit is de advertentie die net onder de header staat van de site.

```<img src="https://s0.2mdn.net/simgad/6792468898842967465" alt="Advertisement" border="0" width="728" height="90" style="display:block">```

Dit is de code die bij de advertentie hoort, hier zie je dat het element wel een alternatieve tekst heeft. `alt="Advertisement"`. Ik ben trots op [speeleiland](www.speeleiland.nl) dat ze nu wel een alternatieve tekst hebben ingevoegd, maar deze is wel in het engels. Terwijl de `<html lang="nl">`, dus dat komt dan ook niet helemaal overeen.

***
Ik had met `crtl+F` de alt teksten opgezocht door `alt=` in te voeren, dan krijg je alles meteen te zien. Het waren er in totaal 5 objecten, waarvan ik de laatste 3 niet kan terugvinden op de site. Echter hebben sommige wel een alternatieve tekst, alleen zijn deze ook niet erg duidelijk.

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/TZJRNVy.png"> <br>

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/dzYAC2Z.png"> <br>

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/Vy1q1gq.png"> <br>


#### test met een narrator
Op Windows heb je een navigator die alle elementen op een site voorleest, laten we eens testen hoe dat verloopt. 

Na een Narrator te hebben geinstalleerd, ben ik op de site gaan kijken. Alweer maakte ik gebruik van de tab-toets. Wat interessant was, omdat hij deze keer een andere volgorde aanhield dan bij de [keyboard test](https://github.com/SamaraFellaDina/all-human-wcag-audit/wiki/%F0%9F%91%8CHandmatige-test#verken-de-site-met-de-tabtoets). De volgorde ging nu zo:

1. Header
2. Footer
3. Body

De vorige keer hield hij een andere volgorde aan, interessant. Verder bestaat de site uit veel linkjes met tekst, dus de narrator kan deze gemakkelijk voorlezen. Echter kwam ik een knop tegen met geen goede alternatieve tekst. Dit element zijn we ook [hier]() tegengekomen. Ook waren een aantal elementen waarbij de narrator ook "containter" zei. Voor een gebruiker nogal onduidelijk en overbodig

##### Wat kan er beter?
De website is eigenlijk al aardig goed opgebouwd aangezien de meeste elementen uit linkjes en geschreven tekst staat, dus leest de narrator gewoon de titel voor. Alleen zijn er dus een aantal elementen die niet (of onduidelijk) worden vernoemd. En weer loopt de volgorde erg raar als bij de [keyboard test](https://github.com/SamaraFellaDina/all-human-wcag-audit/wiki/%F0%9F%91%8CHandmatige-test#kijken-naar-de-labelsalt-teksten-van-de-site)

### interactive elements test
In dit onderdeel word er gekeken of onderdelen wellicht een goede hover hebben om duidelijk over te komen. 

Als voorbeeld heb je hier een afbeelding van een lijst met games. Wat gebeurd er als je eroverheen hovert?

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/bZY5mH0.png">

Er komt dan een soort pop up te staan met een kleine beschrijving

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/CqBGVuO.png">

Het is wel opvallend, aangezien het een groot object word, alleen is het een goed contrast? nee. Daarom zou ik denken dat sommige gebruikers er toch moete mee gaan hebben omdat de content er overeen komt met de rest van de site, waardoor het voor iemand die slechtziend is niet erg goed kan opvallen.

***
Laten we nog een voorbeeld pakken, hier heb je de header van de site.

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/E4IwZO8.png">

Dit gebeurd er als je er met je muis overeen gaat.

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/E4IwZO8.png">

Dit is al veel duidelijker dan het vorige voorbeeld Alleen lijkt de hover erg veel op de home knop, zou dat handig zijn? En toch lijkt het witte lettertype bij het oranje net geen lekker contrast te hebben. Er kan dus nog wel aan gewerkt worden.

#### Wat kan er beter?
Sommige visuele dingen hebben geen goed contrast, waardoor de informatie en tekst kan wegvallen. Sommige dingen vragen niet om veel aandacht, en andere niet goed genoeg. Er kan dus meet naar de kleur gekeken worden van de elementen om de berichten te verduidelijken.

### headings and landmarks test

Het is belangrijk dat een website goed gestructureerd is opgebouwd. Niet alleen voor frontenders, maar ook voor andere gebruikers. Daarom gaan we kijken naar verschillende elementen om dit uit te testen. 

#### Hierarchie
Er zijn bepaalde onderdelen die kunnen bepalen of een website een goede hierarchie heeft. Kijk bijvoorbeeld naar `h1` elementen. Zijn deze op de goede volgorde opgebouwd op de [speeleiland](www.speeleiland.nl) site?

Laten we als eerst het `h1` element opzoeken. 

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/k3QpEWY.png">

Hij is dus wellicht aanwezig, alleen kan je hem niet op de website terugvinden? Dat is niet erg handig dus. 

***
Je kan echter wel de `h2` elementen terugvinden op de pagina

<img width="300" alt="Speeleiland site" src="https://i.imgur.com/iyTV5k9.png"> 
<img width="300" alt="Speeleiland site" src="https://i.imgur.com/ANYWHvd.png"> 

Je ziet dat de kopjes die hetzelfde worden vormgegeven een `h2` element gebruiken, dat zorgt voor een georganiseerde structuur

***
Is er dan ook een `h3` element aanwezig? Ja, maar eigenlijk niet. Het is eigenlijk hetzelfde principe als hij de `h1`. Je kan de elementen wel terugvinden in de code, maar niet op de site.



## The A11y project
[The A11y project](https://www.a11yproject.com/) is een website die ook over accessibility net als bij de Lighthouse test. Het is hier alleen anders genomeerd. Je hebt hier ook een [checklist](https://www.a11yproject.com/checklist/) met vragen waaraan een website moet voldoen. Hierin kan je makkelijk zien of je website wellicht toegankelijk is.

### The A11y checklist
Hieronder kan je zien wat ik allemaal heb ingevuld bij deze checklist.

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/Uv8xmuQ.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/zsXsiiJ.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/jAmtTnf.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/ik1Qur7.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/FAZJhGP.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/is8VOsN.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/tWYP3ll.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/NBvbQI2.png"><br>

> Dit onderdeel was op deze site niet van toepassing.


***

 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/DNv5j76.png"><br> 

> De pagina had wel een formulier, alleen had ik die nog niet laten zien. Je hebt namelijk op de hoofdpagina een functie waar je kan inloggen/aanmelden

<img width="500" alt="Speeleiland site" src="https://i.imgur.com/jjZS7DO.png"><br> 
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/Nyt68vc.png"><br>
<img width="500" alt="Speeleiland site" src="https://i.imgur.com/819JURT.png"><br>
