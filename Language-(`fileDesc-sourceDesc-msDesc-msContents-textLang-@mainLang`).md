Identify the main (often sole) language of the text of the inscription. If the text is written in more than one language, indicate the secondary language using the second pull-down menu. If there are more than two languages in the inscription, you will have to add them in Text Mode. You may have multiple, space-separated values in the `@otherLangs` attribute. Wherever possible, language codes in the metadata fields should use the closest relevant  [ISO 639 language code](https://iso639-3.sil.org/code_tables/639/data). “`und” (undetermined) is used to indicate an unknown language.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-874bc333-7fff-72a1-0428-befb9237fb9f"><div dir="ltr" style="margin-left:56.25pt;" align="left">
language | USEP code | ISO code
-- | -- | --

Latin | L | lat
Etruscan | E | ett
Aramaic (all forms of ancient Aramaic) | A | arc
Hebrew (Ancient) | H | hbo
Punic (use code for Phoenecian) | P | phn
Raetic | R | xrr
Eteo-Cypriot | C | ecy
Unknown Language (Undetermined) |   | und
No linguistic content | X | zxx

</div><br /></b><!--EndFragment-->
</body>
</html>

* The language of an inscription is independent of and sometimes different from the script in which the text is written. For example, the USEP inventory includes Latin texts written in Greek script (lettering) and Greek texts written in Latin script. To indicate that an inscription is written in a script other than the one usually associated with a language, use the [ISO 15924 script codes](https://www.unicode.org/iso15924/iso15924-en.html). Thus, for example, an inscription that is in Greek but written in Latin characters would be marked as `@mainLang="grc-Latn"` where `"grc"` indicates Ancient Greek, and `"Latn"` indicates the Latin script. Similarly, `@mainLang="lat-Grek"`. Note that the language and script codes are case sensitive. 

* In bilingual texts, the primary language is the one inscribed first on the object, if that can be determined, or (if not) the predominant language used in the area in which the inscription is thought to have originated (normally Greek if in the eastern Mediterranean, Latin if in the west).






































