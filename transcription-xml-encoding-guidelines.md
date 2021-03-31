
# Status of this Document
Version: 1.1.1
Last update date: 27/1/2021

Editors:
Lorenzo Allori <lorenzo.allori@gmail.com>

Brendan Dooley <B.Dooley@ucc.ie>

Sara Mansutti <sara.mansutti11@gmail.com>

Carlotta Paltrinieri <carlotta.paltrinieri89@gmail.com>

Wouter Kreuze <kreuzewp@gmail.com>

Davide Boerio <davideboerio86@gmail.com> 


Reference Files:
XSD Schema: TODO

# Table of Contents:

1. Abstract
2. Rules for Transcriptions
- NewsHeader
- NewsFrom
- plTransit
3. Case Scenario
4. How can I check if my XML is correctly formatted and/or write it easily?

***

## 1. Abstract
To be able to include additional fields for the Euronews project inside the MIA framework we decided to encode the transcription field and the synopsis with XML tags in order to be able to easily process this information later with other systems (cross-compatibility).


[[https://github.com/lallori/euronews-documentation/blob/master/image2.png]]

Image 1 - MIA’s  transcription edit view


## 1.a Rules for Place Names
Place names must be typed in directly in the xml inside the following tags:
```xml
<hub>$placename</hub>

<from>$placename</from>

<plTransit>$placename</plTransit> 
```

What to type in has to be checked on to https://www.openstreetmap.org/ before putting it in. If unsure double check it with the tgn (by searching the place name in the MIA place search).

If still unsure please contact Lorenzo at lorenzo.allori@gmail.com. 



## 2. Rules for Transcriptions
XML tags must be inserted into the transcription edit view.

Two main different sections:

### 2.1. NewsHeader
It is the Title in the Avviso - identified by xml tag `<newsHeader>` which has three subfields (nested)
Place where the avviso is from - identified by tag in the original name `<hub>`
Date in the title  - identified by tag `<date>`
Place of Transit - identified by tag `<plTransit>`
Transcription of the actual title  - identified by tag `<transc>`

Example:

```xml
<newsHeader>
  <hub>Augsburg</hub>
  <date>09/01/1574</date>
  <transc>Summario d'avvisi per lettere dalla Corte Cesarea delli 8 et 9 di Gennaio 1547 date in Augusta.</transc>
</newsHeader>
```

If a <date>  is/are unsure. Please insert the unsure tag after the specific tag such as: 
```xml
<date>09/01/1574</date><dateUnsure>y</dateUnsure>


NOTABENE: there should be always a complete UNIQUE header date. If there is not, we put one (which we presume it is the most correct), with the unsureDate to yes. <hub>NA</hub>

Example: if we know only the year 1620 of a avviso we put 
```xml
<date>01/01/1620</date><dateUnsure>y</dateUnsure>
```
HINT: With UNIQUE we mean that, if there is more than one date in the newsHeader title, the most recent should be put in the xml

### 2.1. NewsFrom
It identifies the single news - identified by tag `<newsFrom>` which has three subfields
Place where the news is from - identified by tag `<from>`
Date in the news  - identified by the attribut date=""  inside the <from> tag--> <from date="11/12/1560">
Place of Transit   - identified by tag `<plTransit>`
Transcription of the news  - identified by tag `<transc>`

N.B.the “hub” of the first title is actually in 95% of the cases the Place of Compilation and must be inserted in the appropriate field in the Places section. 

N.B. each “from” value should be typed in with the name of the Principal name in the MIA database (normally is the name of the place in its language, for ex. London (not Londra), Roma (not Rome), but it is mandatory to test it on openstreetmap.org

N.B. the "from" tag value can contain also a specific address for example a street or a square or a building. This has to be entered WITHOUT a comma and must be tested on openstreetmap.org. When entered on openstreet map it should appear as the first result. For example: "Piazza del Carmine Firenze".

[Example on openstreetmap.org "Piazza del Carmine Firenze"](https://www.openstreetmap.org/search?query=piazza%20del%20carmine%20firenze#map=19/43.76867/11.24402)

[Example on openstreetmap.org "Palazzo Vecchio Firenze"](https://www.openstreetmap.org/search?query=palazzo%20vecchio%20firenze#map=19/43.76915/11.25670)


* newsTopic: Health, Military, Religion, Diplomacy, Commerce, Politics, Dynasty, Nature, Government, Art, Movement, Law and Order.

* wordCount (count of the words in the single news - It is not the number of words in the transcription but one of the manuscript image use the transcription if complete). Words with apostrophes count as a single word.  - identified by tag `<wordCount>`

* Position (position of the news in the document - (number): the position number is sequential, it doesn’t start again from 1 when there is a new `<newsHeader>` and a new `<hub>`. - identified by tag `<position>`


If you are not interested in transcribing some news, at least write this information: 
```xml
<from date="">
<transc>[...]</transc>
<wordCount\>
<position\>
```

N.B. [...] identifies only an empty transcription, please use it only inside this tag.

Example:
```xml
<newsFrom>
  <from date="08/01/1547" dateUnsure="y" fromUnsure="y">Augsburg</from>
  <from date="08/01/1547">Augsburg</from>
  <plTransit date="04/01/1547" dateUnsure="y" fromUnsure="y" refersToPlace="Augsburg">Florence</plTransit>
  <transc>Chel signor Ferrando Gonzaga teneva ordine da Sua Maest&#xE0; di mettere in Genova di pi&#xF9; trecento fanti sotto il colonnello Augustino Spinola, per assicurarsi meglio delle cose di quella citt&#xE0; intendendosi massime che si fortificava Antibo, et che quattro galere di Marsilia si preparavano per accostarsi a Genova. Chel Duca d'Alva non era ancora partito per Spagna perche si attendeva a mosse confulse in quella corte.</transc>
  <newsTopic>Diplomacy</newsTopic>
  <newsTopic>Health</newsTopic>
  <wordCount>66</wordCount>
  <position>1</position>
</newsFrom>
```

IMPORTANT IF USING THE OLD SYSTEM WITHOUT ATTRIBUTES N.B. 
Multiple value in subfields <hub> have to be separated by , (comma)
`<hub>Ulm, England</hub>`

NEW SYSTEM:
Multiple entries of <from> instead create multiple <from> tags:
`<from date="08/01/1547" dateUnsure="y" >Augsburg</from>
  <from date="09/01/1547">Augsburg</from>`

`<from date="08/01/1547" fromUnsure="y" fromChild="Piazza del Carmine">Firenze</from>
<from date="12/01/1547">Paris</from>
<from date="09/01/1547">London</from>
  <from date="11/01/1547">Rome</from>`

N.B. the fromChild attribure in the <from> tag is used to specifiy a specific child of a place such as "Piazza del Carmine" in Firenze.
<from date="08/01/1547" fromUnsure="y" fromChild="Piazza del Carmine">Firenze</from>

IMPORTANT IF USING THE OLD SYSTEM WITHOUT ATTRIBUTES: if you have multiple date assigned to one place for example Rome 19/06/1719 20/06/1719 you should put it like this:
`<from>Roma, Roma</from><date>19/06/1719 20/06/1719</date>` `<from>Roma, Bologna, Firenze</from><date>19/06/1719 na/na/na na/na/na</date>` 

Date format to be used is DD/MM/YYYY - put 0 if single number (02 as February)- if the day or the month is not present please use the first day of the month or a month which could be ok and set the date as unsure:
`<dateUnsure>y</dateUnsure>`
Please avoid the use of NA such as NA/02/1547.

If a date is unsure, please insert the dateUnsure attribute inside the from tag: 

`<from date="08/01/1547" dateUnsure="y" >Augsburg</from>`

If a place name is  unsure, please insert the fromUnsure attribute inside the from tag: 

`<from date="08/01/1547" dateUnsure="y" fromUnsure="y">Augsburg</from>`

If there is no date do not put date attribute:
<from>Roma</from>



If a news transcription continues in the following folio, please leave the `<transc>` open and close the `</transc>` in the next folio.

Example in next folio:
```xml
   partito per Spagna perche si attendeva a mosse confulse in quella corte.</transc>
   <newsTopic>Diplomacy</newsTopic>
  <newsTopic>Health</newsTopic>
  <wordCount>66</wordCount>
  <position>1</position>
</newsFrom>
```



 

### 2.3. Place of Transit (plTransit tag)

In case of place of transit you should add attributes for each place of transit see example below:

```xml
<plTransit date="13/03/1575" dateUnsure="y" fromUnsure="y" refersToPlace="Ankara,Instabul,Greece" via="ship" mode="written" stage="1">Napoli</plTransit>
<plTransit date="20/02/1575" dateUnsure="y" fromUnsure="y" refersToPlace="Ankara,Instabul,Greece" via="slave" mode="oral" stage="2">Zante</plTransit>
<plTransit date="17/02/1575" dateUnsure="y" fromUnsure="y" refersToPlace="Ankara,Instabul" stage="3">Koroni</plTransit>
<plTransit date="04/01/1547" dateUnsure="y" fromUnsure="y" refersToPlace="Ankara" via="noble" mode="oral" stage="4">Istambul</plTransit>
```
N.B.
- stage="" you follow the order in the text (stage 1 is the closest stage to that hub and has the earliest date.)
- IMPORTANT: date should be always present try to guess one, if you guessed please add the attribute unsure to y (dateUnsure="y")
- fromUnsure="y" means that you are not sure of the place in the tag value (Ex. Instambul)
- refersToPlace="placeName" refers to a place listed in the newsFrom. It the place of transit refers to more places, put them between comma (for exemple: refersToPlace="Augsburg, Genova")
- via="" attribute refers to the person who brings/sends/conveys the news from the place of transit to the hub. (mail, extraordinary mail, diplomat, soldier, slave, woman, ship, merchant, noble, ecclesiastic, other)
- mode="" (oral, written)


## 3. Case Scenario
We find an Avviso which comprises three folios, 12r and 12v, and the transcription continues on 13r.
 

**Folio - 12r**
_Standard transcription:_

Adviso per littera del secretario del reverendissimo di Trento
Da Olma di XII di Febraro

Il Reverendissimo di Augusta ai 14 si partira spedito da Sua Maesta come si crede all'Arcivescovo fratello di Baviera. 
Qui s'è publicata la morte del Re d'Inghilterra ch'ha fatto testamento a raccomandato il figlio el regno e ogni sua cosa a Caesare, talmente che il figlio s'incoronerà e sara il regno hereditatio contra l'uso de passati, e l'Isola già quattro anni stabili tal cosa [...] a Sua Maesta la quale ordina suo homo per mandarlo la a condolersi [...] 
Che vi erano romori che Svizzeri s'armano per Francia, ma incerti. 
Il Duca di Saxonia s'era partito dall'obsidione di Lipsia con pocha reputatione e perdita della monitione e nel suo esercito era surta nuova infirmita e di mala sorte e li serrati erano saltati fuora e ripreso uno castillo che fu gia del Duca Mauritio, et di qui la partita del Marignano era sospesa che non si partirebbe sino a nuovi advisi [...]

_Encoded transcription:_

```xml
<newsHeader>
  <hub>Ulm</hub>
  <date>14/02/1574</date>
  <transc>Adviso per littera del secretario del reverendissimo di Trento
Da Olma di XII di Febraro</transc>
</newsHeader>

<newsFrom>
  <from date="12/02/1547">Ulm</from>
  <transc>Il Reverendissimo di Augusta ai 14 si partira spedito da Sua Maesta come si crede all'Arcivescovo fratello di Baviera.</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>19</wordCount>
  <position>1</position>
</newsFrom>

<newsFrom>
  <from date="12/02/1547">Ulm</from>
  <from date="12/02/1547">England</from>
  <transc>Qui s'è publicata la morte del Re d'Inghilterra ch'ha fatto testamento a raccomandato il figlio el regno e ogni sua cosa a Caesare, talmente che il figlio s'incoronerà e sarà il regno hereditatio contra l'uso de passati, e l'Isola già quattro anni stabili tal cosa [...] a Sua Maestà la quale ordina suo homo per mandarlo la a condolersi [...]</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>88</wordCount>
  <position>2</position>
</newsFrom>

<newsFrom>
  <from date="12/02/1547">Schweiz</from>
  <transc>Che vi erano romori che Svizzeri s'armano per Francia, ma incerti.</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>11</wordCount>
  <position>3</position>
</newsFrom>

<newsFrom>
  <from date="12/02/1547">Leipzig</from>
  <transc>Il Duca di Saxonia s'era partito dall'obsidione di Lipsia con pocha reputatione e perdita della monitione e nel suo esercito era surta nuova infirmita e di mala sorte e li serrati erano saltati fuora e ripreso uno castillo che fu gia del Duca Mauritio, et di qui la partita del Marignano era sospesa che non si partirebbe sino a nuovi advisi [...].</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>64</wordCount>
  <position>4</position>
</newsFrom>

```

**Folio - 12v**
_Standard transcription:_

Adviso da Lione del 14

Haviamo lettere d'Inghilterra di 2 che hanno eletto il figlio e si metteno in ordine per fare la coronatione, e si è tagliata la testa a quel Duca di Nofolch che era in prigione per che il Re lascio li fatti tagliata.

Da Genova del 14

Qui si attende a risquotere li prestiti per l'Impresa di Monteoglio, la quale non si fara sino alla risposta di Sua Maesta.

Da Olma del XII sul medesimo aviso da

Il Langravio domandava misericordia a Sua Maesta e la Regina Maria l'adiutava e faceva ogni opera li perdonasse, onde si crede Sua Maesta habbia andare a Francfort e quivi verra

_Encoded transcription:_
```xml
<newsFrom>
  <from date="12/02/1547">Deustchland</from>
  <transc>[...]</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>23</wordCount>
  <position>5</position>
</newsFrom>
<newsFrom>
  <from date="12/02/1547">Deustchland</from>
  <transc>[...]</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>26</wordCount>
  <position>6</position>
</newsFrom>
<newsHeader>
  <hub>Lyon</hub>
  <date>14/02/1574</date>
  <transc>Adviso da Lione del 14</transc>
  <newsTopic>Health</newsTopic>
</newsHeader>
<newsFrom>
  <from date="12/02/1547">England</from>
  <transc>Haviamo lettere d'Inghilterra di 2 che hanno eletto il figlio e si metteno in ordine per fare la coronatione, e si è tagliata la testa a quel Duca di Nofolch che era in prigione per che il Re lascio li fatti tagliata.</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>42</wordCount>
  <position>7</position>
</newsFrom>
<newsFrom>
  <from date="12/02/1547">Genova</from>
  <transc>Qui si attende a risquotere li prestiti per l'Impresa di Monteoglio, la quale non si fara sino alla risposta di Sua Maesta.</transc>
  <newsTopic>Health</newsTopic>
  <wordCount>22</wordCount>
  <position>8</position>
</newsFrom>
<newsHeader>
  <hub>Ulm</hub>
  <transc>Da Olma del XII sul medesimo aviso da</transc>
</newsHeader>

<newsFrom>
  <from>Ulm</from>
  <transc>Il Langravio domandava misericordia a Sua Maesta e la Regina Maria l'adiutava e faceva ogni opera li perdonasse, onde si crede Sua Maesta habbia andare a Francfort e quivi verra
```
**13 recto**
_Standard transcription:_
il buon Langravio colla [proposed reading: corda già] al collo e Sua Maesta si risolvera a castigare [...]

_Encoded transcription:_
```xml
   il buon Langravio colla [proposed reading: corda già] al collo e Sua Maesta si risolvera a castigare[...][...]</transc>
   <newsTopic>Health</newsTopic>
   <wordCount>56</wordCount>
   <position>9</position>
</newsFrom>	
```


## 4. How can I check if my XML is correctly formatted and/or write it easily?

You can install vscode with the xml extesions: https://code.visualstudio.com/download

You can use this online editor: https://codemirror.net/demo/xmlcomplete.html




