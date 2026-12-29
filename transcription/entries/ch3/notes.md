# Notes: III. General Properties of Modules (printed pages 29-63, PDF 49-83)

## What was done
All 35 pages were transcribed, §§ 23 to 56. PDF 49 (upper half) and PDF 50 were read on the 150-dpi page images; PDF 49 (lower half) and PDF 51-83 were read on zooms of about 280 dpi, with closer zooms for doubtful subscripts and signs (all in `zoom/`). The OCR text served for the prose only. The displays were counted page by page against the file: 142 in both (table in `manifest.md`). `./scan validate` is clean, and every `xref` has its target. No HTML or PDF was built, so no rendering has been seen.

## Could not settle
Nothing in the text.

## Looks wrong in the original (kept as printed, each with a comment in the source)
- PDF 55, § 31: in both displays for F(...), x_{r+1} follows φ_{r-1}/φ' (or x_{r-1} - ψ_{r-1}/φ') directly; x_r looks omitted. The text just before and after the first display names x_r, x_{r+1}, ..., x_n.
- PDF 56, § 32, last sentence: ψ_2 has a blank where its exponent m² belongs. The page also prints no comma between the dots and ψ_{r-1}.
- PDF 57, § 34: "In the case n = 2"; the sense asks for l = 2 (a curve of order l(l+1)/2 = 3, a basis of l + 1 = 3 members reduced to 2).
- PDF 62, § 39, end: "primary modules of ranks ⩽ r"; the sense asks for ⩾ r, since the spreads found after the first step have dimensions < n - r. The sign was read at 600 dpi and is certainly ⩽.
- PDF 79, § 54: "where A_1, A_2, ..., A_k are arbitrary polynomials" after a display that ends in A_l f_{li}; it should be A_l. The k was read at 590 dpi.

## Faint or broken marks (reading certain or sensible)
- PDF 52, § 26: "Again," has a speck above the comma and looks like "Again;".
- PDF 73, § 52, Example i: the comma after "triple point" has lost its tail and looks like a full stop.
- PDF 77, § 53: in (X)_{x_1 - c_1 = ... = 0}, the first "=" of the left subscript is worn to one bar; the right subscript shows "=".
- PDF 72, § 51: many signs ∂ and one dot of a "..." are broken.
- PDF 76, § 53: the display for X_234 ends "+ .. + ..", with two dots each; set as `\ldots`.
- PDF 51, 53, 57, 61: the stroke of M/M' is often worn away to a trace; every such place was read as a residual, by the trace and the sense.
- PDF 63, 67: the superscript in M^{(l)}, u^{(l)}, F^{(l)} is a small worn italic l, compared with the clearer u^{(l)} at the top of PDF 68.

## Judgments to check
- **Centred headings.** "Unmixed Modules" (PDF 69), "Solution of Homogeneous Linear Equations" (PDF 78) and "Noether's Theorem" (PDF 80) stand above §§ 48, 54 and 55, and the first and third cover more than one article. PreTeXt has no heading between sections, so each centred heading is the title of the article below it (none of the three articles has a title of its own). Section IV has the same case, before §§ 67 and 77.
- **Italic statements.** An italic statement that opens an article or a paragraph is a `theorem`; an italic sentence inside a running paragraph ("Thus if a polynomial F exists ...", "Hence in any H-basis ...") is `em`. The two italic results of § 26 (PDF 52) are items of a list, with `em`, because "§ 26 (i)" and "§ 26 (ii)" are cited.
- **Text after a statement** is plain paragraphs, not a `proof`, except in § 56, where the page prints "Proof of the theorem." (PDF 81). That proof is a `proof` with `ref`; its run-in head is replaced by PreTeXt's own. The proof ends before "The above proof only differs ..." (PDF 83).
- **Extent of "Definitions."** The page does not mark the ends. § 23 (PDF 49-50): up to the definition of the residual, leaving out "In the case of the natural numbers ...". § 29 (PDF 53): up to "Primary modules will be understood to include prime modules." § 33 (PDF 56): up to the H-module. PreTeXt prints the singular "Definition".
- **Extent of examples.** § 34 (PDF 56-57): to the end of the article. § 38 (PDF 60): to the end of the article. § 42 (PDF 64): one paragraph, ending "is 4."
- **"Condition that a module may be unmixed"** (PDF 63) is a `paragraphs`, and holds the paragraph on multiplicity too, to the end of § 41.
- **Citations printed after an article's title** (§§ 37, 39, 46, 56; PDF 58, 60, 68, 81) are in the theorem's `origins`, each a link to the whole entry `references`. A link is not valid inside `creator` (tested), so no `XREF` comment was used there. How `origins` prints, and how the two citations "H_1, Ne" of § 46 are separated, should be looked at in a build. Once `references` is transcribed these five links can point to single works: (H), (L), (H_1), (Ne), (L).
- **"(H, p. 483)"** (PDF 78) stands on the page between the italic run-in head and its full stop; here it opens the paragraph.
- **Footnote on "triple"** (PDF 73): its two paragraphs are joined, since `fn` holds one.
- **"§ 28" at the end of a display** (PDF 64) is moved to the text line after the display, so that it can be a link.
- **"i.e. F^{(γ)} = ΣA..., where ..."** (PDF 72) fills a text line and is set inline, not as a display. The same for "viz. D_145 (...)" (PDF 76).
- **Rows of dots** across a matrix are set as dots in each column (PDF 54, 72, 73, 74, 78, 79, 83).
- **a / α** (PDF 57): in "aα = λv + λ'v'" the first letter is Latin a and the second α, by shape and by sense. All other a's in the entry are Latin.
- **G.C.M., L.C.M.** are small capitals on the page, set as ordinary capitals.
- **"cf. statement iv, § 24"** (PDF 53) links to the paragraph "We can have (i) ..." (PDF 51); "Ex. ii, § 24" (PDF 52) to item (ii) of the examples.

## References left as comments
- `ch1`: § 12 (PDF 68).
- `ch2`: § 17, Ex. iii (PDF 64); § 18 (PDF 55); § 21 (PDF 55, 61, 80); § 22 (PDF 54, 72).
- `ch4`: § 68 (PDF 63); § 89, end (PDF 67).
- `references`: (H), (H_1), (K), (Kr), (L), (M), (Mo), (N), (Ne), wherever they are cited in the text.

## Renumbered divisions
None by hand. The articles keep their printed numbers through their ids (`ch3-art-23` to `ch3-art-56`), and every reference to an article is custom text ("§ 29").

## Conventions to add
- A centred heading above an untitled article is the title of that article.
- An article is a `section` with the id `<entry>-art-<n>`, and an empty `title` where the page prints none.
- A citation printed after the title of a theorem's article goes in the theorem's `origins`.
- G.C.M., L.C.M., H.C.F.: ordinary capitals.
- M with the small roman superscript iv (PDF 52-53): `M^{\mathrm{iv}}`.
- A row of dots across a matrix: `\ldots` in each column.
- An overline used as a bracket is kept: `\overline{...}`.
