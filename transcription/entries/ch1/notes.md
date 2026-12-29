# Notes: I. The Resultant (printed pages 3-17, PDF 23-37)

## What was done
The whole chapter was transcribed, articles 1 to 12. The mathematics was read on 300-dpi zooms, with 600-dpi zooms for some of the small subscripts and exponents (the zooms are in `zoom/`). The prose was taken from the OCR text and read against the page images and zooms. The file has 58 displays, the same number as counted on the pages (page by page in `manifest.md`). `./scan validate` is clean and every `xref` has its target. No HTML or PDF was built, so the four bordered arrays have not been seen rendered. No macros were added.

## Could not settle
Nothing in the text.

## Looks wrong in the original (kept as printed)
- PDF 29, after the array of D': "α_1, α_2, ..., α_n are the (arbitrarily chosen) coefficients". The last subscript is clearly n at 600 dpi, but the border of the array and the later text of the same page run to α_μ, so μ is apparently meant. A comment in the source marks the place.

## Mathematical points noticed, with no comment in the source
- PDF 29, line 1: D is "of degree > L_i" in the coefficients of F_i. The sign has no bar on the zoom. For n = 2 the degree equals L_1, so ⩾ would be the exact statement.
- PDF 27, footnote: "the a_1, a_2, ..., a_n in the first column of the array". The first column runs to a_μ. The sentence may only mean the clash of letters.

## Judgments to check
- Articles: each numbered article is a `section` with the id `ch1-art-N`, which gives the printed number through the book's stylesheet. Articles 1, 4, 5, 7, 9, 10 print no title and have an empty `title`.
- PDF 23, 24: the head "Definitions." is plural and covers the elementary member (page 3) and the resultant (page 4), with ordinary paragraphs between the two. Each is a `definition` of its own, so the build prints a heading on page 4 that the original does not.
- Italic statements that stand as sentences of their own are `theorem` blocks without a title: PDF 25 (§ 4), 30-31, 31 (two), 32 (§ 9), 33 (§ 10), 35 (two), 36 (two). In four of these theorems (both on PDF 31, the one on PDF 32, and the second on PDF 35) the original runs on in the same paragraph; the rest of the paragraph follows the block as a new paragraph. No `proof` was used, since the original prints no "Proof".
- Italic statements inside a sentence are `em`: PDF 27, 28, 30, 31, 37.
- PDF 36: the two theorems begin "Thus" and "Also", as printed.
- PDF 35, 37: "Homogeneous Equations." and "Non-homogeneous Equations." are `paragraphs` with titles. The definitions, theorems and example of article 12 stand inside the `paragraphs`.
- PDF 23, 24, 27, 29: the bordered arrays are `array`s with one horizontal and two vertical rules. The original's rules enclose the body only; here the horizontal rule also passes over the labels at the sides and the vertical rules rise beside the labels at the top, since MathJax has no partial rule. Leaders of dots are `\ldots` in the cells they cover.
- PDF 24: in the array of § 2, columns were assigned by the position of the entries on the zoom. The gaps after the second and fifth rows are kept as blank space; the original prints no dots there. The fifth row has no label at the left, as printed.
- PDF 32: the list of definitions after "Let" is one display of eight lines, broken where the original breaks the line for F_0.
- PDF 26, 29, 30, 35: α (upright, heavier) was told from italic a by shape, on zooms showing both letters: α_1, α_2 in § 5, the border and the determinant symbols in § 7, α_1 ... α_n at the end of § 10.
- PDF 31: the citation "(M_2, p. 14)" is in the italic of the statement; M is set upright, as in the List of References.
- PDF 24, 26, 27: "..." is printed with no comma after it in "x_1^{l_2-2}x_2F_1, ... x_2^{l_2-1}F_1", "λ_1, λ_2, ... λ_{l+2}" and "L_2 = L/l_2, ... L_n = L/l_n"; kept.
- PDF 23: "co-efficients" is broken at line ends and written "coefficients", the form printed mid-line. PDF 37: "non-existent" is broken at a line end and keeps its hyphen, as "non-proper" and "non-vanishing" have it mid-line.

## Faint or broken marks (reading certain)
- PDF 24: a speck joins the equals sign in "t = l + 1", and the semicolon after "polynomials" is worn.
- PDF 32: the first dot of "A, B, ..." is displaced upwards (comment in the source).
- PDF 27, 28, 35: specks near "is seen", before "Hence from" in the footnote, and between "solution" and "of" are dirt and are left out.
- PDF 37: the page is lightly printed; several superscripts (u) of F_0 are broken.

## References left as comments
- (K) PDF 27, (M_2) PDF 31, (E) PDF 33: `references`.
- § 42, PDF 37: `ch3`.

## Renumbered divisions
None of the articles: the ids give the printed numbers. The chapter itself is printed "I", but PreTeXt will number it 2 if the Introduction counts as Chapter 1 (see the notes of the entry `introduction`).

## Conventions to add
- Determinant of a substitution, two letters one above the other in round brackets: `\binom{\lambda}{\alpha}` (`\dbinom` in the text) (PDF 29, 30, 33).
- Bordered arrays: `array` with `{r|cccc|l}`, `\hline` under the top labels, `\ldots` for leaders, `.` for a zero printed as a dot (PDF 23, 24, 27, 29).
- Primes before indices and exponents: `L_{n-1}'`, `a_{n-1}'^{L_{n-1}'}` (PDF 32).
- Σ and Π printed at text size: `\sum`, `\prod` (PDF 23, 29, 34, 36).
- "H.C.F." in small capitals: plain capitals with full stops (PDF 24, 27, 30).
- ≠ printed as an equals sign with a vertical stroke: `\neq` (PDF 26, 36, 37).
- Citations: the letters as printed, with the comment directly after them, `(K<!-- XREF: references, (K) -->, p. 260 ff.)`; a citation with a subscript is `\mathrm{M}_2`.
