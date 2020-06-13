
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
2.1. NewsHeader
2.2. NewsFrom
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

### 2.1. NewsHeader:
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



