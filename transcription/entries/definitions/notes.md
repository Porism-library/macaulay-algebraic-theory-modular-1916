# Notes: Definitions (printed pages xi-xii, PDF 17-18)

## What was done

- The list is one `tabular` of three columns, with a heading row and 66 rows (32 from PDF 17,
  34 from PDF 18). Every row was read on zooms at 300 dpi, and the rows with worn superscripts
  or small capitals at 600 dpi.
- Each article number and page number was compared with the OCR text of the page it
  names (for the Introduction and Section I, with their finished files). All agree except the
  one under "Looks wrong in the original".
- Links: numbers that point into the Introduction and Section I are `xref`s, since those files
  are finished. Numbers that point into Sections II, III and IV carry `XREF` comments.
- `./scan validate`: clean, and every reference has its target. No HTML or PDF was built.

## Looks wrong in the original (kept as printed)

- PDF 18, "51. Basis consisting of the determinants of a matrix ... 52": the definition is in
  § 52, which begins at the foot of page 52 (PDF 72, zoom `p72-art-52.png`). The article number
  should be 52. The printed 51 is kept with an "As printed" comment, and the `XREF`
  comments of both numbers in the row name § 52.

## Judgments to check

- PDF 17-18: one table instead of two. Page xii prints the column heads "ART." and "PAGE"
  again; the second pair is treated as a running head and recorded in a comment.
- PDF 17-18: the dotted leaders are left out, and the column heads, in small capitals in the
  print, are written "Art." and "Page".
- PDF 17-18: the table is a bare `tabular` with `break="yes"`, so it has no caption or number
  that the original lacks. A reviewer should look at the page break in the built PDF.
- PDF 17, "Reduced polynomial" (page 7), "Extraneous factor" and "Leading term of resultant"
  (page 10), "Weight of a coefficient" and "Isobaric function" (page 11): the page numbers link
  to the whole article (§ 6, § 7, § 8), because the paragraphs in `ch1.ptx` that hold the
  definitions have no `xml:id`.
- PDF 17, "Modular system or module" (page 1) links to the definition of a modular system on
  page 1; the word "module" itself is defined on page 2.
- PDF 18, "77, 88. Perfect module ... 87": page 87 is in § 77. The second definition, in § 88,
  is on page 98, which the list does not give.

## Worn marks (no question for a person)

- PDF 17, "The u-resultant F_0^{(u)}": the superscript u is worn. Page 16 (PDF 36) has the
  same symbol, F_0^{(u)}, in the finished transcription of Section I.
- PDF 17, "Complete u-resolvent F_u": the subscript u is filled with ink; page 24 (PDF 44)
  defines the complete u-resolvent as F_u.

## Conventions to add

- G.C.M. and L.C.M., in small capitals in the print, are written as plain capitals, as
  `ch1.ptx` writes H.C.F.

## Renumbered divisions

None.
