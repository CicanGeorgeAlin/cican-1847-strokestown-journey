# Compiled 1,490 List — Page Structure and Pilot Review

**Source:** National Famine Way, *Strokestown 1490 Famine Emigrant List*, credited to Professor Mark McGowan, University of Toronto.  
**URL:** https://nationalfamineway.ie/wp-content/uploads/2017/05/Strokestown1490FamineEmigrantList-1.pdf  
**PDF page count:** 3 (web PDF parser metadata)  
**Review date:** 27 December 2026  
**Status:** Text-layer/page-boundary review only. The PDF page images could not be rendered in the research viewer in this review. This is not a verified transcription.

## 1. Confirmed document structure

The web PDF parser identifies three pages. The extracted text contains a seven-column header:

1. Head of Family
2. Surname
3. No. in Family
4. BNA
5. County
6. USA
7. County

The extracted text starts with a set of family/destination entries on page 1, continues on page 2 and page 3, and then ends with additional notes or narrative fragments. The source credit names Professor Mark McGowan, University of Toronto.

## 2. Page-boundary and table-extraction defects

The text parser merges at least some adjacent rows at page breaks. Examples:

- Page 1 to page 2: the extracted line contains “Pat McNally 7 UC Glenelg/GreyJames Caraher 6 MA Essex”. The likely boundary between two rows is not represented as a clean line break in the text layer.
- Page 2 to page 3: the extracted line contains “John Dorsey 1 UC SydenhamBrian Connor 6 MO St.Louis”.
- Page 3 includes additional material after the main table, including a multi-line “Grandfather of Father Francis Duffy” note, a “burial” note, a “MarriageID” note, and the final Owen McCormick Jnr. entry split across lines.

These are extraction observations, not proof of errors in the original PDF table. The original page images must be inspected to establish the actual row and column boundaries.

## 3. Other data-quality flags

- The same displayed name can appear more than once, for example Margaret McGuire and Thomas Kelly. They must not be merged without independent identifiers and source evidence.
- Some rows have blank family-size or destination fields. Blank means not shown in this extracted field; it does not mean zero, unknown fate or no destination.
- Some county/place text is run together or contains apparent typographical/OCR errors, e.g. “QuebecCity”, “Northumberalnd”, “Lasallle”, “Cape Girardeu”, “Plymton/Lambtom”, “Dumfires”, “Fullrton” and “EastGwilll”. Preserve the raw string and separately record a proposed reading only after image review.
- Abbreviations such as LC, UC, LA, MA, OH, NY, PA, NJ, WI, MO and “uc” are not expanded in this audit. They require a documented legend or source-specific explanation.
- Extra annotations such as “murder”, “burial” and “MarriageID” appear in the extracted text. Do not treat them as table columns or as proven events until their position and context are checked visually and independently sourced.
- The “No. in Family” heading is a source field; it should not automatically be interpreted as a complete list of named household members or proof of biological relationships.

## 4. Safe pilot transcription decision

A structured pilot can be designed, but **no individual rows are approved as verified records yet** because the PDF images could not be inspected in this review.

For each pilot row, retain:
- source_id = SRC-009
- PDF page number (1-based)
- visible table row number, assigned only after visual inspection
- raw extracted text (diagnostic only)
- manual image transcription (blank until checked)
- reviewer and second-reviewer status
- unresolved characters and column ambiguity
- rights and publication status

## 5. Required next action

Obtain the PDF through an accessible page-image route or request a copy from the source/credited research team. Then inspect all three pages at readable resolution. Begin with the two page-boundary transitions and the final notes, since these are where the text layer demonstrably loses structure.

Do not use OCR-derived text as the public dataset. Do not publish a searchable derivative of the list until permissions and provenance are clear.

## Audit conclusion

The PDF is confirmed as a three-page compiled research list. Its extracted text contains row-merging at page boundaries and ambiguous appended notes. It is suitable as a discovery aid, but the project has not yet verified a single person-level entry from its page images. The original archival handwritten list remains a distinct source and must be traced separately.
