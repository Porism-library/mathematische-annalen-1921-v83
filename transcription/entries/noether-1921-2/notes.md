# Notes: noether-1921-2, E. Noether, Idealtheorie in Ringbereichen

Math. Ann. 83 (1921), printed pp. 24–66, PDF 30–72. Written to
`source/entries/noether-1921-2.ptx`; `./scan validate` is clean and every reference has its
target. No macros were added to `main.ptx`; no figures; nothing was left out (no
`left-out.yml`): the entry fills PDF 30–72 alone. Running heads, page numbers and the
signature lines ("Mathematische Annalen. 83.", "3", "3*", "4", "4*", "5") are omitted.

## What was done

- Pass 1: OCR text of all 43 pages read; structure in `manifest.md`.
- Pass 2: every page read from 300-dpi zooms (three bands a page), dense formulas and
  doubtful glyphs again at 450–600 dpi. Prose from the OCR checked against the zooms; all
  mathematics from the images.
- Pass 3: `./scan validate` clean.

## Structure (judgments)

- The article's own table of contents (PDF 30) is a `list` titled "Inhaltsverzeichnis" in the
  chapter's `introduction`; its lines link to the sections. An introduction holds no
  `paragraphs`, and the unnumbered Einleitung cannot be a `section` before § 1 without
  renumbering §§ 1–12. So the Einleitung is the rest of the `introduction`, and its centred
  heading "Einleitung." is a paragraph `<p xml:id="noether-1921-2-einleitung"><alert>…`.
  A reviewer may prefer another device.
- §§ 1–12 are sections 1–12 (no renumbering). The bold run-in "1.", "2.", "3." in §§ 1, 10, 11
  are `paragraphs` titled with the bare number.
- Satz I–XV: `theorem`; Hilfssatz I–VI: `lemma`; Definition I, II, III, IIIa, IV, V, VI, VIa,
  VIII: `definition`; each titled with the bare printed numeral. No printed "Beweis": proofs
  are plain paragraphs.
- Satz I's name "(Satz von der endlichen Kette)" with footnote 9, and Satz III's footnote 14
  (on the heading "Satz III"), open the statement, since the title holds only the numeral.
- The three "Zusatz" (PDF 49, 50, 62) are `corollary` titled "Zusatz"; for the first two only
  the opening sentence (the claim) is in the block, the argument follows as paragraphs. The
  build adds a number the original does not print.
- The two italic statements of the Einleitung (PDF 31, 32), set as paragraphs of their own,
  are `theorem` blocks without title (standing rule). Italic statements run into a sentence
  after a colon ("… erfüllt ist: Enthält Σ eine Einheit …", PDF 62–63; "Allgemein gilt: Das
  kleinste gemeinsame Vielfache …", PDF 71; "Zusammenfassend läßt sich sagen: Jede zweiseitige
  Klasse …", PDF 72) are kept as `em` inside their paragraphs. A reviewer may want these as
  blocks too.
- Equations (1), (2), (3), (4), (5): `number="yes"`; (4') by `\tag{4'}` (PDF 46).
- Displays inside footnotes (fn 10, 11, 18, 19, 20, 22, 38, 44, 47, 51) are inline `m`
  (a footnote holds no display); fn 51's matrices are inline `pmatrix`.
- Page references: none in the text. Footnote references "vgl. ¹⁹)", "in ¹²) zu Satz II" are
  `xref`s to the footnotes with the printed label.
- References to external works' sections ("a. a. O. § 3", "Du Pasquier a. a. O. § 11") are
  left as printed text.

## Renumbered divisions

None.

## Glyph readings to check (with PDF page)

- Fraktur (conventions file: not settled). Read throughout, on 300–600-dpi zooms:
  𝔐 𝔑 𝔄 𝔅 ℭ 𝔇 𝔓 𝔔 ℜ 𝔖 𝔗 𝔏 𝔎 𝔒 and 𝔭.
  - 𝔅 (irreducible ideals) against 𝔇 (the second decomposition, also the g.c.d. 𝔇 = (𝔄, 𝔅),
    PDF 36, 37, 41–42, 47): kept apart by the hooked upper bowl of 𝔅.
  - ℭ for complements and components (PDF 38–42, 51, 71–72); 𝔈 never read.
  - 𝔒 for the Einheitsideal (PDF 52, 57, 67, 68), round body; 𝔇 elsewhere.
  - 𝔑 (Satz III, Satz VIII, PDF 40, 48–49) against ℜ (relativprim ideals §§ 6–8, PDF 51–59,
    and fn 41, PDF 63–64): the OCR distinguishes them (N / R) and so does the transcription;
    the shapes are close at this resolution.
  - 𝔎 for the non-primary ideal in the proof of Satz VI (PDF 45–47), read on a 600-dpi zoom.
  - Lower-case Fraktur 𝔭 for the prime factors of g (PDF 68).
- ν (not v) for running indices: 𝔐_ν (PDF 36–37), 𝔅_i^{(ν)} (38), (1) (39), 𝔏_ν (46), 𝔓_ν^*
  (52), 𝔭_ν (68), 𝔅_ν (71–72). The glyph has a curled left stroke, as the conventions
  describe ν. In the proof of Satz I (PDF 37) the indices are r and s, upright-looking.
- ρ written \rho (the print's ϱ), κ written \kappa (print ϰ), ε \varepsilon (conventions).
- PDF 37 display "f = g + h, g ≡ 0(𝔐_r) …": the mark after the first h is small and low,
  like a subscript r; read as a comma (comment in the source). Changes no mathematics.
- PDF 39 "𝔐 = [𝔅₁ … 𝔅_ρ ℭ]": subscript read as ρ (p38 uses l in the like formula).
- PDF 48 Definition IV subscript α; PDF 49 𝔅_μ.
- PDF 54 "𝔔_{i_1}" (subscript 1 under the i) in one place where 𝔔_{i1} stands elsewhere:
  kept as printed.
- PDF 59 G'_{τ'} and 𝔗̄_{τ̄}: read on 600-dpi zooms.
- PDF 65 ℜ₃ = [𝔔₃, 𝔔₄]: the first subscript is broken; 3 is forced (ℜ₂ = 𝔔₂ already).
  Comment in the source.
- PDF 65–67 exponents of the two polynomial examples are tiny. Read on 600-dpi zooms and
  checked by computing the l.c.m.s the text asserts: 𝔅₄ = (x³, y, z), 𝔅₅ = (x², y², z),
  𝔔₄ = (x³, y², x²y, z), ℜ₃ = (x³, x²y, xy², z), fn 44 (x³, xy, y³) = …; and for the even
  polynomials 𝔅₄ = (x⁴, xy, y², xz, yz, z²) (the 4 is clear). In 𝔇₄ = (x³, y + λx², z),
  𝔇₅ = (x² + μxy, y², z), 𝔔̄₄ = (x³, x²y, y² + λxy, z) (PDF 66) 2 and 3 cannot be told apart
  by shape; read so that they replace 𝔅₄, 𝔅₅, 𝔔₄ (y + λx³ would give 𝔇₄ = 𝔅₄). Please check
  on a sharper copy.
- PDF 66: the arguments in f ≡ φ(z²) + xzψ(z²) (𝔓₁) are z² (the italic z of the font), not x².
- PDF 67 "λ·μ ≠ 1" and PDF 68 fn 47 "p₁ ≠ p₂": the sign is the old crossed equals sign,
  written \neq (scans.md rule).
- PDF 70 "P₁A_{i₁} + … + P_s A_{i_s}": the last subscript is blurred; read as s.
- PDF 70: the modules are an upright sans-serif A, B (\mathsf{A}, \mathsf{B}), the matrices
  italic A, B.

## Looks wrong in the original (kept as printed, with comments)

- PDF 36 fn 9 "Anwen-/wendungen" (Anwenwendungen) for "Anwendungen".
- PDF 38 fn 11 "…, y^λ)]. wo λ ≧ 2": full stop where a comma is meant (kept).
- PDF 42 "die Bedingungen (2) von Satz II": the conditions (2) are those of Satz III. Left as
  plain text (no link) with a comment.
- PDF 48 "𝔅^k ≢ (𝔑_i)" and PDF 49 "𝔑 ≢ (𝔓)": the 0 is missing.
- PDF 49 fn 22 "𝔔 = [x², xy, y^λ]": square brackets for the ideal (round elsewhere).
- PDF 50 "Zusamenfassend".
- PDF 50 Zusatz to Satz IX: "nach Hilfssatz IV: 𝔔_i = [𝔔_i^*, (𝔏_i, 𝔔_i)]" — the formula is
  that of Hilfssatz II; kept without a comment, since the author may mean the chain of
  reasoning; a reviewer may want a note.
- PDF 57: Definition VIa is followed by "Definition VIII"; no Definition VII is printed.
- PDF 68 "(2a) = [(2·2^{ρ₀}), (2p₁)^{ρ₁}, …, (2p_α)^{ρ_α}]": the exponents stand outside the
  brackets (the primary ideals are (2p^ρ), PDF 67). Kept, with a comment.
- PDF 69 "Zerleguug".
- PDF 71 "ensprechen"; "… für den größten gemeinsamen Teiler," (paragraph ends in a comma).
- PDF 72 "irrreduzible".

## Faint or broken marks kept at their sensible reading (no question)

PDF 30 "Endl·chkeitsbedingung" (broken i); PDF 35 "rek··rierend" → rekurrierend; PDF 44
first dots of a sum ". : ."; PDF 53 a reversed opening bracket ")i₁…i_λ)"; PDF 56 "emem"
→ einem; PDF 59 ". .·." dots; PDF 67 a full stop for a comma in 𝔔̄₄ = (x⁴. x³y, …);
PDF 69 "bèkannt" (speck); PDF 69 heading "Elemꝑntarteilertheorie"; PDF 69 fn 48 "ibid,,"
→ "ibid.,"; PDF 72 "entsprechendз" → entsprechende; PDF 71 a speck after 𝔅₁.

## Hyphenation

"vollständig-/reduzible" (PDF 69) written "vollständig reduzible", as fn 39 prints it.
"relativ prim" (two words, Definition VI, PDF 55) kept as printed beside "relativprim".

## Conventions to add

- Ring operations of § 9 (PDF 60): ring addition printed as a plus with two vertical strokes
  (⧺), written `\mathbin{+\mkern-10mu+}`; ring multiplication ×, `\times`; subtraction in Σ
  a minus with a dot above (∸), `\mathbin{\dot{-}}`. Inline, no macro; the build should be
  checked for the look of the double plus.
- Divisibility `f \equiv 0\,(\mathfrak{M})`, non-divisibility `\not\equiv` (the print's ≡
  with a vertical stroke).
- Elementarteiler systems `(a_1 \mid a_2 \mid \ldots \mid a_n)`; class relation `\sim`.
- Noether's sans-serif module letters (§ 12) as `\mathsf{A}`.

## For the reviewer

- The build (not run here) should be looked at for: the double plus of § 9; the two untitled
  `theorem` blocks in the introduction and how the porism numbering shows them next to the
  Roman-titled Sätze; the `list` "Inhaltsverzeichnis" and the "Einleitung." paragraph.
