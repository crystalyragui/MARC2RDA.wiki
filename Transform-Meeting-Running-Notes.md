2022-08-18
Present: Theo, Zhuo

Agenda and Notes
1. Review Zhuo's 030--Code--code vs. spreadsheet--issue tracking--can we run it?
2. $5--collection module-->assign to Zhuo?
<www.marc2rda.edu/ColWor/aealjj>  rdfs:type  rdac:Work ;
          hasMan  <www.marc2rda.edu/ColMan/aealjj> ;
          hasNameOrWhatever “Collection of [lookup label in "Organizations scheme in MADSRDF format serialized as XML."]”
          hasAgentEtc  <www.marc2rda.edu/agent/{gen-ID}>.
<www.marc2rda.edu/agent/{gen-ID}> properties  values ;
          hasAppellationEtc
<www.marc2rda.edu/Nomen/{gen-ID}> [info about Nomen] .
<www.marc2rda.edu/ColMan/aealjj> rdamd:hasAppellofMan “Collection of {aealjj-Label}” ;
          manOfWork  <www.marc2rda.edu/ColWor/{$5}>  .


2022-08-04
Present: Theo, Zhuo
Regrets: Benjamin

Agenda and Notes
1. Sita volunteered to help -- do we need help right now?
Not now; perhaps in time.
2. Approval of Workflow decisions
Note: there's a new category on the main project workboard: "Almost Done"
3. Anything on Zhuo's mind? It's good.
4. How can we record issues specific to the transform?
Create a new issue. 
Name the issue TXXX.
Apply 2 label: "XXX" and "Transform"
5. Theo introduced pipeline design
6. Review of this week's coding
    * 6a. Include discussion of $5
Concerning $5. We probably shouldn't mint IRIs for ALL 500 fields with a $5 for all institutions. Probably shouldn't mint IRIs for other institution's items. DEFINITELY should not assign the same IRI to different items.
