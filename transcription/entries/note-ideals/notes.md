# Notes: Note on the Theory of Ideals (printed pages 101-112, PDF 121-132)

## What was done
The whole Note was transcribed. Prose and mathematics were read on 300-dpi zooms covering the text of every page (the zooms are in `zoom/`), with zooms at about 600 dpi for doubtful letters, primes and subscripts, and one at 1200 dpi. The prose was taken from the OCR text and corrected against the zooms. The file has 24 displays, the number counted on the pages (page by page in `manifest.md`). `./scan validate` is clean and every `xref` has its target. No HTML or PDF was built, so nothing has been seen rendered.

## Could not settle
Nothing.

## Looks wrong in the original (kept as printed, each with a comment in the source)
- PDF 131, display after "Multiplying by α_u, and putting F_i = Dφ_i": the left side ends in φ_k u^l. The exponent is clearly l at 600 dpi. The norm of α_u ends in F_k u^k, so φ_k u^k is meant.
- PDF 125, first paragraph: "Moreover z is whole relatively to x_1, ..., x_r". The letter z is the unknown of the equation on PDF 124; the function being defined is α, so α is probably meant.

## Faint or broken marks
- PDF 125, first paragraph: in "x_{r+1}, ..., x_n" the plus sign has lost nearly all of its upright stroke and looks like a short minus. At 1200 dpi a trace of the upright remains above the bar, and the sense requires r + 1. Written r + 1, with a comment.
- PDF 124: a speck makes one "H.C.F." look like "H.C.F:". Written with a full stop, with a comment.
- PDF 125: the first letter of the page, α, is broken. The reading is certain.
- PDF 121, 125, 131: several brackets, commas and solidi are worn (for example "(D)", "Ω(α)", "ε_u'/ε_u"). The readings are certain and have no comment.

## Judgments to check
- α and a: told apart by shape on the zooms, using "a_0 α" (PDF 122) and "a_1 α_1 + a_2 α_2 + a_3 α_3" (PDF 125), where both letters are printed side by side. On PDF 125 the rational integer that multiplies and divides ("divided by a") is Latin a, as is the a of "aα_1". On PDF 132 the coefficients α'' are Greek.
- Seven italic statements that stand as sentences of their own are `theorem` blocks without a title: PDF 124 (two), 127, 128 (two), 132 (two). The first theorem of PDF 128 closes a paragraph in the original, and the first of PDF 132 opens one; each is split from the rest of its paragraph.
- The two theorems of PDF 132 begin "Hence" and "It follows that", as printed.
- Arguments that follow a theorem are ordinary paragraphs, since the original prints no "Proof".
- Italic statements inside a sentence are `em`: PDF 131 ("the only ideal in a given corpus ..."), PDF 132 ("any unmixed ideal of rank 1 is ...").
- Defined terms in running prose are `em`, with no `definition` block, since the original prints no heading "Definition".
- PDF 129, "Let M = ..., M' = ..., M'' = ..." and PDF 131, "Hence (β_{i0}, ...) ...": formulas on lines of their own, set as displays, with the opening word left in the paragraph.
- PDF 129, 131, 132: the last members of the bases are α'_{k'}, α''_{k''}, F'_{k'} and α'_{l'}, with a prime on the subscript as well. The small primes were read at 600 dpi on PDF 129 and for F'_{k'} on PDF 131, and at 300 dpi elsewhere.
- PDF 130: the first display is one `md` of three aligned lines, broken where the original breaks the line.
- PDF 123: the product sign has its limits above and below in the text line. Written `\prod_{i=0}^{m-1}` in the sentence, so the limits may be set at the side.
- PDF 121 and 129: the footnotes of five and two paragraphs are run together into one, since `fn` holds no paragraphs.
- PDF 127-128: the footnote † runs over the page; a comment marks the turn.
- PDF 121: "pp. 1, 2 above" is two links, to the definition of a modular system (page 1) and to the definition of a module (page 2).
- PDF 132: the degree-like ring after XIII is written as a raised circle, `\mathrm{XIII}^\circ`.
- PDF 132: the printer's imprint at the foot of the page belongs to the volume and is left out, with a comment.
- PDF 122: "co-efficients", broken at a line end, is written "coefficients", the form printed mid-line. "non-factorisable" keeps its hyphen, as it is printed mid-line.

## References left as comments
- (D), (DW), (K), (Kr): `references`.
- § 23 (PDF 126), § 47 (PDF 127), § 24 Ex. i (PDF 128): `ch3`.
- Statements XIII, p. 89 and XIII°, p. 92 (PDF 132): Kronecker's memoir, outside the book.

## Renumbered divisions
None.

## Conventions to add
- "norm" before a letter: `\norm`, a macro for `\operatorname{norm}` (PDF 123, 130, 131, 132). "Norm" at the start of a sentence is ordinary text (PDF 123).
- Primes with a primed subscript: `\alpha'_{k'}`, `F'_{k'}`; with a plain subscript: `\alpha_1'`, `F_i'` (PDF 129, 131).
- Equivalence ~: `\sim` (PDF 122, 124, 128, 131).
- "ith", "jth" with raised letters: `i^{\mathrm{th}}`, `j^{\mathrm{th}}` (PDF 128, 129).
- "G.C.M.", "L.C.M.", "H.C.F." in small capitals: plain capitals with full stops, as in ch1.
