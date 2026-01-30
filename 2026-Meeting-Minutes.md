# January 30, 2026
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20251107T183000&p1=234&p2=155&p3=136&p4=250&p5=4558&p6=26&p7=16&p8=396&p9=264)** <br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present: Crystal, Deborah, Jian, Jorge, Laura, Doreen, Kyla, Sarah C., Ebe**<br>
**Absent:**<br>
**Time: N/A**<br>
**Notes: Sarah C.**<br>

## Water Cooler/Agenda Review/Roles for Meeting (5)

## Updates
* Crystal, Deborah, Rick, and Cypress working on [proposal for ALA Core LDIG session](https://docs.google.com/document/d/1x17yzHh-Fj95bySqX_-Mx9okZwnwkM5kpCOH1HjT0hk/edit?usp=sharing) - a short 15 minute update on what we've accomplished in "phase 1.5" and what we are working on for phase 2, with time for q&a. deadline for this is February 13--we need to get it in soon!
* Triplestore team meeting again February 19
* Transform now outputs the aggregate pattern that caused an aggregate to not be processed
* Transform team hard at work on the translation implementation set-up

## Entities & their attributes - high-level Phase II work distribution (60)

## Entities for Phase II manifestation types, aggregating works, and appellations
* WEMI stack created first thing in transform for SEM
* Creating scaffolding for how manifestations and works in phase II ought to be shaped and named will give us places to put our attributes/relationships
* Small team needed to flesh out -- Xiaoli and Kyla interested in working with Deborah on this?
* Collection works could be mostly done at the same time, since very few elements will not map to the aggregating work (pretty much just analytical access points)

## Expression element table
* Thinking through Phase II portion of table, filling out as we do earlier columns - could make work more efficient and interesting
* Deborah present ideas then figure out what the group wants to do

## Wrap-up
### Backburner
### Action items

# January 23, 2026
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20251107T183000&p1=234&p2=155&p3=136&p4=250&p5=4558&p6=26&p7=16&p8=396&p9=264)** <br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present: Crystal, Deborah, Jian, Jorge, Laura, Doreen, Kyla, Sarah C., Ebe**<br>
**Absent:**<br>
**Time: N/A**<br>
**Notes: Sarah C.**<br>

## Water Cooler/Agenda Review/Roles for Meeting (5)

## Updates
* Crystal, Deborah, Rick working on [proposal for ALA Core LDIG session](https://docs.google.com/document/d/1x17yzHh-Fj95bySqX_-Mx9okZwnwkM5kpCOH1HjT0hk/edit?usp=sharing) - a short 15 minute update on what we've accomplished in "phase 1.5" and what we are working on for phase 2, with time for q&a
* Translation workflow is coming along, transformation team is working on getting spreadsheets that can be converted into XML and implemented in the XSL
* Crystal sent scheduling poll for the next triplestore team meeting, Gordon drafted an agenda
* Crystal cloned Clair's repository with queries and accompanying scripts and shared with the rest of the triplestore team, as Clair is out on leave
* Tynan working with Lazaros on Wikibase Suite instance for us to share with Open Knowledge Greece, with an experimental dataset. Possible interest to triplestore team, but also will be neat as a proof-of-concept

* Questions on Updates: 
  * Will our Wikibase Suite instance be separate from Greece's? Answer: Yes,
    it will.

## Expressions Mapping Table working session
* Add a new column for "MARC Field Links" (DF)
* Rename " Source: MRC Field" as "Source: Searched MARC fields" (DF)
* Clarify together what goes in notes column, what goes in an issue, and what goes in a discussion
  * In Columns: notes on a field that do not need action.
  * Issues: action items that do not need further discussion. 
  * Discussions: ask questions, discuss ideas.

##  Mapping Notes and Questions
* Stage 3 under expression table work [form](https://github.com/crystalyragui/MARC2RDA/blob/main/Instructions/README.md#stage-3-fill-out-m2r-mapping-column-january-february-2025) has step-by-step instructions.
* Self-deprecated fields are marked with "not mapped".
* If you run into challenges that need further input from team members, you can create discussion posts. Add labels to better organize discussions. Remember to put discussion link in "Github Discussion or Issue Link" column and row associated with field in the sheet. (Can keep main workflow discussion link, or replace it with specific discussion link).
* All information for a MARC field associated with a given RDA curie should stay in one row of the sheet, even if the conditions/subfield are different. Just add it to the same row to avoid creating more rows in sheet.
* 255 $a - NLNZ says this is mapped to "additional scale information", which is different than existing M2R mapping. Should we change mapping to match NLNZ, or keep it as is? View and contribute to discussion [here](https://github.com/crystalyragui/MARC2RDA/discussions/782)
* If a field needs info from mappings heading table or F&M, this information does not have to be added to individual field-by-field tables. Rather, we can just link the relevant tables in the mapping expression categories sheet.

## Wrap-up 
### Action items
* Work asynchronously on mapping in [mapping expression categories](https://docs.google.com/spreadsheets/d/1KACL_nBqdzq60k-kJIDi5DzYhHHAo6Mw/edit?gid=1282199378#gid=1282199378).
* Crystal will update all tabs in "Mapping expression categories" with new
  column for "MARC field Links" and rename.
* Crystal will add descriptions for distinguishing what goes into columns, issues, and discussions to notes, to Wiki, and to ["Welcome to MARC2RDA Discussions!"](https://github.com/crystalyragui/MARC2RDA/discussions/18) section.
* Crystal will finish individual on-boarding.
### Backburner

# January 16, 2026
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20251107T183000&p1=234&p2=155&p3=136&p4=250&p5=4558&p6=26&p7=16&p8=396&p9=264)** <br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present: Laura, Crystal, Deborah, Cypress, Ebe, Sita, Doreen, Jian, Xiaoli, Kyla, Jorge, Sarah C., Zhuo, Dee**<br>
**Absent:**<br>
**Time:Ebe**<br>
**Notes:Doreen**<br>

## Water Cooler/Agenda Review/Roles for Meeting (5)


## Updates (5)
* Richard made some updates to M2R-online:
    * Security updates
    * Minor improvements to UI
    * Support for uploading .mrc files
    * Statistics on processing
    * Existing links are not affected--shouldn't be very noticeable on surface
* Crystal, Deborah and Cypress met about the transformation workflow
    * Initial translation workflow will take time to set up
    * Once established, translations to additional languages (beyond Spanish) will be easier
* Crystal and Deborah spent time on the expressions mapping table workflow. Crystal did some formatting cleanup on the spreadsheet. Things should be ready to use
* Crystal and Gordon exchanged emails about the next triplestore meeting. Crystal will send a scheduling poll today
* Clair is on parental leave--Crystal will likely clone and re-upload her repository and then share with triplestore team members
## Conceptual Discussion: RDA ↔ BIBFRAME / SHARE-VDE
* **Question (Xiaoli):** whether BIBFRAME → RDA mapping exists.
* **Response (Crystal):**
  * RDA → BIBFRAME mapping is possible.
  * BIBFRAME → RDA is generally not feasible due to lower granularity and inconsistent semantics.
* **Notes:**
  * SHARE-VDE uses a modified BIBFRAME profile; interoperability with other BIBFRAME variants remains unclear.
  * LC “hubs” are inconsistently defined and cannot be reliably mapped into RDA.
* RDA remains the source-of-truth model; reverse mapping from BIBFRAME is out of scope.
## Expressions Mapping Table Workflow Review 
* [You can access the table here](https://docs.google.com/spreadsheets/d/1KACL_nBqdzq60k-kJIDi5DzYhHHAo6Mw/edit?pli=1&gid=1282199378#gid=1282199378)
* [You can access Phase II mapping instructions here](https://github.com/crystalyragui/MARC2RDA/tree/main/Instructions)
### Overall plan review (10)
* Review overall plan, making sure everything is clear and order of steps makes sense
### RDA Vocab column (5)
* RDA vocabularies tab should be kept up to date
* Important for future creation of **F&M tables**
* Deprecated RDA vocabularies remain consultative, not primary
### Notes column (5)
* Notes that represent **needed changes** should be turned into **GitHub issues**
* Notes that are purely informational can remain notes
* If an issue already exists:
  * either reopen it (if appropriate), or
  * create a new issue and link to the old one
* Notes tab needs **additional documentation** clarifying:
  * when to create an issue
  * when to create a discussion
  * when a note is sufficient
* Blank Source Mapping cells are ambiguous:
  * unclear whether a mapping exists but is not yet done
  * recommendation: include a link to the relevant sheet even if mapping is not complete
### M2R Mapping Column (40)
* Test the Source: M2R Mapping column again
* Co-working session: everyone self-assign an element and walk through the workflow, asking questions as we go along
* Example discussed:
  * 041 $a / $d
  * Existing condition (Leader 06 = J) identified as **redundant**
  * Decision: do **not** include unnecessary conditions in mapping
  * Action: create GitHub issue to remove redundant condition and trigger code recheck
* When working independently:
  * It is acceptable to mark “needs further discussion”
  * Issues/discussions can be created without full resolution
### F&M Tables (10)
* Stage 4 (F&M tables) expected Feb–Mar 2025, likely longer
* Two-step process:
  1. Identify **needed / not needed**
  2. Determine whether an F&M table already exists or must be created
* Best suited for contributors with experience in both:
  * mapping
  * transformation coding
* Volunteers encouraged; not expected for one person to do all work

## Wrap-Up (5)
### Backburner
### Action Items
* Crystal to send triplestore scheduling poll
* Crystal to clone and re-upload Claire’s repository and re-share access
* Add documentation clarifying use of Notes tab (issue vs discussion vs note)
* Begin self-assignment and start filling M2R Mapping column
* Set up individual onboarding sessions if needed:
  * Crystal with Kyla and Xiaoli
* Explore optional co-working sessions if helpful

# January 9, 2026
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20251107T183000&p1=234&p2=155&p3=136&p4=250&p5=4558&p6=26&p7=16&p8=396&p9=264)** <br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present: Laura, Crystal, Deborah, Cypress, Ebe, Sita, Doreen, Jian, Xiaoli, Kyla, Jorge, Sarah C., Zhuo**<br>
**Absent:**<br>
**Time:Ebe**<br>
**Notes:Sarah**<br>

## Water Cooler/Agenda Review/Roles for Meeting (5)
* Reminder that anyone can add agenda items which they want to address in
  meetings. 

## Updates (5)
* National Library of Norway (Deborah) 
  * They are looking for ways to convert good-quality MARC21 records to RDA/RDF in RIMMF. 
  * Should we suggest that they get involved in our project?
  * Crystal suggested that it would be great to get them involved, 
    especially with consideration to our recent translation efforts. We 
    could invite 
    them to a meeting to get to know more about M2R. 
  * Cypress suggested that even if they don't want to get heavily involved, they can use our conversion tool and provide feedback.
  * We could possibly get records for them, once we've established 
    translations more.
  * Deborah will reach out to them and ask about how/if they want to be 
    involved.
* Translations workflow is coming along
* Crystal has been added to Clair's [GitHub Repository with GraphDB queries](https://github.com/Superraptor/MARC212RDA-queries), but needs to check in with Clair (who is on leave) about permissions to add others

## Expressions Mapping Table Workflow Review: Column H (40)
* [You can access the table here](https://docs.google.com/spreadsheets/d/1KACL_nBqdzq60k-kJIDi5DzYhHHAo6Mw/edit?pli=1&gid=1282199378#gid=1282199378)
* [You can access Phase II mapping instructions here](https://github.com/crystalyragui/MARC2RDA/tree/main/Instructions)
* Do a couple of properties, ask questions for Deborah
* Once this is clear and working well for everyone, Crystal can reach out to new folks for individual mapping training sessions
* We will continue discussion and development of mapping instructions for Phase II asynchronously. The discussion on Github is [here](https://github.com/crystalyragui/MARC2RDA/discussions)

## Expressions Mapping Table Workflow Review: Columns J & K (30)
* Deborah explanation
### Column K (F&M Table):
* Provides a link to a "Finding and mapping table" for the RDA element. Example: Frequency mapping table
* If an element is associated with an RDA vocabulary, then it will need a simple F&M table. It would be helpful if someone could fill out portions of these types of tables, using a blank template that will be provided (example of blank template from Deborah)
* If an element is associated with multiple MARC fields, then:
    * Those fields could be added to a Vocab F&M Table
    * Or they might require the creation of a more complicated F&M Table
* Question: for the document versions of these tables, would it be helpful if they all lived in the same Google Drive folder? Once Crystal understands how to identify them she's happy to move things around to make them more findable for everyone else.

## Wrap-Up (5)
### Backburner
### Action Items
* Crystal get in touch with Clair and add everyone to her repository
* Triplestore team meet again to talk about work plan (Crystal to schedule)