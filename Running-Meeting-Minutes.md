# August 24, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Crystal, Theo, Gordon, Laura, Jian, Zhuo, Sofia, Sita, ???<br>
Absent: Adam, ???<br>
Timekeeper: ?<br>
Notes: Laura<br>
### Review Agenda & Volunteer for Roles (5 minutes)
### $5 modeling decision finalization (15 minutes)
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/345) and [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/361)
* Summary from last week:
> # $5 Related to Items
> This mapping will apply when $5 indicates an item-level statement (most times)
> 
> ## Preliminary processing for cultural heritage organizations and their collections
> Prior to transformation:
> 
> 1. Take information from id.loc’s Code List for Cultural Heritage Organizations
> 2. Reconcile appellations against NAF (prefer?) or mint corporate bodies for each nomen
> 3. Mint one collection work for each organization using boilerplate for appellations based on institution label in the code list and identifiers based on codes
> 4. Mint one collection manifestation for each collection work using similar boilerplate, including identifiers based on codes
> 5. Publish for re-use (Wikidata?)
> 
> ## MARC2RDA Mapping
> During transformation, when $5 is encountered and this mapping is indicated,
> 
> 1. Mint one item for each occurrence of $5
> 2. Relate the item to the published collection manifestation that corresponds to the code value in $5
> 
> ## Illustration of model:
> ![image](https://user-images.githubusercontent.com/43214565/185227542-b251525a-d8d3-4241-85fb-44fa18101b70.png)
*  We will take information from the MARC Code List for Organizations and attempt to go further - could lookup in id.loc.gov Cultural Heritage Organizations, but no direct link to NAF, so might require manual effort or possibly use of Viaf/Wikidata to map from there to an IRI for the organization (id.loc.gov - agents).  At the minimum, we include the MARC Code list code in a Nomen/nomen string as appellation for the organization we mint an IRI for, that is the collector of the (collection) work we mint. 
*  We should document this under Decisions, with at least one example mapping fully worked out in RDA (Laura volunteers) and an advisory for users of the transformation alerting them that the process mints a new item for each field with $5 and that they may want to do consolidation of these IRIs or further linkage to item information if contained in the record, if they want to make item description more specific, since there is no entity at the "holdings" level for manifestations in RDA.  Mappers can then reference this decision in the spreadsheets if appropriate to the field, rather than providing detailed mapping/transform information in each one.

### Review mapping of [245 field](https://docs.google.com/spreadsheets/d/1XVXAOGK14sw6PJ6tcB5kdZEyAVcghYUGqo0Bhd6g6fg/edit?usp=sharing) (50 minutes)
### Summarize where we are for $6, set stage for resolving that [issue](https://github.com/uwlib-cams/MARC2RDA/issues/344)
### Action items

# August 17, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Gordon, Jian, Laura, Melissa, Sita, Sofia, Theo, Zhuo<br>
Absent: Benjamin, Junghae<br>
### Review agenda, assign timekeeper and notetaker (5 minutes)
* Timekeeper: Sita
* Notes: Jian
### $5 modeling decision (30 minutes)
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/345) and [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/361)
* To identify institutions: Preprocess id.loc [Cultural Heritage Organizations](https://id.loc.gov/vocabulary/organizations.html) data, including institution codes and IRI's, and use to generate collection works and manifestations associated with the agents identified in $5's. Publish somewhere for reuse
* Mint an item for each $5 that occurs, assert that it is holding of collection manifestation
* Use model shown in Gordon's diagram: item-->collection manifestation-->collection work-->agent-->nomen
* Some statements with $5 are not at an item level. We will treat these separately and address them as they arise
* Crystal posted summary for comments in discussion [here](https://github.com/uwlib-cams/MARC2RDA/discussions/361#discussioncomment-3417516)
### Review mapping of [245 field](https://docs.google.com/spreadsheets/d/1XVXAOGK14sw6PJ6tcB5kdZEyAVcghYUGqo0Bhd6g6fg/edit?usp=sharing) (50 minutes)
* Parallel fields are soft deprecated in RDA, so we will not map them
* 245 $b: Cannot rely on punctuation; subfield b should just map to other title information, retaining whatever punctuation is present, as teasing out more specific values is not possible to do reliably. Converted subfield a to a single element, and subfield b to a single element, preventing false information downstream
* Retain existing punctuations for sub a, b, and c 
* Subfield c mapped to statement of responsibility relating to the title proper
Delete has title of work, has statement of responsibility, etc. only keep statement of responsibility relating to the title proper
* Subfield d and e not mapped
* Subfied f and g: 
    * Subfield f and g are used for archival collections
    * Gordon: Subfield f and g should map to has date of manifestation
    * Adam: subfield f could be part of the title so it would display with the title proper together like in a MARC record
    * 264 sub c and 245 subfield f don’t seem to be used at the same time in a record. 
    * Both mapping to has date of manifestation is fine.
    * Decision: map to has date of manifestation
* Subfield h:
    * Recording method is structured. It is used in AACR2 record as general material designation (GMD)
    * No decision has been made. Will revisit this next week.
### Action items
* Crystal will summarize $5 discussion for asynchronous review and finalization
# August 10, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Benjamin, Crystal, Gordon, Junghae, Laura, Melissa, Sita, Zhuo <br>
Absent: Sofia, Theo <br>
### Review agenda, assign timekeeper and notetaker (5 minutes)
### [Aggregates discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/354) update (5 minutes)
*Quick review of conditions that have been added, reminder to asynchronously participate so we can finalize soon
* 300 $e: There are cases where you have a book and you have an exact same content of the book in CD-ROM.  It is the same work in a different format.  It is not an aggregate, but a multipart manifestation.  So, it is not practical to use 300 $e to detect an aggregate. 
* ISBD punctuations: With RDA, we keep punctuations and transcribe as found. So ISBD punctuations (=, /, etc.) do not necessarily help to figure things out any more.
### Review mapping of [245 field](https://docs.google.com/spreadsheets/d/1XVXAOGK14sw6PJ6tcB5kdZEyAVcghYUGqo0Bhd6g6fg/edit?usp=sharing) (45 minutes)
* Sita originally mapped the 245 field. 
* Discussion:
  * Focus on a nonaggregate work if it is detectable.  
  * Keep 'has title proper.'
  * Delete 'has title of manifestation' since it is redundant.
  * Leave 'has title of work' for now with a question mark. Will revisit later.
    * If there is no 130 or 240, that draws inferences that the title proper recorded is the same as the preferred title of work...  But, this is not always reliable. 
  * Parallel elements are deprecated. 
    * Delete 'has parallel other title information' and 'has parallel title proper.'
    * All parallel titles should not be treated as titles proper but as titles of manifestations or variant titles.
### $5 modeling decision (30 minutes)
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/345) and [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/361)
* Discussion:  
  * code in $5 and relation to id.loc.gov organizations list vs. how it's expressed - use authorized code in https://www.loc.gov/marc/organizations/ (non-Linked Data Service for the MARC Organization Codes).
  * IRIs for "Real World Objects" - id.loc.gov SKOS Concepts use leads to confusion.  Authorities, labels, SKOS concepts... not RWO URIs. Codes were treated as SKOS notations.  VIAF RWO URI is treated as exact match but that doesn't seem correct.  Could be related to RDA Nomen.  A related corporate body agent could be a RWO.  
  * Laura's example bypasses the issue by just including the code parenthetically in a note about the minted collection manifestation. No agreement on this example.
### Action items
* Add 245 issues (e.g. parallel titles, "other title information") to future agenda/discussion
* Continue discussion on $5 in its discussion page, clarify relation of different code lists and which to reference, and whether organization RWO URI should be introduced into mapped RDA.  
  * Laura will reformat her example to be more readable.  Anyone (including Laura) can provide additional suggestions showing different mappings for the $5. Plan to resolve questions in the discussion page and be ready to decide ("vote"?) which model to follow when use of implied item is appropriate in mapping.
# August 3, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Gordon, Junghae, Laura, Melissa, Sita, Zhuo <br>
Absent: Sofia, Theo <br>
### Meeting Structure (15 minutes total)
Goal time: 8:00am - 8:15am <br>
Actual time: 8:00am - 8:11am <br>
* Fuzzy areas: (5 minutes)
    * Taking turns talking and listening
    * Starting and ending meetings on time
    * Over-packing agendas and tabling many items
    * Getting sidetracked
* Options: (5 minutes)
    * Hand-raising, stack, rules of order, or some other form of taking turns talking and listening during complex discussions
        * Majority agrees to utilize hand-raising feature of Zoom
    * Assigning times to agenda items
        * No objections
    * Rotating timekeeping and note-taking duties so Crystal can facilitate more effectively
        * Rotation would be amongst UW members
        * No objections
        * Melissa volunteers for note-taking today
    * Establishing a "backburner" section in our meeting notes for ideas/topics that get us sidetracked but are important to remember and discuss at a more appropriate time
        * No objections
* Crystal can implement some, all, or none of these if the group desires
    * :loudspeaker: Decision: hand-raising, assigning times to agenda items, rotating timekeeping/note-taking duties amongst UW members, and establishing "backburner" section will be implemented today and going forward.
* Vote/try to get consensus or start asynchronous discussion so we can decide next week (5 minutes)

### Identify field for group review next week (5 minutes)
Goal time: 8:15am - 8:20am <br>
Actual time: 8:11am - 8:14am <br>
* Group decides on 245

### Aggregate Detection and mapping strategy (25 minutes)
Goal time: 8:20am - 8:45am <br>
Actual time: 8:14am - 8:48am <br>
* NACO discussing the use of 075 to identify type of entity, but will mostly be used for things excluded from RDA as persons
    * May also be new code list for RDA entities, so one could use 075 to explicitly state if the record is for a Work or Expression
    * This is for authority records, not for bib records
* Goal is to make as robust a list as we can for detecting aggregates
    * Brainstormed a beginning list; see [Discussion #354](https://github.com/uwlib-cams/MARC2RDA/discussions/354#discussioncomment-3317754)

### $5 (35 minutes total)
Goal time: 8:45am - 9:20am <br>
Actual time: 8:48am - 9:31am <br>
* Project management/workflow question: If this (or another similar thing) is holding up a mapping going to review and transform, should we send it through to transform and loop it back to in-progress, or wait until we've worked out the best way to do it? (5 minutes)
    * Considerations:
        * Presentation of MVP at end of year
        * Sanity of mappers
        * Duplicating work for transformers
        * Expanding project management work
    * :loudspeaker: Decision: [New column added](https://github.com/uwlib-cams/MARC2RDA/projects/1#column-19095604) for fields that are waiting for decisions - "almost done"
        * Add explanation for why it's in the "almost done" column in the field's GitHub issue
        * Won't review them until they are done
* $5 Entity modeling (30 minutes)
    * [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/345) and [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/361)
    * What counts as a collection? Does it have to be a specific, named collection, or can it refer to a whole library's collection?
        * It can refer to a whole library's collection
    * If there is a $5, you can assume it's part of that agent's collection
    * We can "make up" the name of the collection; e.g. Stanford might not call their holdings "the Stanford Library collection", but we can "make it up" for our mapping
    * Should we be able to describe an institution's holdings rather than having to describe distinct items?
    * If an institution makes one note about multiple items in one record, where does that go in our mapping?
        * That note could go to all of those items, or to the manifestation - which way should the transform go?
    * Tabled
### Action items
* Accumulate aggregate-identifying conditions in aggregates discussion
* Prepare to make a decision on $5 next week
### Backburner
# July 27, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Benjamin, Crystal, Jian, Junghae, Laura, Sita, Theo, Zhuo <br>
Absent: Gordon, Sofia <br>
### Revisit question of representing Aggregates in our spreadsheets
* See Gordon's [Reification of MARC 21 Bibliographic records](https://github.com/uwlib-cams/MARC2RDA/files/8958378/Reification.of.MARC.21.Bibliographic.records.docx)
#### Modeling Aggregates in RDA-RDF
* Non-aggregates use W-E-M-I structure
* Aggregates use aggregating works (locked with aggregating expressions), aggregated expressions (which are expressions of works in themselves), manifestations (work manifested --> aggregating work), items
* Different types of aggregates: collection vs. augmenting vs. parallel
* An application profile in Sinopia Stage where experimental data can be created natively in RDA would be useful for modeling this out, as those present do not have a firm grasp of what the RDA-RDF ought to look like for various types of aggregates
* :loudspeaker: Decision: We will model aggregates according to Official RDA guidelines, using aggregating works and aggregated expressions, where they can be detected
#### Detecting Aggregates in legacy MARC21
* We can't detect aggregates very well currently. So, most aggregates that come through will be transformed as singleton WE descriptions. Manifestation and Item level descriptions won't be bad, but WE will be incorrect
* We need to identify MARC conditions for aggregates (potentially multiple types) so we can ignore them for this first layer of the mapping. Then we can return to them and do separate modeling for aggregates. Too overwhelming to try to map all at once
* Possible ways to detect:
    * Multiple 7xx fields with second indicator 2
    * 505 under certain conditions, such as distinct $r values
    * Record type/fixed fields?
* LC recently indicated to the MARC Advisory Committee through the MARC Listserv that they want to represent works and expressions in MARC bibliographic records rather than in authority records. This will make detection and mapping more complicated for us if/when it is implemented 
#### Transforming MARC21 to RDA-RDF when aggregates are involved
* :loudspeaker: Decision: For now, we will weed out aggregates when possible in order to focus on a baseline mapping of a singleton expression using the W-E-M-I model. These will be addressed later, as they cannot be ignored.
* When we do include aggregates, we may want to identify sets of MARC21 conditions which safely indicate aggregates (of various types? or one aggregate model to rule them all?) and run them through a separate transform made for the purpose. 
* Could list these conditions in separate documents, and indicate them in the main mapping using the transformation notes column or conditions column
* Could also duplicate the entire mapping
* Will need more thought to determine which will be the least tedious, including transformation code writers in decisionmaking. Will likely follow a similar pattern when we introduce serials (CSR is the milestone prioritized after the BSR)
* Theo reminds us that we're not only mapping MARC21--we're also starting with descriptions created under the old RDA Toolkit or earlier content standards--the entities we're trying to identify didn't exist as they do in Official RDA at the time of creation for most of our legacy MARC21 data. Some distinctions just won't be possible to make
### $6: Modeling nomens
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/344)
* Tabled
### $5 : Entity modeling
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/345) and [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/361)
* Question about this for next week: If a mapping is being held up from transform just because of $5 or some other lingering open question, can we move it to "awaiting review" and to "ready for transform"?
    * (Maybe add a label "move back to to-do after transform"?)
* Tabled
### Action items
* Crystal will set up a meeting in a week or so with Laura and Jian about IGELU presentation
# July 20, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Gordon, Jian, Junghae, Laura, Melissa, Sita, Sofia, Theo, Zhuo<br>
### Updates/Reminders
* IGELU presentation is coming up in September (Crystal, Jian, and Laura presenting)
    * Crystal, Jian & Laura will set up a separate meeting to discuss
    * Content should be pretty similar to the LD4 presentation, won't be too much work
* MVP priorities
    * Crystal will do it this week
### $5 
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/345) and [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/361)
* Laura: $5 codes correspond to URI's for institutions, and should be used
* Potential alternative to more expanded/collection manifestation model = 
    `rda:Item ownedByOrSimilarProperty [URI for institution].
    rda:Item hasNoteOnItemOrSimilarProperty [Note string]`
* 583: Can identify an item. $5 = item is owned by an agent
* Situations differ: note on item, owner of item, custodial history, etc.
* Approaches for unambiguous single items vs. multiple items. MARC issues with ambiguous entity boundaries
* DCRM/rare books community discussion on this from many years ago left it alone
* GD: Build in collection level descriptions. WEMI-lock for collection level description. Complexity in this approach can be left to machines
* Baseline for 5xx = note on manifestation
* Bottom layer for notes can be manifestations, we can build more complexity on top by customizing as it's possible/safe
* We will take another week (at least) to think about $5
* Sample data would be useful, particularly outside of the University of Washington/500 notes
### $6
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/344)
* SZ: Two questions: Do we want to skip $6 data when it's about an entity with an authority, as BIBFRAME does? Do we want to mint Nomens? Under what conditions?
* :loudspeaker: Decision: We will preserve $6 data, even for entities where authorities exist
* It follows from this decision that we will need to mint nomens sometimes. Further thought and discussion is needed regarding modeling options.
* It is necessary to create Nomens when we want to say things about nomen strings.
* When 880's exist, we know it refers to the same entity as the corresponding tag
* Note for next week: Gordon and Sofia may not be able to make it. If they are missing, postpone further discussion until next meeting.
### Action Items
* Crystal identify MVP priorities
* Gordon send visual materials for $5 discussion
* All send Theo examples of $5 (outside of 500 field)
# July 13, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Gordon, Jian, Junghae, Laura, Sita, Sofia, Theo, Zhuo<br>
Absent: Melissa<br>
### Updates/Reminders
* [LD4 presentation](https://2022ld4conferenceonlinkedda.sched.com/event/13sdY) is tomorrow at 9am PDT
* Remember to review your CSV output and [send feedback to Theo through this discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/369)
### $5
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/345)
* "holding of" --> Collection Work 
* Gordon has lots of experience here and can send a visual representation of the model, which has already been implemented in Scotland
* Item (exemplar) --> holding of --> Manifestation --> Expression --> Collection Work
* This model has some problems:
    * Multiple exemplars of the same manifestation in the same collection
    * Different states of the same manifestation/expression (depending on your opinion) treated as same or different manifestations
* So, what is the safest mapping for $5?
    * Note on collection manifestation, note on manifestation with boilerplate added to indicate institutional owner of item to which the note applies, note on the item itself (when that can be determined)
* Everyone will send examples of places where this can go wrong to Theo so they can be accounted for in the transform and mapping
### $8
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/343)
* Review Adam's take on the $8
* Should we exclude this subfield from the mapping, and add it to a list of questions for the RSC? Does Gordon have thoughts on what we ought to do with this data?
* :loudspeaker: Decision: $8 will be excluded from the mapping until a use case is provided
### $6 
* [See issue](https://github.com/uwlib-cams/MARC2RDA/issues/344)
* Sofia did a lot of work, described in the issue. 
* Nomens linking with script and orientation
* Left-to-right is not identified because it's the default. 
* Many don't have a script identification code...
* Rule = depending on linking tag, do same mapping
* RDA/LRM = language of manifestation is reflected in titles and names
* Do we want to use Nomen here, or not? Don't want to create blank nodes and also don't want to deal with the complexity of minting IRI's for ephemeral/experimental data. We should have minting URI's as a recommendation for implementers at production? Do blank nodes stand in until then to avoid IRI pollution?
### Action items
* Crystal will identify and record MVP priorities
* Gordon will follow up on the $5 discussion, providing a visual representation of the related collection work model
* All will continue discussions and look over $5 and $6, thinking about proposals for paths forward next week
* Junghae, Theo, and Crystal will present to LD4 conference on Thursday
* Continue mapping work
# July 6, 2022 NO MEETING
# June 29, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Crystal, Gordon, Jian, Junghae, Laura, Sita, Sofia, Theo, Zhuo<br>
Absent: Adam, Melissa<br>
### Updates
* SWIB proposal submitted
* LD4 presentation coming up, lots of attendees registered
* Crystal will be out of town from July 1-11. Back July 12. Will not be checking email.
* No meeting next week.
### [MVP Conceptual/Content](https://github.com/uwlib-cams/MARC2RDA/discussions/366)
* Transform should have no trouble keeping up with mapping
* Crystal will assign Priority labels to some fields, and keep an eye on the discussion
* Aside from "Priority" fields, PCC RDA BSR = MVP
* Right now, Theo and Zhuo working on XSLT. Anyone else who wants to be involved, contact Theo (tgis@uw.edu)
### Subfields 5, 6, and 8
#### 6 and 8
* These are holding things up--how do we want to treat them?
* Laura: To me, the question whether to map subfield 8 or not comes down to how much desire we have to demonstrate a mapping that could be “backward converted” to MARC21.  It’s very rare to see one of these actually used.   But, we have to figure out, for subfield 6, if we have non-roman content, how to model the romanized and non-roman (original) data in the linked fields.  This would involve connecting the linked 8xx fields to the fields they are paired with, which would be a conditional mapping I think
* Adam is the one with expertise on $8. Crystal assigned, hopefully he will have time to take a look
* Sofia can do $6. EU Publication Office uses $6 a lot, and records are available through British Library. She sees $6 used in serials records
* $6 doesn't appear in Connexion, but populates when you push to ILS such as Alma
* Gordon: Both vernacular and transliterated/romanized script versions are Nomens, related by a script relationship. Would need to reify nomens to make statements about script. We don't really need to spell out script information since current technology is capable of recognizing script on its own.
* A lot of $8 is sequence-related, which may or may not matter in RDA-RDF
#### 5
* In a significant subset of MARC fields, $5 means the field content is specific to a particular institution's copy/item.
* Laura: How do we begin to address item relationships (which would involve, most likely, “minting” URIs and associating them with whatever data or identifiers we have about an item)?  This would be of most interest to rare book catalogers/archivists.  This is not only for note fields – name added entries for “former owner” are another example.   Item relationships are also a part of the range of 7xx tags shared with MARC Holdings Format (76x – 78x).  
* Crystal and Laura assigned to $5
### Minting URIs (part of Reification)
* Laura: Example, 505 -  If I wanted to try to demo out an additional mapping for “enhanced” contents notes (gnashes teeth) so that indexing of titles and names as such at a keyword level could be done for subfields t and r (something our and many other discovery systems do), I think there’s no way to practically do this other than mint URIs for both the contained parts (works) and the responsibility aspects – or to have blank nodes. 
* Laura: Then there’s the challenge of how to do an ordered list in RDF and could tables of contents be made to fit
* Gordon: There are 3 options for tables of contents: 1) Transcribe the TOC as manifestation statement. 2) Add a structured note for TOC. 3) Describe each of the contents as a separate expression.
* We want to preserve the ability to keyword index on titles and authors in 505's
* We can add subproperties to official RDA elements. Possible to publish locally and use them in the mapping.
* Create a local list, publish, use, and contact NARDAC to add to community in RDA Toolkit, then potentially ask RDA Steering Committee to add properties
* Pushing downstream for now.
### Action items
* Crystal will prioritize some fields for MVP with "Priority" label. Aside from that, BSR milestone = MVP
* Everyone review Theo's CSV output and participate in [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/369)!
* Crystal will follow up with Adam RE: $8
* Sofia will work on $6
* Crystal and Laura will work on $5
# June 22, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Crystal, Gordon, Jian, Laura, Sita, Sofia, Theo, Zhuo<br>
Absent: Adam, Junghae, Melissa <br>
### Updates/Reminders
* Crystal is submitting the [SWIB proposal](https://github.com/uwlib-cams/MARC2RDA/issues/356) tomorrow 6/23
### [Datatype/Object properties](https://github.com/uwlib-cams/MARC2RDA/issues/129)
* Datatype/object properties should be used.
* Recording method clearly defines whether a datatype or object property should be used, so that can function as a basis for programmatically updating URI's in the spreadsheets and populating the transform
* IRI as the only recording method = object property. Any other combination of/single recording method(s) = datatype property.
### [CSV output](https://github.com/uwlib-cams/MARC2RDA/tree/main/Working%20Documents/Draft%20Field%20By%20Field%20Spreadsheets/csv) review
* Crystal checked [700](https://github.com/uwlib-cams/MARC2RDA/blob/main/Working%20Documents/Draft%20Field%20By%20Field%20Spreadsheets/csv/007.csv#L1), noticed all notes are not present (was that on purpose?) and an extra column to the left of "Status"
* Please put further feedback/discussion in [this discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/369)
### [Notes/Breadcrumbs Discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/367)
* We've excluded reification of every triple as an option at this point, so this discussion is seeking alternatives to that
* Alternative to data provenance
* Discussed the need for, and lack of community leadership on, entity/identifier management in open linked data environment generally
* Open-source, public approach is desirable
* See discussion for more detail
### [MVP Conceptual/Content](https://github.com/uwlib-cams/MARC2RDA/discussions/366)
* Didn't get to this.
### [Transform Code & Output](https://github.com/uwlib-cams/MARC2RDA/discussions/368)
* Didn't get to this
### Action items
* Theo will provide feedback/work on SWIB proposal today
* Crystal will create a discussion for CSV output feedback, and everyone will take a look at their CSV output this week. Theo will do another transform on Friday. [Link to discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/369)
# June 15, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present:  Adam, Crystal, Jian, Junghae, Laura, Sita, Theo, Zhuo<br>
Absent: Gordon, Melissa, Sofia <br>
### Updates
* [SWIB proposal](https://github.com/uwlib-cams/MARC2RDA/issues/356)
* GitHub pushes from Google Sheets
    * Everyone will review the .csv versions of the mappings they have worked on.
    * Crystal/Zhuo will look at the rest of the .csv output documents
    * Crystal will delete older outputs from pre-Python workflow
### Datatype/Object Properties & related decision(s)
* We discussed and are leaning towards recommending the use of datatype/object properties as part of implementation documentation and transform process, but not recording the datatype/object IRI's in the mapping documents.
* Sofia and Gordon both have valuable expertise on the subject, so we put off any decision until next week.
* Once a decision is made, Crystal will record in the index.
### [MVP](https://github.com/uwlib-cams/MARC2RDA/discussions/366)/[Transform/Test Data](https://github.com/uwlib-cams/MARC2RDA/discussions/368)
* We will discuss conceptual/content-related aspects of the transform in one discussion, and technical aspects in another.
* Theo and Zhuo will do the transform together (if anyone else wants to participate, let Theo know). It should not be too complex; the time-consuming thing is the mapping
* Let's decide what goes in the MVP and prioritize those things ASAP
* :loudspeaker: Workflow change: A column/status was added to the project board. After a mapping is reviewed, and before it is marked done, it will be "ready for transform". 
### [Notes/Breadcrumbs Discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/367)
* Gordon added to the discussion. Those present needed another week to asynchronously discuss and digest. Tabled until next week.
### Action items
* Provide feedback on the SWIB proposal
* Review .csv output
* Think about & discuss MVP for Transform, Notes/Breadcrumbs
* Reminder: Work on the control & numeric subfields
# June 8, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Junghae, Laura, Melissa, Sita, Sofia, Theo, Zhuo <br>
Absent: Gordon, Jian <br>
### Updates
* Milestone timelines
* Google to GitHub Python conversion update
* Grant application(s)
### 007/008 working spreadsheets: Sita
### SWIB proposal?
* We might have something cool to show off and will likely have a MVP by end of November/early December
* Community engagement efforts: How much do we want to do to encourage people to use LRM/RDA/RDF?
### Notes discussion: how to leave breadcrumbs for future humans/machines to improve data
* National Library of Greece's work using LRM/RDA/RDF in Wikibase: qualifiers; internal notes with the goal of being able to convert back into MARC
* BIBFRAME's note type vocabulary
* RDA elements can be subtyped
* Unconstrained RDA elements
* Gordon's MARC properties in Open Metadata Registry
### MVP/Transformation 
* In the interest of moving towards a minimum viable product for transformation to accompany mapping, should we record some requirements for this MVP?
* Expressed interest in helping to write transform: Theo, Crystal, Laura, Zhuo
* Theo will ask Benjamin, but they likely don't have time
* Use cases
### Action Items
* Theo will create a discussion about grant proposals 
* Theo will run the transformation from Google Sheets to .csv and push changes
* Theo, Crystal, anyone else who's interested will view output to check for any errors/problems
* Crystal will draft a SWIB proposal
* Crystal will delete the copy of 008 spreadsheet
* Crystal will create discussions for breadcrumbs and Transform MVP
* Crystal will start an issue for a spec for our mapping syntax
* We will work on/prioritize numeric and control subfields so we can complete all the other mappings
### LD4 Discovery Affinity Group
* Laura: Meeting from yesterday was interesting, discussing UI design based on internal relationships between records, had questions about how RDA treats relationships 
* [Notes](https://docs.google.com/document/d/1426Qiv5a2MoL9NcoJ9vidD5GVGFGpfQ1tbU7szFtd2Q/edit?usp=sharing)
* [Recording](https://drive.google.com/file/d/1g94eNA9xL9ooTh1dIuN3HVegNlEANAD9/view?usp=sharing)
# June 1, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Gordon, Jian, Junghae, Laura, Sita, Sofia, Zhuo<br>
Absent: Theo<br>
### Updates
* IGeLU proposal accepted
* Theo and Erin are considering grant opportunities
* Crystal and Theo are testing an idea for automated conversion of google sheets into csv using Python, stay tuned
### Weekly meetings through end of August?
### [Datatype properties?](https://github.com/uwlib-cams/MARC2RDA/issues/129): Sofia
* Sofia will record datatype properties in 264 spreadsheet
* We should use datatype properties as they are appropriate
* Many of us do not have a good grasp on how to use datatype properties, instructions would be useful
### [Obsolete MARC tags](https://github.com/uwlib-cams/MARC2RDA/issues/339): Junghae
* We will table this for now. Basically, OCLC said we need to figure out whether obsolete fields are in Worldcat or not on our own. Since these fields are not a top priority, we will address downstream as needed.
### Aggregates discussion continued 
* Detailed notes in [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/354)
* See [Final Report of the Working Group on Aggregates](https://www.ifla.org/wp-content/uploads/2019/05/assets/cataloguing/frbrrg/AggregatesFinalReport.pdf) for additional context
### Notes discussion: how to leave breadcrumbs for future humans/machines to improve data
* Didn't get to this. Next meeting.
### MVP/Transformation 
* In the interest of moving towards a minimum viable product for transformation to accompany mapping, should we record some requirements for this MVP?
* Didn't get to this. Next meeting.
### Action items
* Crystal will review milestones and propose soft deadlines for them
* Crystal will extend scheduling for meetings, we'll meet on a weekly basis through the end of August
* Crystal and Melissa will work on fixing errors in the 008 spreadsheet
* Laura will take on the 505
* Theo and Erin will work on grants
* Theo and Crystal will work on automating Google Sheets --> GitHub CSV workflow for more frequent updates
# May 25, 2022: NO MEETING
# May 18, 2022 8:00am - 9:30am Pacific Daylight Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Gordon, Jian, Junghae, Laura, Sita, Sofia, Theo, Zhuo<br>
Absent: <br>
### Announcements
* LD4 Conference Proposal was accepted 
* IGeLU conference proposal was submitted
* [Google Drive spreadsheets](https://drive.google.com/drive/folders/0AADaSAA_Nl-vUk9PVA) are ready, mappers no longer need to worry about pushing/pulling changes to/from GitHub
    * Adding links to GitHub issue from first notes (uncategorized) cell, and links to spreadsheets from GitHub issues (can replace links to old working documents), would be very helpful. Sofia has already done this for [issue 129](https://github.com/uwlib-cams/MARC2RDA/issues/129)
    * Keep discussions/questions/decisions in GitHub rather than in Google Sheets comments 
    * Google sheets are meant to make mapping work easier. Make any formatting/stylistic changes you'd like 
    * Crystal added control and numeric subfields back into spreadsheets, it wasn't working in practice. We should add approaches to decisions index so we can apply decisions uniformly throughout the mapping. Crystal hasn't gotten to this, if someone else wants to do it, it would be a great contribution
* Theo and Erin working on finding grants for conversion code writing
### [Aggregates](https://github.com/uwlib-cams/MARC2RDA/discussions/354): Zhuo
* Discussion today
    * Need a unified approach to URI's for aggregating works. LC-PCC-PS and LC-PCC-MGD not in agreement.
    * How can we use MARC conditions to indicate whether a resource is an aggregate when it's important to determine in the mapping?
        * Data quality is poor, encompasses many decades of different cataloging practice
        * Identify as well as we can from what is there
        * Standards for aggregates etc. only really apply from here on
        * RIMMF 3 has done work on this, consult what we have from them
    * Aggregate != Collection. Aggregate = Manifestation of multiple Expressions. Collection = Collection of Items - out of scope re: aggregates
        * Part != aggregated expression. Part-ness inherited by expressions
        * Parallel aggregate = aggregated and aggregating work
        * Aggregates require aggregating work
        * Representative expressions intended to help identify works through expression elements/access points in absence of other distinguishing characteristics
    * 041
        * Determine whether we're dealing with an aggregate
        * Aggregating expressions do not have language
        * For non-aggregates with a single $a: language of expression (create the expression)
        * Where RDA mapping is unclear/might be incorrect in some cases, transform to notes on manifestations
    * Gordon working with ISBD, finding it's nearly impossible to find examples of things that are not aggregates. Novels, produced materials, art are often not aggregates. Most published materials are.
    * Gordon working on paper RE: reification of entities, stay tuned
    * Stop at the entities being directly described in a MARC record for minting IRI's. Going further and creating duplicate IRI's, (example: 041__$a eng $h rus --> [IRI for English expression] is translation of [IRI for Russian Expression not directly described in this MARC record] will result in duplicate IRI's for the same Russian Expression that can't be deduplicated by a machine. Notes are more useful in these cases.
    * Minimum Viable Product mindset
    * Concerns expressed about notes, undifferentiated from one another being used when things don't fit well. Need a plan for leaving breadecrumbs for developers/retaining incoming metadata so humans and machines can potentially improve data later on (including MARC tag and OCLC number or something like that)
    * It's possible to extend RDA. But don't misuse existing RDA elements/classes 
### [Datatype properties?](https://github.com/uwlib-cams/MARC2RDA/issues/129): Sofia
* Did not get to this, will discuss asynchronously and in meeting June 1
### Action items
* Crystal will set up a meeting about the LD4 conference presentation
* Crystal will email Theo a list of the control/numeric subfields
* Theo will set up issues & discussions for each control/numeric subfield
# May 11, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Adam, Crystal, Jian, Junghae, Laura, Sita, Sofia, Theo, Zhuo<br>
Absent: Gordon <br>
### [SWIB 2022](https://github.com/uwlib-cams/MARC2RDA/issues/356)
* Considering, tabled until next week.
### Reminder: [IGeLU 2022 proposal](https://github.com/uwlib-cams/MARC2RDA/issues/350) will be submitted tomorrow, get comments in today!
### Haven't heard back about LD4 proposal yet
### Discussed future/trajectory of the project:
* Laura: we need a timeline for completing mapping, more concrete plans for how we will move forward
* Theo: agreed, need to get going on grants and switch gears/start on a MVP (minimum viable product) version of transform code as we complete the mapping
* Sita: we could start with one straightforward format, like monographs, as a jumping-off point for transform
### Proposal: Spreadsheets, GitHub, and a globally-dispersed team have made our work more difficult than it needs to be. We should switch to Google sheets for day-to-day mapping work, and Crystal will push changes from there to GitHub periodically.
* This will remove the need for anyone to clone/push/pull changes between the GitHub repo and their machine
* This will eliminate concerns about editing conflicts
* Periodic pushes to GitHub will alleviate versioning concerns
* We will continue to use GitHub for project management, discussions, and documentation
* GitHub's "Issues" and "Discussions" are superior to comments in Google Sheets. (this was a major reason behind choosing GitHub in the first place). Should we have a best practice against entering comments/having discussions in Sheets?
* Sofia: let's add links to GitHub issues/discussions to spreadsheets in notes 
* Proposal adopted 2022-05-11
### [765 Original Language Entry](https://github.com/uwlib-cams/MARC2RDA/issues/271)
* Discussed $c and the issue of a manifestation MARC field being used for an expression-level relationship (translation)
* Adam: free translation is a work-work relationship in RDA. RSC mapping inclusion of free translation properties are errors.
* Zhuo will work at the mapping, we will continue discussion asynchronously, and talk about it again next week
* Adam will check with Steve S. about serials catalogers' use of 765 $c
### [Aggregates](https://github.com/uwlib-cams/MARC2RDA/discussions/354)
* Tabled until next week
### Action Items
* Crystal will draft a timeline for mapping project and loop in development of transformation tool
* Theo will ask Erin if she wants to help write a grant (for transformation tool development) and get started this week
* Crystal will but Melissa about the obsolete 00X fields
* Crystal will revise instructions to include adding links to relevant GitHub issues/discussions in spreadsheet notes
* Crystal will transfer all spreadsheets to Google sheets and update related instructions/decisions/etc.
* Adam will as Steve about 765 $c in CONSER records? 
# May 4, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-ga-atlanta-united-kingdom-edinburgh-netherlands-the-hague-greece-athens/8am)
Present: Crystal, Gordon, Jian, Junghae, Laura, Sita, Sofia, Zhuo <br>
Absent: Adam, Theo <br>
### Follow-ups:
* How's [obsolete](https://github.com/uwlib-cams/MARC2RDA/issues/339) spreadsheet issue going? Should Crystal follow up with Melissa about it? 
> Yes, Crystal should follow up with MCM
* Are we ready to discuss Excel spreadsheet issues, or would Laura prefer to wait until next week when Theo returns?
### Excel spreadsheet issues [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/355)
> Issues with some commonly used characters, etc., and numbers converting to dates. Laura gave an update and will continue working on it this week. Crystal will email TG to remind and ask MCM to take a look
### Personas [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/340)
> Went over discussion, GD elaborated on Nomens/parts of nomens: authorized access points/access points generally are a special case for string encoding schemes, where Nomens for WEM entities concatenate strings based on other nomen strings. Individual parts are also nomens. While local SES's only allow one authorized access point per persona, RDA has no such restriction and allows for differences between localized authorized access points. VIAF is an example of this kind of thing, bringing together many authorized labels for the same persona. Related to LRM: manifestations/expressions/works all have creators, doesn't elevate creation of work over other WEM levels of creation. 
> Persona --> Nomen --> part of nomen for manifestation/expression/work will be SZ's approach in local work
### GitHub/.txt file workflow
* Changes being overwritten sometimes, example: 5xx spreadsheet. CEC needs to remove numeric and control subfields from 5xx again and overwrite into new spreadsheet. Check others as well. 
* Push changes frequently, pull changes frequently, always pull before we push.
* Zhuo will check to see whether work on 5xx was overwritten. If so, Crystal will look into options for switching over to Google Sheets or making instructions more explicit, or separating spreadsheets into individual MARC fields
* Sofia and Crystal will meet separately when Sofia is ready to do some mapping to review spreadsheet and GitHub workflow
* Gordon shared [RDA Registry maintenance and workflow presentation](http://www.gordondunsire.com/pubs/pres/RDARegistryMaintenance.pptx), which gives more info on using csv files for RDA
### Action items
* Crystal will remind Melissa to look into/fix [obsolete] tags and ask her to take a look at the spreadsheet issues discussion as well
* Laura and Theo will continue to work on spreadsheet issues, Crystal will email Theo a reminder since he missed today's meeting
* Crystal will review/revise 5xx and numeric and control subfields spreadsheets
* Everyone should pull/push changes frequently
* Zhuo will check to see whether work on 5xx was overwritten
* Crystal will look into other collaborative spreadsheet editing workflows if Zhuo's changes were overwritten in 5XX
# April 27, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Adam, Crystal, Gordon, Jian, Junghae, Laura, Sita, Sofia, Theo, Zhuo <br>
Absent: <br>
### Welcome & tour for SZ
### Updates:
* Emailed, but haven't heard back yet from NDMSO
* Drafted [IGELU conference proposal](https://github.com/uwlib-cams/MARC2RDA/issues/350)
### Excel quote marks etc.
* Opening .txt files from file explorer using Excel as default, or clicking and dragging from file explorer to Excel, is wreaking havoc on values including / or : by converting them to dates/times
* Opening using file-->open in Excel is causing rogue "" marks. Maybe caused by things like return or tabs in content of cells? Text delimiters/qualifiers causing headaches. Laura and Theo will investigate asynchronously and report back next week.
### [521 Discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/349)
* RDA has multiple elements for audience. Which do we want to use? How to handle $b and $3?
* What about PCC Policy Statements and MGD? These can always change. We should incorporate usages into mappings but map to most correct RDA rather than preference of PCC (when the two are different). We definitely need to add them to references and take them into consideration.
* GD: audience for manifestation element comes from LRM. Meant for accessibility stuff/carrier types. RSC soft-deprecated specific notes, such as "has note on audience of manifestation" in favor of using general notes ("has note on manifestation"). Can add boilerplate language to note values for differentiated MARC notes. Can use indicators in some cases to decide WEMI level of note. Potentially use MARC Report to extract contents of fields/subfields/various indicators to check out values when making decisions. Note fields are all the same from data processing point of view, unrealistic to have high semantic expectations of note fields. Open Metadata Registry MARC vocabulary project exists (about 10 years out of date). Shows how we can build up boilerplate content from MARC21 using captions taken from MARC manual etc. 
* Subfields a, b, and 3 will all be one concatenated value of the same property (note on manifestation/expression depending on indicator 1 value), with "according to:" and "applies to" language. 
* This avoids the problem of multiple parts of the same statement floating around separately, getting jumbled between repeated fields. This problem is common to many MARC fields
* We don't have any school/public librarians in this group--521 content could be especially important to them.
### Action items
* Laura and Theo will investigate Excel text delimiter/qualifier issues and report back next week.
* Crystal will add general notes discussion to decisions index/521 discussion
* Crystal will add LC-PCC-PS and MGD links to resources section of Wiki
# April 20, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Adam, Crystal, Gordon, Jian, Junghae, Laura, Sita, Theo, Zhuo<br>
Absent: Melissa <br>
### Updates
* Damian I. got back to us: RSC/Technical Working Group can't be formally involved in mapping. "Ideally, NDMSO would be the body to formulate the mapping and would then submit it to the RSC for their consideration, and after formal back and forth, the mapping would be published by NDMSO. However, the RSC recognizes the importance of your work and would be more than happy to serve in a consultancy role via the Technical Working Group regarding specific questions you may have or to review the mapping when you feel it is ready to be published." Thoughts?
> There is a formal protocol agreement between RSC and NDMSO, RSC will only endorse a mapping with agreement from the body in charge of the other standard. Formal endorsement isn't essential, but Crystal will contact NDMSO to see if they're interested in our work/endorsing the mapping, and again once we're ready to publish.
* GD and SZ interested in joining meetings/mapping efforts, hooray!
> GD clarified role as consultant on discussions, lending expertise on RDA & answering questions.
> SZ should be here next week and we can see about what role they want to take on then
* Crystal created additional spreadsheet for numeric and control subfields, so they will no longer appear in other spreadsheets. Please pull the changes.
### If new folks at meeting, quick tour/q&a
* Gordon will take a look at decisions index
### Propose same talk as LD4 conference for [IGELU conference](https://igelu.org/call-for-presentations/) in September? Anyone interested? Casting wider net for mapping participants would be the goal, unless someone has a different idea 
* General support for idea. Crystal will draft a proposal and share. Laura mentioned it would be a good idea to link somehow to ex libris customers/products.
### [Labels](https://github.com/uwlib-cams/MARC2RDA/discussions/338)
* Adopted decision to stick with decision from last week. Crystal will make sure it's recorded in index.
### [500's/things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330) (also included discussion on 521)
* Semantics on note elements are very relaxed, so mapping needs to be relaxed too. 500 can always be stretched to be about a manifestation.
* Question to ask ourselves when mapping questions arise: Is the result going to be an obvious error?
* For provenance information: Reify triples, record provenance information as quads
* Idea to map all notes to manifestation due to impracticality of differentiating notes based on uncontrolled string contents was discussed.
* For subfields containing uncontrolled strings in notes fields, would be good to publish a string encoding scheme to recommend for implementers, for uniform output on "note on manifestation"
* Will continue discussion on 521 asynchronously, and revisit at meeting next week.
### Action items
* Crystal will contact NDMSO
* Crystal will draft IGELU conference proposal and share on repository
* Gordon will look at [decisions index](https://github.com/uwlib-cams/MARC2RDA/wiki/Decisions-Index) (thank you!)
* Junghae will assemble all the obsolete fields/subfields/character positions and email OCLC to ask whether any are present in the database [issue](https://github.com/uwlib-cams/MARC2RDA/issues/339)
* Crystal will make sure labels discussion decision is in index.
* All will review/continue discussion on 521. Crystal will transfer discussion from issue and create the discussion.
# April 13, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Adam, Crystal, Jian, Junghae, Sita, Theo, Zhuo<br>
Absent: Laura, Melissa<br>
### Follow-up from last week
* Conference proposal submitted
* RSC RDA/MARC21 alignment task force emailed, no responses yet
* Instructions updated with conditions
* Lots of open discussions
### Push changes today?
* CEC is ready to take subfields 0, 1, 2, 3, 5, 6, and 8 out of all the current spreadsheets and put them in the appendix, as planned. Would like to be able to do that today, don't want to create a bunch of Git conflicts. 
### Obsolete character positions/subfields
* SK question: TAG 008 has [OBSOLETE] characterPositionLabels. What to do with? Should it be mapped or ignored? 
* CEC thinks: If they've been removed from database by OCLC (cleaned up), don't map. If examples of use exist in legacy data, then map. Should we have some instructions for how to investigate?
### Question from colleague
* Since you are working on a project regarding RDA representation of bibliographic data I would like your opinion on the representation of pseudonyms. 
The aim is to be able to model a Person with all his/her pseudonyms, and also which version of his/her name is used in a specific Work or Expression. This mechanism already exists for Manifestation, but I have not found anything for Work and Expression entities. In case you know that there is way for representing the case I am describing, please tell me so. 
With the implementation of this scenario, (I hope that) it will be possible to cluster all Works authored by a Person and provide also sub-clusters under Pseudonyms or variations of the name. Variations of names are important for Greek Name Authorities especially for priests and monks that change their names and titles frequently, e.g. 'Monk A of monastery name' during 1920-1930, 'Bishop A of Thessaloniki' during 1931-1952, and 'ArchBishop A of Greece' during 1953-1960. 
Please check the attached image and start reading from the Manifestation level (bottom-up). I have included with dashed arrows what I would expect from RDA and I did not find. 
* SB shared powerpoint from Gordon D that explains relationships between persons and multiple identities for persons (nomens). 
* Group still a little unclear on relationships between works/expressions and nomens for uncontrolled access points in legacy MARC21 data. Will this transform create a bunch of blank "Person" type blank nodes?
* But, dashed arrow relationships (we think) don't need to exist, because relationships between works/expressions, persons, and their nomens, plus authorized access points for works/expressions/manifestations and nomens for persons, should be enough? No direct relation between Nomen and Work/Expression?
* Crystal will email Sofia, and start a discussion about this topic, and put Gordon's powerpoint from Sita in <>Code section somewhere.
### Action items
* Everyone will push their changes ASAP so Crystal can create appendix spreadsheet
* Junghae will assemble all the obsolete fields/subfields/character positions and email OCLC to ask whether any are present in the database (next week). CEC will create and assign an issue.
* Crystal will respond to Sofia's question, CC Gordon D, including Sita's powerpoint (put up on GitHub so we can all refer back in future as well).
# April 6, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Adam, Crystal, Jian, Junghae, Laura, Sita, Theo, Zhuo <br>
Absent:  Melissa <br>
### Logistics
* Meeting times ok to extend through this month? Do we still need the full 1.5 hours or could we change to 1 hour? Are weekly meetings still useful?<br>
_Yes, we'll extend same meeting times through the end of Spring, then revisit._
* If you want to provide feedback on the [LD4 Conference proposal](https://docs.google.com/document/d/1DdgqXXzBoCDAK08PlGXxIBLPsmuoomK2NCT3CqkuSSU/edit?usp=sharing), please do so by the end of the day tomorrow. Crystal cleaned it up yesterday.
### Onboarding and Outreach
* Anyone have feedback on onboarding process? <br>
_Laura: Walk through a mapping we've already done, including managing Excel/spreadsheet manager of choice. There is a lot to absorb, make sure they're aware of decisions index/active discussions/active issues being commented on._ 
* LD4 conference: Crystal will ask for more collaborators if proposal for talk is accepted.
* Crystal will reach out to RDA/MARC 21 Alignment Task Force within the RSC Technical Working Group inviting them to collaborate once any feedback from today is implemented in onboarding materials/process.
### Recording conditions in the spreadsheet
* Theo's [report](https://github.com/uwlib-cams/MARC2RDA/blob/main/Working%20Documents/Non-Mapping%20Documents/conditions/conditionReport-2022-04-05.txt); current practice; discussion on prescribed practice <br>
_Includes operators/value node constraints. Need to add to instructions: indicators shouldn't be conditions if they're already specified in the row. Don't repeat information already expressed by other columns in the same row. Spaces are important. Crystal will create human-readable instructions based on TG's documentation. Including examples with whole rows for context. <br>
Adding columns to spreadsheets is ok if more AND conditions are needed._
### When we can't find anything in RDA Registry, as in [this example](https://github.com/uwlib-cams/MARC2RDA/issues/49), what is our plan? Should we use the [Open Metadata Registry](https://github.com/jonphipps/Metadata-Registry)? Any outside vocabularies? Use unstructured descriptions? Ask RSC?
* Should we add supplemental URI values (from outside RDA Registry) when no appropriate RDA IRI is available? <br>
_If a value makes sense, we should leave it as-is. <br>
URI's from other vocabularies are ok where no RDA IRI is available. We need to document our preferred sources of outside IRI's in the decisions index. Crystal will open a discussion where we can all ask for sources to be added, and discuss strategies around this issue. We will ask RSC about this practice, add "RSC question" to discussion. <br>
IRI's for values are ok. Still considering practice of using outside IRI's as subjects of triples (aka IRI squatting). Outside properties are out of scope for this mapping and should not be used. Maybe we'll add some later as a supplement, but for now, mapping to RDA Registry properties is enough work._
* Should mapping supply label values in addition to IRI's, or should implementation pull labels from sources using URI's? <br>
_We decided that where IRI's and labels are both available, we will map to the IRI and rely on implementers to pull labels from sources. <br>
We will discuss the label issue further, might add implementation suggestions for the mapping. URI's break/deprecate, and labels change. Does our mapping anticipate this, or is this a linked data implementation issue we don't need to be concerned with right now? For now, we'll map to URI's, rely on them to supply labels, and leave broken links for implementers to worry about. Crystal will open a discussion on the labels question._
### Action items
* CEC schedule meetings through end of Spring
* CEC review Wiki home page, make sure we're ready to onboard new folks
* CEC email RDA/MARC21 Alignment Task Force to see if they want to help with mapping
* CEC put together more coherent outreach plan
* CEC consult with TG and make human-readable instructions for conditions. Include full-row examples
* CEC add decision about adding condition columns to index
* CEC create outside vocabularies discussion
* CEC add outside URI decisions to index
* TG investigate URI squatting
* CEC create label/URI/both discussion
* Everyone: review LD4 conference proposal if desired, deadline is end of day (5:00 PST) tomorrrow
* CEC submit LD4 conference proposal 6:00 PST 2022-04-07
# March 30, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Adam, Crystal, Jian, Junghae, Laura, Theo, Zhuo <br>
Absent: Melissa <br>
### Announcements
* LD4 Conference Proposal is drafted, Crystal will submit at end of day April 7th.
* New Status values: "reviewed" and "done" added
* New labels: RSC Question, community engagement, asynchronous discussion needed, meeting discussion needed
* Theo progress on conditions syntax?
* Discussion facilitation tool: "stack"
### Continue [$0's and $1's discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/328)
1. We are getting into a lot of details in our discussion. Do we have a current, coherent outline of open questions we need to answer for the mapping?
2. Would additional documentation section, maybe within the discussion, be useful? Or just links in comments as we have been doing?
3. What are our options for how to treat $0/$1 in mapping?
4. Can we use meeting time to lay out what our questions and options are, and asynchronous communication to decide what to do from there?
* We made a [decision](https://github.com/uwlib-cams/MARC2RDA/wiki/Decisions-Index#iic1-triple-structure-for-01-mapping-in-situations-where-the-object-of-a-triple-statement-is-an-rda-entity)! See [comment in discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/328#discussioncomment-2471776) for summary.
### Action Items
* CEC will document $0/$1 decision in discussion and decisions index.
* ZP will create a document with evidence for our decision to treat $0's and $1's both as direct values of mapping properties when only one of them exists. When he is done, we will review as a group and send off to the RSC to check with them about that choice.
* TG will work on a syntax for conditions
* TG will investigate URI squatting etiquette, particularly regarding decision on $0's and $1's (example 2 in discussion of Option A)
* CEC will work on draft of LD4 conference proposal, and submit on April 7th
# March 23, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Zhuo, Adam, Theo, Laura, Junghae, Jian, Crystal<br>
Absent: Melissa<br>
### LD4 Conference Proposal
* Anyone want to do a talk on the mapping project? [Proposal submission form.](https://docs.google.com/forms/d/e/1FAIpQLScZpHpK-KJ05wUJcKxmBSBh38hSI5z7-AoPobgDDz2MlO_ldQ/viewform) 
* Crystal will submit a proposal.
* Crystal will create a brainstorming document and share with others, everyone is welcome to collaborate.
### Review 043 Mapping
* What do we want spreadsheet to look like? Any outstanding questions?
* Justifications for "delete", reasons we didn't map, should go in notes-Uncategorized rather than Justification for Mapping.
* Mappers should add transformation notes whenever possible, as they are very useful.
* Crystal will add two new statuses, "reviewed" and "done"
* We need a syntax for conditions! Theo will collect examples and make a list, and link to instructions documentation.
### We are making a lot of decisions about specific situations we're encountering as we map. Example: _When $2 contains "rda" in the 3xx fields, we will treat the URI's as RWO's._ Where should such decisions be recorded? 
* New Wiki page that functions as an index. Numbered/organized. Crystal will create. 
### [Zhuo's 041 questions](https://github.com/uwlib-cams/MARC2RDA/issues/74#issuecomment-1068599810)
* Plan to follow up on details asynchronously. 
* Should we have labels for "asynchronous discussion needed" and "meeting discussion needed" for issues/questions/discussions? In order to use our time most effectively? Yes. Crystal will create.
### Continue [$0's and $1's discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/328) from last week, specifically:
* How will we represent "entity2" and what property will link between that entity and $0 value?
> [entity]-->[property indicated]-->[entity2]-->[property indicating relationship between entity2 and an authority for entity 2]-->[value of $0]
### [500's and 700's and things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330) 
* We will (for now), map as notes on manifestations, with status "?". We will need to make our best guesses as we go through the mapping, and revisit later. Laura will add solution to discussion and move on for now.
### Action items
* Crystal will start and share a brainstorming document for an LD4 conference proposal.
* Crystal will add two new statuses, "reviewed" and "done".
* Theo will collect and make documentation on a syntax for conditions.
* Crystal will create a decisions index.
* Crystal will replace label "discussion needed" with two new labels, "asynchronous discussion needed" and "meeting discussion needed"
* Laura will record temporary solution to [500's and 700's and things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330) 
* Everyone: Review https://www.rdatoolkit.org/sites/default/files/2022-03/Addendum_March2022_Release.pdf and think of solutions to $0's and $1's discussion for next week, when we will _briefly_ discuss and decide on next steps. Particularly need to figure out how to identify the entity that is the object of the property between the resource and the value, and the subject of the property that links to the value of $0. Is it a typed and strategically labeled blank node, do we mint URI's, is there another solution within MADSRDF? Do we need to ask RSC? 
# March 16, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Laura, Crystal, Zhuo, Sita, Adam, Theo, Junghae<br>
Absent: Jian, Melissa<br>
### Continue $0's and $1's discussion from last week
* When $2 contains "rda", and a URI is in $0, we will treat as if it were a RWO in $1. Making them direct values of properties rather than identifiers for authorities. 
* When $2 does not contain "rda", $0 values will be mapped like this:
`[entity]-->[property indicated]-->[entity2]-->[property indicating relationship between entity2 and an authority for entity 2]-->[value of $0] `
* In these scenarios, when $1 is present, it will be the URI for entity2. 
* When $1 is not present, we need to decide how entity2 will look. Node with label derived from $0 value to facilitate reconciliation? Mint a URI? Plan to go out and fetch a URI?
* Whether $1 is present or not, we need to decide what property relates entity2 to the value of $0. 
* We will think on these questions and try to decide on them at meeting on 2022-03-23
### [Zhuo's 041 questions](https://github.com/uwlib-cams/MARC2RDA/issues/74#issuecomment-1068599810)
* Add a status for when MARC is more specific than LRM/RDA/RDF as far as we can tell, "loss"
* Ran out of time, will discuss questions next week. 
### Action items
* All will review [043 mapping](https://github.com/uwlib-cams/MARC2RDA/issues/76#issue-1063028878), so we can go over and decide next week what we want final product to look like
* Crystal will add "loss" status
* We will revisit 041 at start of meeting next week. We can also discuss asynchronously in issue comments.
* Prepare for discussion of [500's and 700's and things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330)
* Prepare for deciding RE: $0's: How will we represent "entity2" and what property will link between that entity and $0 value? Where:
> [entity]-->[property indicated]-->[entity2]-->[property indicating relationship between entity2 and an authority for entity 2]-->[value of $0]  
# March 9, 2022 9:00am - 10:00am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/9am)
Present: Sita, Zhuo, Crystal, Jian, Junghae, Adam, Theo, Laura <br>
Absent: Melissa <br>
### [$1's and $0's](https://github.com/uwlib-cams/MARC2RDA/discussions/328)
* Gordon Dunsire's [Alignment of RDA vocabulary IRIs with the MARC 21 encoding standard](http://www.rda-rsc.org/sites/all/files/RSCAnalysisPCCURIGuidelines.pdf)
* PCC LDAC's [response](https://docs.google.com/document/d/1L94g62O0zJuoKQj-1ijA3DLxIu51f3Ht4YmnbqOkVBQ/edit?pli=1)
* Meeting discussion: <br>
RSC publishes RDA vocabulary IRI's as skos:Concepts and specifies that they are to be treated as RWO's <br>
Skos:Concept does not define itself as being RWO or authorities defined in knowledge organization schemes, it can be used as both as far as we can tell from the [spec](https://www.w3.org/TR/skos-reference/#concepts)<br>
PCC/PoCo decided that all URI's classed as skos:Concept will be treated in MARC as authorities, and entered in $0. This works with VIAF, id.loc, etc. pretty well, because those vocabularies have been careful to type authorities as skos:Concept (because of PCC/PoCo guidance?)<br>
RSC asked them to reconsider, since their vocabularies for RWO's are typed as skos:Concepts and RSC thinks that as RWO URI's, it makes more sense to put them in $1. <br>
PCC said no, and these URI's will continue to appear in MARC (when they are included) in $0. <br>
Most MARC records will only include labels and codes for RDA vocabularies, not URI's. <br>
PCC guidance applies to MARC fields, not to RDA conversion. We could map RDA VES URI's as RWO's and make them direct values of properties, rather than identifiers for authorities. <br>
We could also reach out to RSC and/or PCC/PoCo to ask them to reconsider use of skos:Concept. Unlikely to be successful, since they're both a little bit right. <br>
We could also map the RDA VES URI's as authorities (which would be more complex, and would go against RSC's explicit instructions to treat them as RWO's)<br>
Discussion will continue next week, we went over time limit (eek!)<br>

### Zhuo's questions about 041 Mapping
* Languages for parts of expressions
* Languages for the original (different expression from the one being described)
* 2's, 6's, 8's: Save for later?
* Obsolete data & subfields, such as multiple language codes in one subfield
* Tabled until next week (Crystal will follow up today, Zhuo had to leave on time for class)
### Action items
* Discussion of $6's and $8's should be on our radar (March 30?)
* Discussion of [500's and 700's and things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330) pushed to March 23
* [$1's and $0's](https://github.com/uwlib-cams/MARC2RDA/discussions/328) will continue next week
* Crystal will follow up with Zhuo
# March 2, 2022 9:00am - 10:00am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/9am)
Present: Crystal, Jian, Junghae, Laura, Sita, Theo, Zhuo <br>
Absent: Adam, Melissa <br>
### Introduce Zhuo Pan :)
### [$1's and $0's](https://github.com/uwlib-cams/MARC2RDA/discussions/328)
* We will probably end up having to decide between PCC's and RSC's interpretations.
### [500's and 700's and things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330)
* Table to March 16.
### Next week's meeting time
* Determined to meet at the same time next week, rather than 7am PST. Needed to move meeting due to a conflict with ALA LDAG meeting that many of us want to attend
### [007 Question](https://github.com/uwlib-cams/MARC2RDA/issues/49#issuecomment-1056473431)
#### Original question: I wonder what the RDA property is for 'category of material' in 007 field. 007 is a physical description fixed field. Is the information at manifestation level only? RDA property Category of manifestation?
#### Discussion:
* Category of manifestation? Media type? Carrier? Content? All? 
* What are our guiding principles? Do we want to create a lossless conversion from MARC, or the best RDA we can create? Can we pursue both goals?
* Is round-tripping back to MARC one of our goals?
* Could be good to consult the TMQ mapping alongside the BIBFRAME mapping for extra guidance on these and similarly challenging areas
* Add question marks to mappings we're not sure about so they can be reviewed by another person and discussed at end of milestone?
* When we categorize something as "not mapped", we ought to provide a reason in our "Justification for Mapping" column
### Action items
* Everyone will read [Gordon's paper](http://www.rda-rsc.org/sites/all/files/RSCAnalysisPCCURIGuidelines.pdf)
* Laura will follow up on PCC's response to above paper (Thank you Laura!)
* Crystal will email Adam a summary of action items
# February 23, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Jian, Adam, Sita, Junghae, Crystal<br>
Absent: Laura, Theo, Melissa<br>
### [.txt vs .csv](https://github.com/uwlib-cams/MARC2RDA/discussions/332)
* We will switch from .csv to .txt
### How is "Status" going?
* Status is great.
* Laura suggested adding a "done" status in an email--good idea!
### [Labels inconsistent between old and new toolkit](https://github.com/uwlib-cams/MARC2RDA/discussions/333)
* We will put multiple values for the same marc subfield condition with OR relationships in the same cell, using | as delimiter
### [$1's and $0's](https://github.com/uwlib-cams/MARC2RDA/discussions/328)
* tabled
### [500's and 700's and things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330)
* tabled
### Action items
* Crystal will make the switch from .csv to .txt and figure out how to get .txt files to open more easily in Excel
* Crystal will add "done" to status
* Crystal will update spreadsheet instructions for multiple values in one cell
# February 16, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Crystal, Sita, Junghae, Adam, Theo, Laura <br>
Absent: Melissa <br>
### Update on new student
### Spreadsheet review
* Tracking original RSC mappings vs. changes
* Status column?
### 500 Notes: Mapping discussion
### Action items
* Everyone will change their "Not Mapped" column to a "Status" column
* Crystal will change spreadsheets that aren't assigned to anyone and add instructions for "Status" to Melissa's documentation
* Laura will see if anyone from PCC is aware of receiving [this document](http://www.rda-rsc.org/sites/all/files/RSCAnalysisPCCURIGuidelines.pdf), or if they have plans to respond one way or another
* Everyone will think on these discussions for next week:
> * [$1's and $0's](https://github.com/uwlib-cams/MARC2RDA/discussions/328)
> * [500's and 700's and things that don't map to a single entity easily](https://github.com/uwlib-cams/MARC2RDA/discussions/330)
# February 9, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Sita, Jian, Adam, Theo, Junghae, Laura, Crystal <br>
Absent: Melissa <br>
### $0's and $1's, continued
* Lots of discussion about real-world objects vs. authorities, which URI's/identifiers go where, and how the identifier recording method is supposed to work in RDA.
* General confusion. We decided to table these issues until later so we can get some work done.
* Discussed spreadsheet "Not mapped" column and "DELETE" notes, and the idea of retaining original RSC mapping choices rather than overwriting them when we think they're incorrect. Adding another row rather than adding new columns? Let's revisit next week.
* Idea of a "status" column rather than "Not mapped" or adding deletion notes in notes columns. Human-readable statuses so we know what's been worked on, what we want to get rid of, what we still need to review. Revisit next week.
### Action items 
* We will all think about reconfiguring the spreadsheet/better defining how we use it before next week's meeting as we go about our mapping work.
* Theo and Crystal will work on hiring and onboarding another student worker.
# February 2, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Crystal, Sita, Jian, Adam, Theo, Junghae, Laura <br>
Absent: Melissa <br>
### Questions about 007
Base material? Material? Mount? Non-projected graphic materials, primary and secondary support materials. Primary support = base material. Secondary support = Mount. 
Unknown/Other as values = not mapped/recorded in RDA. We want only valuable values. Provenance information?
MARC to BIBFRAME conversion is a good resource! 
### [0's and 1's](https://github.com/uwlib-cams/MARC2RDA/issues/327)
* [discussion document for brain splat](https://docs.google.com/document/d/1vSKnzE5qVKCbuzammNogNAjLOCnlIqIQm-uae4ubkmM/edit#)
* issue converted to discussion, for details of meeting discussion see [this comment](https://github.com/uwlib-cams/MARC2RDA/discussions/328?converting=1?converting=1#discussioncomment-2100407)
### Action Items
* Add MARC2BF conversion to resources section (CEC)
* Add cleaned-up version of $0 and $1 discussion to notes (CEC)
* Think about "how we will map" $0's and $1's for next week (all)
# January 26, 2022 8:00am - 9:30am Pacific Standard Time
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: Crystal, Laura, Sita, Junghae, Theo, Jian <br>
Absent: Adam, Melissa <br>
### Repeated MARC elements
* Sita: "TAG 007 has coded data that also is recorded elsewhere in the bibliographic record. That is the information is also recorded in another TAG like 3XX, 5XX etc.
Sometimes you have to combine all those TAGS for the mapping to RDA."
* TG: Don't be afraid of redundancy, write as few conditions as possible
* General decision: Map the redundant data, push any issues of redundancy downstream.
### Go through Sita's findings/how to push changes to GitHub
* Will do another time, or maybe outside the general working meeting.
### Laura's questions
* Are we mapping just manifestations? Or all entities? 
* All entities present in the MARC are being mapped to all relevant RDA entities.
* Are we using pull requests?
* No, we're just committing changes and pushing them to the master branch. 
### Action Items (previous action items have been converted to issues/assigned to folks in GitHub):
* CEC will create an [issue](https://github.com/uwlib-cams/MARC2RDA/issues/327) about the $0's and $1's, assign to everyone and put on the agenda for next week's discussion
* Laura will claim the 500 field and start working on it (thank you Laura!)
# January 19, 2022 8:00am-9:30am Pacific Standard Time 
## [See time zone conversion](https://savvytime.com/converter/wa-seattle-to-netherlands-the-hague-ga-atlanta/8am)
Present: <br>
Absent: <br>
### Welcome Laura!
* Tour GitHub repository and mapping spreadsheet
### Working meeting times and onboarding materials feedback requested by Crystal
* CEC is working on a demonstration video of filling out the spreadsheet
* MCM is working on improving spreadsheet documentation/instructions
### Issues
#### Call numbers: include or not?
* https://github.com/uwlib-cams/MARC2RDA/issues/82
* https://github.com/uwlib-cams/MARC2RDA/issues/21
#### Timespans: when is a date a timespan vs a string?
* https://github.com/uwlib-cams/MARC2RDA/issues/323
* https://github.com/uwlib-cams/MARC2RDA/issues/79
### Practice session: 007
* https://github.com/uwlib-cams/MARC2RDA/issues/49
### Action Items
# January 13, 2022 2:00pm-3:30pm
Present: Crystal, Jian, Melissa, Junghae<br>
Absent: Theo, Adam, Laura, Sita<br>
### Welcome Laura!
* Tour GitHub repository and mapping spreadsheet
### Working Meetings
* Propose change to Wednesday mornings? Seems like a good time for Sita and maybe everyone else? Want to avoid multiple working meetings per week and also make sure everyone can attend. Alternate Wednesday mornings and Thursday afternoons?
### Ideas for smoother onboarding process? Further spreadsheet instructions?
### Issues
#### Call numbers: to include or not? Where?
* https://github.com/uwlib-cams/MARC2RDA/issues/82
* https://github.com/uwlib-cams/MARC2RDA/issues/21
#### Control subfields
* https://github.com/uwlib-cams/MARC2RDA/issues/20
* CEC proposes to add a spreadsheet to the working documents for control subfields in [Appendix A](https://www.loc.gov/marc/bibliographic/ecbdcntf.html) of MARC Bibliographic. Then we can refer out to this as control subfields occur in other fields. Does this make sense? 
* Would map to provenance information, however we find RDA-RDF deals with that?
### Action items
* JPL will change 100 mappings to give each independent condition its own row
* CEC will add $4 conditions to 700 mapping
* Move meetings to Wednesday mornings CEC
* Email TG about timespans CEC
* Make video of spreadsheet fill-out work for onboarding CEC
* Improve spreadsheet instructions/documentation for filling out spreadsheet columns MCM
* Need more opinions/agreement about call number issues
* Make a bucket for repeated subfields that are always the same, incl. appendix A, $3, etc. and link from all spreadsheets so we don't have to repeat ourselves
# January 6, 2022 7:00am-8:30am
Present: Sita, Crystal, Theo, Adam, Jian, Junghae<br>
Absent: Melissa
## Agenda/Notes
### Project Onboarding: Welcome Sita!
* Reviewed GitHub repository and mapping
### Action items
* Sita will ask colleague how they changed mapping spreadsheet into a transform/machine-readable document for their mapping of relator terms
* Sita will choose a field to work on and we will meet to go over it together
* Crystal will send out a when-to-meet poll to schedule another working meeting, and determine how we will schedule working meetings now that we span many time zones

# December 16, 2021 2:00pm-3:30pm
Present: Crystal, Melissa, Junghae, Jian<br>
Absent: Theo, Adam
Notetaker: Crystal
## Agenda/Notes
### [Issue 79](https://github.com/uwlib-cams/MARC2RDA/issues/79)
* See issue for details
### [Issue 26](https://github.com/uwlib-cams/MARC2RDA/issues/26)
* See issue for details
# December 02, 2021 2:00pm-3:30pm
Present: Crystal, Theo, Junghae, Benjamin, Melissa  
Absent: Adam, Jian  
Notetaker: Benjamin  
## Agenda/Notes
### Update on project management stuff
- There are [milestones](https://github.com/uwlib-cams/MARC2RDA/milestones)
- We looked at the [PCC RDA BSR milestone](https://github.com/uwlib-cams/MARC2RDA/milestone/6)
	- This milestone has been added to every issue that is for a field included in the BSR 
	- This makes it possible to filter issues to look for BSR fields that are still undone
	- Also NOTE that we switched from *one-issue-per-field-group* to *one-issue-per-field*
- There is also a [project board](https://github.com/uwlib-cams/MARC2RDA/projects/1)
	- No need for mappers to worry about moving things on the board, this will either be automated, or Crystal will do it 
- Question - Even if I'm working on a specific field, I still might be working in the same CSV file as someone else??
	- That's why we are using GitHub--we can track changes and have some safeguard against unwanted changes, data loss, etc.
	- This should be fine--we won't be working on the same field at the same time 
- So we are really splitting things up field-by-field? *Yes*
- Do we need to download individual files??
	- No, you don't need to download individual files if you have already cloned the repo and pulled changes, etc.
	- CEC uses GitHub desktop to navigate to files on her local machine sometimes, but this isn't necessarily better than just getting there via File Explorer, etc.
- CEC: Any feedback on the setup here? And all of the issues??
	- Junghae: If I assign 250, for example, to myself, will the issue move to in progress??
	- Looks like the automation doesn't move issues in the board based on assignment; but CEC can do this 
	- BUT if you are done, it *is* a good idea to move that issue into the **Awaiting Review** column
### Mappers self-select sections
- Some discussion was had, some issues were selected
- [...]
### Review Gordon Dunsire's response to BMR email after last meeting [regarding Nomens](https://github.com/uwlib-cams/MARC2RDA/issues/25#issuecomment-965659528), revise 490 mapping document accordingly (correspondence details [below](#correspondence-with-gordon-dunsire))
- Any thoughts on the correspondence?
- TG: A key statement of GD's response is that *a Nomen should refer to an RDA Entity as a whole*
   - CEC: Okay, but what RDA Entities?
   - TG: If it's a name for the thing (the RDA Entity) as a whole. So, for example, something like a contents note isn't an appellation of the thing as a whole
   - For example (we think):
```
<> a rdac:Agent, 
   rdaproperty:hasBirthplace <Place> . # obviously fudging the examples here 
<> a rdac:Place ,
   rdaproperty:hasAppellation <Nomen> . 
<> a rdac:Nomen ,
   rdaproperty:hasNomenString "The Nomen string is here! Finally!"@en .
```
- We also noted that (again, I think), GD said that we don't really have to create any Nomens! (Was this just in the context of converting legacy data? What was the context for this again??)
- Also *seems to be* recommending the use of object and datatype properties...
   - (He also seemed interested in people using these when we communicated with him for BFWE...)
   - We may want to clarify our practices
- Example of object/datatype:
   - RDA prop with range Nomen
   - We decide to enter literal values for it
   - You'd expect that there would only be an object property, since there is a range, BUT
   - We should look and see whether there is a datatype property for the given element, and if so we should use this
   - (But is it strange to have a datatype property available when there is a range for the property??)
   - \#futuregoals
   - Maybe only make these decisions for props in application profiles
- Okay, so now we need to fix our 490 mapping  
   - NOTE that in correspondence with GD he said that a series statement is never a structured description because it is transcribed  
   - BUT we are talking about using values from MARC that include subfield information so that we will be noting 'structured' for some of these 490 mappings
   - See 2021-12-02 commit [**need link here**]() for changes to 490 mapping  
   - Discussion around retaining MARC subfields\*
      - "Retaining MARC subfields" = outputting subfield labels to literal value?
      - TG: Might be preferable to substitute some other kind of punctuation or separator instead of outputting "$..."
      - CEC: OK but we couldn't use anything that is *also* ISBD punctuation, because other literal values in the data will include ISBD punctuation...
      - TG: But would it really do great damage? It would be an RDA dataset, ISBD punctuation isn't required
- 📢 IMPORTANT NOTE: The assumption with this mapping is that values are values for the RDA properties given (no intermediate blank nodes or resources)
### [Issue 26](https://github.com/uwlib-cams/MARC2RDA/issues/26)
- saving this until next time
### Action items/Next steps
- saving this until next time
### Correspondence with Gordon Dunsire
#### BMR's original message: 
**Sent: Nov 18, 2021 05:20 PM**  
**From: Benjamin Riesenberg**  
**Subject: Possible to express relationship to Nomen resource using RDA/RDF properties with no range?**  
Hello all:   
A group of colleagues and I were looking at the RDA element "has series statement" [Toolkit link] recently. We were considering using this element in a linked-data implementation. An initial question was, "Would the value of this element (in an LD implementation, the object of a triple with rdam:P30106 as predicate) be a resource typed as rdac:Nomen? Looking at [Recording methods], and considering a series statement which is a string-structured or unstructured-we saw the following statements:  
- "a structured description of an RDA Entity is a string that is a kind of Nomen"
- "an unstructured description of an RDA Entity is a string that is a kind of Nomen"
Based on this, it seemed to us that a linked-data implementation of "(has) series statement" might look something like the following (Turtle syntax; use of blank node versus IRI as Nomen resource is somewhat arbitrary):
```
<> a rdac:C10007 ; # Manifestation
 rdam:P30106 _:01 . # series statement
_:01 a rdac:C10012 ; # Nomen
 rdan:80068 "[series statement string]" . # Nomen string
```
BUT there are a few details which make me wonder if such an implementation would actually be correct, in terms of the RDA/RDF ontology, intended use of RDA/RDF properties, etc.  
One is the fact that rdam:P30106 has no rdfs:range.  
Another is the fact that Toolkit guidance for series statement includes…  
> "Recording an IRI  
> This recording method is not applicable to this element."  

…which would seem to me to indicate that the element (the RDF property rdam:P30106) should not be used to express a relationship between a resource which has rdf:type Manifestation and one which has rdf:type Nomen.  
Any thoughts on whether use of rdam:P30106 as per the above code snippet would be "correct"? Thanks all!  
Sincerely,  
Benjamin Riesenberg  
#### GD's response:
**Benjamin and colleagues**  
The Recording methods guidance sets the context: the methods are for recording "the data value of an RDA element".  
The specific guidance "An unstructured description of an RDA entity is a string that is a kind of Nomen" refers to a string that references an instance of an entity as a whole, rather than one of the elements used in the metadata description set for the instance. This is reinforced by the definition of Nomen as "a label for any RDA entity except a nomen". In other words, such a string or label is an appellation for the instance, and strictly speaking the string is the data value of an appellation element for the instance of the entity.  
There is fuller guidance on the association of recording methods for an entity and appellations/nomens of the entity in Recording methods and nomens.  
That guidance includes the two basic options for recording a nomen string or a nomen IRI as the value of an appellation element.  
These options align with linked data implementations that use OWL datatype elements (nomen string) and object elements (nomen IRI).  
```
<> # IRI of instance of manifestation
rdam:P30277 "Appellation string" ; # statement 1: manifestation has appellation that is a string
rdam:P30277 nomen1 . # statement 2: manifestation has appellation that is a nomen
nomen1 rdan:P80068 "Appellation string" . # statement 3: the instance of nomen has nomen string (i.e. an appellation that is a string)
```
In an OWL implementations, rdam:P30277 can be replaced with rdamd:P30277 (element as datatype) in statement 1, and with rdamo:P30277 (element as object) in statement 2. This is optional; the canonical element rdam:P30277 is often good enough.  
Note that it is not necessary to declare that an instance is of a specific entity; the domain of the element already makes that statement.  
Blank nodes can and should be entirely avoided in well-formed RDA. If an implementation only needs to record nomen strings, the approach used in statement 1 is just fine. The approach used in statement 2 + statement 3 is functionally equivalent, but the cost of creating a metadata description set for an instance of nomen is usually not justified outside of authority control.  
rdam:P30106 is an element subtype of rdam:P30292 ("manifestation statement"). It has no range because the value is always an unstructured description string that is transcribed from a manifestation that is being described. A manifestation statement is not an appellation of the instance of manifestation, and the string is not a nomen string.  
Correct usage is:  
```
<> rdam:P30106 "Series statement string" .
```

# November 18, 2021 2:00pm-3:30pm
**Present**Crystal C., Junghae L., Theo G., Adam S., Jian L., Benjamin R., Melissa M.<br>
**Absent** Cate G.<br>
## Agenda/Notes
### Continue discussing and mapping 490
### Mappers self-select sections
### Action items/Next steps
Everyone grab a MARC field and work on mapping it before the next meeting. <br>
Benjamin will email the RDA listserv about why the range of "has series statement" isn't "Nomen". <br>
## Meeting Notes for Nov 18
We discussed GitHub as a project mgmt tool.<br>
Worked on 490 field “has series statement” <br>
### Discussions:
#### what a nomen is and it isn’t
•	Definition of a nomen: A label for any RDA entity except a nomen. A label includes a name, title, access point, or identifier.
•	If the range of a property is nomen then it is an instance of a nomen?
•	Series statement does not have a range, but it could be a nomen
o	Benjamin sent email to the RDA list to ask why series statement does not have a range or range of a nomen
•	Value of the series statement is a Nomen, with a nomen string
•	IRI is not a nomen.
#### Is it structured or unconstructed description important?
•	It will use to identify if they include punctuation or not.
•	If a series statement only has subfield a, it is still structured description.
#### Issues: MARC records may not have the correct punctuations, e.g., lacking subfield a in front of the second subfield “a” for parallel series statement
•	Add MARC Tag conditions for records with ISBD punctuation: LDR18 = a or i
•	How to indicate putting all subfields together?
o	MARSubfield use * for all (any subfields)
•	Justification for mapping chose not to use sub-properties because number of conditions is not sustainable for transformation.
#### Scheme of nomen=ISBD
TG: everything we get is a nomen string? Need to add a field for nomen.<br>
CC: We need to understand the RDA elements better than we do.

# November 10, 2021 10:00am-11:30am
**Present**Crystal C., Junghae L., Theo G., Adam S., Jian L., Melissa M., Benjamin R.<br>
**Absent** Cate G.<br>
## Agenda/Notes
### Overview of GitHub Project page/Issues/Labels/Milestones/Discussions
### Review 490 mapping homework
### Begin Outreach Efforts
### Mappers volunteer for initial sections
### Action items/Next steps
## Meeting Notes for Nov 10
- Reviewed features of the Github project site, especially the Project Management Board.
- Various levels of interactivity possible between the Github modules, like between the Project Management Board and the Issues.
- Issues were reviewed. They can be filtered when viewing. Use labels and other ways (like milestones) of organizing issues. 
- Discussion are enabled but we have no specific use for them yet.
- We then reviewed MARC 490 spreadsheet homework. Opened the spreadsheet and attempted to go through subfield by subfield.
- Some subfields were present that don't exist in the MARC specification.
- Our Git workflow was reviewed. We should pull, then add/commit, then push.
- We favor making changes to actual spreadsheet rather than creating and working-in separate worksheets.
- Next steps: (1) We should all select our own field. (2) We will continue discussing the 490 next time.
# October 27, 2021 9:00am-10:00am
# 2021-10-27
**Present**  
Crystal, Theo, Adam, Jian, Melissa, Junghae, Benjamin<br>
**Absent**  
Cate
## Agenda/notes
### GitHub [repository](https://github.com/uwlib-cams/MARC2RDA) tour
- There is a README with essential stats, but...
- The [wiki](https://github.com/uwlib-cams/MARC2RDA/wiki) is really the "main page"
  - Essential info is there including meeting minutes, project outline, Zoom link
- Back to the repo:
  - [Instructions](https://github.com/uwlib-cams/MARC2RDA/tree/main/Instructions)
  - [Working Documents](https://github.com/uwlib-cams/MARC2RDA/tree/main/Working%20Documents): Only one file at this time but we will in all likelihood be breaking this up and creating *multiple* spreadsheets 

### Go through the mapping
- We're going to do this today, but first let's talk about some decisions we need to make...
- We'll come back to this (see below)

### Decisions
1. How frequently and for how long we will meet once we're doing the actual mapping work
  - CEC: Meet weekly at first?
  - TG: Yes, weekly sounds good at the outset
  - CEC: Yeah, I thought we could meet weekly while we are all getting up and running, let's meet for 1.5 hours initially at least

2. When we will reach out for collaboration, and where it makes sense to do this
  - CEC: I think we should be comfortable with the workflow and have it well underway before we ask others to join
  - AS: Yeah, makes sense to know what we are doing before reaching out
  - TG: There is an item here with the British Library:
    - They may be interested in contributing
  - BR: Create a doc to add names as we think of people we may want to reach out too
    - Let add these to SharePoint > MARC to RDA > Admin > outreach
  - TG: Note, do we want our Zoom link in the public repository's wiki?

3. How we will divide the work, should we do it in stages, starting with the core elements?
  - How to do this? Do it in stages? Split it up and do it until it's done?
  - Who'll map?
    - Theo, Adam, Crystal, Jian, Junghae
	- Benjamin and Melissa: Will not sign on for much mapping, only enough to understand what is happening, hope to support in other ways
	- Where to start our mapping? "Core"?
	  - AS: I don't think "core" is really a thing anymore... 
	  - CEC: I'm referring to "core" as elements that appear in our MARC data
	  - AS: New RDA says that, essentially, agents creating metadata decide what is core 
	  - AS: Start with BIBCO/CONSER standard records?
	  - CEC: Yeah, let's start with those and move out from there 
	  - All: Sounds good!
	  - CEC: Note that I don't have serials experience. Does anyone know serials? (re: the CSR)
	  - Jian: I've done serials before
	- TG: What is happening with diachronic works? Who knows about this??
	  - AS: Serials could be an area where we specifically reach out for help
	- CEC: OK, so, perhaps meet next week and divvy up the BSR/CSR? Oops, Adam out next week; let's divvy it up today 
		- CEC will add links to BSR/CSR to wiki

4. Should we alter the timeline/revise the project outline?
  - See [existing outline](https://github.com/uwlib-cams/MARC2RDA/wiki/Project-Outline): As of today's meeting it seems outdated, the timeline seems overly aggressive
  - BR: Is a deadline really what we need right now?
  - Junghae: Perhaps deadlines for stages?
  - \[CEC adds/makes changes to project outline\]
  - CEC: Hmm... this needs more work; perhaps let's work on this asynchronously in a Google doc and then post
  - CEC will create a Google doc for this

### Going through the workflow (continued from above)
CEC provides a demo using the [GitHub for Desktop](https://desktop.github.com/) user interface  
Note that [we have instructions](https://github.com/uwlib-cams/MARC2RDA/blob/main/Instructions/GitHub%20Beginner%20Instructions.pdf)!
- Use Show in Explorer to open working docs
- Look at the way that GitHub for desktop shows changes to a file
- Adding a commit message
- Clicking "commit" to stage changes
- Fetch if you haven't fetched recently
- Then push your commit
- View the repository online and confirm

More notes on the GitHub workflow:
- Commit and push frequently, don't work for a week and then commit 
- Remember to fetch changes before you begin working
- Q: Is it okay for two people to work on the same file at the same time?
   - Yes, it should be okay
   - But do we want the file to be this big?

Ideas about splitting up the mapping:
- How do people feel about how it should be split up and displayed for you?
  - TG: Perhaps organize around the structure of the BSR and CSR?
  - AS: How easy will it be to combined spreadsheets later?
  - AS: If you are working on one field, you shouldn't need to jump all over the spreadsheet, so really working in one huge sheet might not be that bad?
  - CEC: Hm... A sheet for the 7XX fields, a sheet for the 2XX fields, etc.?
  - AS: Thinking about combining later, maybe minimize the breaking up?
  - CEC: We are adding another column for "milestone"
    - BR: What's this again?
	- CEC: This would be where you would refer to the phase or stage of the project; GitHub project management refers to them as [milestones](https://github.com/uwlib-cams/MARC2RDA/milestones)
  - Junghae: Would it be good to have a column for who is working on the field?
    - AS: Or will we track these somewhere else?? These will be assigned in advance right?
	- Jian: Perhaps let's create another tab in the spreadsheet to track this 
  - BR: Note on pushing CSV data to GitHub: You can't push a CSV file with multiple tabs; one tab = one .csv file
  - Junghae: When we are making our files, can we combine related fields, like combining 1XX and 7XX fields in one file?
    - CEC: The mappings will have to be separate, but we could combine like with like 
	- AS: I don't think there would be an easy way to copy everything you did in a 1XX into a 7XX 
	- AS: It'd be interesting to see whether 1XX and 7XX mappings come out very differently 
  - Multiple: What about review!? We are going to need more eyes on this
    - CEC: For a first pass, I don't know whether review will be practical

What's next?
- TG: What about trying the 490 and then meeting in 2 weeks when Adam is back?
- CEC: Let's do a little now to get started, then work independently, then meet next and discuss 

We wrapped up looking at the mapping for series statement
- Starting at ROW 26131
- Important idea: Let's not delete rows, let's add "D" or "DELETE" etc. in a column to note this 
## Action Items
* Split the big spreadsheet into many, smaller spreadsheets (CEC)
* Schedule working meetings (CEC)
* Map the 490 field independently before the next meeting (2 weeks from now) (all mappers)
* Look into security concerns about Zoom link (CEC)
* Outreach documentation: put in sharepoint (CEC/TG)
* Identify mappers on project roster
* Add milestones/project board? (CEC)
* Add links to other mappings to resources sections (CEC)
* Revise project outline (CEC draft and send to all to review)

# October 13, 2021 10:00am-11:00am 

## Present: Cate Gerhart, Benjamin Riesenberg, Jian Ping Lee, Adam Schiff, Crystal Clements, Theo Gerontakos 

## Agenda 

Look at new spreadsheet 

Go over test mapping attempt together: 250 field 

GitHub spreadsheet 

Google sheet 

Individual edits living somewhere else? 

CSV mapping attempt from Benjamin is here (ack!) 

“Vertical” format of Crystal’s instructions - available here 

Take-aways: 

CEC: we may need to simplify the mapping going from MARC to RDA (rather than RDA to MARC as RSC did) because of many-to-one relationships and inability to pick apart distinct RDA elements from single MARC data points 

Workflow: what will we use to collaborate on the mapping itself and for tracking issues? Where will documentation live? Need to remember we’re thinking we need help from outside UW.  

# September 29, 2021 9:00am-10:00am 

## Present: Adam S., Benjamin R., Cate G., Crystal C., Jian L. 

## Absent: Theo G., Melissa M. 

## Agenda 

Look at Spreadsheet in the GitHub Sandbox 

Start test mapping together in the Sandbox 

Semi-finalize spreadsheet structure 

Check out Github workflow 

Demonstrate: clone, finding files, fetching updates and pushing changes 

Test issues on large spreadsheet 

What should documentation & instructions look like? Another sample tab in spreadsheet?  

Until next meeting:  

Select a subset of the mapping spreadsheet for us all to work on together: 250 field! 

Think about best practices, test out the Github and Google workflows on the sample spreadsheet to help us decide which to use: ALL 

Create a sample spreadsheet with versions in Github and Google Sheets, with a sample sheet featuring mapping instructions, and send to group: CEC 

Write out instructions for GitHub workflow (save in repo) and send to group: CEC 

Summarize meeting content in email form to send to group including Theo: BMR 

# September 22, 2021 9:00am-10:00am 

## Present: Crystal C., Benjamin R., Cate G., Adam S., Jian P.L., Theo G. 

## Agenda 

### Spreadsheet review (almost finished) 

Is this formatted the way we need it to be for mapping work? 

What would be the best way to divide this into manageable chunks? 

Notes 

Separate indicator values 

Add not mapped column first so mappers can ignore things we decided to ignore 

Add 3 more distinct notes fields 

Work together on a test subset of the spreadsheet in order to: 

Finalize what the spreadsheet should look like 

Come up with best practices/guidance documentation 

Hold off on breaking up into multiple tabs  

### Github workflow demo 

Github can render a CSV file when you’re looking at it in a browser, but doesn’t work so well for super big spreadsheets (which means editing would need to be done in Excel or similar program) Test with sandbox with pointing to code? Benjamin could do some tests in sandbox 

Everyone has a github acct. Except Cate, she will use her uw email and create a username 

Benjamin will invite Cate and Adam to sandbox 

Is this something individual mappers should be asked to do? 

If so, would written instructions be helpful? 

Consider: 

LC uses github for their BIBFRAME developments, converters etc. 

LD4 uses github 

Will it be useful to have version history hanging out in github if/when we write conversion code? 

Workflow Options 

Everyone works from a master spreadsheet in the Github repository and pushes changes as they go 

Or: working spreadsheet lives in google drive or sharepoint, and someone periodically pushes changes to github 

Or: we abandon github (and its superior features, like issues and showing exactly where differences are with each push) and rely on google sheets (and its broader familiarity/accessibility) 

Notes: 

We will try Github by playing in sandbox next meeting 

### Action items 

Spreadsheet: separate indicator values, add “not mapped”, add 3 more distinct notes fields: CEC/MCM 

Get a Github user account using uw email address so you can be part of uwlib-cams, send username to Ben: CG 

Put latest iteration of spreadsheet into UW’s github sandbox, make sure everyone on team is invited, do some testing of issues pointing to code, etc.: BR 

Next meeting: look at spreadsheet/sandbox together, commence test mapping in sandbox. Consider: finalizing spreadsheet structure, what documentation/instructions should look like (separate document? Separate sample tab? Github?)  
 
# September 1, 2021 

9am-10am 

## Present: Cate, Crystal, Theo, Ben, Adam, Melissa, Jian 

## Agenda/Notes: 

-Spreadsheet review (CEC & MCM) 

Crystal & Melissa have been working on creating a master spreadsheet for the mapping based on the RDA Registry RDA2MARC bibliographic mapping and the LC list of MARC fields here.  

Crystal has created a spreadsheet of all the rda registry uris. About 70000 lines in the spreadsheet.    

Crystal explained how the code values control how the spreadsheet will work with different types of material.  MARC tags should be coded consistently.  Recording method may not be needed in the spreadsheet. 

Melissa used Python to create a list of all the MARC fields that can be used to populate our spreadsheet.  She explained that there are some questions about how the mappings work and what needs a row and what doesn’t.  There may be rows that we won’t ultimately need to use and can be deleted.   

Crystal says we’ll be giving catalogers chunks of the spreadsheet to work on.  The cataloger will then work on their chunk.  T 

What should we do with obsolete values?  No need to check for validity?  Probably not. 

Asterisks come from the RDA registry.  You can only see them on download. 

When we are ready to do the conversion, do we need to know the recording method? 

Adam asked about whether we’re doing bib and authority.  Crystal says the scope is just the bib format.  Theo thinks knowing the recording method might be important.  Might be difficult for catalogers to figure out if something is structured or unstructured.   Keep column and think further about how we should use it.  Probably need some kind of training document that catalogers can refer to so they know what to do!  Okay for cataloger to leave this column blank? 

Theo, should we all map a field and see what we each come up with?  That way we could see how problematic it will be.  Crystal thinks some guidelines before testing with be needed if we want any consistency. 

RDA definitions for  

Are columns what we expect? Any suggestions? 

Action plan for finishing up 

-CEC/MCM will ask Alan Danskin at British Library questions about RDA mapping symbols 

-Github/Workflow planning (CEC, MCM, TG cc:BR): Next meeting 

-Schema update (TG) 

Not a handy machine-readable form 

Transformation code can be machine-readable 

Let’s not worry about it. 

### Action items 

CEC/MCM will ask Alan Danskin at British Library questions about RDA mapping symbols 

CEC/MCM complete first draft of spreadsheet 

Procedure for mappers to follow on mapping 

TG create 2-row spreadsheet with proposed instructions for what to put there & send to CEC ; may contain some examples along with a proposal for syntax 

# July 21, 2021 

3-4pm 

## Attendees: Crystal Clements, Theo Gerontakos, Jian Lee, Melissa Morgan, Cate Gerhart, Adam Schiff 

## Absent: Benjamin Riesenberg 

## Agenda: 

### Syntax 

Theo made some documents: https://teams.microsoft.com/_#/school/files/MARC%20to%20RDA?threadId=19%3Ac8c0da51181f4dc38bbdcba7e0b518de%40thread.tacv2&ctx=channel&context=UW-mapping&rootfolder=%252Fsites%252Fog_library_cams%252FShared%2520Documents%252FMARC%2520to%2520RDA%252FWorking%2520Documents%2520and%2520Links%252FUW-mapping  

Turtle: 

<http://uwMarc.edu/006/05//identifier> uwp:hasRda [ rdfs:label "has intended audience of manifestation" ; 

            rdf:value <http://rdaregistry.info/Elements/m/P30305> ] . 

  <!-- CEC: We could, using this structure, "assign" mappings to separate named graphs for each MARC material type using rdfs:comment. Eh? 

        <http://uwMarc.edu/006/01/identifier> uwp:hasRda [ rdfs:label "has relief type" ; 

            rdf:value <http://rdaregistry.info/Elements/e/P20318> ; 

            rdfs:comment "blvl/type combo for maps" ; 

            rdfs:comment "another blvl/type combo for maps" ], 

        [ rdfs:label "has frequency" ; 

            rdf:value <http://rdaregistry.info/Elements/w/P10368> ], 

        [ rdfs:label "has duration" ; 

            rdf:value <http://rdaregistry.info/Elements/e/P20219> ] . 

    --> 

RDF/XML 

<rdf:Description rdf:about="http://uwMarc.edu/006/01/identifier"> 

        <uwp:hasRda> 

            <rdf:Description> 

                <rdf:value rdf:resource="http://rdaregistry.info/Elements/e/P20219"/> 

                <rdfs:label>has duration</rdfs:label> 

            </rdf:Description> 

        </uwp:hasRda> 

    </rdf:Description> 

 

<rdf:Description rdf:about="http://uwMarc.edu/006/01/identifier"> 

        <uwp:hasRda> 

            <rdf:Description> 

                <rdf:value rdf:resource="http://rdaregistry.info/Elements/w/P10368"/> 

                <rdfs:label>has frequency</rdfs:label> 

                <!--  CEC suggestion <rdfs:comment>blvltypecombo for serials</rdfs:comment> --> 

            </rdf:Description> 

        </uwp:hasRda> 

    </rdf:Description> 

 

Theo exclaims, Gah, I don’t think a comment would be sufficient. We’ll need lots of data points to cover. Something like this I’m thinking, with additions in yellow color font: 

 

Something similar in XML? It’s beastly. Spreadsheets might be best after all with a conversion script to … something.  

Notes: 

Turtle will be easier for Theo and Crystal, spreadsheets will be easier for Cate, Adam, anyone else less accustomed to working with RDF.  

So, we will have a master spreadsheet (Crystal will put together this week/next week and populate with mappings others have already done) and a master .ttl file, in a Github repository, with branches saved to each mapper’s spot in shared docs. Someone (Melissa? Crystal? Ben? Theo?) will go through at some determined time interval and push/pull between branches and master, and translate changes between spreadsheets and .ttl.  

Theo will work on getting .ttl format down this week, and will work on getting some more examples together for the meeting next week. 

We’ll go over both formats at the meeting next week, and start figuring out how the Github workflow will function. 

# Working Meeting: Mapping Syntax 

2021-07-13 <br>

(See notes from July 7th meeting) <br>
 
# Wednesday, July 7, 2021 

9am-10am 

## Present: Crystal, Cate, Theo, Ben, Jian, Lou, Adam, Melissa 

## Agenda 

### Review: Existing Mappings 

RDA Registry  

[“MapsToMARC21.url”  Sharepoint link: I can’t get it to go anywhere –TG (I removed the link but am having trouble replacing it in Sharepoint this morning, something to do with permissions? Anyways this is what it was trying to point to: http://www.rdaregistry.info/Maps/#marc21 -CEC)] 

RDA Registry >> Tools >> Maps >> MARC 21 formats: 

RDA-to-MARC 21 Authority 

rdaa:P50117 rdakit:hasM21 "MARC 21 Authority 100 0* $a [unstructured description]" . 

RDA-to-MARC 21 Bibliographic 

rdae:P20312 rdakit:hasM21 "MARC 21 Bibliographic 245 ** $a [unstructured description]" . 

RDA Alignments, Bibliographic (RDA-to-MARC) 

RDA Alignments, Authority (RDA-to-MARC) 

RDA Alignments, RDA-to-LRM, elements 

RDA Alignments, RDA-to-LRM, entities 

Map: RDA Classes to LRM 

Map: RDA Properties to LRM 

Old RDA Toolkit	 

`MARC-to-RDA Bibliographic `

`245 `

  

`Title statement `

  

  

`245 `

`a `

`Title `

`2.3.2 `

`Title Proper `

`245 `

`b `

`Remainder of title `

`2.3.3 `

`Parallel Title Proper `

`245 `

`b `

`Remainder of title `

`2.3.4 `

`Other Title Information `

 

`The “old” RDA Toolkit mappings are the ONLY MARC-to-RDA!? `

 

`Library of Congress Cataloging and Support Office `

`MARC-to-RDA for LOC core elements `

`MARC `

`RDA no. `

`RDA element `

  

  

  

  

`Ldr/7 (Bibl Lvl) `

`2.13 `

`Mode of issuance `

`008/18-19 `

`2.14 `

`Frequency `

 

MARBI 

RDA-to-MARC (2008) 

MARC-to-RDA (2006) 

 

This mapping is rather old as many, many new MARC fields have been published since the mapping was published 

Still seems that this will be very useful! 

 

ExLibris 

Their mapping may be exposed 

There’s a page on RDA/RDF 

Difficult to actually find this mapping, it *may not* be publicly available 

Create MARC records with values like “100a” etc., then output to RDA to see what we get? 

PCC 

BIBCO Standard Record has RDA-to-BIBFRAME that could be useful  

Don’t overlook this!  

These (BSR+CSR) also include a column for MARC information 

NOTE that our mappings include BSR+CSR mappings, but that we didn’t document when we deviated from these mappings 

RIMMF -- see the TMQ.RIMMF directory in Sharepoint  

This mapping is yet another spreadsheet  

IFLA 

RDA-to-LRM at PUC (Permanent UNIMARC Committee); Héloïse Lecomte seems to have done most of the work 

Would have to request the document; it is only a spreadsheet, HL said 

Anyone else find significant work elsewhere? 

Don’t overlook alignments with LRM... But, this might be a bit beyond our goals 

Perhaps, looking to a mapping to LRM might provide insight in some cases, when we are having trouble with a mapping... So maybe we *should* be keeping LRM alignment in mind as we work?? 

### Syntax for Mapping 

MARC is available as  

MARCXML: https://www.loc.gov/standards/marcxml// 

MARC Formats (human-readable): https://www.loc.gov/marc/marcdocz.html  

RDA-RDF available at rdaregistry.info 

Maps to MARC21 bib/authority formats are there, but the marc elements are literal values to a hasmarc property 

How do we combine existing mappings between available MARC and RDA elements into a format we can 

Use to map from an XML to an RDF format with hundreds of conditions 

Easily edit and add to in the future 

Encode as concisely as possible 

Turn into machine-actionable application profiles with minimum fuss in the future 

? 

Jerome Euzenat 

MAFRA Semantic Bridge Ontology, ca. 2002 

OWL 

<owl:Property rdf:about="&onto1;#author"> 

<owl:equivalentProperty rdf:resource="&onto2;#author"/> 

</owl:Property> 

 

<owl:Class rdf:about="&onto1;#Book"> 

<owl:equivalentClass rdf:resource="&onto2;#Volume"/> 

</owl:Class> 

 

<owl:Class rdf:about="&onto2;#title"> 

<owl:subClass ="&onto1;#name"/> 

</owl:Class> 

C-OWL --> “C-OWL is an extension of OWL to express mappings between heterogeneous ontologies” 

Semantic Web Rule Language (SWRL), see Wikipedia article 

Euzenat’s Expressive Alignment Format, see Jérôme Euzenat, François Scharﬀe, Antoine Zimmermann. Expressive alignment language and implementation. [Contract] 2007, pp.60. <hal-00822892> at https://www.researchgate.net/publication/261179983_Expressive_alignment_language_and_implementation  

SEKT (2004) seems to be the basis for Scharffe’s work at DERI see A Language to Specify Mappings BetweenOntologies, François Scharffe, avail at https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.96.3241&rep=rep1&type=pdf  

SKOS 

 

SYNTAX DISCUSSION 

We should consider using OWL; some triples above to indicate how this *might* work 

Of course, this will involve learning OWL 

But here, as with any system, the challenges are how to express conditional mappings (if A then mapping B, if C then mapping D, …) 

Examples of complexity: 

Sound recording compilations; no collective title, so titles and composers are crammed into one subfield 

This can also happen for literary titles 

This would be headings towards many “contains work” triples in RDA/RDF 

Perhaps 7xx fields from catalogers could help with differentiation? But only the first or most predominant work is required by PCC policy so 7xx will vary by record 

[Discussion regarding punctuation in subfields... It isn’t always consistent, abbreviated words with punctuation can interfere with subfield-delineating punctuation...] 

A 245 can just map to manifestation statement, but it is when we try to atomize into values for more specific props that we will run into problems and complexities 

More questions about OWL: 

MARC isn’t expressed in RDF... So how would we possibly use OWL to map it? 

TG: It should work, even moving from MARC/XML to RDF/XML 

Is the mapping functionality a part of “OWL proper,” or are these functions part of extension(s) to OWL? 

Not totally sure at this time, fuzzy on details 

Is an action item for this week to begin the dive into OWL? 

Other options (or not-options): 

SWRL 

SEKT (“I don’t even want to look at that”) 

SKOS: It isn’t going to get us there, not an option (note that in OWL you can create logical sets—this will help with conditional stuff?) 

Is this why some people just write code (like XSLT) directly when working on mappings, instead of creating an intermediate resource?  

But of course this makes the mapping less-intelligible to people who can’t read XSLT. 

We’ll still probably end up creating multiple docs (machine- and human-readable) 

We also discussed *extending MARC/XML* to express mappings 

But we are trying to avoid “home-grown”/”one-off” solutions 

Also, would it really work well given all the conditional stuff? 

Well, but all the conditions for the 245, for example, would be children of that element... So perhaps not a terrible solution? 

But we’d still be faced with possibly needing to convert to a standard later 

What about extending something else? SKOS, SWRL, etc.? 

EDOAL: Expressive and Declarative Ontology Alignment Language – is this the Euzanat thing? 

 

## More action items: 

Start more focused reading/research with OWL this week? 

We won’t figure this out in a week! 

We’re going to move toward working meetings and take a few weeks 

(We’re thinking a lot about mappings! We need a way to express them!!) 

Is everybody really just using spreadsheets?? 

What about florid prose? Sonnets?? 

Ideas for going forward: 

Something that would allow for writing mappings without mastery of the decided-upon syntax mapping? For example, a form... (HTML form, XForms, …) 

But remember: 

Even if we make the “wrong choice,” as long as it is machine-processable we can reuse in future 

 

## Brain Splat 

Play with AI tools/see if an MSIM or CS grad student would be interested in checking out GLUE or something similar to get us started 
 

What exactly are the AI tools doing? 

Seems like, machine learning to produce matches? Hmm... very difficult?? Could it actually work? Do any of us know anything about machine learning? 

There has been a lot of talk about AI in libraries. Will the LDT ever “jump in” with AI? 

Other tools 

KARMA (?):  

 

Create using XML tools  

Convert MARCXML to an ontology in Protégé and use that program to create a mapping between the RDF ontologies 

### Some articles of note: 

Aslanidi, Maria & Stefanidakis, Michalis. (2019). Library Reference Model and MARC 21 Format for Authority Data: A case study on the [musical] Work entity. Library Reference Model and MARC 21 Format for Authority Data: A case study on the [musical] Work entity | Request PDF (researchgate.net) 

Gordon Dunsire, Deborah Fritz & Richard Fritz (2020) Instructions, Interfaces, and Interoperable Data: The RIMMF Experience with RDA Revisited, Cataloging & Classification Quarterly, 58:1, 44-58, DOI: 10.1080/01639374.2019.1693465 
# Kickoff Meeting: Thursday, July 1, 2021 

10am-11:30am 

## Present: Crystal, Jian, Ben, Erin, Theo, Melissa, Adam 

## Absent: Lou 
 
## Agenda: 

### Clarify roles and responsibilities 

Q: Who’s in charge of what? 

Crystal will wrangle/schedule meetings/move work along 
Delegate major tasks (see outline) 

We need a delegator, a meeting-scheduler, a document wrangler; it’s good to identify these roles at the beginning (don’t want to step on others toes) 

CEC stepping into overall project manager role for present 

We will delegate work as we come to it 

### Approve project outline 
Starting point for work 

Old RDA is dead, won’t be used after 2022  

But if we map to 2017 RDA the work will be transferable  

Q: But if we are mapping to the ontology in the registry, isn’t it decided--we are mapping to 3R?  

A: Yeah but there are still some deprecated props we could use if we wanted to  

A lot of the new 3R has no mapping at all; focus on the stuff that does have mappings  

Q: Create an RDA/RDF application profile and then “reverse engineer” the MARC fields/subfields?  

Q: Are we going to map just MARC bib formats? Bib and authority formats??  

Thinking about goals: If we want to be able to process our MARC to create RDA/RDF, the focus would be on MARC bib data--so, not sure that there is a need at this point to focus on APs or authority data in the context of this project  

But, if we do this without APs: There are so many possible mappings from MARC to RDA/RDF; [so an AP would inform our selection among possible mappings]  

Look through the Toolkit to see where PCC policy statements already exist to get some hints re: PCC APs?  

Broader discussion: Will the new RDA actually be implemented by the PCC?  

The mapping is “instructions for coders”; if you see a piece of data in MARC, we need to express conditions (depending on other values) that allow for making a decision about where in RDA/RDF that piece of data should be output  

Holy moly how to express a mapping where so many conditionals need to be expressed!? How to go “beyond spreadsheets”?  

### Participants 

Q: If we are going to invite people, we need to be clear on what we are inviting them to. Perhaps we will get clarity during this discussion.  

CEC: Let’s approve a project outline, perhaps write it up briefly somewhere, then invite folks to join the effort  

Decide when to recruit others, and approve list  

Establish a rough timeline for tasks (a year?) 

Establish timelines on a rolling basis, “a chunk at a time” 

### Project management

Plan for meeting frequency 

Regular meetings 

Bi-weekly  

Plan for documentation & storing work 

Working documents 

Code/Issues/Task Management: GitHub Repository 

Other: TEAMS & SharePoint  

Deliverables 

Github content 

SharePoint content (documents) 

Link from CAMS website 

Does anything belong on Staffweb: Project Page 

Theo will convert projects to Staffweb folders 

Include original proposal 

Link to other stuff 

Probably just update the outline 

Do a report of some kind 

### Syntax for mapping 

Kiegel syntax is for nested data (BF) so we don’t need it  

We probably won’t use pseudo-Turtle  

Extend MARC/XML to allow for expression of mapping information!?  

This allows for XML processing as well  

Probably no one has ever done that  

It might also be reusable (an XML schema for mappings/mapping languages)  

I think we proved in our last mapping that we don’t want to use symbolic logic b/c of the huge learning curve  

Is JSON another option?  

But we aren’t as good at processing JSON as at XML?  

We can go back and forth from XML to JSON very easily 
 

### Communications 

New channel on Teams + emails when needed. 

### Action items: 

Schedule next meeting(s) (CEC) 

Bi-weekly meetings starting next week 

Start on: 

Finding and somehow synthesizing work already done by others 

Theo, Crystal, Jian 

Crystal will set up a review meeting for all 

Establishing a syntax for the mapping (maybe based on how we store the already-done work we find) 

Think about this, then schedule a meeting if needed (after work done by others meeting) 

Explore grant funding opportunities: 

For conversion project which is separate 
# 2021-04-14 

TG, CEC, LW, JPL, BR, AS 

TG: I'm struggling with what seems like a huge project; so maybe let's look at how this fits into our bigger picture; then maybe we can take the temp and see who would want to be involved 

CEC: We talked about the MARC2RDA mapping being huge and time-consuming, so: 

Assess existing mappings, see where they fall short 

How much does RIMMF map? 

RDA Registry has published mappings 

Other ideas: 

Catalog in RIMMF RDA and in BF, convert both to MARC 

Maybe fully make the RDA/RDF vs. BF case before jumping into a MARC2RDA/RDF project 

Use Wikibase to assess discovery for RDA/RDF? Use wbStack? Use our instance if it exists? Use cradles to create RDA/RDF description in/for Wikibase?* 

This means recreating the RDA/RDF and BF ontologies in a WB instance 

*This would overlap and/or make redundant the Sinopia RDA/RDF templates?? 

TG: Note that some of these ideas are "going the other way" RDA/RDF to MARC… 

TG: There's something here with "standards" or "formats" to work with in the 2020s: 

RDA/RDF 

BF 

MARC 

Wikidata 

TG: We are missing a repository for RDA/RDF! 

Where would this be? Not sure that Sinopia is the right place for this… 

IF we are going to do this conversion, let's create this repository 

TG: RIMMF seems a dead-end 

TMQ going out of business 

RIMMF is not open-source 

TG: This is a *really* tough mapping--breaking a MARC record into 13 different RDA Entities 

CEC: But if we took what had already been done and built on that, it would be doable 

CEC: This is important, this will allow the community to have RDA/RDF as an option; WE HAVE TO BE ABLE TO BRING OUR LEGACY DATA ALONG 

BMR: I'm willing to contribute to mapping work 

I can't commit to writing conversion code 

Some things--the idea to create description sets in Wikibase with cradles--might obviate the plan for for Sinopia RTs 

LW: What about this idea of…what comes first? 

Make the case for RDA/RDF over BF? or 

Make the MARC to RDA/RDF mapping? 

CEC: The RDA/RDF to BF mapping is a good starting point for making our case; I don't think that the MARC to RDA/RDF mapping is going to add too much to the "case-making" 

TG: Do we even need to make a case? 

Well, we've talked about how we want to demonstrate some stuff 

This, again, means: 

We need a conversion tool 

We need a repository for RDA/RDF data 

We need to build a user interface to make 

AS: Would the RSC be willing to contribute in some way? Participate in a mapping project? Not sure if they have funds. 

TG: Well the existing mappings should certainly be a good starting point. 

TG: What would we ask the RSC to do? 

AS: Maybe supply people to work on this? 

CEC: Where do we want to put this data? For Sinopia templates, and maybe for other work, it might make sense to have a direction in where we want this data to live. 

If we don't have something in place there is potential to waste a lot of work 

TG: If we are thinking in increments, we could just think about a local data store, in terms of keeping it simple 

TG: So let's use a local Fuseki instance, this will be quite easy (it would be harder if we wanted to migrate the data currently in the instance) 

So, what is the project? 

A mapping from MARC to RDA/RDF (and that’s all for right now) 

Start with an analysis of the mappings that exist 

Use analysis as a springboard for talking with the people that did that work 

A repository, interfaces, etc., is all out of scope for right now 

What about the project writeup? 

TG will write it up and circulate for feedback 

Tentatively thinking start early June 

Plan for a one-year timeline

We still want to think about “the bigger picture” and how this fits in--to be continued 
# April 2, 2021
## Participants: 

Crystal C., Adam S., Jian P.L., Ben R., Lou W., Erin G., Melissa M. 

## Notes and discussion 

See Project Outline - I think we will be discussing this today 

### Grant funding: 

Perhaps a stretch? Thinking about a Friends of the Libraries Award. 

Talk to Trish Addison in Finance

Also interested in soliciting participation from iSchool support 

### Are we doing this? We’re here to discuss that.  

Using the new MCI project initiation form may be helpful in deciding whether/how to move forward 

There’s a good amount of work that already exists! Crystal has been gathering information and saving it to our project folder 

See Existing Mappings folder 

Nobody has done detailed mapping for new RDA 

Crystal has started a “what would it take?” doc - MARC2RDABIB 

Just from 245 and 246, 100+ mappings are needed (!) 

Indicators change content and meaning, different combinations of the indicators mean different things 

Some variations + combinations will need mapping, some won’t 

Mapping just 3 properties took a couple of hours 

### About this mapping work: 

There is a need to combine values (Ben was thinking of combining RDA/RDF values in the same BF bnode, for example, in terms of potential challenges in combining values in mapping and conversion) 

Note that some MARC fields aren’t used much here at UW, but these may be used a lot in parts of the world still using AACR2, they may be in legacy records that we want to use 

We will most likely focus on MARC21, not UNIMARC (also we don’t have much UNIMARC experience?) 

How to record the mapping? 

CEC: Could we use JSON to make the mapping easier to view and more lightweight? 

Adam: Why MARC to RDA and not the other way?? What is this for? 

CEC: To convert legacy data (MARC) into RDA/RDF. Thinking in terms of moving to linked bibliographic description.  

As opposed to converting MARC to BF? 

We already can convert MARC to BF. This is one way that BF is sort of privileged in the battle of linked bibliographic description models. 

Another thought on “why”? 

A MARC-to-RDA/RDF conversion would offer significant opportunities, and a new way, to evaluate RDA/RDF against BIBFRAME. 

Adam: I was thinking about it in a different way--LC’s ILS needs MARC so they are converting BF-to-MARC. I was thinking in terms of looking at a RDA/RDF-to-MARC… 

Are MARC-to-RDA/RDF mappings functional “both ways”?? 

If our goal is to compare a MARC record set converted into both RDA/RDF and BIBFRAME, why not just start by putting together a test set of MARC and converting 1) via RIMMF and 2) via the LC BF converter? 

Oops--wait--RIMMF doesn’t export data!? 

Could we/should we catalog in RIMMF in RDA/RDF and export in MARC and compare it to BF2MARC? 

So...what to do? Some options: 

Assess the existing mappings first? This might be a good starter project. 

Catalog in RIMMF and convert to MARC; compare to BF converted to MARC (some details sketchy?). 

Have we fully made our BIBFRAME vs. RDA/RDF case yet? Perhaps we still have some work to do there. Publish something peer-reviewed? Being able to write a piece like this--comparing descriptions of the same resources, etc.--may still be some way off? 

RDA/RDF and BIBFRAME in a Wikibase instance to make some assertions about differences in discovery? 

Use cradle forms for catalogers to describe items in both BF and RDA/RDF? 

# Wednesday, March 3, 2021 
2:00pm-3:00pm 
## Agenda and Minutes 
### Attendees: Benjamin Riesenberg, Xiaoli Li, Crystal Clements, Erin Grant, Adam Schiff, Theodore Gerontakos, Jian Ping Lee, Laura Akerman, Melissa Morgan 
### Introductions 
### Background 
Note that the PCC standing committee on applications’ BF-to-Wikidata mapping has been “kicked down the road” <br>
RDA in BIBFRAME vs. RDA in RDA <br>
We’ve published a partial mapping with WEMI entities/RDA Core <br>
We did a presentation recently for BCM-IG <br>
UW is interested in exploring RDA-RDF further <br>
_Sinopia/LD4 _ <br>
Most institutions used BIBFRAME application profiles/resource templates <br>
We created some in RDA-RDF <br>
The data maintains the specificity of our RDA descriptions without the lossiness inherent in BIBFRAME <br>
we don’t think it will be possible to create useful RDA/RDF from BF <br>
Sinopia was developed with BIBFRAME primarily in mind, so they are clunky to use with a more property-heavy ontology. Their goal is to be ontology-agnostic and we’re keeping up with the tool’s development <br>
### Discussion
_3R _ <br>
We need application profiles for this <br>
RDA-RDF is the most likely data model to accommodate RDA rules <br>
Will undoubtedly widen the gap between RDA description and BIBFRAME (new classes introduced, etc.) <br>
_MARC2RDA converter _<br>
Bringing legacy data along, as we have been doing with BIBFRAME with the Library of Congress converter <br>
We think it will help illustrate the advantages of using RDA. <br>
RDA-RDF to BIBFRAME conversion at UW Libraries <br>
We are converting our Sinopia-created RDA-RDF into BIBFRAME using our mapping and RML. RDA can be used to create BIBFRAME but BIBFRAME creates lossy RDA. <br>
_MARC to RDA Mapping Project_
Is there a need for conversion from MARC2RDA? <br>
*Xiaoli: Laura and I are working in the I/E LOD WG 
*There has been a desire for MARC to RDA/RDF conversion in Alma; this was brought to Ex Libris, Ex Libris provided feedback: There aren’t any use cases 
* Also, we don’t know what a good end product would look like (what should the converted RDA/RDF look like?) 
* Ex Libris is considering a connection with Sinopia to Alma, this might offer new opportunities for using RDA/RDF in Alma 
What expertise is needed? <br>
With whom do we want to collaborate? <br>
If we want to move forward, what should our goals be? <br>
The UW Sinopia application profiles--were these entirely RDA/RDF, or a mix with BF, etc. 

Crystal:  

These include BF AdminMetadata, some other rdfs, etc. 

Xiaoli: Are the UW RDA/RDF profiles ready for use in Sinopia? 

Ex Libris Linked Open Data Roadmap: 

This includes “integrate 3rd party linked data editor [...] Sinopia, LC BIBFRAME editors” for 2021 

Xiaoli: We will be asking for some details about this; what would you like us to ask related to RDA/RDF? 

Laura: We don’t know anything about *how* the external editors, the linked-data store, would actually be integrated with Alma, for example with holdings, etc. 

MARC will probably still be needed for Alma functionality?  

Laura: What is your understanding of the landscape? I’ve never understood very well why BIBFRAME did not better reflect the RDA data model and key concepts… 

The best answer I’ve heard was in a workshop about BF. We asked “What’s wrong with RDA?” The answer was something like “the art community had problems with that model; they don’t deal with expressions.” This seemed a peculiar answer; because MARC isn’t really used for art much--why would that feedback shape the development of a replacement for MARC?? 

Might we discover that there are barriers to converting MARC to RDA/RDF that we don’t know about? 

Adam: There are bound to be as many barriers in converting MARC to BF 

I just think that the development of BF was intended to be a format not specifically tied to AACR2 or RDA, one that could work with a variety of descriptive standards 

Crystal: I heard that they wanted it to be more interoperable for users outside of libraries (although museums don’t seem to be using BF) 

Xiaoli: Seems that converting individual records won’t be much of a problem, but the challenges are making accurate relationships and clustering entities which are included in multiple “records” 

Laura: The OCLC presentation yesterday indicated that the SEMI will provide entity clustering 

Crystal: Work cluster will be difficult regardless of data model 

Laura: Primo does some things based on the FRBR WEMI model, this functionality is used by customers, my institution is fond of some of these (for example, “‘de-duping’ manifestations of the same expression”) 

Theo: Let’s return to Sinopia being incorporated into Alma. How will that data be exposed? 

How will we be able to get to it? 

Can we query it? 

I think that these will be important questions to ask Ex Libris. 

Xiaoli: I’m not sure whether Ex Libris is really committed to creating linked-data infrastructure. It seems that the storage, querying, etc., still depends on the MARC format. 

Does it make sense for our institutions to create a mapping and a conversion from MARC to RDA/RDF? 

Crystal:We could store it in various places, perhaps 

Xiaoli: There is community interest in converting MARC to RDA/RDF 

Have you all ever presented at an ELUNA users’ group meeting? 

I think that there is more interest in RDA/RDF outside the US 

I suggest that UW present at one of these events, this would give the opportunity to solicit international interest and participation 

Xiaoli: MARC has 999 fields 

This may just be too much to handle 

Perhaps a solid use case is needed before committing to map thousands and thousands of data elements, or this might allow identification of core elements for a smaller-scale mapping 

Crystal: Right, maybe start with the RDA elements used in PCC profiles to create a core set to start with for mapping and conversion 

Xiaoli: Expressing relationships will be a challenging aspect of mapping MARC to RDA/RDF 

The BSR is missing some of this; missing some mapping of relationships 

Adam: PCC URIs in MARC pilot project 

We are preparing to move to 5XX fields, where we will put RDA relationship designators 

Laura: I want to raise the question of resources 

We need cataloging and metadata expertise, but we also need programmers 

How could we get support and get the human resources, and knowledge, that are needed for doing these mappings 

Perhaps grant funding?  

We need to think hard about the resources that will be needed for this. 

Ben: Yes, this is important 

The LOC MARC-to-BF converter was created by a team of 8 people over years 

Saying “we have people who know XSLT” is quite different than saying “we can build a converter” 

Laura: Perhaps this would happen in stages, maybe 

Create the mappings 

Pass these to a programmer--perhaps existing conversion code could be repurposed? 

Ask the community who would be willing to commit time to this 

Xiaoli: What are we actually going to do with RDA/RDF records?  

Why do we want to do this?  

Do we actually have tools to use the data we create? (The same goes for BIBFRAME) 

What is the goal for RDA/RDF at the University of Washington? 

Crystal: Perhaps we have to make the data, and the discovery layer(s) will follow. 

Laura: Stanford is adding features to Blacklight to take advantage of BF 

Can you write user stories about what your library would be able to do if only you had RDA/RDF data? 

Xiaoli: How essential is linked data to your library’s operations? 

Theo: Yes, we may lack a practical implementation for RDA/RDF data, but we are facing a problem 

RDA 3R is being implemented, and there is no appropriate “transport vehicle,” the RDA 3R model cannot fit into MARC or BIBFRAME 

Laura: I think that is right; this is a reason that this mapping should happen as quickly as possible 

Laura: Would we like to open this discussion to other institutions? 

Xiaoli: We had about 90 people join the I/E LOD WG’s “town hall meeting”--perhaps we could have another such meeting to discuss this topic 

The UW group could present at this, then we could open up for discussion 

I encourage you to present at the I/E group to solicit international interest 

Let’s meet again, we can focus more on action items 

Whatever we do, I think we need to start with a mapping 

UW could reach out to the LD4 groups; this outreach would be greatly aided if we knew that Ex Libris was going to integrate Sinopia in its products somehow 

Laura: The BCMIG presentation was great, but more examples of where BIBFRAME falls short in supporting functionality for users are needed 

UW is in the best position to present such examples 

Xiaoli: You mentioned the possibility to create RDA/RDF in Wikidata, is UW doing this? 

Are you requesting properties? RDA/RDF properties can’t be used in Wikidata. 

Wikibase can be used with any ontology desired. 

Ben: Is this correct? I’m not sure that RDA/RDF properties can be used, even in a local Wikibase installation. 

We would be creating hundreds of new properties, and then saying that each is the same as a corresponding RDA/RDF property. 

### Action Items 
* Project outline 
* Division of tasks 
* Outreach/recruitment 
* Project scaffolding: Google Group? Email list? Git repo? 