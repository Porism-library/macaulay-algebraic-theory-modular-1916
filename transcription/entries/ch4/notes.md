# Notes: IV. The Inverse System and Modular Equations (printed pages 64-100, PDF 84-120)

## What was done
The whole chapter was transcribed, articles 57 to 93. The dense mathematics was read on 300-dpi zooms, with 600-dpi zooms for small subscripts and doubtful marks (the zooms are in `zoom/`). The prose was compared with the OCR text page by page after the file was written. The file has 102 displays, the same number as counted on the pages (page by page in `manifest.md`). `./scan validate` is clean and every `xref` has its target. No HTML or PDF was built, so nothing has been seen rendered. The three diagrams are crops of the scan, `assets/ch4-figure-1` to `-3`; the crops were looked at and nothing is cut off.

One macro was added to `source/main.ptx`: `\derivate`, the low dot of the "A-derivate" `A . E` (§ 60), defined as `\mathbin{.}` so that the dot has space on both sides.

## Could not settle
- PDF 105 (§ 76): "Σh ⩽ α = α, and h = 1" is the clear reading at 600 dpi, but the intended text is uncertain. See the next section.

## Looks wrong in the original (kept as printed)
- PDF 105 (§ 76): "Σh ⩽ α = α". Probably "Σh ⩽ α, = α" or "Σh = α" is meant: each of the α numbers h is at least 1. A comment in the source marks the place.

## Strokes supplied
- PDF 105 (§ 76): the stroke of "/" has not printed in three places, where the page shows only a gap: "M/Q'", "(M_0)_{x_0=0}/(Q_0')_{x_0=0}" and "[E_1, E_2, ..., E_h]/P". The sense requires a residual module in all three places ("the residual module M/Q'"), so the stroke is supplied, each time with a comment.

## Judgments to check
- Centred headings, PDF 97 and PDF 105: "Properties of Simple Modules" (over §§ 67-76) and "Modular Equations of Unmixed Modules" (over §§ 77-93) are `section`s holding the articles as `subsection`s. Articles 57 to 66 stand before the first centred heading and are `section`s directly in the chapter. The ids `ch4-art-N` give the printed article numbers in both cases. The two centred headings will show a PreTeXt number that the original does not print.
- Articles 57-59, 61-63, 67-77, 80, 81, 83 and 89-93 print no title and have an empty `title`. The title of § 64 is printed in italic, the other titles in bold.
- PDF 84 (§ 57) and PDF 98 (§ 68): the head "Definitions." is plural and covers five and three definitions. Each is a `definition` of its own, so the build prints headings that the original does not.
- PDF 99 (§ 68): "complete set of remainders" and "simple complete set", and PDF 107 (§ 77): "regular", "extra", "regular form", "perfect", are defined within running text and are `em`, not `definition` blocks.
- Italic statements that stand as sentences of their own are `theorem` blocks without a title. Where the original runs on in the same paragraph, the rest of the paragraph follows the block as a new paragraph. No `proof` was used, since the original prints no "Proof". Several theorems begin "Hence", "Thus", "Also", "Similarly" or "This is", as printed.
- PDF 89 (§ 60): in the theorem on the finite basis the opening words "In a slightly modified sense which will be explained later (§ 82)" are upright and only the rest is italic. The whole sentence is in the `theorem`.
- PDF 100, 102, 103 (§§ 71, 73, 74): the citations at the end of the statements are upright in the original.
- PDF 109 (§ 79): "This will be the whole system of n-dimensional equations of M if M is unmixed, as we shall assume hereafter is the case." is wholly italic and is a `theorem`, although the sentence is partly an assumption.
- PDF 109 (§ 79): the italic statement "there is no ω_{-p} on the right-hand side of (B) of less absolute degree than ω_{-i}" stands inside a sentence and is `em`, in two pieces around the upright "(B)".
- PDF 118 (§ 88): "Any module of rank n is perfect, by definition." and "An unmixed H-module of rank n-1 is perfect; for ..." are italic only in their first part and are paragraphs with `em`; the three wholly italic statements of the same page are `theorem`s.
- PDF 106, 109: the run-in heads "The dialytic array of M^(r)." and "The n-dimensional equations." are `paragraphs` with titles.
- PDF 102 (§ 73): the Example ends with the sentence "Hence ... the multiplicity of M_μ/M'_μ' is μ' > μ - μ'.", the last on the page.
- PDF 87, 94, 116: the diagrams have no caption and have an empty `caption`. Diagrams 1 and 2 stand in the middle of a sentence in the original and are placed after the paragraph. Diagram 3 stands at the right of its paragraph and is placed after the paragraph.
- PDF 91-93 and 117: the displays numbered (1) to (5) and, from § 87, again (1) to (4) are numbered by PreTeXt, and the references to these displays are automatic (`text="global"`). The numbers will differ from the printed numbers. The displays (A), (B), (C) keep their printed letters as `\tag`; (B') and (B'') on PDF 112 name systems that are not displayed and are plain mathematics.
- PDF 114, footnote: the module in the example is set on a line of its own in the original. A display is not valid inside a footnote, so the module is in the line, with a comment.
- PDF 111 (§ 83): "(footnote § 76)" is a link to the footnote of PDF 104.
- PDF 101, 105: α (upright, heavier) is the number of points in "E_α, γ_α, a_α" and "the α points"; italic a is a coordinate.
- PDF 89: "(1)" in "The system inverse to (1) has no member" is the module (1), not the number of a display.
- PDF 116: "Chap. v" has a small capital v and is written "Chap. V".
- PDF 92 (§ 64): the polynomial F' "inverse to E'" has x_1 ... x_n without primes, although the first display of the page has x_1' ... x_n'. Kept as printed.

## Faint or broken marks (reading certain)
- PDF 89: the comma after x_1 in "(x_1, x_2, ..., x_n)" is broken.
- PDF 92: the second figure 1 of the subscript in a'_{11}, in the inline formula for E', is battered (comment in the source).
- PDF 96: one dot of a leader in the third display is displaced upwards.
- PDF 99, 103: the stroke of "[E_1]/O" and of "M_μ/M'_μ'" is faint or broken, but visible.
- PDF 114, footnote: the "of" in "whole basis of M^(2)" is broken and looks like "cf".

## References left as comments
- Chapter 3: § 54 (PDF 84), § 48 and § 49 (PDF 86), § 56 (PDF 95, 97), § 49 (PDF 100, 112, 118), § 32 (PDF 101), § 24, Ex. ii (PDF 102), § 43 (PDF 106, 110), § 38 (PDF 118).
- `references`: (M) PDF 84, 100 (twice), 102 (twice), 103; (M_1) and (L) PDF 97; (M_3) PDF 101; (BN) PDF 104, 116.

## Renumbered divisions
The articles keep their printed numbers through their ids. The two sections with centred headings (PDF 97, 105) have no number in the original. The numbers of the displays named above change.

## Conventions to add
- A centred heading over a run of articles: a `section` with an id of the form `<entry>-section-...`, holding the articles as `subsection`s with the ids `<entry>-art-N`.
- The dot of the A-derivate `A . E`: the macro `\derivate` (PDF 89 and after).
- An infinity sign over Σ with nothing below: `\sum^\infty`; an index below: `\sum_p` (PDF 89-112).
- "L.C.M." and "G.C.M." in small capitals: plain capitals with full stops, as "H.C.F." (PDF 90, 106, 109, 119).
- "F_1-, F_2-, ..., F_L-derivates": the hyphens stay outside the mathematics (PDF 100, 102).
- Modules at special values of the variables: `M_{x_{r+1}=\ldots=x_n=0}` (PDF 106, 118-120).
