# Notes: List of References (printed pages xiii-xiv, PDF 19-20)

## What was done

Both pages were transcribed whole: the introductory sentence and the 20 labelled works.
Every line was read on a zoom, with closer zooms of worn letters and numbers.
There are no displays, figures, tables or footnotes. No macro was added.
`./scan validate` is clean and every reference has its target.

## Could not settle

Nothing.

## Looks wrong in the original, kept as printed

- PDF 20, last sentence: "snbject" for "subject". On the zoom the letter is a clear n, the
  same shape as the n of "in" just before it. Commented in the source.

## Judgments for the reviewer

- PDF 19 and 20: the works are a description list (`dl`), with the printed labels as
  titles, and not a `references` division. The list then keeps the printed wording, order
  and punctuation, and each work can still be the target of an `xref`.
- PDF 19: the example "(L, p. 51)" in the first sentence is linked to the work (L), and
  "(K)" in the work (Kr) is linked to the work (K).
- PDF 19: the two parts (i) and (ii) of (Kr) are two paragraphs of one item, with (i) and
  (ii) typed, because (i) follows the author's name in mid-line.
- PDF 19, (D): "278/288". Only the foot of the stroke between the two numbers is printed.
  The three page ranges after it have the stroke.
- PDF 20, (Sa): the closing quotation mark after "Equations" shows one comma only. Taken
  as a worn double mark, since the opening mark is double.
- PDF 20, (W_1) and (W_2): "Teil I, Bd. I" and "Tome I" are small-capital roman numerals on
  the page, as are "Chap. IX" (PDF 19, Kr) and "Lesson XIX" (PDF 20, Sa). Written as ordinary
  capitals.
- PDF 20, (W_2): the page number is 233. The OCR has 283, which is the number in (W_1).

## Worn type that does not change a reading

- PDF 19, (D): a speck over the "al" of "algébriques".
- PDF 19, (L): a blot between the u and r of "Zur"; the bracket before "1905" is nearly gone.
- PDF 19 and 20: several an n has lost its thin arch and looks like a u ("rank",
  "Clarendon", "Moduln", "Elimination", "On"). Read as n: "rank", zoomed at 2400 dpi, still
  has the remains of the arch and the foot of an n.

## Conventions to add

- **Citations of the literature.** Each work in the List of References has an `xml:id`:
  references-bn, -d, -dw, -e, -h, -h1, -k, -kr (its parts -kr-i and -kr-ii), -l, -m, -m1,
  -m2, -m3, -mo, -n, -ne, -s, -sa, -w1, -w2. A citation "(L, p. 51)" in any entry is
  `(<xref ref="references-l" text="custom">L, p. 51</xref>)`.
- **Labels with a subscript** are upright mathematics, since the page prints upright
  capitals: `<m>\mathrm{M}_1</m>`. This keeps the citation (M_1) apart from the module M_1,
  which is italic.
- **Abbreviated journal titles** are `pubtitle`; titles of articles, printed in quotation
  marks, are `q`.

## Renumbered divisions

None.
