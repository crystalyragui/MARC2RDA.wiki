# January 22, 2025
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20250108T160000&p1=234&p2=25&p3=1314&p4=304&p5=26&p6=22)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:**<br>
**Absent:**<br>
**Time:**<br>
**Notes:**<br>

## Water Cooler/Agenda Review/Roles for Meeting (5)
## Updates (10)
* Check-in on [deadlines](https://docs.google.com/document/d/1PFRb6vjB1BKJHSwprGTm7iQPL7013sHsIFuJOyNArO0/edit?usp=sharing): Reminders to do mappings and reviews ASAP so transformation team can get work done
* IFLA coming up soon
* Ying-Hsiang handing off Wikidata code to Cypress and Tynan on Friday

## Dataset Numbers: Crystal needs to send to OKG/NLG this week (10)
* LC: 500K random records (Crystal emailed Theo for tips on how to download)
* UW: 545k records
* NLG: 700k records
* NLNZ: 600k
* Emory:
* DNB: 

## Transforming Augmentation Aggregate Records (25)
* [Discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/477#discussioncomment-11916453)
* [Deborah's Document](https://docs.google.com/document/d/1tIGBUjSe4l3XZn88Naael-vUX4Aw2Hcc/edit?pli=1)
* Is it possible to transform the way Deborah suggests in document?
* Any substantive objections?

## WEM Access points - Are we doing them? (30)
* Currently meeting RDA minimum description requirements, with W and E having identifiers generated from 001, and M having a title.
* 130 and 240?
* [Access Point Mapping Table](https://docs.google.com/spreadsheets/d/1CXBDgFvXzFiRytEz8G-9dkax8oyEA3q_/edit?gid=610540737#gid=610540737)

## Wrap-up (5)

### Action items
### Backburner
* RIMMF Demo: Next week?

# January 15, 2025
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20250108T160000&p1=234&p2=25&p3=1314&p4=304&p5=26&p6=22)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present: Crystal, Adam, Deborah, Laura, Ebe, Gordon, Jian, Junghae, Sara, Sita, Doreen**<br>
**Absent: Cypress**<br>
**Time: Sara**<br>
**Notes: Doreen**<br>

## Water Cooler/Agenda Review/Roles for Meeting (5)
## Updates (10)
* Release 5.2.0 of the RDA Registry downloads was published yesterday (14 Jan 2025). The release notes say 'This release supports the February 2025 issue of RDA Toolkit. This release contains several new object elements with a range of skos:Concept.' The object elements were added following a suggestion from this project to the RSC Technical Working Group, and should already be in use within the transform. We should check the object elements used by the transform against this release.
* Crystal: Will be gone on 1/29. Cypress will facilitate the meeting.
* Crystal will get back on uploading meeting recordings. 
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
    * UW: count number of UW-authored records in Alma (Junghae will check and share indication rule with Laura) Crystal would like to know how many exist and want all of them. Answer: 544,316 bib records in Alma for which the University of Washington (UW) is the original cataloging agency
    * NLNZ: 599923
    * DNB: Sita will ask about willingness to participate
    * Emory: Laura will check
    * Would like to receive answers to these questions by next week so Crystal can get back to our partners. 
* Additional Discourse: Adam: Can we make a list of records we want in the sample pool? If LC doesn't have them, we can add to it. 
    * Crystal: Random sample is the safest way. We can establish criteria for what to include. This sample set is for Phase 1 and 2 (including aggregates and non-aggregates). 
    * Can do this again at the end of Phase II but this is good now. 

## Linking fields (30)
* [Linking fields discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/444)
* Deborah's table for these fields: [Linking Entry Fields.20250115](https://docs.google.com/spreadsheets/d/1TuU9Esu2Zi18R9kFa1S2M1yAN_ovP8Gt/edit?usp=sharing&ouid=106066247188335830400&rtpof=true&sd=true)
* Examples: [Linking Entry Fields Examples](https://drive.google.com/drive/folders/194GR-5D_xCAfaP5a_vZh6IYfcScjGulh?usp=drive_linkh)
* Gordon proposed: trying to do related entity --> Deborah whether we can do that?
* WEM Entity column shows which WEM entity is this linking entry field suppose to carry information? 
    * Even for ones that should be clear, examples are mixture of description of work and manifestation (Because there are no restrictions)
    * I.e. 770 Could be expression? Could be work? 
    * 765 – Should be expression but examples given are expression or work --> can’t tell whether linking entry is for expression, a single-part, or multi-part or aggregating part. 
* Deborah’s research shows that similar to added entry fields where we came up with a default (related work of manifestation), the best Deborah can come up with is Manifestation related manifestation of manifestation. 
    * We could trust folks and say it must be a series. Everything that’s not a series is an error
    * Adam: Series can include multi-part monograph --> Deborah: would you put it in linking entry fields? --> Adam: If it can be done, someone has done it. Deborah: Similar to 830s we cannot tell, this we cannot tell. 
* What is the purpose of linking entry fields??? --> Then what do they meant in RDA???
    * Adam: Meant to link you from one bibliographic record to another bibliographic record --> Literally meant to provide links but never really used that way. No $w because there isn’t actually a bib record for the related work.
* Adam: Multi-prolonged approach; if there’s more completed data, do one thing but for no information ones do a note. --> Takes fair bit of coding --> Crystal: Make more sense to do these as notes for Phase I and say in Phase II do something more granular 
* **Majority votes map as notes**
* Gordon: anything that is a note on manifestation MUST apply to all exemplars of the manifestation. 

### Transforming Augmentation Aggregate Records (20)
* Document is in Aggregates Main Folder > CW_DW_AM_Markers.20241113 folder: [Transforming Augmentations.20250108.docx](https://docs.google.com/document/d/1tIGBUjSe4l3XZn88Naael-vUX4Aw2Hcc/edit?usp=sharing&ouid=106066247188335830400&rtpof=true&sd=true)
* Did not have time to address. Bring questions for Deborah after reviewing Deborah's document next week and Cypress will be here for the full discussion.

## Wrap-up (5)
### Action items
* Crystal will upload [meeting recordings to Drive](https://drive.google.com/drive/folders/1A-PlvjZDHeAqMuvX78KCg8HbjoYN1wgd); apologies for lagging behind on this! (This is done!)
* Crystal will create a [discussion on transformation augmentations](https://github.com/uwlib-cams/MARC2RDA/discussions/477) (This is done!)
* Review Deborah's Transforming Augmentations document and bring questions to discuss. 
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
