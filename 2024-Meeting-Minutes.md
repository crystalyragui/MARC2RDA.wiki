# January 10, 2024
**[See time zone conversion](https://www.timeanddate.com/worldclock/converter.html?iso=20240103T160000&p1=234&p2=25&p3=304&p4=26&p5=264)**<br>
**[Meeting norms](https://docs.google.com/document/d/1-KwvzpxD5jumzs93a7UpsfC-qQOjc1qTbulgUnffirc/edit?usp=sharing)**<br>
**Present:** <br>
**Notes:** <br>
**Time:** <br>
## Announcements
## Project Milestones and Timeline
### Aggregates
### BSR/CSR
### Transformation
### Timelines
## 700 field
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

