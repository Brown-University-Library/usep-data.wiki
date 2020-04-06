## Summary

USEP is receiving renewed attention because the department has funded a graduate student proctor and an undergraduate encoder. Although most of their work is devoted to cleaning up old content and adding new inscriptions and images, this has resulted in weekly meetings, and a plan to resume work on the display and infrastructure. The proctorship will be an ongoing position. Work this semester will focus on data, mostly carried out by Gaia and Sophia, with Scott's assistance. Other areas that need attention are the search functionality, reviewing the Oxygen Author mode, updating the Epidoc XSL used for display, adding encoding documentation. John Bodel and Scott DiGiulio will be teaching the Roman epigraphy seminar at the American Academy in Rome (AAR) this summer so components relevant to that work need to be finished by end of May.

_People_
* John Bodel, Principal Investigator
* Scott DiGiulio, Project Manager: Approving data pull requests, XSLT
* Gaia Gianni, Graduate proctor: text encoding, documentation, proofreading
* Sophia Papandonatou, undergraduate encoder
* Elli Mylonas (consultation and some supervision, CSS, XSLT)
* volunteer contribution from Luther Karper (encoding, adding persName information)

_Repositories and Issues_
* Data Repository (and data issues): https://github.com/Brown-University-Library/usep-data
* Image Repository: https://github.com/Brown-University-Library/usep-images
* Code Repository (and framework issues): https://github.com/Brown-University-Library/usepweb_project

## Encoding and Schema
* Add new inscriptions (GG, SP)
* Add transcriptions to "metadata only" inscriptions  (GG, SP)
* Encode names (GG, SP, LK)
* Redo Bibliography data structure (EM, SJD to begin with) (EM, SJD about 20+ hours, BD may only be 5 hours)
    This is a big project, and may not happen until the summer. 
    * **DONE** We have to explore the best way to handle bibliography, either in Zotero, or, more likely, in TEI `<bibl>s` so that it will continue to be a stand-alone data component. DECISION made to use TEI `<bibl>` elements.
    * Once the data structure is agreed upon, SJD/EM will have to transform the current bibliography into the new format. 
    * EM/SJD recode the inscription display XSLT to handle the new bibliography
    * Work with Birkin or a student to recode the bibliographic handling on the citations page. This may not be so compliated, as it's handled by an XSL stylesheet that is managed by SJD and EM. 
* Make the new interface live. see issue https://github.com/Brown-University-Library/usepweb_project/issues/49 . We did the first pass on this. Need to work on the formatting of individual inscription pages before it can go live. Main page and collection pages require some very small changes (mixed case from all upper case names). Probably about 10-15 hours, but it's not a high priority.
* Improve encoding and code for displaying modern copies or fakes [EM, SJD about 4 hours)
* Add `<div type="translation"> to all inscriptions that don't have one. Issue https://github.com/Brown-University-Library/usepweb_project/issues/122 (EM 5 hours)
* Fix encoding for letter height in older inscriptions issue https://github.com/Brown-University-Library/usepweb_project/issues/136 (SJD mainly, some EM)


## Oxygen Author Mode (EM, about 20 hours)
* Add new encoding features for provenance (etc.)
* Improve the proofreading view
* Fix existing bugs, primarily with 2nd order controlled vocabularies  
* Add Schematron rules 

## Display and Framework
* Mostly make changes requested by John Bodel to inscription display page (in issues) (IN PROGRESS)
* Update and test latest Epidoc stylesheets (EM, SJD) (10 hours)
* Add metadata capabilities for more languages - Etruscan, Rhetic (will require modifications in Oxygen, inscription display and perhaps framework) (EM, SJD, maybe BD)
* Make search page work (BD, EM, SJD) 
    This is a largish and important component that should have priority. The search page has never worked correctly. This requires effort from Birkin, possibly with EM to make adjustments to the Solr scripts and fields. A student could be part of this effort, working under BD's supervision.

## Encoding Documentation (GG, some contributions from SJD, EM)
* Create USEP encoding doc based on any older information we have. 
* Link to Epidoc Guidelines and USEP examples. 
* Review in the summer (EM, SJD - 20 hours)


