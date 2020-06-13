
# Status of this Document
Version: 1.0.0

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
3. Case Scenario
4. Rules for Synopses

***

## 1. Abstract
To be able to include additional fields for the Euronews project inside the MIA framework we decided to encode the transcription field and the synopsis with XML tags in order to be able to easily process this information later with other systems (cross-compatibility).


[[https://github.com/lallori/euronews-documentation/blob/master/images/image1.png]]
Image 1 - MIA’s  transcription edit view


## 2. Rules for Transcriptions
XML tags must be inserted into the transcription edit view.

Two main different sections:

### 2.1. NewsHeader
It is the Title in the Avviso - identified by xml tag `<newsHeader>` which has three subfields (nested)
Place where the avviso is from - identified by tag in the original name `<hub>`
Date in the title  - identified by tag `<date>`
Place of Transit - identified by tag `<plTransit>`
Place of Transit Date - identified by tag `<plTransitDate>`
Transcription of the actual title  - identified by tag `<transc>`

Example:

```xml
<newsHeader>
  <hub>Augsburg</hub>
  <date>09/01/1574</date>
  <plTransit>Ulm</plTransit>
  <plTransitDate>09/01/1574</plTransitDate>
  <transc>Summario d'avvisi per lettere dalla Corte Cesarea delli 8 et 9 di Gennaio 1547 date in Augusta.</transc>
</newsHeader>```

### 2.1. NewsFrom
It identifies the single news - identified by tag `<newsFrom>` which has three subfields
Place where the news is from - identified by tag `<from>`
Date in the news  - identified by tag `<date>`
Place of Transit   - identified by tag `<plTransit>`
Place of Transit Date  - identified by tag `<plTransitDate>`
Transcription of the news  - identified by tag `<transc>`

N.B.the “hub” of the first title is actually in 95% of the cases the Place of Compilation and must be inserted in the appropriate field in the Places section. 

N.B. each “from” value should be typed in with the name of the Principal name in the MIA database (normally is the name of the place in its language, for ex. London (not Londra), Roma (not Rome).

* wordCount (count of the words in the single news - It is not the number of words in the transcription but one of the manuscript image; use the transcription if complete). Words with apostrophes count as a single word.  - identified by tag `<wordCount>`

* Position (position of the news in the document - (number): the position number is sequential, it doesn’t start again from 1 when there is a new `<newsHeader>` and a new `<hub>`. - identified by tag `<position>`


If you are not interested in transcribing some news, at least write this information: 
```xml
<from>
<date>
<transc>[...]</transc>
<wordCount>
<position>
```

N.B. [...] identifies only an empty transcription, please use it only inside this tag.





