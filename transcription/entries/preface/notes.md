# Notes: Preface

## What was done

- The whole preface (printed pages v-vi, PDF 11-12) is transcribed in `source/entries/preface.ptx`: four paragraphs and the signature. Every line was read on 300-dpi zooms, with the OCR text beside the zooms.
- OCR errors corrected from the image: "Kénig" is "König" (three times, PDF 11); "$§ 50—53 and $79" is "§§ 50—53 and § 79" (PDF 11); "F. §. MACAULAY" is "F. S. MACAULAY" and "Lonpon" is "London" (PDF 12).
- "accept-/ance" (PDF 12), divided at a line end, is written "acceptance".
- Displays: none on either page, none in the file. No figures, no footnotes, no macros added.
- `./scan validate`: clean, and every reference has its target. HTML and PDF were not built.

## Could not settle

Nothing.

## Looks wrong in the original

Nothing.

## Judgments for the reviewer

- PDF 11, "(p. xiii)": linked to the whole List of References (`references`), whose first page is p. xiii. The preface may mean the entries (K) König and (Kr) Kronecker on p. xiii in particular; the List of References was still a placeholder, so no narrower target existed.
- PDF 11, "§§ 50—53" and "§ 79": chapters 3 and 4 were still placeholders, so the printed text stands with `XREF` comments. The survey puts §§ 50-53 in `ch3` and § 79 in `ch4`.
- PDF 11, "§§ 50—53": the dash is printed long, and is written `<mdash/>`.
- PDF 11, "Section I" to "Section IV": each is an `xref` with the printed words as custom text, because PreTeXt would call the target "Chapter 1" and so on.
- PDF 12, signature: marked up as `attribution`, three lines in the printed order (name, place, date). The page sets the name in capitals at the right, and the place (small capitals) and date at the left; the capitals and the positions are treated as typography. "June" is italic on the page and is `em`.
- PDF 11 and 12, specks: small dots under "a" in "in a parallel", after "Dedekind's", over "results", above "be" in "will be discovered", under "discovered", and around the date are marks on the paper, not punctuation, and are left out.

## Renumbered divisions

None in this entry.

## Conventions to add

- Dash in a range of articles ("§§ 50—53"): printed long; written `<mdash/>` here.
- References to the book's Sections I-IV: `<xref ref="chN" text="custom">Section N</xref>` with the printed Roman numeral.
