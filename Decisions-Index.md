# I. Documentation

## I.A. Spreadsheet

### I.A.1. "Delete" status
Reasons for not mapping a row/justifications for recording "Delete" should go in "Notes--Uncategorized" column, not in "Justification for Mapping" column. _2022-03-23_

**I.A.1.a. "Not Mapped" status**
Like "Delete" status, "Not Mapped" reasons for not mapping a row should go in "Notes--Uncategorized" column, not in "Justification for Mapping" column. _2025-01-22_

### I.A.2. Transformation notes
Add transformation notes whenever possible. _2022-03-23_

### I.A.3. Comments
Do not comment on spreadsheets in Google Sheets. Comments, discussions, and issues should be located and tracked in GitHub. _2022-05-18_

### I.A.4. Syntax

**I.A.4.a. Condition Layering**

&nbsp;&nbsp;&nbsp;&nbsp;**_I.A.4.a.i._** Multiple values for the same MARC subfield condition with OR relationships should be recorded in the same cell, with | as delimiter. _2022-02-23_

&nbsp;&nbsp;&nbsp;&nbsp;**_I.A.4.a.ii._** Independent conditions get separate rows in the spreadsheet. Layered conditions are in multiple columns of the same row. _2022-01-06_

&nbsp;&nbsp;&nbsp;&nbsp;**_I.A.4.a.iii._** New sets of MARCTagCondition/ConditionValue columns may be added as needed to create more layered conditions with AND relationships to one another. _2022-04-06_

**I.A.4.b.** Punctuation differences in label values for conditions should be ignored/treated as the same. For instance, “Based on (work)” and “Based on work” should be treated as the same string. _2022-02-23_

**I.A.4.c.** Updated [Instructions](https://github.com/uwlib-cams/MARC2RDA/tree/main/Instructions#spreadsheet-instructions) to include formatting for MARCTagCondition cells and corresponding value cells. _2022-04-06_

**I.A.4.d.** Added [table](https://github.com/uwlib-cams/MARC2RDA/tree/main/Instructions#operators) with prescribed syntax operators. _2022-04-06_ 

### I.A.5. Finished Spreadsheets
Mapping Spreadsheets that are finished should move rows with final statuses other than "done" to new sheets in the workbook to reduce redundancy and improve readability. E.g., move deleted rows to a new “Deleted” sheet within the workbook. See [issue](https://github.com/uwlib-cams/MARC2RDA/issues/475). _2024-12-04_

## I.B. Versioning

### I.B.1. GitHub Version Control
We will rely on GitHub’s versioning control, and refrain from adding new columns/notes to record different iterations of the mapping spreadsheets over time. _2022-02-16_

### I.B.2. Draft Versions in Google Sheets 
Draft versioning will rely on Google Sheets, with frequent semi-automated pushes to GitHub by Theo. _2022-06-22_ 

## I.C. Transformation Disclaimers for Users

### I.C.1. [rdam:P30103](http://rdaregistry.info/Elements/m/P30103) "has exemplar of manifestation"

**I.C.1.a.** This mapping and transform mints a distinct rda:Item for each field indicating item-specific data, such as $5, even when they occur with the same values within the same MARC record. This avoids conflating distinct items within the same collections, but runs the risk of minting redundant rda:Item entities and IRIs when only a single item exists. Manual reconciliation after conversion at the institution level is recommended. _2023-05-31_

### I.C.2. [rdam:P30134](http://rdaregistry.info/Elements/m/P30134) "title of manifestation"

**I.C.2.a.** Inconsistent application of punctuation and MARC subfielding rules create messy data here. The transformation has been written to accommodate a majority of cases. Manual review is suggested where manifestation titles include ISBD punctuation such as " = " or " ; ". _2023-05-31_

### I.C.3. Reconciliation and Deduplication Approach
**I.C.3.a.** In Phase I, URIs are using an approach that mimics access point and appends to the end of a stub URI and attempts to dedupe Manifestation, Work, Expression that way. However, the approach currently creates some merges of things that are not the same (e.g., some video recordings), while also not reconciling some that are the same (e.g., APs constructed with variation due to cataloging practices). The project group is aware and acknowledges this. In conclusion of Phase I, some example scenarios will be outlined for illustrative purposes with recommendations. See [meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2025-Meeting-Minutes#reconciliation-and-deduplication-timing-30). _2025-02-19_

## I.D. MARC21 Fields & Subfields Not Mapped 

### I.D.1. When we decide to exclude a MARC field or subfield and mark it "not mapped", we ought to provide a reason. This section provides a list of unmapped fields/subfields and justification where not self-explanatory. Undefined or redefined subfields and character positions are excluded. _2023-06-13_

### I.D.3. $8 "Field link and sequence number"

**I.D.3.a.** We will not map $8 until a use case is provided. _2022-07-14_ 
### I.D.4. 008 "Fixed Length Data Elements" Character Positions

**I.D.4.a.** 008/05 "Date entered on file" _2023-06-13_ 

**I.D.4.b.** 008/38 "Modified record" _2023-06-13_ 

**I.D.4.c.** 008/39 "Cataloging source" _2023-06-13_ 

**I.D.4.d.** 008/32 BOOKS "Main entry in body of entry" [OBSOLETE] _2023-06-13_ 

**I.D.4.e.** 008/18 COMPUTER FILES "Frequency" [OBSOLETE] _2023-06-13_ 

**I.D.4.f.** 008/19 COMPUTER FILES "Regularity" [OBSOLETE] _2023-06-13_ 

**I.D.4.g.** 008/27 COMPUTER FILES "Type of machine" [OBSOLETE] _2023-06-13_ 

**I.D.4.h.** 008/20 CONTINUING RESOURCES "ISSN center" [OBSOLETE] _2023-06-13_ 

**I.D.4.i.** 008/30 CONTINUING RESOURCES "Title page availability" [OBSOLETE] _2023-06-13_ 

**I.D.4.j.** 008/31 CONTINUING RESOURCES "Index availability" [OBSOLETE] _2023-06-13_ 

**I.D.4.k.** 008/32 CONTINUING RESOURCES "Cumulative index availability" [OBSOLETE] _2023-06-13_ 

**I.D.4.l.** 008/34 CONTINUING RESOURCES "Entry convention" _2023-06-13_ 

**I.D.4.m.** 008/26-27 MAPS "Publisher code" [OBSOLETE] _2023-06-13_ 

**I.D.4.n.** 008/32 MAPS "Citation indicator" [OBSOLETE] _2023-06-13_ 

**I.D.4.o.** 008/30 MIXED MATERIALS "Case file indicator" [OBSOLETE] _2023-06-13_ 

**I.D.4.p.** 008/32 MIXED MATERIALS "Processing status code" [OBSOLETE] _2023-06-13_ 

**I.D.4.q.** 008/33 MIXED MATERIALS "Collection status code" [OBSOLETE] _2023-06-13_ 

**I.D.4.r.** 008/34 MIXED MATERIALS "Level of collection control code" [OBSOLETE] _2023-06-13_ 

**I.D.4.s.** 008/32 MUSIC|VISUAL MATERIALS "Main entry in body of entry" [OBSOLETE] _2023-06-13_ 

**I.D.4.t.** 008/21 VISUAL MATERIALS "In LC Collection" [OBSOLETE] _2023-06-13_ 

**I.D.4.u.** 008/23-27 VISUAL MATERIALS "Accompanying matter" [OBSOLETE] _2023-06-13_

### I.D.5. 245 subfields

**I.D.5.a.** $d "Designation of section (SE)" [OBSOLETE] _2023-06-13_ 

**I.D.5.b.** $e "Name of part/section (SE)" [OBSOLETE] _2023-06-13_ 

### I.D.6. 871 "Variant corporate name" [OBSOLETE] 
Could not find sufficient MARC documentation _2023-06-13_ 

### I.D.7. 870 "Variant personal name" [OBSOLETE]
Could not find sufficient MARC documentation _2023-06-13_ 

### I.D.8. 381 "Other distinguishing characteristics of work or expression"
No way to determine whether this applies to the work or expression entity. Field not widely used. _2023-06-06_ 

### I.D.9. 562 "Copy and version identification note"
Diffuse semantics _2024-02-01_

### I.D.10 6XX Fields $e and $4
All relationships for all 6XX fields map to ‘subject _____’ _2024-06-26_

### I.D.11. 085 SYNTHESIZED CLASSIFICATION NUMBER COMPONENTS
This field duplicates the classification number recorded in fields 082 and 083, so it does not need to be transformed. _2024-04-02_ 

### I.D.12. 042 "Authentication code"
This is authenticating the MARC record as part of a workflow among specific agencies. Outside of scope of RDA as not treating MARC record as a metadata work that relates to an RDA data set. _2025-01-08_

### I.D.13. 025 "Overseas Acquisition Number"
These numbers only apply for Library of Congress internal acquisitions. Will not map unless there's clear utility beyond LoC internally. _2025-01-04_

### I.D.14. LDR Positions Not Mapped
**I.D.14.a.** 00-04 Logical record length <br>
**I.D.14.b.** 00-05 Record status <br>
**I.D.14.c.** 00-08 Type of control <br>
**I.D.14.d.** 00-09 Character coding scheme <br>
**I.D.14.e.** 00-10 Indicator count <br>
**I.D.14.f.** 00-11 Subfield code count <br>
**I.D.14.g.** 12-16 Base address of data <br>
**I.D.14.h.** 17 Encoding level <br>
**I.D.14.i.** 18 Descriptive cataloging form <br>
**I.D.14.j.** 20 Length of the length-of-field portion <br>
**I.D.14.k.** 20-23 Entry map <br>
**I.D.14.l.** 21 Length of the starting-character-position portion <br>
**I.D.14.m.** 22 Length of the implementation-defined portion <br>
**I.D.14.n.** 23 Undefined Entry map character position <br>

### I.D.15 DIR Positions Not Mapped
**I.D.15.a.** 00-02 Tag <br>
**I.D.15.b.** 03-06 Field length <br>
**I.D.15.c.** 07-11 Starting character position <br> 

## I.E. Values Not Mapped

### I.E.1. Values not considered useful:
* "Unknown" <br>
* "Other" <br>
* "Not applicable" <br>
* "Not specified" <br>
* "No attempt to code" <br>
* "Not [*]" <br>
* "None of the following" _2023-06-13_ <br>

### I.E.2. Obsolete values
Not mapped unless unique (code not redefined, for instance) and believed to be useful _2023-06-13_ <br>

# II. Mappings
## II.A. Redundancy
### II.A.1 Write as few conditions as possible. 

### II.A.2. Map the redundant data, push any duplicate triple issues downstream. _2022-01-26_ <br>

## II.B. 5XX Notes

**II.B.1.** We will map 500 notes as ["has note on manifestation"](http://rdaregistry.info/Elements/m/P30137) for now, with status "?". Revisit later. _2022-03-23_

**I.B.1.a. 535**: Note on manifestation: note with boilerplate describing what the field and subfields mean in context of indicators. -Meeting choice, _2023-12-13_ See [issue discussion](https://github.com/uwlib-cams/MARC2RDA/issues/209) and [meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2023-Meeting-Minutes#december-13-2023)

**II.B.2.** When subfields are collated into one unstructured description, we will separate subfields with a '; ' _2024-07-02_

**II.B.3** When a field or subfield is private, the field or subfield is reified as a metadata work with category of work "private" _2024-07-23_

e.g. 

```
ex:Item1 rdaio:P40164 ex:MetaWork1 [is item described with metadata by]
ex:MetaWork1 rdf:type rdf:statement .
ex:MetaWork1 rdf:subject ex:Item1
ex:MetaWork1 rdf:predicate http://rdaregistry.info/Elements/i/P40026 [has custodial history of item]
ex:MetaWork1 rdf:object "[contents of private field or subfield]" .
ex:MetaWork1 rdawd:P10004 "private" [category of work]
```
[See issue for field 561 for discussion on decision](https://github.com/uwlib-cams/MARC2RDA/issues/225)

## II.C. $0/$1 

### II.C.1 $0's and $1's for RDA Entities

**II.C.1.a** We will use a developed list of approved sources for $0, $1, and $2 values for each RDA entity type to determine whether $1 and $2 values are retained in the mapping and transform ([see slides for additional details](https://docs.google.com/presentation/d/1_RJ7Px5MoQ_O7loOMvcQx5fLJI5e2sD_/edit?usp=sharing&ouid=107028048308947749195&rtpof=true&sd=true) - “Approved” refers to [Approved URI](https://docs.google.com/spreadsheets/d/1ryMjPPLD6QyRx2vEruxqR7xWYNinaZjA1DWDuLr4ltI/edit?gid=0#gid=0) list, which is used alongside [URIs in MARC](https://urldefense.com/v3/__https://www.wikidata.org/wiki/Wikidata:WikiProject_URIs_in_MARC__;!!K-Hz7m0Vt54!mp419bC4XElozU53dru1CyfR8tB8vmhnMVAwgt6cPJxwm0e9MKB9wXYNSvteNfFg2V_-w_P4jRLRsg$) list). 
* When $1 is approved: $1 value is used as the entity IRI
* When $1 is unapproved or not present: an IRI is minted for the entity
     * When $1 is present: it is stringified as an identifier for the entity
* When $2 is present: a nomen is minted for the access point with the scheme of nomen from $2
     * When $2 is approved: the access point is authorized (AAP)
     * When $2 is unapproved: the access point is not authorized (AP)
* When $2 is not present: The access point is not authorized (AP) and is a string value with a datatype property _2024-11-13_



&nbsp;&nbsp;&nbsp;&nbsp;**_II.C.1.a.i._** We will not make statements about the IRI in subfield $1 except for adding an access point triple and any identifiers stringified from $0 or $1 values. If the source of the heading is given, the heading object will be a minted nomen; if not, the object will be a literal string. If a nomen is minted, we will make statements about the nomen that include the nomen string and the scheme/source of the nomen. _2024-07-03, 2024-11-06_

&nbsp;&nbsp;&nbsp;&nbsp;**_II.C.1.a.ii._** When the field contains multiple $1 values, we will accept the first approved value provided. _2024-11-06_

&nbsp;&nbsp;&nbsp;&nbsp;**_II.C.1.a.iii._** In phase 1, we will recognize and process $0 values as $1 values for RDA Entities only when they are FAST identifiers that can be transformed into RWO IRIs. _2024-11-27_

&nbsp;&nbsp;&nbsp;&nbsp;**_II.C.1.a.iv._** Unused, unapproved $1 values will be retained as stringified identifiers for the RDA Entity. _2024-11-13_

&nbsp;&nbsp;&nbsp;&nbsp;**_II.C.1.a.v. How to mint the IRI_**
 * Nomens always use opaque IRIs, i.e. are randomly generated.
 * If an approved source is present, the IRI uses the source and access point to mint the IRI for the entity.
 * If there is not an approved source, the IRI also uses the source and access point to mint the IRI for the entity.

### II.C.2 $0's and $1's for 3XX fields

**II.C.2.a** We will record an external IRI in a subfield $0 or $1 from a 3XX field as the object of a triple of an attribute property. _2024-07-16_

&nbsp;&nbsp;&nbsp;&nbsp;**_II.C.2.a.i._** We will recognize and use subfield $0 values as IRIs when they contain 'http'. _2024-07-16_

[See discussion for more details](https://github.com/uwlib-cams/MARC2RDA/discussions/456)

### II.C.3 $0's and $1's for skos:Concepts
Any $1 value is used, and $0 is used if it is a FAST identifier and can be converted _or_ if it is identified as an IRI (containing http). We do not have an approved list for concepts like we do for RDA Entities.

## II.D. Properties and IRIs from Outside the RDA Registry

### II.D.1. IRIs

**II.D.1.a.** When an IRI is needed and cannot be found in the RDA Registry, IRIs from other sources may be used. _2022-04-06_

**II.D.1.b.** Prefer the following sources, in this order, for supplying outside IRIs:

&nbsp;&nbsp;&nbsp;&nbsp;**_II.D.1.b.i._** [Library of Congress](https://id.loc.gov/)

&nbsp;&nbsp;&nbsp;&nbsp;**_II.D.1.b.ii._** [MARC21 Vocabularies from Metadata Management Associates, available via Open Metadata Registry](http://www.marc21rdf.info/)

### II.D.2. Properties

**II.D.2.a.** Assigning properties from outside the RDA Registry is out of scope at this time. Assign the next-most-specific appropriate RDA property and record "loss" in the Status column. We will compile these later and send to RSC for advice. _2022-04-06_ 

**II.D.2.b.** An exception to Decision II.D.2.a has been made with regard to concepts, such as those represented by classification numbers and subject headings. We will follow RDA's lead and use SKOS properties to refer to skos:Concepts in this mapping. _2024-03-06_ 

## II.E. Control Fields

### II.E.1. Unknown/Other as values
Will not be mapped/recorded. We only want to include "valuable values". _2022-02-02_ 

## II.F. Obsolete Fields/Subfields/Character Positions

We will need to check on whether obsolete fields/subfields/character positions are being used in source data ourselves. Since they are obsolete, we will not prioritize this work right now, and will put off mapping obsolete fields/subfields/character positions until at least the end of the PCC RDA BSR/CSR milestones. _2022-06-01_ 

## II.G. $6

### II.G.1. We will preserve $6 data, even for entities where authorities exist. _2022-07-20_ 

### II.G.2. The 880 should be mapped according to the associated field identified in $6. _2022-10-19_

### II.G.3. Incorrect MARC in 880s
In practice, the regular field associated with the 880 through $6 may not contained the corresponding romanized form of the 880 or vice versa, especially for 520 or 650/655 fields. This is incorrect MARC, and will not be accounted for in the mapping. Libraries with holdings attached to such records should clean up incorrect fields.

_Examples:_

`https://lccn.loc.gov/2021421243`

`520 ## |6 880-06 |a Detailed summary in vernacular field only.`

`880 ## |6 520-06/$1 |a "学者的人间情怀"是陈平原的代表作,论及"学术史""走出'五四'""左图右史""述学文体","演说现场","报刊研究"等重要话题,也都点到为止,好在大都日后在专业著作中有所展开.最重要的是,反映了他当时"压在纸背的心情".`


`OCLC #910728126`

`650 7藝術社會學. ǂ2 lcstt ǂ0 http://catld.ncl.edu.tw/subject/sh0018327`

`650 7Art and society. ǂ2 fast ǂ0 (OCoLC)fst00815432`

`650 7中国书法. ǂ2 local/OSU`

`650 7Calligraphy, Chinese. ǂ2 fast ǂ0 (OCoLC)fst00844390`

`651 7中國. ǂ2 lcstt ǂ0 http://catld.ncl.edu.tw/subject/sh0001067`

`651 7China. ǂ2 fast ǂ0 (OCoLC)fst01206073`

`655 7歷史. ǂ2 lcstt ǂ0 http://catld.ncl.edu.tw/subject/sh0016956`

`655 7History. ǂ2 fast ǂ0 (OCoLC)fst01411628`

### II.G.4. $6 and Minting of new Nomen Entities for literal field values

**II.G.4.a.** We will mint Nomens where the property range for a regular/880 field maps to either an RDA Entity with a secondary property with a range of Nomen, or when the mapped property's range is simply a Nomen. Where a property lacks a range, we will create literal values only. We will not reify triples with literal values in order to retain equivalence relationships between string values not associated with a Nomen. _2022-10-18_

**II.G.4.b.** Where a Nomen is minted, the MARC 880 and regular field linked by $6 are mapped this way: 

`[WEMIEntity1] [propertyWRangeNomen1] [Nomen1]` 

`[Nomen1] [hasNomenString](rdand:P80068) ["literal value of regular field"]`

`[Nomen1] [isEquivalentTo](rdand:P80113) ["literal value of 880"]` _2022-10-18_ 

**II.G.4.c.** Where a Nomen is not minted, the MARC 880 and regular field linked by $6 are mapped this way: 

`[WemiEntity1] [propertyWORangeNomen] ["literal value of either field"]`

_2022-10-18_ 

**II.G.5.d** Script and language of strings cannot be reliably determined from the MARC format in $6, and so are not mapped. _2022-10-18_

See [2022-10-05 meeting notes for more notes on this decision](https://github.com/uwlib-cams/MARC2RDA/wiki/2022-Meeting-Minutes#6-documentation-review-discussion-approval-30-minutes)

## II.H. Access Points

### II.H.1 Punctuation

**II.H.1.a** Internal punctuation provided in the MARC field will be retained in the transformed access point. _2024-06-12_

**II.H.1.b** For now, the code will retain all ending punctuation apart from commas for agent access points. When we take a look at output data from the transform, we will be able to see if there are other punctuation we would like to handle differently. _2024-06-12_

**II.H.1.c** We remove periods from subject headings unless the word/abbreviation is part of a list we compile. This will utilize a function and lookup table in the transform. _2024-09-18_

### II.H.2  Map all valid name subfields from a heading for an Agent entity access point, even if some of those subfields are not typically used _2024-06-12_

### II.H.3 We will not try to fix data when creating access points, and will just map the data as we find it _2024-06-12_

## II.I. Priorities

### II.I.1. Milestones

**II.I.1.a.** Current milestone: BSR. MVP for Transform has been collapsed into BSR. Mapping Review has been abandoned. Publication has been collapsed into BSR or CSR as appropriate. Priority order for subsequent milestones: Post-Phase I Close-out, CSR [Phase II]. See [discussion](https://github.com/uwlib-cams/MARC2RDA/issues/462#issuecomment-2433399837). _2024-10-23_

**II.I.1.b.** Old milestone: MVP for Transform. Priority order for subsequent milestones: BSR, CSR, Mapping Review, Publication [milestone for transform will be created once we have MVP done]. _2022-07-27_

### II.I.2. Entity Types and Structures

**II.I.2.a.** We will focus initial mapping of MVP and BSR Milestones on singleton Work-Expression entities (non-aggregates), with aggregates and serials integrated in layers afterward. _2022-07-27_ 

**II.I.2.b.** We will create a set of conditions to identify and exclude aggregates, serials, collections etc., adding them back and treating them appropriately in stages. _2022-07-27_ 

## II.J. $5

### II.J.1. Preliminary processing for cultural heritage organizations and their collections _2022-08-24_

**II.J.1.a.** Take information from id.loc's Code List for Cultural Heritage Organizations

**II.J.1.b.** Mint corporate body IRI for each nomen

**II.J.1.c.** Mint one collection work IRI for each organization using boilerplate for appellations based on institution label in code list and identifiers based on codes

**II.J.1.d.** Mint one collection manifestation for each collection work using similar boilerplate, including identifiers based on codes

**II.J.1.e.** Publish somewhere for re-use (Wikidata?)

### II.J.2. When $5 indicates that a statement applies to an item entity

**II.J.2.a.** Mint one item entity/IRI for each occurrence of $5 _2022-08-24_ 

**II.J.2.b.** Relate the item to the published collection manifestation that corresponds to the code value in $5 _2022-08-24_ 

**II.J.2.c.** Illustration of model:
> ![image](https://user-images.githubusercontent.com/43214565/185227542-b251525a-d8d3-4241-85fb-44fa18101b70.png)
>


**II.J.2.d.** [Example Mapping:  MARC Record with Multiple $5's](https://github.com/uwlib-cams/MARC2RDA/discussions/361#discussioncomment-3655941) 


## II.K. $2 and 65X indicator 2

### II.K.1. When there is no accompanying IRI, retain the source in $2 or 65X indicator 2

**II.K.1.a.** For a concept, use as skos:inScheme _2024-07-03_

**II.K.1.b.** For a nomen, use as rdan:P80069 has scheme of nomen _2024-07-03_

### II.K.2. If we expect the source vocabulary to have an IRI somewhere (for example, a "Source Vocabulary" at id.loc.gov, or an RDA vocabulary at the RDA Registry), enter that information in the spreadsheet in the "Transformation Notes" column.

**II.K.2.a.** The transform will have to perform look-ups for the source IRIs. This should be easier than searching all the specific source vocabularies for specific string values, which will be done later in the transformation pipeline.

A bulk download of files for these vocabularies at the start of the transform and performing local lookups to those files during the transform. 
For 3XX: the terms can often be looked up and an IRI retrieved to be used as the object of the attribute property. If we cannot do this, mint a skos:concept and [II.K.1.a.](https://github.com/uwlib-cams/MARC2RDA/wiki/Decisions-Index#iik1-when-there-is-no-accompanying-iri-retain-the-source-in-2-or-65x-indicator-2) applies

**II.K.2.b.** If the value of $2 cannot be associated with an IRI of a source vocabulary, then the transformation should output a message that a $2 value has been lost. Preferably, a report of all lost $2 values will be produced.

## II.L. Reproductions

### II.L.1. Minting of separate manifestations for original and reproduction

For records describing reproductions of originals that include details about the original, we attempt to distinguish the descriptive elements of the original manifestation. These elements will be associated with a minted URI for the original manifestation. This process relies on specific cues, such as the presence of tag 533 and other conditions. This approach aligns with PCC decisions and practices regarding reproductions, including microfilm, electronic (including "provider neutral"), and print-on-demand reproductions. However, this may not handle all cases where original dates or details appear in the main descriptive fields of reproductions, particularly when cataloging practices are inconsistent. See [Reproductions Guidance](https://github.com/uwlib-cams/MARC2RDA/wiki/Reproductions-Guidance) for more detail. _2024-08-15_


## II.M. LRM/RDA/RDF Data Structure
### II.M.1. Intermediate blank nodes and resources are never implied in this mapping

The assumption is that values are direct values for the RDA properties given. If otherwise, a transformation note is required.

### II.M.2. When an IRI is given as a value, the mapping will not also include a corresponding label.

Labels should be retrieved via IRI by implementers, and unless an IRI is not present, are out of scope for this mapping. See [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/338) for more detail. _2022-04-20_

### II.M.3. Datatype/Object Properties

**II.M.3.a.** Where IRI values are expected, object properties should be used. In other cases, datatype properties should be used. _2022-06-22_

**II.M.3.b.** Within spreadsheets, recording method column may be used to determine property type. _2022-06-22_

### II.M.4. Aggregates

**II.M.4.a.** We will model aggregates according to Official RDA structure, using aggregating works and aggregated expressions, where they can be detected. _2022-07-27_

## II.N. Identifiers
### II.N.1. We will consistently mint Nomens for nomen strings for identifiers found in MARC data. See [meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2023-Meeting-Minutes#identifiers-strings-or-things-45-minutes). _2023-06-07_ 

**II.N.1.a** Aligned with approach to minting Nomens, if a source is not present the identifier cannot be treated as a minted nomen. See [discussion](https://github.com/uwlib-cams/MARC2RDA/issues/54) and [II.C.1.a](https://github.com/uwlib-cams/MARC2RDA/wiki/Decisions-Index#iic1-0s-and-1s-for-rda-entities). _2025-01-04_

### II.N.2. We will not use outside IRIs to identify these Nomens (although these could be mapped later), or link to these from the Nomens that we create at this time. _2023-06-07_

### II.N.3. Provide a scheme for the Nomen ('in scheme' + LC vocab IRI) _2023-06-07_

### II.N.4. Add a status for invalid identifiers (use n/P80168 'status of identification'...) _2023-06-07_

### II.N.5. [II.G.4.b](https://github.com/uwlib-cams/MARC2RDA/wiki/Decisions-Index#iig4-6-and-minting-of-new-nomen-entities-for-literal-field-values) will not apply for Nomens minted for identifiers. Paired 0XX fields are rarely used. _2024-06-25_

### II.N.6. The control number for a bibliographic description maintained by an agency is treated as an identifier for the manifestation described by the record. 

I.e., the default entity for an identifier in a MARC21 record is Manifestation, in the absence of any fields indicating it is assigned to a different entity. See [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/375) and [issue](https://github.com/uwlib-cams/MARC2RDA/issues/54). _2025-01-02_

### II.N.7. Identifier subfields can be mapped to Nomen provenance properties, aligned with approach for 6xx. See [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/375). _2025-01-02_

## II.O WEMI-to-Agent and WEMI-to-WEMI Relationships

### II.O.1 WEMI-to-Agent: We will default to related agent of manifestation
When the relationship between an Agent and a WEMI Entity cannot be determined from the MARC field and relator subfields, the default will be a relationship with the manifestation. _2024-06-28_

### II.O.2 WEMI-to-WEMI: We will default to related work of manifestation
When the relationship between a described WEMI and an associated WEMI cannot be determined, the default will be a related work of manifestation. See [2024-7-17 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#july-17-2024). _2024-7-17_

### II.O.3 We will map original RDA labels

MARC records are using Original RDA, so we will map Original RDA Labels that have changed or become deprecated alongside our mapping of Official RDA labels. _2024-06-28_

## II.P 245

### II.P.1 Punctuation

For square brackets, decided to only strip surrounding brackets and [sic]. Strip ending punctuation for 245. See [2024-10-9 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#marc2rda-tiebreaker-survey-00-results-5). _2024-10-9_

### II.P.2 $n $p $s

$n, $p, and $s following $b other title information should be part of the title proper not other title information.
See [2024-10-9 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#remaining-open-245-question-for-discussion-aside-from-poll-30). _2024-10-9_

## II.Q 264 $c Dates

Use date in 008 as publication date, if it has one. If we can’t get a date from a more reliable field, pick the 1st date in 264 $c. See [2024-8-7 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#264-c-dates-15). _2024-8-7_

## II.R 3XX with $3 Present

The 3XX fields that map to a manifestation property (34Xs, 336-338), $3 can be mapped to a note on manifestation that states something like "[value] applies to: [$3]". See [2024-07-10](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#3xx-with-3-present-25) and [2025-02-19](https://github.com/uwlib-cams/MARC2RDA/wiki/2025-Meeting-Minutes#issues-meeting-discussion-needed-25) meeting notes. _2024-07-10_, _2025-02-19_

## II.S 656, 657, 658

### II.S.1 We will map to note on work. 

See [2024-10-23 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#656--657658-mapping-review-15) for more notes on this decision. _2024-10-23_

## II.T 8XX

### II.T.1 800 series added entry--personal name

Treat the same as 1xx and 7xx; they're like 7xx except with presence of numbering at the end.
See [2024-10-30 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#8xx-treatment-question-5).
See related [Issue](https://github.com/uwlib-cams/MARC2RDA/issues/16). _2024-10-30_

### II.T.2 841-88X

Everything after 83X we will not complete. Exceptions are: 856, 857, 880, 881 (stay in Phase I) and 843, 883, 886 (stay in Phase II). See [2024-12-4 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2024-Meeting-Minutes#outstanding-bsr-tasks-what-do-we-attempt-to-do-who-will-do-it-and-what-do-we-push-to-phase-ii-25), [2025-02-26 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2025-Meeting-Minutes#mapping-check-in-45). _2024-12-04, 2025-02-26_

## II. U Appendix J

### II.U.1 $7 postponed to Phase II. 
It is not yet implemented and in use. See [2025-02-26 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2025-Meeting-Minutes#mapping-check-in-45). _2025-02-26_

## II. V Linking Entry Fields

### II.V.1 Labels
In Phase I, we will label our RDA-RDF note on manifestation mappings of MARC21 Bibliographic linking fields in 760-787 using amended RDA Registry Element Labels. These are labels Deborah has created which amend labels from the RDA Registry based on what elements the linking fields might be mapped to, if entities rather than notes had been created to make them more user-friendly. See [table](https://docs.google.com/spreadsheets/d/1TuU9Esu2Zi18R9kFa1S2M1yAN_ovP8Gt/edit?gid=673960371#gid=673960371) under "Field labels" tab, Column D. _Poll, 2025-03-19_

## II. W 6XX

### II.W.1 Agents
In Phase I, we will not break out agents from 6XX fields unless they are WE headings. See [2025-05-07 meeting notes](https://github.com/uwlib-cams/MARC2RDA/wiki/2025-Meeting-Minutes#6xx) _2025-05-07_

# III. Workflow

## III.A GitHub

### III.A.1. We will use semi-automated script to push changes directly to Master branch. We're not utilizing pull requests. _2022-7-27_

### III.A.2. When we close an issue, if it isn't self-explanatory, we will include a note and link to related decisions recorded in the decisions index at the time of issue-closing. _2022-06-08_ 

### III.A.3. Issue Phases: Mapping and Initial Transformation

**III.A.3.a.** Project issues begin in the "to-do" category of the GitHub project, and are prioritized using Milestones.

**III.A.3.b.** Issues are self-assigned, and moved to "in progress" category at that time.

**III.A.3.c.** Once a first pass is complete, mappers move issue to "awaiting review". 

**III.A.3.d.** If one or a few open questions are holding up the first pass, a mapper may move the issue to "almost done" column, adding a note in the issue explaining what needs to be done in order to complete a first pass. The self-assigned mapper will finish the mapping when the open questions are answered, or will find someone else to adopt the issue. Crystal will monitor "almost done" column to make sure nothing lingers unnecessarily. Once a first pass is complete, these issues move to "awaiting review". If a mapper believes the mapping is too complex for a single person to reasonably complete, and that the mapping would benefit from group review, the mapper will also label the issue "meeting discussion needed". _2022-09-21_

**III.A.3.e.** Any project participant except for the person who performed the initial mapping may elect to take on the role of "reviewer" on a piece of the mapping. Reviewers self-assign issues from "awaiting review" to review mappings. Once review is complete, issues are moved to "ready for transform". _2022-09-21_

**III.A.3.f.** Transformers select issues from "ready for transform" and write code for them. Once code is complete, issue is closed and automatically moved to "done".

**III.A.3.g.** If changes are needed after an issue has been moved to "done", the issue is re-opened and re-assigned, and moved to the appropriate column. Notes should be made in the issue to indicate to mappers that transformation code needs to be adjusted/checked against any changes.

**III.A.3.h.** If a reviewer makes changes to the mapping and the mapping has a tag indicating a transformer is writing code for that mapping, ("coding-ar", "coded-ar", "coding-rip", "coded-rip", "coding-rft", or "coded-rft"), the reviewer should add the "code re-check" label to the issue to indicate that transformers need to update the code. _2024-06-12_

**III.A.3.i.** Once Transformers have re-checked issues with the "code re-check" label and made any needed updates to the code, remove the re-check label when done. _2024-10-29_

### III.A.4. Issue Phases: Transformation Review _2025-05-07_

**III.A.3.a.** Transformation review issues begin in the "transformation review to-do" category of the GitHub project, and are prioritized using Milestones.

**III.A.3.a.i.** When created, issues include links to mapping spreadsheets, the mapping and initial transformation issue (which should be closed), and links to and descriptions of any related patterns adding complexity to the mapping and transformation of that field. 

**III.A.3.a.ii.** New transformation review issues are assigned the labels "Transformation review" and "Input data needed" to indicate that test MARC records should be supplied to coders at this point.

**III.A.3.a.iii.** Once input data related to a transformation review issue is added to [the MARC Datasets folder](https://github.com/uwlib-cams/MARC2RDA/tree/main/Working%20Documents/transformationCode/marcDatasets) and linked as a comment to the issue, the "Input data needed" label should be replaced with "Output data needed" to indicate that coders should run test input through the transformation and place the output into [the output data for review folder](https://github.com/uwlib-cams/MARC2RDA/tree/main/Working%20Documents/transformationCode/outputDataForReview), linked as another comment in the transformation review issue

**III.A.3.a.iv.** Once test output data has been attached to an issue, the "Output data needed" label should be replaced with "ready for transformation review"

**III.A.3.a.v.** Issues are not assigned, because everyone is assigned to all of these issues. Crystal moves issues which are ready for transformation review to "transformation review in progress" as issues become ready for group review.

**III.A.3.a.vi.** Transformation review process: Issues which require changes to mapping or coding should be given labels reflecting the needed changes. For instance, "code re-check" should be added to issues where output is reviewed and as a result, mappings change. Discussions should be noted during meetings, and asynchronous discussion should be tracked using feedback discussions specific to each issue. Comments on issue should provide baseline information for reviewers, and record who is doing what when action needs to be taken. "Meeting discussion needed" and "Asynchronous discussion needed" labels should be added and removed as appropriate.

**III.A.3.a.vii.** Once review is complete and any outstanding discussion is resolved or pushed downstream, Crystal moves the transformation review issue to "transformation review complete". The issue should be closed at that point. If changes are needed after an issue has been moved to "transformation review complete" and the changes can't be done immediately, the issue is re-opened and moved to the appropriate column. Notes should be made in the issue to describe what work is to be done and by whom. Once the work is complete, issues should be closed again.

### III.A.3. Issue Phases: Transformation Review

**III.A.4.a.** Transformation Review issues begin in the "Transformation Review To-Do" category of the GitHub project and are assigned an appropriate milestone, along with labels "Transformation Review To-Do" and "Input Data Needed". Other labels can be assigned as appropriate for sorting. Each issue includes links to the corresponding initial mapping and transformation issue, mapping spreadsheet, and input and output from the field-by-field testing done at the time of transformation by the coders. <br>

**III.A.4.b.** Crystal, Adam, or Deborah supply input test data to review issues either together or in groups. 

**III.A.4.b.i.** Test data in the form of approximately ten records in MARC XML format goes into the [MARCDatasets folder](https://github.com/uwlib-cams/MARC2RDA/tree/main/Working%20Documents/transformationCode/marcDatasets) in the GitHub repository. <br>

**III.A.4.b.ii.** Once a test dataset has been supplied, it is linked to in a comment in the Transformation Review issue(s) and a corresponding review discussion is created. Review discussions are also linked from the Transformation Review issues as comments. One discussion per review dataset may be used, to combine discussions on several tags at once. <br>

*III.A.4.b.iii.** The label "input data needed" is replaced with "output data needed" and "needs coder attention". <br>

**III.A.4.c.** Coders self-assign issues with the labels "input data needed" and "needs coder attention". Input data from the [MARCDatasets folder](https://github.com/uwlib-cams/MARC2RDA/tree/main/Working%20Documents/transformationCode/marcDatasets) is run through the current version of the transformation to produce outputs in the [output data for review folder](https://github.com/uwlib-cams/MARC2RDA/tree/main/Working%20Documents/transformationCode/outputDataForReview). At this point, the labels "need coder attention" and "output data needed" are replaced with "ready for transformation review"

**III.A.4.d.** Review <br>

**III.A.4.d.i.** Once it is decided to review an issue, the "ready for transformation review" label is removed and "transformation review in progress" is added. Issues may be reviewed either asynchronously or during a meeting or both. "Asynchronous discussion needed" and "Meeting discussion needed" labels should be added to both issues and discussions as appropriate at this stage. <br>

**III.A.4.d.ii.** If no problems are found with the code, reviewers should state this in the discussion and change the issue from "transformation review in progress" to "done" in the workflow. <br>

**III.A.4.d.iii.** If problems are found in the code, discussions should be used for all feedback until a clear comment can be left in the issue directing coders on how to fix the problem. After a clear comment has been made, the labels "code re-check" and "needs coder attention" should be added to the issue. Once issues are resolved, the issue can be closed. <br>

**III.A.4.d.iv.** Issues with code may be found outside of this regular transformation review process. If that happens (say, for example, an issue with a field that isn't being reviewed yet is found during review for another field), create a new issue typed "Bug" with the labels "Transform" and "needs coder attention". Add the prefix [BUG] to the title. If possible, link to the area in the code that needs work. At least, link to the mapping spreadsheet and initial mapping and transformation issue related to the problem if they are relevant. Assign bugs to the to-do column of the project. Coders self-assign bugs by moving them into the "in progress" step in the workflow and assigning themselves to the issue. Once the bug is fixed, move the issue to "done". <br>


## III.B Google Sheets

Mapping contributors will edit the draft mappings in [Google Sheets](https://drive.google.com/drive/folders/0AADaSAA_Nl-vUk9PVA). _2022-05-18_

## III.C Transformation

### III.C.1. Select fields to code, field by field

Select field using the main project board and assign yourself to the issue on GitHub. Do not code fields in "To Do" or "In Progress." It is OK to code fields in "Awaiting Review" or "Review in Progress" if the procedure below (III.C.3) is followed. It is best to select fields from "Ready for Transform"; follow the procedure below in (III.C.4). _2024-03-11_

### III.C.2. A field can be moved into "Done" on the main project board if two conditions are met:
(1) the coding is done; (2) mappers have moved the field into "Ready for Transform." _2022-07-28_

### III.C.3. When selecting a field to code in "Awaiting Review" or "Review in Progress":

**III.C.3.a.** Manually edit the issue by adding the appropriate label indicating the field's status on the main project board at the time of the coding. Either use "coding-ar" (for a field being coded while "Awaiting Review") or "coding-rip" (for a field being coded while "Review in Progress"). _2022-07-28_

**III.C.3.b.** Add/Commit the code for the single field; include a commit message that includes the following: -m "Code for field XXX [awaitingReview OR reviewInProgress] #[issueNumber]." Example: "Code for field 100 awaitingReview #102." _2022-07-28_

**III.C.3.c.** When coding is complete, manually edit the issue by removing the "coding-ar" or "coding-rip" label and replacing it with the "coded-ar" or "coded-rip" label as appropriate. _2024-03-11_

### III.C.4. When selecting a field to code in "Ready for Transform": 

**III.C.4.a.** Manually edit the issue by adding the label "coding-rft" (i.e. "We are coding this field in the main project board's category 'Ready for Transform"). _2022-07-28_

**III.C.4.b.** Add/Commit the code for the single field; include a commit message that includes the following: -m "Code for field XXX #[issueNumber]." Example: "Code for field 100 #102." _2024-03-11_ 

**III.C.4.c.** When coding is complete, remove the "coding-rft" label and replace it with the "coded-rft" label. _2024-03-11_

### III.C.5. To complete a field:

**III.C.5.a.** Change the transformation-related tags from the appropriate "coding" tag to the matching "coded" tag. If the field was in "Ready for Transform", close the issue for the field. _2024-03-11_


# IV. Meeting Norms

## IV.A. 
We will talk and listen in turns, using hand-raising functionality in Zoom interface to order discussions. _2022-08-03_

## IV.B. 
Agendas, set by Crystal and edited by anyone, will include time limits for items. Unused time can be rolled over to the next item. _2022-08-03_

## IV.C. 
Timekeeper and note-taker will be assigned at the start of each meeting (as separate duties). Note-taking should rotate between UW members. Notes may be amended by anyone after each meeting. _2022-08-03_

## IV.D. 
Off-topic but important items will be noted in a "Backburner" section of the notes/agenda in an effort to keep conversations focused. _2022-08-03_ 

