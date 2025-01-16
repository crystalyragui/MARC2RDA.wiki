# January 15, 2025
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20250108T160000&p1=234&p2=25&p3=1314&p4=304&p5=26&p6=22)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:**<br>
**Absent: Cypress**<br>
**Time:**<br>
**Notes:**<br>

## Water Cooler/Agenda Review/Roles for Meeting (5)
## Updates (10)
* Release 5.2.0 of the RDA Registry downloads was published yesterday (14 Jan 2025). The release notes say 'This release supports the February 2025 issue of RDA Toolkit. This release contains several new object elements with a range of skos:Concept.' The object elements were added following a suggestion from this project to the RSC Technical Working Group, and should already be in use within the transform. We should check the object elements used by the transform against this release.
## Transformation Dataset (15)
* Our initial transformation is happening soon
* NLG and OKG need information about how many records, from which institutions, in order to make their proposal to the Ministry of Education for the Wikibase expansion we asked them to do
* See: [RDA Wikibase Collaboration](https://drive.google.com/drive/folders/0AC9rwF_kemtjUk9PVA)
* Which records from LC will we include? 
    * Obtaining the "entire" catalog (or close enough): [2016 selected datasets](https://www.loc.gov/collections/selected-datasets/?all=True&fa=contributor:library+of+congress.+cataloging+distribution+service&st=list), plus downloading post-2016 records 10k at a time from catalog.loc.gov and deduplicating those that are just updated post-2016.
    * Obtaining a certain number of records from catalog.loc.gov, 10k at a time, and downsizing our initial goal
        * Yes to this option. 500k random records.
    * OCLC export? Crystal could ask them how they would feel about participation. Don't know about rights.
    * NLG: 700k
    * UW: count number of UW-authored records in Alma (Junghae will check and share indication rule with Laura)
    * NLNZ: 599923
    * DNB: Sita will ask about willingness to participate
    * Emory: Laura will check

## Linking fields (30)
* [Linking fields discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/444)
* Deborah's table for these fields: [Linking Entry Fields.20250115](https://docs.google.com/spreadsheets/d/1TuU9Esu2Zi18R9kFa1S2M1yAN_ovP8Gt/edit?usp=sharing&ouid=106066247188335830400&rtpof=true&sd=true)
* Examples: [Linking Entry Fields Examples](https://drive.google.com/drive/folders/194GR-5D_xCAfaP5a_vZh6IYfcScjGulh?usp=drive_linkh)

### Transforming Augmentation Aggregate Records (20)
* Document is in Aggregates Main Folder > CW_DW_AM_Markers.20241113 folder: [Transforming Augmentations.20250108.docx](https://docs.google.com/document/d/1tIGBUjSe4l3XZn88Naael-vUX4Aw2Hcc/edit?usp=sharing&ouid=106066247188335830400&rtpof=true&sd=true)

## Wrap-up (5)
### Action items
* Crystal will upload [meeting recordings to Drive](https://drive.google.com/drive/folders/1A-PlvjZDHeAqMuvX78KCg8HbjoYN1wgd); apologies for lagging behind on this! (This is done!)
* Crystal will create a [discussion on transformation augmentations](https://github.com/uwlib-cams/MARC2RDA/discussions/477) (This is done!)
### Backburner
* WEM Access points, RIMMF Demo

# January 8, 2025
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20250108T160000&p1=234&p2=25&p3=1314&p4=304&p5=26&p6=22)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:**<br>
**Absent:**<br>
**Notes: Tynan**<br>
## Water Cooler/Agenda Review/Roles for Meeting (5)
## Updates (10)
* Ying-Hsiang cycling off project, arranging handoffs soon. Thank you for your incredible contributions, Ying-Hsiang!
* Doreen is primarily working Fridays and in the mornings during the rest of the week now, and 15 hours per week rather than 19.5 this quarter
* We now have Cypress full time (not all on M2R, but more than before)
* Crystal will miss the last meeting in January
* We had a long follow up discussion regarding 773 (I'm sorry, I lost the notes in a conflicting edit, will go back to the recording to augment), but we decided to discuss next week, so we can dive in further then
* Crystal heard back from Theo at LOC, catalog is not free unless you use an outdated version, not a lot of RDA in it; you can get 10,000 records at a time through the catalog; if we went to the catalog and did 10,000 records at a time we can get as much as we want, although they block bots from doing this; the system will slow you down if you try to automate it; this has to be done manually or by a slow program; they also have a way to purchase the catalog, but it's very expensive (e.g. $25,000!); Theo recommends downloading 10,000 at a time and compile a dataset of 100K should be enough
    * Deborah: download bulk from 2019 and use the 10k at a time approach for the rest; we would need to de-duplicate the records 
## Project Plan Review and Update
### [Project Overview](https://docs.google.com/document/d/1PFRb6vjB1BKJHSwprGTm7iQPL7013sHsIFuJOyNArO0/edit?usp=sharing)
* Problem statement: adding a need to mention differing and non-interoperable ontologies
* Goals: 
    * Deborah: one of the things in the impact should be a description of the entities and their relationships -- this is the main new thing in RDA
    * Sofia: move from record-based cataloging to entity-based cataloging 
* Impact discussion
    * How much is a large pool? The available bulk download is from 2019; we can download records 10k at at time 
    * Laura: we can talk to Jeff at OCLC; where would we host the records -- National Library of Greece Wiki? 
        * Would give us a better picture to give people than just using LC's record; could also discover things about the transformation
        * Decision: add this to a discussion for next week 
        * Sofia: wikibase database has size limits, asking how to make the storage bigger
    * Are we reducing dependency on vendor systems? 
        * Laura: in order to demonstrate this reduced dependency, we have to use it in a system that is not a vendor system and provide library services off of it
        * Rephrase to reinforce commitment to open-scholarship 
        * Laura: main impact is to demonstrate that RDA can be implemented using RDF directly; there is a path for adopting it for libraries that have a large legacy store of MARC data
        * Ebe: if someone doesn't want to use RDF, but wants to use something else -- should we be specific about the type of encoding? 
        * Decision: we don't want to promise that we can help people encode another way 
* Phase I
    * Java extension is not in phase I anymore
        * Instead for phase I we have moved on to having pre-approved iri sources
    * Ying-Hsiang, send documentation to Cypress and Tynan for scripts to feed Bibliographic into Wikibase Cloud
* Post-Phase I close-out
    * We may not need to justify phase II, UW libraries approved 
    * We can think about grant applications to support phase II, 
    * We may also consider submitting to additional conferences
    * A composition that describes in a granular way what we did for Phase I, why we did it, what the results were; goal to get this published somewhere
        * Deborah's project plan is a good outline for this 
        * We may want to have an open-source version of this to make information more accessible 
* Phase II 
    * Collection records
        * What will we do with collections? We are pulling them out of phase I; what does RDA need for collections? 
    * Item-level mappings -- not part of phase I, will be part of phase II
    * CSR 
        * You can have diachronic works that fall into a BSR (multipart monos/series)
        * Removing machine-readable mapping -- we don't have the capacity for that right now 
    * BSR
    * Guidelines for pre and post processing -- part of our documentation in phase II, we have python scripts to serialize  
* Timeline
    * Close-out is June-August of 2025
    * Start Phase II in August 
    * How much time do we need for review and re-coding? We need to extend the deadline for ending phase I to April 30th
        * Mapping done by Feb 28, 2025
        * Mapping review by Mar 31, 2025
        * Transform code by April 30, 2025
        * Output review by May 30, 2025
    * This means starting phase II in September 
* Deliverables
### [Phase I](https://docs.google.com/document/d/1jq19j5BNcB3n7kJe9eN-dFarlJftru4r/edit?usp=sharing&ouid=106066247188335830400&rtpof=true&sd=true)
### [Deborah Project Plan (Simplified Incomplete)](https://docs.google.com/document/d/1r3QuezE5xBFdEaAuvvFObhUIICkQhEHm/edit?usp=sharing&ouid=106066247188335830400&rtpof=true&sd=true)
## Transformation Review (if time)
## Wrap-up (5)
### Action items
### Backburner
* [Linking fields discussion for next week](https://github.com/uwlib-cams/MARC2RDA/discussions/444)
