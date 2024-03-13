# Transform Guidance

This page contains information on the organization of the transform code and its files as well as guidance for handling specific conditions. 

For these conditions, this page may indicate that a field within the transform code can act as an example and contains comments to show why it is coded a specific way. 

## Organization
The transform code is divided into three layers. m2r.xsl contains templates which process the file that contains the MARC records and then each individual record. Templates for processing individual fields are split by field number into files 0xx.xsl, 1xx.xsl, 2xx.xsl etc. Each of these files has an associated file that ends in -named.xsl. These contain named templates that process the field or its subfield under specific circumstances. 

### m2r.xsl
- Template 0
    - match /
    - admin info only
    - apply templates: marc:collection
- Template 1
    - match marc:collection
    - create output root rdf:RDF with namespaces
    - apply templates: marc:record
- Template 2
    - match marc:record
    - create rdf:Description nodes for each RDA entity
    - Assign IRIs for each entity
    - Apply templates: * with mode for each entity
    - Create relationships between entities
 
### 0xx.xsl, 1xx.xsl, 2xx.xsl, etc.

Each template within these files match on a specific field in a specific mode. Each mode determines where the resulting RDA properties appear within the output. The "wor", "exp", and "man" modes mean that those properties will appear within the rdf:Description for that entity. The "ite" mode will create a new rdf:Description for that item described in that field. 

### xxx-named.xsl files

The named files contain templates that are called from within the specific field match templates. 
These templates are named following a specific pattern:

FXXX-XX-XXXXX

- Each starts with F + field number e.g. F336
- The next characters are for the indicators. If the template is only called for a specific indicator value, specify that here. 
    - *e.g. F561-0x is called when the 1st indicator is 0.*

- The last characters indicate specific subfields. 
    - *F526-xx-iabcdz5 indicates that this template handles the listed subfields and that they are concatenated into one RDA property*
    - *F264-x3-a_b_c indicates that this template handles the listed subfields but each subfield maps to a separate RDA property*

- Some template names may end in '-iri' or '-string', indicating how the data is being handled. 

These naming conventions do not account for all possible cases that may be encountered, but are intended to act as guidelines so that the purpose of a template can be more easily understood by anyone looking at the code. 


### getmarc.xsl and appendLabels.xsl

These two files are used to make testing and viewing transform output easier by adding comments to the output which show the MARC input and the RDA property labels.

getmarc.xsl is called within each field template, while appendLabels.xsl can be run on the initial transform output to produce a second output that includes RDA property labels. 

## Generating IRIs

### Works, Expressions, Manifestations

At this stage, while we are doing testing, the base IRI we are using is "http://fakeIRI2.edu/". For each MARC record, an IRI for the associated Work, Expression, and Manifestation is generated in m2r.xsl by concatenating this base IRI, the record's control number, and 'wor', 'exp', or 'man'. 

`<xsl:variable name="baseIRI" select="concat($base, marc:controlfield[@tag = '001'])"/>`

`<rdf:Description rdf:about="{concat($baseIRI,'wor')}">`

### Items

In order to ensure a unique IRI is generated for each item, the IRI is generated using the base + control number + 'ite' + an ID generated using xsl's `generate-id()`. 

This is a [unique id generated to describe the current node being processed](https://www.w3schools.com/xml/func_generateid.asp). It will be the same value for that node the entire transformation, but is not guaranteed to be the same value when the transformation is run again.

`<xsl:variable name="genID" select="generate-id()"/>`

`<rdf:Description rdf:about="{concat($baseIRI,'ite',$genID)}">`

The item IRI is generated within the template for the field that identifies this item, so `generate-id()` is generating an ID for the that specific instance of that field within the input MARC record. 


## Metadata Works - see 583, 526

Metadata Works are created for private fields and nonpublic notes.

**For Items:**
Both the Item's rdf:Description and the Metadata Work's rdf:Description are generated within the field match template and named templates. **See 583 for an example**. 

**For Works, Expressions, and Manifestations:** 
Because the field template is called within the rdf:Description for the entity, the field match template needs to be called twice, once with the mode for that entity and once with `mode="metaWor"` to create the rdf:Description for the Metadata Work. **See 526 for an example**. 

### Metadata Work IRIs

Metadata works also need to have unique IRIs. 

We can't simply use `generate-id()` because even a single field (and thus a single node) may map to multiple metadata works. 

The other challenge is that the same IRI needs to be generated from multiple templates, because the metadata work is described both within the associated WEMI rdf:Description and within its own rdf:Description. 

To ensure that 1) Each metadata work has a unique IRI and 2) This IRI can be repeatedly generated from within different templates, metadata work IRIs are generated using `position()`. 

This function [returns the position of the node within the current context](https://www.oreilly.com/library/view/xslt/0596000537/re59.html). This means that when iterating through a marc:record, each marc:field will have its own position (1, 2, 3, etc.), and when iterating through a marc:field, each marc:subfield will also have its own position within the marc:field context (also 1, 2, 3, etc.). 

For Metadata Works describing Items, the IRI is generated using "http://marc2rda.edu/fake/MetaWor/" + [item's $genID] + `position()`. This `position()` is the marc:field position if the entire field is private, or the marc:subfield position if it is a specific subfield that is private. **See 583 for an example**.

For Metadata Works describing Works, Expressions, and Manifestations, the IRI is generated using "http://marc2rda.edu/fake/MetaWor/" + [marc:field`position()`] if the entire field is private, and 'http://marc2rda.edu/fake/MetaWor/' + [marc:field `position()`] + [marc:subfield `position()`] if the marc:subfield is private.  **See 526 for an example**.

## $6, 880, and item templates - see 561 

For each field template, there are three possible matches: 
-	The original field
-	A linked 880 field with a matching occurrence number
-	An unlinked 880 field with a 00 occurrence number 

Currently, we mint a new item for each field that indicates the existence of an item in order to prevent wrongly assuming two items are the same ([Decision I.C.1](https://github.com/uwlib-cams/MARC2RDA/wiki/Decisions-Index#ic1-rdamp30103-has-exemplar-of-manifestation)). 

For fields that indicate the existence of an item that also have a $6 subfield, we know that the associated 880 field is referring to the same object as the original field. 

Therefore, each item template for a field should match on the field, as well as any 880s with a $6 value of [field]-00. Then, if the field has a $6, match to the associated 880 field *within the template* using the occurrence number, and perform the same mapping within the template so that this field is linked to the same item. **See 526 for an example**.  