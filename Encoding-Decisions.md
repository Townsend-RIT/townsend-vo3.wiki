**DECISIONS:**
* \<pb> remain on the same level as \<div>, not within
    * \<pb> = physical page number (Townsend’s number?)
    * \<fw> = defines a running header which can include the in-text page number
        * \<fw pageNum="3/4">¾\</fw>
* use \<ab> over \<p> as it's more flexible and contains less baggage
* \<pb> should be on same level as <div> for now
    * discussion to come about this
* verses should be marked as \<ab type="scripture">XXX\</ab>
* drawings on the page should be marked as \<figure> with a \<figDesc>
* tables used as examples should be marked with @type [example]
* don't mark quotations (") in the document, just mark it using @rend or @style, put in markup rather than in document  
* such as ALLCAPS, mark it in TEI, not in text  
* use @styles over @rend when possible for continuity over all documents and compatibility with CSS
    * mark any discrepancies then mark in project tab
* shifts in text size shouldn't be treated differently
* dates should be marked

***

**TO THINK ABOUT:**
* Names (reference the [[Regularizing|Regularizing Terms and Attributes]] page)  
* Regularization (can a common person still read it without a \<reg> tag?  
* Marking hyphens (using TEI markup or putting it in the document)  
* Should flourished lettering be marked as such?


