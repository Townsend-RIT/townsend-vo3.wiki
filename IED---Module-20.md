**Non-hierarchical Structures**

XML is highly hierarchical, and the guidelines try to account for structures that exist within documents that surpass the rules. Examples of conflict: 
* Disparity between physical structure (volume, page, column, line) and linguistic structure (chapters, paragraphs, sentences)
* Between text’s metrical structure (arrangement in stanzas or lines) and rhetorical or linguistic structure (phrases, sentences, components of plays) 
* Between different analytical views or descriptions of a text

Methods for handling non-hierarchical information: 
* Redundant encoding of information in multiple forms 
* Use of empty elements to delimit boundaries of non-nesting structure
* Division of single non-nesting elements into segments that nest hierarchically, but also can be reconstituted across boundaries
* * 20.3: Fragmentation and Reconstitution of Virtual Elements
* * * Virtually combine elements that might be broken up by other pieces 
* * * Called ‘chaining’ (assign sequential, or sub-set XML:ids (s2a; s2b; s3a; s3b)) 
* * * * Or can use @part attribute described in 16.3 with value I (Initial), M (Medial), or F (Final)
* * * * Can use with <seg> so <seg part=“I”>text text</seg>
* * * Or use <join> element (in line and defined elsewhere (header?)
* * * * Define by using <join> with @result and @target, pointing to the XML:ids assigned to pieces you want to join
* ****Stand-off markup; annotating information by pointing at it, rather than putting XML tags in it

**This module contains no new elements**. The ideas may inform how we represent certain content in the manuscript, but I believe we do not need to include any of the ideas at this time. 
