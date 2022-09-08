# I. Documentation
## I.A. Spreadsheet
**I.A.1.** "Delete" status: Reasons for not mapping a row/justifications for recording "Delete" should go in "Notes--Uncategorized" column, not in "Justification for Mapping" column. _2022-03-23_ <br>
**I.A.2.** Add transformation notes whenever possible. _2022-03-23_ <br>
**I.A.3.** If we decide to exclude a MARC field/subfield, recording "not mapped", we ought to provide a reason. In "Notes--Uncategorized" column. _2022-03-23_ <br>
**I.A.4.** Do not comment on spreadsheets in Google Sheets. Comments, discussions, and issues should be located and tracked in GitHub. _2022-05-18_ <br>
### I.A.4. Syntax
#### I.A.4.a. Condition Layering
**I.A.4.a.i.** Multiple values for the same MARC subfield condition with OR relationships should be recorded in the same cell, with | as delimiter. _2022-02-23_  <br>
**I.A.4.a.ii.** Independent conditions get separate rows in the spreadsheet. Layered conditions are in multiple columns of the same row. _2022-01-06_ <br>
**I.A.4.a.iii.** New sets of MARCTagCondition/ConditionValue columns may be added as needed to create more layered conditions with AND relationships to one another. _2022-04-06_ <br>
**I.A.4.b.** Punctuation differences in label values for conditions should be ignored/treated as the same. For instance, “Based on (work)” and “Based on work” should be treated as the same string. _2022-02-23_ <br>
**I.A.4.c.** Updated [Instructions](https://github.com/uwlib-cams/MARC2RDA/tree/main/Instructions#spreadsheet-instructions) to include formatting for MARCTagCondition cells and corresponding value cells. _2022-04-06_ <br>
**I.A.4.d.** Added [table](https://github.com/uwlib-cams/MARC2RDA/tree/main/Instructions#operators) with prescribed syntax operators. _2022-04-06_ <br>
## I.B. Versioning
**I.B.1.** We will rely on GitHub’s versioning control, and refrain from adding new columns/notes to record different iterations of the mapping spreadsheets over time. _2022-02-16_ <br>
**I.B.2.** Draft versioning will rely on Google Sheets, with frequent semi-automated pushes to GitHub by Theo. _2022-06-22_ <br>
## I.C. LRM/RDA/RDF Data Structure
**I.C.1.** Intermediate blank nodes and resources are never implied in this mapping. The assumption is that values are direct values for the RDA properties given. If otherwise, a transformation note is required. <br>
**I.C.2** When an IRI is given as a value, the mapping will not also include a corresponding label. Labels should be retrieved via IRI by implementers, and unless an IRI is not present, are out of scope for this mapping. See [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/338) for more detail. _2022-04-20_ <br>
### I.C.3. Datatype/Object Properties
**I.C.3.a.** Where IRI values are expected, object properties should be used. In other cases, datatype properties should be used. _2022-06-22_ <br>
**I.C.3.b.** Within spreadsheets, recording method column may be used to determine property type. _2022-06-22_ <br>
### I.C.4. Aggregates
**I.C.4.a.** We will model aggregates according to Official RDA structure, using aggregating works and aggregated expressions, where they can be detected. _2022-07-27_ <br>
### I.C.5. Items
**I.C.5.a.** User advisory: This mapping and transform mints a new item for each field with $5, even when they occur with the same values within the same MARC record. This avoids conflating distinct items within the same collections, but runs the risk of duplicating entities for the same items. Users may want to consolidate these item IRIs or further link to item information. _2022-08-24_ <br>
# II. Mappings
## II.A. Redundancy
**II.A.1.** Write as few conditions as possible. <br>
**II.A.2.** Map the redundant data, push any duplicate triple issues downstream. _2022-01-26_ <br>
## II.B. 500 Notes
**II.B.1.** We will map as ["has note on manifestation"](http://rdaregistry.info/Elements/m/P30137) for now, with status "?". Revisit later. _2022-03-23_ <br>
## II.C. $0/$1
### II.C.1. Triple structure for $0/$1 mapping in situations where the object of a triple statement is an RDA Entity
_For information on rationale and other ideas we considered, see [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/328). For more specific decision documentation see [this comment](https://github.com/uwlib-cams/MARC2RDA/discussions/328#discussioncomment-2471776) in the discussion._ <br>
**II.C.1.a.** When $a and either $0 or $1 (but not both) exist in the same MARC field, we will create two triples with the same subject and predicate, and the values of $a and $0/$1 as direct values. _2022-03-30_ <br>
_Example:_ <br>
`[Entity] [predicate] [$a value].`<br>
`[Entity] [predicate] [$0 or $1 value].`<br>
**II.C.1.b.** When $a, $0, and $1 all exist, we will create the group of triples below. [predicate] will be the mapping predicate, as used in the above example. [predicate1] will be one of the RDA properties that links a RWO and an appellation for a RWO, as appropriate for the RDA Entity class, such as "has authorized access point for Person". [predicate2] will be one of the RDA properties that links a RWO to a metadata work describing the object, as appropriate for the RDA Entity class, such as "is Person described by metadata Work". _2022-03-30_ <br>
_Example:_ <br>
`[Entity] [predicate] [$1 value].` <br>
`[$1 value] [predicate1] [$a value].` <br>
`[$1 value] [predicate2] [$0 value].`<br>
## II.D. Properties and IRIs from Outside the RDA Registry
### II.D.1. IRIs
**II.D.1.a.** When an IRI is needed and cannot be found in the RDA Registry, IRIs from other sources may be used. _2022-04-06_ <br>
#### II.D.1.b. Prefer the following sources, in this order, for supplying outside IRIs: <br>
**II.D.1.b.i.** [Library of Congress](https://id.loc.gov/) <br>
**II.D.1.b.ii.** [MARC21 Vocabularies from Metadata Management Associates, available via Open Metadata Registry](http://www.marc21rdf.info/) <br>
### II.D.2. Properties
**II.D.2.a.** Assigning properties from outside the RDA Registry is out of scope at this time. Assign the next-most-specific appropriate RDA property and record "loss" in the Status column. We will compile these later and send to RSC for advice. _2022-04-06_ <br>
## II.E. Control Fields
**II.E.1.** Unknown/Other as values: Will not be mapped/recorded. We only want to include "valuable values". _2022-02-02_ <br>
## II.F. Obsolete Fields/Subfields/Character Positions
**II.F.1.** We will need to check on whether obsolete fields/subfields/character positions are being used in source data ourselves. Since they are obsolete, we will not prioritize this work right now, and will put off mapping obsolete fields/subfields/character positions until at least the end of the PCC RDA BSR/CSR milestones. _2022-06-01_ <br>
## II.G. $8
**II.G.1.** We will not map $8 until a use case is provided. _2022-07-14_ <br>
## II.H. $6
**II.H.1.** We will preserve $6 data, even for entities where authorities exist. _2022-07-20_ <br>
## II.I. Priorities
### II.I.1. Milestones
**II.I.1.a.** Current milestone: MVP for Transform. Priority order for subsequent milestones: BSR, CSR, Mapping Review, Publication [milestone for transform will be created once we have MVP done]. _2022-07-27_ <br>
### II.I.2. Entity Types and Structures
**II.I.2.a.** We will focus initial mapping of MVP and BSR Milestones on singleton Work-Expression entities (non-aggregates), with aggregates and serials integrated in layers afterward. _2022-07-27_ <br>
**II.I.2.b.** We will create a set of conditions to identify and exclude aggregates, serials, collections etc., adding them back and treating them appropriately in stages. _2022-07-27_ <br>
## II.J. $5
### II.J.1. Preliminary processing for cultural heritage organizations and their collections _2022-08-24_
**II.J.1.a.** Take information from id.loc's Code List for Cultural Heritage Organizations <br>
**II.J.1.b.** Mint corporate body IRI for each nomen <br>
**II.J.1.c.** Mint one collection work IRI for each organization using boilerplate for appellations based on institution label in code list and identifiers based on codes <br>
**II.J.1.d.** Mint one collection manifestation for each collection work using similar boilerplate, including identifiers based on codes <br>
**II.J.1.e.** Publish somewhere for re-use (Wikidata?) <br>
### II.J.2. When $5 indicates that a statement applies to an item entity
**II.J.2.a.** Mint one item entity/IRI for each occurrence of $5 _2022-08-24_ <br>
**II.J.2.b.** Relate the item to the published collection manifestation that corresponds to the code value in $5 _2022-08-24_ <br>
**II.J.2.c.** Illustration of model:
> ![image](https://user-images.githubusercontent.com/43214565/185227542-b251525a-d8d3-4241-85fb-44fa18101b70.png) <br>
>
**II.J.2.d.** Example mapping of multiple MARC fields with $5:
**Fragments of MARC record containing multiple $5:
>
001 990000266450302486
035 a| (OCoLC)13719724
245 1 0a| Eusebium Pamphili De euangelica praeparatione latinum ex graeco beatissime pater iussu tuo effeci...
500 a| Initial letter E illuminated in blue, green, gold, purple and black; elaborately decorated at foot of page with coat of arms. Initials supplied in red. 5| GEU-T
500 a| Frequent annotations, no longer legible because of washing. 5| GEU-T
561 1 a| From the collection of Charles Spenser, 3rd Earl of Sunderland (Puttick and Simpson, Sale II, April 22, 1882, lot 4351). 5| GEU-T
700 1 a| Sunderland, Charles Spencer, c| Earl of, d| 1674-1722, e| former owner. 5| GEU-T

RDA statements:
ex:Manifestation1 rdamo:P30103 ex:Item1
** Manifestation (minted IRI) - has exemplar of manifestation - item (minted IRI)

ex:Item1 rdaid:P40028 "Initial letter E illuminated in blue, green, gold, purple and black; elaborately decorated at foot of page with coat of arms. Initials supplied in red."
** minted item IRI - has note on item – string, content of 500 subfield a

ex:Manifestation1 rdamo:P30103 ex:Item2
** Manifestation (minted IRI) - has exemplar of manifestation - item (minted IRI) for second 500

ex:Item2 rdaid:P40028 "Frequent annotations, no longer legible because of washing."
** minted item IRI - has note on item - string, content of second 500 subfield a

ex:Manifestation1 rdamo:P30103 ex:Item3
** Manifestation (minted IRI) - has exemplar of manifestation - item (minted IRI) for 561.

ex:Item3 rdaid:P40028 "From the collection of Charles Spenser, 3rd Earl of Sunderland (Puttick and Simpson, Sale II, April 22, 1882, lot 4351)."
** additional minted item IRI - has note on item - string, content of 561 subfield a

ex:Manifestation1 rdamo:P30103 ex:Item4
**Manifestation (minted IRI) - has exemplar of manifestation - item (minted IRI) for 700

ex:Item4 rdaio:P40019 ex:Agent1
**ex:Item4 (minted IRI) - former owner agent - ex:Agent1 (minted IRI) or RWO agent IRI from id.loc.gov if this can be verified

ex:Agent1 rdaao:P50403 ex:Nomen1 // or id.loc.gov agent IRI
** minted Agent IRI - authorized access point for agent - id.loc.gov agent IRI if this can be determined, or supply a Nomen with Nomen string, scheme of Nomen, etc.

**for each of the minted items, generate more statements following this pattern:

ex:CollectionManifestation1/geut rdamo:P30460 ex:Item //(1, 2, etc.)
** minted collection manifestation IRI using the normalized version of code in $5 – holding – minted item IRI

ex:CollectionManifestation1/geut rdamd:P30277 "Collection of Candler School of Theology"
**minted collection manifestation IRI - has appellation of manifestation - "Collection of [name of organization assigned the code in $5]" - Organization name harvested from the MARC Code List for Organizations

ex:CollectionManifestation/geut rdamo:P30135 ex:CollectionWork/geut
**minted collection manifestation IRI – has work manifested – minted (collection) Work IRI

ex:CollectionWork/geut rdawd:P10329 "Collection of Candler School of Theology"
**minted (collection) work IRI - has appellation of work - "Collection of [name of organization assigned the code in $5]" - Organization name harvested from the MARC Code List for Organizations

ex:CollectionWork/geut rdawo/P10631 ex:CollectorCorporateBody1/geut
**minted collection Work IRI – collector corporate body – minted collector corporate body IRI

ex:CollectorCorporateBody1/geut rdaa:P50383rdaa ex:Nomen1
**minted collector corporate body – identifier for agent – minted Nomen for identifer.

ex:Nomen1 rdand:P80033 “GEU-T”
**Minted nomen for collection owner agent – is identifier for agent of – code (content of subfield 5)

ex:Nomen1 rdano:P80069 "https://www.loc.gov/marc/organizations/"
**minted nomen for collection owner agent - scheme of nomen - unstructured (stringified) URL for MARC Code List for Organizations.
>
**II.J.2.e.** Statement to be added to mapping documentation:
> This mapping generates a different item URI for each field containing, for example, a $5 indicating item-specific data, in order to establish a relationship with a manifestation and apply notes or other relations according to the field content. The result may easily have redundant item IRIs when only a single item exists, since practice at many institutions results in $5 in multiple fields in a description of, for example, rare materials or archives. Data in MARC is not sufficient to identify specific items or relate item data from different parts of the record with specific generated IRI identifiers. Item data may thus require manual reconciliation after conversion, depending on the institution's needs.
# III. Workflow
## III.A GitHub
**III.A.1.** Theo will use semi-automated script to push changes directly to Master branch. We're not utilizing pull requests. _2022-7-27_ <br>
**III.A.2.** When we close an issue, if it isn't self-explanatory, we will include a note and link to related decisions recorded in the decisions index at the time of issue-closing. _2022-06-08_ <br>
### III.A.3. Issue Phases
**III.A.3.a.** Project issues begin in the "to-do" category of the GitHub project, and are prioritized using Milestones. <br>
**III.A.3.b.** Issues are self-assigned, and moved to "in progress" category at that time. <br>
**III.A.3.c.** Once a first pass is complete, mappers move issue to "awaiting review". <br>
**III.A.3.d. ** If one or a few open questions are holding up the first pass, a mapper may move the issue to "almost done" column, adding a note in the issue explaining what needs to be done in order to complete a first pass. The self-assigned mapper will finish the mapping when the open questions are answered, or will find someone else to adopt the issue. Crystal will monitor "almost done" column to make sure nothing lingers unnecessarily. Once a first pass is complete, these issues move to "awaiting review". _2022-08-03_ <br>
**III.A.3.e.** Reviewers self-assign issues from "awaiting review" to review mappings. Once review is complete, issues are moved to "ready for transform". _2022-08-03_ <br>
**III.A.3.f.** Transformers select issues from "ready for transform" and write code for them. Once code is complete, issue is closed and automatically moved to "done". <br>
**III.A.3.g.** If changes are needed after an issue has been moved to "done", the issue is re-opened and re-assigned, and moved to the appropriate column. Notes should be made in the issue to indicate to mappers that transformation code needs to be adjusted/checked against any changes. <br>
## III.B Google Sheets
**III.B.1** Mapping contributors will edit the draft mappings in Google Sheets. _2022-05-18_ <br>
## III.C Transformation
**III.C.1.** Select fields to code, field by field. Select field using the main project board. Do not code fields in "To Do" or "In Progress." It is OK to code fields in "Awaiting Review" or "Review in Progress" if the procedure below (III.C.3) is followed. It is best to select fields from "Ready for Transform"; follow the procedure below in (III.C.4). 2022-07-28. <br>
**III.C.2.** A field can be moved into "Done" on the main project board if two conditions are met: (1) the coding is done; (2) mappers have moved the field into "Ready for Transform." 2022-07-28 <br>
**III.C.3.**   When selecting a field to code in "Awaiting Review" or "Review in Progress": <br>
**III.C.3.a.** Add/Commit the code for the single field; include a commit message that includes the following: -m "Code for field XXX [awaitingReview OR reviewInProgress] #[issueNumber]." Example: "Code for field 100 awaitingReview #102." 2022-07-28 <br> 
**III.C.3.b.** Manually edit the issue by adding the appropriate label indicating the field's status on the main project board at the time of the coding. Either use "coding-ar" (for a field being coded while "Awaiting Review") or "coding-rip" (for a field being coded while "Review in Progress"). 2022-07-28 <br>
**III.C.4.** When selecting a field to code in "Ready for Transform": <br>
**III.C.4.a.** Manually edit the issue by adding the label "coding-rft" (i.e. "We are coding this field in the main project board's category 'Ready for Transform"). 2022-07-28 <br>
**III.C.4.b.** Do not commit until the coding is complete. 2022-07-28 <br>
**III.C.5.** Pending decisions regarding the trasformation workflow <br>
**III.C.5.a.** UNDECIDED: what to do about issue labels when done. 2022-07-28 <br>
**III.C.5.b.** UNDETERMINED: how to indicate a field is DONE beside moving it on the project board; for example, it's possible we can "close" the issue using a commit message. 2022-07-28 <br>
**III.C.5.c.** UNDECIDED: the proper commit message when we commit a field marked "coding-rft." We may be able to auto-change status to some flavor of "DONE." 2022-07-28 <br>
**III.C.5.d.** UNDECIDED: should there be a separate project board for Transformation Workflow? If that project board is created, does it need any more columns than "To Do" and "In Progress"? 2022-07-28 <br>
# IV. Meeting Norms
**IV.A.** We will talk and listen in turns, using hand-raising functionality in Zoom interface to order discussions. _2022-08-03_ <br>
**IV.B.** Agendas, set by Crystal and edited by anyone, will include time limits for items. Unused time can be rolled over to the next item. _2022-08-03_ <br>
**IV.C.** Timekeeper and note-taker will be assigned at the start of each meeting (as separate duties). Note-taking should rotate between UW members. Notes may be amended by anyone after each meeting. _2022-08-03_ <br>
**IV.D.** Off-topic but important items will be noted in a "Backburner" section of the notes/agenda in an effort to keep conversations focused. _2022-08-03_ <br>



