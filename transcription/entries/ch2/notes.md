# Notes: II. The Resolvent (printed pages 18-28, PDF 38-48)

## What was done
The entry was transcribed whole, §§ 13-22. Every page was read on 300-dpi zooms (in `zoom/`), with the OCR text beside the zooms, and doubtful letters were read at 600 dpi or more. `./scan validate` is clean, and every `xref` has its target. No HTML or PDF was built.

## Could not settle
Nothing in the text.

## Looks wrong in the original
No certain misprint. One sentence for the reviewer's attention:
- PDF 42, Example ii: "Kronecker (Kr, p. 31) says that the system of equations ... is irreducible in this case". The page clearly prints "irreducible" (the OCR reads "reducible"). "In this case" has two possible antecedents, the simple case and the mixed case. Kept as printed, with no comment in the source.

## Judgments to check
- **α or a.** PDF 43, Example iii: the roots, and the letter in the two products, are read as α. The glyph is upright and heavier, like the α on PDF 122, and unlike the slanted *a* of a_0, a_1, a_2 on PDF 42. The following are read as italic *a*: a_i in § 15 and x_i + a_i in Example i (PDF 41), the coefficients a_1, a_2 (PDF 42, 43, 44).
- **E or F.** PDF 46, footnote: the first barred capital is read as E, from the serif at the lower right, which the F's of the footnote on PDF 47 do not have. The subscripts are italic *t*, the superscripts *h*.
- **≡ and =.** §§ 14 and 15 (PDF 40) print ≡ in three places in the text and in the footnote, and = in the others. Each sign was read on a zoom and kept as printed, although the conventions file says that ≡ is used only with the Resultant.
- **Footnote on a display.** PDF 40: the mark stands at the end of the display "DF_i^(1) = 0 mod (F_1, ..., F_k),". A display can hold no footnote, so the note hangs on the word "and" before the display. A comment in the source records the move.
- **Footnote inside an italic sentence.** PDF 47: the sentence "Hence the whole coefficients* of the power products ..." is two `em` elements with the footnote between the two.
- **Theorems without a heading.** Seven italic statements standing as paragraphs of their own are `theorem` blocks (PDF 40, 41, 45, 46), including the three that begin "It follows that" or "It also follows that". `corollary` would be the other choice for those three. The arguments after the statements are plain paragraphs, since the page prints no "Proof".
- **Italic sentences inside a paragraph** stay `em`, not theorems: "Homogeneous coordinates are excluded." (PDF 38), "every irreducible factor of F_u ... has all or none ..." (PDF 46), "Hence the whole coefficients ..." (PDF 47).
- **"Definitions."** PDF 40: the plural run-in head is one `definition` block. PreTeXt prints the singular.
- **Examples i to iv.** PDF 41-44: `example` blocks, with the discussion inside each block. PreTeXt numbers the examples with the chapter's blocks; the references "Ex. ii" and "Ex. iii" keep the printed words.
- **Line-end hyphens.** PDF 38: "co-/ordinates" is "coordinates", as mid-line on PDF 38 and 48. PDF 38 and 41: "non-/homogeneous" keeps the hyphen, by the pattern of "non-linear", "non-degenerate" and "non-true"; the word itself is never printed mid-line in the entry.
- **Displays with a leading word.** PDF 40, 42, 43, 47: "For", "and", "or", "Similarly" and "Hence", printed at the left margin on the line of a display, are words of the sentence before the display.
- **Untitled articles** (§§ 13, 14, 15, 16, 19, 20) have an empty `title`.

## Faint or broken marks (reading certain)
- PDF 39: a stray mark before "any" in "for any homogeneous linear substitution" is dirt; the word "algebraic" at the head of the page has a damaged letter.
- PDF 41: a small ring over the "o" of "mod" in the display is dirt.
- PDF 45: in "x_{r+1}, ..., x_n" (fourth line) one of the three dots and part of the subscript are worn away.
- PDF 43, 44, 48: specks near "obtain", after "putting", after "(F_1, F_2, ..., F_k)." and over dots are not punctuation.

## References left as comments
- To the List of References: (K) on PDF 42 and 46, (Kr) on PDF 42, (W_2) on PDF 42 and 44, (W_1) on PDF 44. The page numbers after the labels are pages of the works cited.
- To Section III: § 31, in the footnote on PDF 47.

## Renumbered divisions
None. The section ids `ch2-art-13` to `ch2-art-22` let the build show the printed numbers.

## Conventions to add
- α also occurs outside the Note: PDF 43 (Example iii).
- ≡ also occurs outside the theory of the Resultant: PDF 40 (§§ 14, 15).
- "H.C.F." and "L.C.M.", in small capitals on the page, are written as plain capitals with full stops.
- Labels of works with a subscript are written `<m>\mathrm{W}_2</m>`, followed by the `XREF` comment.
- ≠ printed with a vertical stroke (PDF 44) is `\neq`.
- Limits of a product are kept as printed: `\prod_{i=1}^{i=d}` (PDF 47).
