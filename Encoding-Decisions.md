Date  
Time (don't need to use this tag)  
Names (reference the [[Regularizing|Regularizing Terms and Attributes]] page)  
Regularization (can a common person still read it without a \<reg> tag?  
Quotations (marking)  
Verses  
Using \<ab> over \<p>  
Text within quotations (is it dialogue, a verse; we don't care, just mark it as quoted)  
Don't mark quotations (") in the document, just mark it using @rend or @style, put in markup rather than in document  
Such as ALLCAPS, mark it in TEI, not in text  
Using @styles over @rend when possible for continuity over all documents, if any discrepancies then mark in project tab  
Marking hyphens (using TEI markup or putting it in the document)  
Shift in size shouldn't be invested in (?)  
Should flourished lettering be marked as such?
\<pb> marked physical page number, \<fw> marks the inked number on the page
* \<fw> has @type pageNum

DECISIONS TO MAKE: 
Naming of div (pg. 37 +)
How are we handling nesting of <div> and <pb> -- order? 
How are we indicating page number - image number and Townsend pgs? 
Include file name in header (image number) - can be stripped out later if too cumbersome
<pb> = physical page number (Townsend’s number?)
Do we care about these? - Do page beginnings matter? - for online display?
Where do we put this tag? 
<fw> = defines a running header which can include the in-text page number
<fw pageNum=”3/4”>¾</fw>


