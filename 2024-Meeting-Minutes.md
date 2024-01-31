# January 31, 2024 
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20240103T160000&p1=234&p2=25&p3=304&p4=26&p5=264)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:** <br>
**Notes:** <br>
**Time:** <br>
## Announcements
* Per Gordon's recommendation, Crystal and Cypress decided not to map field 562. Reasoning: Diffuse semantics. 
* Theo is leaving the project March 1. Coding will be left to Cypress; Theo will contribute in February, at least getting Cypress coding.  
* Gordon will be absent today, we'll discuss classification mappings next week
* Crystal is meeting with Ex Libris in February, they are interested in the mapping and transform
## Updates to [Projected Phases/Timelines](https://github.com/uwlib-cams/MARC2RDA/wiki/Projected-Phases-and-Timelines) (Theo)
## Review
* This is a bottleneck in our workflow
* Let's asynchronously review some mappings and get them ready for transformation!
### 541 Immediate Source of Acquisition Note
# January 24, 2024
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20240103T160000&p1=234&p2=25&p3=304&p4=26&p5=264)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:Gordon Dunsire, Crystal Yragui, Laura Akerman, Ebe Kartus, Deborah Fritz, Junghae Lee, Sita Bhagwandin, Theo Gerontakos, Pengyan Sun** <br>
**Notes: Crystal, Laura** <br>
**Time:** <br>
## Announcements
* Crystal responded to an email from Ex Libris expressing interest in the project
* With the January release of Toolkit NLNZ will have 98% of our policy statements available. Ultimately NLNZ will have a policy statement against every option in Toolkit.
    * The other documents that will be made publically available via Toolkit are:
        * NLNZ guidance  (I think this will be public with the January release but it will be Draft)
        * NLNZ String Encoding Schemes
        * NLNZ language guidance for RDA
        * NLNZ alternative arrangement of Manifestation: extent of manifestation
        * NLNZ Vocabulary Encoding Schemes
## Relationship label discussion
* See [spreadsheet](https://docs.google.com/spreadsheets/d/1BfyFNwYr66RKoEluulQKr3Xm1R6YLT-gU0vuE3UWEh8/edit?usp=drive_link)
* Deborah set up table for relators to RDA relationships.
* Want to use constrained properties.
* column for id.loc.gov relator URIs, MARC code from list for relators, MARC label combining, Registry label (TK label).  
* always 5 mappings (person, family, corporatebody, collectiveagent, agent).  One unconstrained URI maps to 5 constrained URIs.  Use heading field and indicators to determine which of 5 relations to map to.
* discussion about conferences being mapped to corporate bodies.  should collective agent be used (of which corp bodies are a subcategory)?  RDa might develop a more complex sub categories, if you want to you could use collective agent in anticipation.  RDA doesn't make distinction between corp bodies and conference/meetings currently.  
* Gordon thinks on principle we should go from where we are and map to corporate body.  Suggests create statement "Has category of corporate body --- conference".  
* Can a conference be a creator?  Note, a conf. proceeding will be an aggregating wk. (What about a ship?)
* Mention of family being creators - yes, e.g. family bible...
* we should not transform to toolkit labels, just to the RDA relation URI.
* Deborah not sure about a few mappings, and some are missing from one side (MARC relators or Registry relations) or the other.  Gordon - says the relations are up to date, discuss any strange ones with him.
* there are patterns for aggregates (single or multi part)
* this table is only for agent fields that are differentiated but there may be older records with no relator code that we may need to have a more generic relation.  other parts of marc may have names in a subfield without a type of agent and without a relator that might be mapped to an agent category.
* for collections (aggregates), the only relations would be aggregator or contributor to aggregation. Cannot call them an "author" by default.  
* Deborah, if record describes a single part etc. if you have x00, x10, x11, look at whether an expression relationship, mint expression and put name portion of agent...  if we don't have a relator, all we can say is that this name is simply related to the manifestation and we have no other information.  But if it is a collection aggregate, then based on what that relationship is, e.g. translator, corresponding to "text", you can say they are "contributor of text".  (or cartography, etc.)
* Crystal - we can't do level of detail to tease out aggregation variants in Phase 1 = we don't have resources.  Gordon:  we have to take into account, needing to know aggregating status in order to know what entity (work, expression, manifestation) is being related to.  Gordon thinks we need to tackle other issue first - top down.  Deborah, if you can't process other than single part, you have to pre-process and have them fall about 
* Long history in MARC, at one point, having an author of a collection if they authored all the parts was correct.  It's not wrong under those rules.  
* Theo is thinking maybwe we do need to process aggretes and could do it in PHase 1... (tbc)
* This looks like the data we wanted a table for for mapping 1xx, 7xx, etc relations.  It's in this projects spreadsheets.
* Thank you Deborah!
# January 17, 2024
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20240103T160000&p1=234&p2=25&p3=304&p4=26&p5=264)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:** <br> (Laura absent, maybe until last 1/2 hr.)
**Notes:** <br>
**Time:** <br>
## Announcements
* Crystal considering doing a talk on the project at the ALA Core IG Week Session for the MARC Formats Transition Interest Group. Anyone want to join? See [CFP](https://connect.ala.org/discussion/marc-formats-transition-interest-group-call-for-proposals-2024-ala-core-ig-week-2#bme2c779b2-8a16-4f6f-aa6d-ac509b752f43)
## Classification mappings
* See [discussion](https://github.com/uwlib-cams/MARC2RDA/discussions/434)
* A good number of the remaining unassigned mappings are classification fields. Students are ready to take them on if we can decide how we want to model them. Let's decide today! We can always change our minds down the line.
## 700 field
* [Spreadsheet](https://docs.google.com/spreadsheets/d/1UkdZcPlI8rSm39au1QH0KjAjnTy5l-wsxu9c-uiLFXY/edit?usp=sharing)
* [7XX work party notes](https://docs.google.com/document/d/1KCfJqYNyxgTm_M3W9Opy6i-3BO-SHGqoavHODG_qXSo/edit?usp=sharing) from November 2023
* [Issue for relator terms and codes table/spreadsheet](https://github.com/uwlib-cams/MARC2RDA/issues/432)
## Action items

# January 10, 2024
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20240103T160000&p1=234&p2=25&p3=304&p4=26&p5=264)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present: Adam Schiff, Crystal Yragui, Deborah Fritz, Ebe Kartus, Gordon Dunsire, Jian P. Lee, Junghae Lee, Laura Akerman, Penny Sun, Sita Bhagwandin** <br>
**Notes: Crystal Yragui** <br>
**Time: Ebe Kartus** <br>
## Project Milestones and Timeline
### Aggregates
* DF: A problem with aggregates is that you can't describe non-aggregates until you eliminate all the aggregates. Her experience shows that it's a slow crawl through the database. The "let's deal with aggregates later" approach is probably a good idea due to this fact. Will need a completely different transformation pipeline for aggregates. One example of layers of complexity is aggregating works vs. multi-part works. WE lock in aggregating works, multiple expressions in multi-part works. Different creator relationships. Different work modeling. 
* AS: Ignore small markers like "writer of preface" or "writer of introduction" relationships in 700 fields, treating those as singleton manifestations rather than aggregates since the aggregate isn't really described and users are not likely to care about small augmenting pieces of aggregates such as introductions to the extent that they need entities minted for them?
* DH: Rephrase. Describe augmented aggregates as singleton expressions.
* Explaining aggregates is difficult and will take more time. Where does it fit into our timeline?
* LA: What are the limits of what we can automate with regard to aggregates?
    * There may be limits to what we can pull out of MARC. What is an acceptable level of detail? What is the cost/benefit?
    * New aggregates concepts not considered during legacy MARC creation. People going to have to review transformation output anyway. Add disclaimer to transformation stating that most aggregates will follow non-aggregate mapping?
* GD: We're going down a rabbit hole here. We can't extract more information from MARC records than was put into them in the first place. Conflating what went before with what should happen in the future. We should be trying to extract what is useful from existing data, avoiding making false statements, optimizing the level of detail in the output. Results won't be pretty and cleanup is a necessary part of the process.
    * Boils down to entity/identity management. Shouldn't get too bothered about whether something is an aggregate or not.
    * Complicated aggregate MARC21 records present another deduplication challenge that needs to be met during a cleanup phase. The more we wish to retain, the more we will duplicate. Someone else (with more resources) will have to do this work.
    * We need to accept limitations on transformation and acknowledge that tidying-up will be part of a future project.
* :loudspeaker: We will do our best to map glaringly obvious RDA aggregate fields, such as 700_2, as well-formed RDA aggregates during this phase of the mapping. We will add markers to recognize potential aggregates in legacy MARC data for the benefit of future projects which may refine the transformation. Other aggregates will either be excluded from the transformation or passed through as singleton expressions. Let's check with Theo, review next week, and add to decisions index.
### Review Workflow
* Review has become a bottleneck. Let's get more serious about review and add it to meetings once we're through the 700 field. 
### BSR/CSR
* Only 19 unassigned tags left in BSR
* CSR after that should be less time-consuming due to overlap
* We have enough serials expertise in the current group to tackle serials
* There is the aggregates aspect to consider!
### Transformation
* Laura should get in touch with Theo about potentially working on tranform if she has time
* :pushpin: We need help on the transformation after May. If you or someone you know has XSLT expertise and some time to spend on this, please volunteer or put them in touch with Crystal and Theo.
### Timelines
* Tentative first pass on BSR by end of May
* Tentative review of BSR by end of September
* Tentative transformation of BSR by end of 2024
* Let's put our mapping hats on! :world_map:
## Bound-withs
* These are collections in RDA. 773 tag re-assigned to Laura, as she's working on it for a BIBFRAME project
## 700 field
* [Spreadsheet](https://docs.google.com/spreadsheets/d/1UkdZcPlI8rSm39au1QH0KjAjnTy5l-wsxu9c-uiLFXY/edit?usp=sharing)
* [7XX work party notes](https://docs.google.com/document/d/1KCfJqYNyxgTm_M3W9Opy6i-3BO-SHGqoavHODG_qXSo/edit?usp=sharing) from November 2023
* [Issue for relator terms and codes table/spreadsheet](https://github.com/uwlib-cams/MARC2RDA/issues/432)
* We got half of one line finished. It's a start! 
## Action items

# January 3, 2024
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20240103T160000&p1=234&p2=25&p3=304&p4=26&p5=264)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:** Benjamin Riesenberg, Crystal Yragui, Adam Schiff, Ebe Kartus, Jian Ping Lee, Junghae Lee, Pengyan Sun, Sita Bhagwandin, Theo Gerontakos, Laura Akerman<br>
**Notes:** Benjamin Riesenberg<br>
**Time:** Ebe Kartus<br>

## Announcements (5)

## Aggregates check-in (30)
> **Since we are missing several members of our group, let's treat this as a brainstorm and put off any big decsision-making until well after the holidays when everyone (or mostly everyone) can attend**  
> * Are we ready to begin applying what we've learned about aggregates to the mapping? If not, what needs to be learned/decided?*   
> * Ideas for how will we approach transformation of aggregates, particularly with regard to minting descriptions of aggregated works/expressions?*  

- Are we ready to start mapping aggregates? If not, what is holding us back?
	- If we wait to be ready, we'll wait forever; we need repetition of all the concepts; we ought to just start mapping and make mistakes and correct them (practice)
	- We'll do a first pass and a review in any case
- For aggregates, do we need to re-evaluate tags which have already been mapped?
- Might be helpful to map a tag together, like we did with 008 tags 
	- Great idea -- how about the 700? That tag will need to be redone since we decided to use a table for relationships 
- Worth considering doing ***two mappings*** on some tags? (Aggregates and non-aggregates)??
	- We've talked about separating records out into aggregates and non-aggregates, so that might help with this 'divide and conquer', running separate transformations 
- Right, how will we approach the transformation of aggregates??
	- Example: Aggregates for which aggregated W/Es haven't been described in the record! Why mint an IRI for something we can't describe?
	- Example: Something has a 700 analytic field pointing to aggregated W/Es, run this through an 'aggregates' pipeline (?)
- Discussion of crowdsourcing
	- People are happy to help if there's a platform to do this 
	- Thinking of crowdsourcing for data cleanup, reconciliation/clustering 
- I think a good approach would be looking for 'sure bets' for aggregates and get those mappings down
	- Going further, it seems like we are looking for sophisticated tools to identify aggregates? But unsure about this. Would these need to be applied to a body of records prior to mapping, to sort aggregates and non-aggregates?
	- How will we handle more bifurcation of the mapping in terms of conditions? First pass and then look more deeply, provide more detail based on conditions in a second pass? 
	- Trying to deal with *all the kinds of aggregates* would slow us down 
- We have a problem with the project as a whole, lots of work has come to a standstill without immediate prospects of starting back up
	- We may need to clearly mark a boundary between phase one and phase two, we thought this was going to happen quickly but it may not; I know the mapping can continue but I'm not sure the transformation can continue 
	- What is the 'total plan' for this project? Is it to separate into 1) non-aggregates and aggregates for which aggregated W/Es are not described and 2) aggregates, then run the transform for 1, then revisit 2 and begin to look at further indicators for aggregates 
	- I think we had intended to not map serials until a later phase, we are focusing on BSR for now; may be useful to list out or articulate what we are or are not focusing on in phase one 
- We have a gap: Lots of people invested in mapping, not a lot of people invested in doing the transform work 
	- There is a need for people to sign on for XSLT work on the transform 
	- TG and CP will be starting XSLT work on phase one transform in the coming weeks 
	- Note that this will include coding for the markers to identify aggregates - the purpose of this will be so that, as records go through the pipeline, once a flag for an aggregate goes up, the record is ejected from processing
	- OK, but what about 'easy' aggregates like 700 analytics? Could we go ahead and transform some 'easy' aggregates in phase one? 
	- Well, we could, but phase one should result in a useful product. What's useful? For example, is it useful to have a transform that identifies/flags aggregates and kicks them out of the transform project? I think this might be useful 
	- It's a huge amount of records that will be thrown out, though 
	- Thinking about things like identification of a writer of a preface or introduction, this results in rejecting even more records 
- Serials are aggregates, so if phase two is aggregates, phase two would include serials

## Pick a tag to review as a group (45 minutes)
> ***Let's look at the 533 for the rest of the meeting***  
> See [533 reproduction note issue](https://github.com/uwlib-cams/MARC2RDA/issues/207), see [533 spreadsheet](https://docs.google.com/spreadsheets/d/1lbrcZwWM8GaKqn4l8Zytx0mDX1q9C2k3InhEsLtLDzY/edit?usp=sharing)\*

\* *Restricted access*  

## Action items

