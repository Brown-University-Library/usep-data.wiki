# Encoding Directions

To include information about the provenance of an object, click the “Insert subsequent location” button. Wherever possible, add further information on where, when, and for how long the inscription was moved from its place of origin. Pressing the button will introduce a `<provenance>` element in the XML. Because provenance information contains markup for names and places within it, it is easier to edit this section in Text Mode; see below for examples. 

If details about place and date of finding or subsequent observation and recording are known, record each observation as a separate event in space and time, each in a separate `<provenance>` element inside the `<history>` section. The `@type` attribute is used with the following standard values to distinguish the major types of events. The different `@type` attributes are listed below: 

| Markup | Use |
| --- | --- |
| `<provenance type="found">` | encodes information about the first appearance, or key re-appearance, of the text-bearing object in modern times |
| `<provenance type="observed">` | encodes information about subsequent modern observations |
| `<provenance type="not-observed">` | encodes information about a specific, unsuccessful attempt to locate an object in a presumed or previously recorded location |
| `<provenance type="transferred">` | encodes information about documentable modern relocations of the text-bearing object |

If more information is known, each @type element can have its own @subtype attribute. Here is a list of @subtypes as suggested in the EpiDoc guidelines: 
* standard values for subtype on <provenance type="found">
    * "discovered"
    * "rediscovered"
    * "first-recorded"
* standard values for subtype on <provenance type="observed">
    * "seen"
    * "recorded"
    * "reported"
* standard values for subtype on <provenance type="transferred">
    * "moved"
    * "sold"
    * "given"
    * "loaned"
    * "purchased"
    * "acquired"
    * "donated"

If there is no information, use “unknown”

Persons (`<persName>`) and organizations (`<orgName>`) should have a `@role` attribute to indicate their agency. Values for role are: 
* buyer
* seller
* donor
* recipient
* lender
* funder

## Examples

To document the original findspot, code as follows:

``<history>
	<provenance type="found">
		<p>In a vineyard outside <placeName>Rome</placeName> in 
		<date when="1975">1975</date></p>
	</provenance>
</history>``

To document a transfer to a museum, the “transferred” type should be used:

``<history>
	<provenance type="found" >
		<p>In a vineyard outside <placeName>Rome</placeName> in 
		<date when="1975">1975</date></p>
	</provenance>
	<provenance type="transferred" >
		<p>Acquired by the <orgName>Yale 
		Art Museum</orgName> in <date when="2011">2011</date></p>
	</provenance>
</history>``

If additional details about museum acquisitions are known, a combination of type + subtype can specify or further define the nature of the event. For example, it is possible to include that the object was `<provenance type="transferred" subtype="acquired">`:

``<history>
<provenance type="found" >
<p>Found in a vineyard outside<placeName>Rome</placeName> in <date when="1975">1975</date></p>
</provenance>
<provenance type="transferred" subtype="acquired"> 
<p>Acquired by the <orgName role=”recipient”>Yale Art Museum</orgName> through <persName role=”donor”>Dell’s</persName> family donation in <date when="2011">2011</date></p>
</provenance>
</history>``

``<history>
	<provenance type="found">
		<p>In a vineyard outside <placeName>Rome</placeName> in 
		<date when="1975">1975</date></p>
	</provenance>
	<provenance type="transferred" when="2011">
		<p>Acquired by the <orgName role="acquirer">Yale 
		Art Museum</orgName> through <persName role="donor">Dell</persName> 
		family’s donation in <date>2011</date></p>
	</provenance>
</history>``

If detailed historical, dating and provenance information is not known, a general description of the history of the object may be given in a `<p>` element:

``<history>
	<provenance>
		 <p> The stone might have been in Lee’s collection; however, it did not reach the antiquities’ market </p>
	</provenance>
</history>``

