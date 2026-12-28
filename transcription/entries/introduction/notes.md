# Notes: Introduction (printed pages 1-2, PDF 21-22)

## What was done
Both pages were transcribed whole. All the prose and mathematics was read on 300-dpi zooms (in `zoom/`), with the OCR text beside the zooms. `./scan validate` is clean, and every `xref` has its target. No HTML or PDF was built.

## Could not settle
Nothing in the text.

## Looks wrong in the original
Nothing.

## Judgments to check
- PDF 21: the book title printed above "Introduction" is left out of the text, since the book element carries the book title; a comment records the omission.
- PDF 22: the run-in head "Definitions." (plural) is one `definition` block holding four paragraphs, from "A modular system will be called a module" to "where X_1, X_2, ..., X_k are polynomials". PreTeXt prints the singular "Definition". The page does not mark where the definitions end; the italic theorem that follows was taken as the end.
- PDF 21: the block "Definition." holds only the first paragraph. "Hence if F_1, F_2, ..., F_k belong ..." is taken as a consequence, outside the block.
- PDF 22: "Every module of polynomials has a basis ..." is a `theorem` with no title, though the page prints no heading. The words "(Hilbert's theorem, § 37)", upright on the page, are kept inside the statement, so the PDF will set the words in italic.
- PDF 22: the defined terms *module*, *member* and *basis* are `em`, by the rule that italic words are `em`; `term` would be the other choice.
- PDF 21, 22: the footnote marks are asterisks on the page; PreTeXt numbers the footnotes.
- PDF 21: in the first footnote, "Note at the end" is linked to the entry `note-ideals`.
- PDF 21: the coefficient in "aF, where a is a quantity" is read as italic Latin *a*.

## Faint or broken marks (reading certain)
- PDF 22: the first F_1 in the sentence defining a basis has a broken F; a comment in the source records the broken letter.
- PDF 22: specks before "A basis", under "Algebra" and between "including" and "a" are dirt, not punctuation, and are left out.

## References left as comments
- PDF 22: "§ 37" (ch3, § 37) and "(Sa)" (references, Salmon). Neither entry was transcribed when this entry was written.

## Renumbered divisions
- Introduction: the original prints no number. As the first `chapter` of the book, the Introduction (`introduction`) will probably be numbered Chapter 1, which would move Sections I to IV (`ch1` to `ch4`) to Chapters 2 to 5. The reviewer may want to settle this for the whole book, since the original cites its Sections by Roman numeral.

## Conventions to add
- Dots in sums and in chains of equalities are on the baseline: write `\ldots`, not `\cdots` (PDF 21, 22).
- Italic defined terms: `em` (or `term`, if the reviewer prefers; one choice for the whole book).
