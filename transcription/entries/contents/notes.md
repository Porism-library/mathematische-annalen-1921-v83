# Notes: contents (PDF 5, printed [iii])

## What I did
- Transcribed the alphabetical list of the volume's 21 articles from the page image (the OCR is poor here, with the dot leaders garbled); every word and page number was checked on two 300-dpi zooms.
- Markup: `preface` containing a paragraph "(In alphabetischer Ordnung.)" and a two-column `tabular` (entry | page), with a header row "Seite". The bold author names are `<alert>`. Each title is an `xref` with `text="custom"` to the article's id, keeping the printed words.
- The dot leaders and the closing short rule are left out (typography only).
- Words broken at line ends are joined: Dezimal-/bruchentwicklung, Unterfunk-/tionen, kon-/vexen, Funk-/tionen, Ord-/nung. "Ober- und Unterfunktionen" keeps its real hyphen.
- The page numbers agree with the survey's page map (Schur 143, Schoenflies 173, Noether E. 24, Pál 311, and so on).
- `./scan validate`: clean.

## Readings for a reviewer to check (all PDF 5)
- Baule: the page prints "Kreise und" with a worn u that looks like "and" (OCR reads "and"). I read it as "und", with a comment in the file.
- First Boehm line: "Karlsruhe i. B." shows a speck over the i, so it looks like "Î.B.". I read it as "i. B.", as in the next line. The spacing "i.B." vs "i. B." is normalised to "i. B.".
- I wrote "Györ" with ö, as printed (the modern spelling is Győr). It is not a misprint of the scan.

## Looks wrong in the original
- Nothing.

## Left out
- Nothing else is on the page; no left-out.yml is needed.

## Conventions to add
- A table of contents is set as a `tabular` (title | page), with each title as an `xref text="custom"` to its entry, and author names as `<alert>`.

## Renumbered divisions
- None.
