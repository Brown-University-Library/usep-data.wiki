Each USEP inscription has a unique identifier. These may be used to cite a USEP inscription, to find it on the web and also are used extensively by the applications that generate and run the USEP website. It is very important that the USEP ID number be properly formed, consistent and also that it matches the name of the file. 

The USEP number is made up of three elements: 1) the USEP collection code, 2) the language indicator, and 3) the inventory or accession number of the inscription in its collection. The three elements are listed in order and are separated by dots.

1. USEP collection code: normally encoders will not create USEP codes but will use existing codes or, in the case of new collections, will be given new collection codes by the USEP Director or Project Manager. Please do not try to form your own collection code. 
_Note_: USEP collection codes are constructed on the same principle as URL addresses, listing locator elements in descending order of specificity, separated by dots: 
    * U.S. Postal code state abbreviation
    * City or town name, normally abbreviated as follows: if the settlement has a single name, a 3-5-letter abbreviation of the name (e.g. Bos = Boston, Princ = Princeton); if it has a two (or more) word name, a 2 or 3-letter acronym/abbreviation (e.g. NY = New York, SF = San Francisco, SL = St. Louis, MS = Mississippi State) [S = San, Saint].
    * Institution that holds the inscription, normally abbreviated on the same principles as the city name
    * Repository name (where relevant, in the case of institutions holding more than one collection), abbreviated
2. Language code: an abbreviated indication of the language (as opposed to the script) of the text, in most cases either “G” for “Greek” or “L” for “Latin”. In the case of bi- or tri-lingual texts, list the relevant language codes in order of presumed priority (e.g. “GL” or “LG”, depending upon context: see further below under “Summary”)
    * Note that the language as it appears in Author Mode is not the same as the information that is actually entered into the EpiDoc file in Text Mode. The Author Mode value is intended to be clear to the person entering or reading the inscription. The code that is entered into the EpiDoc file is a universally recognized 3 letter language code which is described in more detail below under “Summary > Language”.

3. Accession number: the inventory or accession number of the inscribed object in its collection, normally indicated by a combination of letters and numbers separated by punctuation. 
    * Collection accession numbers are unpredictable, and can contain spaces, ampersands (&), plus signs (+), hashes (#) and other characters that may cause difficulties either when they appear in a URL or to the applications that generate the USEP website. There are therefore two forms of the USEP id. One, which we refer to as the standard, or human readable, form contains the accession number as it appears in the museum or collection, including these special symbols, if they are used. The other, which we refer to as the “clean id” has some standard substitutions for the troublesome characters. The name of the file should match the clean id. 
List substitutions here, with examples (COMING SOON).
    * If the holding institution or collection does not use accession or inventory numbers, we assign a USEP registration number, which indicates the date at which the item is first registered at USEP: first, by a two-digit indication of the year, then a two digit indication of the month (01-12), then the sequence of numeration within that month. These USEP assigned registration numbers are distinguished as a class in our USEP records. Standard or human readable IDs place the symbol # preceding the date; the clean ID substitutes the string “tmp” in place of  #. In some cases, the home collection is content to use our USEP registration numbers as identifiers, in which case the “temporary” designations (“tmp” and “#”) are omitted.  Effectively, in these cases, the USEP no. becomes the object’s ID no. for further referencing (e.g. in Trismegistos)
    * USEP aims to include inscribed materials of the ancient Mediterranean that date between roughly 800 BCE and 700 CE (the approximate covered by the two standard corpora, IG and CIL). If there is reason to think that either the inscribed object or the inscription itself did not originate in this period, the three-letter abbreviation “mdn” (for “modern”), preceded by a dash, is added as a “suffix” (appended at the end) of the USEP no. to indicate that some part of the identified object did not originate in the classical world. In these instances, the shorthand designation “-mdn” simply flags an inscribed object as belonging to a large miscellaneous category of “not ancient”.  In some cases the object is genuine but an inscription intended to be classical in form was added in modern times (ca. 1000 to present); in others a genuine inscription from antiquity is copied directly (often by plaster cast); in others a made-up inscription is carved (or otherwise inscribed) onto a modern object; etc. All these cases would be marked “-mdn”.

N.B. For every entry designated “-mdn”, indicate briefly in the Commentary section the reason for the designation by identifying the nature of the “modernity”. E.g. “plaster cast”; “modern text carved onto an ancient ash urn; text combines two known inscriptions”; “letters cut by machine tool”; “garbled epitaph with implausible names”; “copy of CIL 6.3276 in the Vatican Museums, Rome”; etc.


Examples

* `NJ.Princ.PU.AM.G.2003-96`  A Greek inscription in the Princeton University Art Museum, Princeton, New Jersey 
* `VA.GladeSpring.PHHS.L.02-mdn`  A modern copy of an ancient inscription (plaster cast) at Patrick Henry High School in Glade Spring, Virginia
* `NY.NY.MMA.E.22.139.61`  An Etruscan inscription in the Metropolitan Museum of Art in New York City, New York

The USEP ID appears in three places:
1. TITLE (`fileDesc/titleStmt/title`): Put in the USEP number
1. CLEAN ID (`fileDesc/publicationStmt/idno`): Enter the ID number again, but if there is a difference between the standard and the clean IDs, use the clean ID.
1. You will have to add the ID one more time, this time in Text Mode. 
    1.Switch to Text Mode. You will see the following XML code:`<publicationStmt>
	<authority>Brown University</authority>
	<idno type="USEpigraphy"
	 xml:id="NJ.Princ.PU.AM.L.y1985-34">Repeat USEP ID</idno>
</publicationStmt>`
    1. Replace the text “`Repeat USEP ID`”, with the standard ID number (you can just copy and paste).
    1. You can now switch back to Author Mode

4. ID INFORMATION (`fileDesc/sourceDesc/msDesc/msIdentifier`): Break out the same information contained in the ID and enter into the individual element contents: state abbreviation, city abbreviation, institution abbreviation, repository abbreviation (when needed), accession number. Every ID includes an institution element. It is only the repository information that is optional.