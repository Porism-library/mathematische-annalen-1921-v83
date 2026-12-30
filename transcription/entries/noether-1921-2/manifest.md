# Manifest: noether-1921-2, Emmy Noether, Idealtheorie in Ringbereichen

Mathematische Annalen 83 (1921), printed pages 24–66, PDF pages 30–72 (printed = PDF − 6).
The entry fills its pages alone: it begins at the head of PDF 30 and ends at the foot of
PDF 72 (place and date, date of receipt). Nothing of a neighbour is on these pages.

## 1. Front matter

- Title (PDF 30): "Idealtheorie in Ringbereichen." (title stored without the period).
- Byline: "Von Emmy Noether in Göttingen." → `<author>Emmy Noether</author>`; the place
  "in Göttingen" is not markup that PreTeXt has in a chapter author; kept in a comment.
- The article prints its own table of contents (Inhaltsverzeichnis, PDF 30).
- Closing: "Erlangen, Oktober 1920." and "(Eingegangen am 16. 10. 1920.)" (PDF 72).
- No abstract, keywords, subject codes.

## 2. Divisions

| printed | PDF | element | xml:id |
|---|---|---|---|
| Inhaltsverzeichnis | 30 | `paragraphs` in the chapter's `introduction` | noether-1921-2-inhaltsverzeichnis |
| Einleitung | 31–35 | `paragraphs` in the `introduction` (unnumbered, so not a section) | noether-1921-2-einleitung |
| § 1. Ringbereich, Ideal, Endlichkeitsbedingung | 35–37 | section | noether-1921-2-section-1 |
| § 2. Darstellung eines Ideals als kleinstes gemeinsames Vielfaches von endlich vielen irreduziblen Idealen | 37–40 | section | noether-1921-2-section-2 |
| § 3. Anzahlgleichheit der Komponenten bei zwei verschiedenen Zerlegungen in irreduzible Ideale | 40–43 | section | noether-1921-2-section-3 |
| § 4. Primäre Ideale. Eindeutigkeit der zugehörigen Primideale bei zwei verschiedenen Zerlegungen in irreduzible Ideale | 43–48 | section | noether-1921-2-section-4 |
| § 5. Darstellung eines Ideals als kleinstes gemeinsames Vielfaches von größten primären Idealen. Eindeutigkeit der zugehörigen Primideale | 48–50 | section | noether-1921-2-section-5 |
| § 6. Eindeutige Darstellung ... relativprim-irreduziblen Idealen | 51–55 | section | noether-1921-2-section-6 |
| § 7. Eindeutigkeit der isolierten Ideale | 55–57 | section | noether-1921-2-section-7 |
| § 8. Eindeutige Darstellung eines Ideals als Produkt von teilerfremd-irreduziblen Idealen | 57–59 | section | noether-1921-2-section-8 |
| § 9. Ausdehnung der Untersuchung auf Moduln. Anzahlgleichheit ... | 60–63 | section | noether-1921-2-section-9 |
| § 10. Spezialfall des Polynombereichs | 63–67 | section | noether-1921-2-section-10 |
| § 11. Beispiele aus der Zahlentheorie und der Theorie der Differentialausdrücke | 67–69 | section | noether-1921-2-section-11 |
| § 12. Beispiel aus der Elementarteilertheorie | 69–72 | section | noether-1921-2-section-12 |

Sections are numbered 1–12 by PreTeXt (article numbering), the printed § numbers. No
division is renumbered. The bold run-in numbers "1.", "2.", "3." inside §§ 1, 10, 11 are
`paragraphs` titled with the bare number (noether-1921-2-section-N-part-K).

## 3. Numbered items

Satz I–XV: `theorem`, title the bare Roman numeral, ids noether-1921-2-satz-1 … -satz-15.
Definition I, II, III, IIIa, IV, V, VI, VIa, VIII (no VII is printed; PDF 57):
`definition`, title the printed label, ids noether-1921-2-definition-1, -2, -3, -3a, -4, -5,
-6, -6a, -8.
Hilfssatz I–VI: `lemma`, title the numeral, ids noether-1921-2-hilfssatz-1 … -6.
Zusatz (unnumbered; PDF 49, 50, 62): `corollary` (the build adds a number), ids
noether-1921-2-zusatz-satz-8, -zusatz-satz-9, -zusatz-section-9.
No printed "Beweis": proofs are plain paragraphs after the block.
Displays labelled (1)–(5) with (4') (PDF 39–47): number="yes" where in the run, (4')
\tag{4'}; ids noether-1921-2-eq-1 … ; noether-1921-2-eq-4p.
Footnotes 1)–51), one run through the article: `fn`, ids noether-1921-2-fn-N.
Final summary of § 12 (PDF 72, "Zusammenfassend läßt sich sagen: Jede zweiseitige Klasse …")
is spaced/italic text inside a paragraph, not a block.

## 4. Numbering

porism.numbering="article": theorem-like blocks numbered by PreTeXt in one run per article;
the printed Roman numerals are kept as titles; equations (1)–(5) number="yes".

## 5. Macros and notation

No macros added. Forms used throughout:
- Ring: \Sigma. Ideals: Fraktur capitals \mathfrak{M}, \mathfrak{N}, \mathfrak{A}, \mathfrak{B},
  \mathfrak{C}, \mathfrak{D}, \mathfrak{E}, \mathfrak{L}, \mathfrak{P}, \mathfrak{Q}, \mathfrak{R},
  \mathfrak{S}, \mathfrak{T}, \mathfrak{O} (Einheitsideal), \mathfrak{G} (Gruppe) as read.
- Divisibility: f \equiv 0\,(\mathfrak{M}); not divisible: \not\equiv.
- l.c.m. [\mathfrak{B}_1, \ldots, \mathfrak{B}_k]; g.c.d. (\mathfrak{A}, \mathfrak{B}).
- Exponents rho: \rho (plain form).
- \leqq, \geqq per conventions.

## 6. Bibliography

No bibliography; citations are in footnotes, journal and book titles as `<pubtitle>`.

## 7. Figures and tables

None.

## 8. Render risks

Fraktur capitals (\mathfrak) — standard in MathJax and LaTeX.

## 9–11. Unreadable, looks wrong, judgments

Kept in notes.md as the passes find them.
