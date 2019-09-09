**IED Module 13**
**Names, Dates, People, and Places**

**Names:**
We will be encoding various types of names. 

For **person** names, we will use the <persName> element. A name encoded in this fashion may either be full or partial, but one must be sure that a partial name is meant as a person’s name, and not as a reference to something else. We will not be encoding titles such as Mr., Mrs., or Dr. We will not be encoding God as a <persName>, but rather, as a

On page 0213: Mr. <persName>Vickers</persName>
On page 0041: <persName>William Townsend</persName>

For **organization** names, we will use the <orgName> element. Some organizations Townsend talks about he may not name specifically for a bit--the most obvious example of this is the union he talks about throughout his journal. This will still be encoded as an <orgName>, despite lacking a formal name. If we want to get more specific, we may consider using the @type attribute to sort the kinds of organizations we come across, but for now, we will not use this.

On page 0337: <orgName>Sheffield School Board</orgName>
On page 0362: <orgName>Masters Union</orgName>

For **place** names, we will use the <placeName> element. A place is any named location. We are not going to worry about relative locations for the time being. There are some places that we may be able to categorize further, such as addresses--in this case, you should use an <address> tag within the <placeName> tag, especially if the address is only part of the place’s name.

On page 0051: <placeName>Birmingham</placeName>
On page 0039: <placeName><address>Surrey St</address><placeName>

Note that some names may overlap--an organization may contain a person’s name, for example. We will encode both names accordingly.

On page 0051: <orgName><persName>Thomas Firth</persName> & Sons</orgName>
On page 0050: <orgName><placeName>Sheffield</placeName> Corporation Water Depart</orgName>

Finally, if we come across something we know is a name, but are unsure of what type of name, we will use the <name> element. 

**Dates:**
We will only be encoding dates when time is explicitly mentioned. We are not going to worry, at the moment, about the context of a date. We will encode dates that contain a day, month, year, or some combination of the three.

On page 0049: <date when=”1902-12-29”>Dec 29/1902</date>
On page 0054: <date when=”1891-6”>June 1891</date>
On page 0049: <date when=”1909”>1909</date>

**People + Places:**
If we decide we want to link out any encoded names, places, or organizations to a larger list document, there are tags we can use to provide information about these things within the list document itself. However, those tags are irrelevant here, as we are not aiming to do that within the manuscript itself. Module 13 is the place we want to go for further information if this is something we decide to implement in the future, though. Implementation and connection with this database could be achieved through use of the @ref attribute, which is usable for all types of names.
