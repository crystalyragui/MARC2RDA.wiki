# I. Documentation
## I.A. Spreadsheet
I.A.1. "Delete" status: Reasons for not mapping a row/justifications for recording "Delete" should go in "Notes--Uncategorized" column, not in "Justification for Mapping" column. _2022-03-23_ <br>
I.A.2. Add transformation notes whenever possible. _2022-03-23_ <br>
I.A.3. If we decide to exclude a MARC field/subfield, recording "not mapped", we ought to provide a reason. In "Notes--Uncategorized" column. _2022-03-23_ <br>
### I.A.4. Syntax
I.A.4.a. Multiple values for the same MARC subfield condition with OR relationships should be recorded in the same cell, with | as delimiter. _2022-02-23_  <br>
I.A.4.b. Independent conditions get separate rows in the spreadsheet. Layered conditions are in multiple columns of the same row. _2022-01-06_ <br>
I.A.4.c. Punctuation differences in label values for conditions should be ignored/treated as the same. For instance, “Based on (work)” and “Based on work” should be treated as the same string. _2022-02-23_ <br>
## I.B. Versioning
I.B.1. We will rely on GitHub’s versioning control, and refrain from adding new columns/notes to record different iterations of the mapping spreadsheets over time. _2022-02-16_ <br>
## I.C. LRM/RDA/RDF Data Structure
I.C.1. Intermediate blank nodes and resources are never implied in this mapping. The assumption is that values are values for the RDA properties given. If otherwise, a transformation note is required. <br>
# II. Mappings
## II.A. Redundancy
II.A.1. Write as few conditions as possible. <br>
II.A.2. Map the redundant data, push any duplicate triple issues downstream. _2022-01-26_ <br>
## II.B. 500 Notes
II.B.1. We will map as ["has note on manifestation"](http://rdaregistry.info/Elements/m/P30137) for now, with status "?". Revisit later. _2022-03-23_ <br>
## II.C. $0
II.C.1. When $2 contains “rda”, and a URI is in $0, we will treat URI as if it were a RWO in $1, making them direct values of properties rather than identifiers for authorities. _2022-03-16_ <br>
II.C.2. When $2 does not contain “rda”, and both $0 and $1 exist, we map like this: [Entity] [property] [$1 value]. [$1 value] [is RDA entity(or whichever appropriate class) described by metadata work] [$0 value]. _2022-03-16_ <br>
## II.D. Control Fields
II.D.1. Unknown/Other as values: Will not be mapped/recorded. We only want to include "valuable values". _2022-02-02_ <br>
# III. Workflow
## III.A GitHub
II.A.1. Push changes directly to Master branch. We're not utilizing pull requests. _2022-01-26_ <br>


