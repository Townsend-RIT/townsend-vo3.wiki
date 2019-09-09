**Certainty, Precision, and Responsibility**

Indicate certainty (or uncertainty) in the text with: 
* Note element with attribute @type of ‘certainty’
* Certainty element - record nature and degree of uncertainty 
  * Defined in this module
* Precision element - record accuracy of numerical value (like date or quantity)
  * Defined in this module 
* Alt element - use for linking and segmentation to provide alternative encodings for parts of text (described in 16.8) 
  * Only available with module for linking (16)

Methods of indicating responsibility for aspects of text: 
* TEI header: records who is responsible with respStmt element and more specific elements = author, sponsor, funder, principal (used within titleStmt, editionStmt, or revisionDesc elements) 
* Note element: can be used with attribute @resp or @responsibility 
* Respons element: can be used to record information about responsibility for individual tags in the text 
  * Use this when you need to convey fine-grained information on responsibility - like if you need to “distinguish between the individuals responsible for transcribing the content and those responsible for determining that a word or phrase constitutes a proper noun”

Precision and Certainty elements contain lots of options for exact description of your certainty of a decision - either accuracy of an encoding or the precision with which a value is specified 

**Elements in this module:**
* Certainty 
* Precision
* Respons 

**We do not need to use this module at this time**. If, in the future, we wish to encode specific responsibility information for values, we may choose to, but we would likely use the @resp or @responsibility attribute on elements, not the <respons> element itself. 
