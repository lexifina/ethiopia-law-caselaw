# Ethiopia: Federal Supreme Court cassation decisions in git

Decisions of the Cassation Division of the Federal Supreme Court of Ethiopia, whose interpretations of law bind all
federal and regional courts (Federal Courts Proclamation No. 1234/2021, Article 10(1)). One file per decision,
`cassation/<year>/<file number>.md`, in Amharic as published in the Court's volumes; one commit per decision, dated
12:00 Africa/Addis_Ababa on the day it was decided (Gregorian), with the Ethiopian calendar date in the
`Ethiopian-date` trailer.

**Private repository.** Family, child and sexual-offence cases are left out (any decision whose opening text names
marriage, divorce, adoption, paternity, maintenance, a child or a sexual offence).

## Source and text

The volumes are the Court's published PDFs, copied from Abyssinia Law
(<https://abyssinialaw.com/decisions/federal-supreme-court-cassation-decisions>). The text is the volumes' own text
layer; no OCR is used. The PDFs map some Ethiopic glyphs to the neighbouring character (ፍ shown as ፌ, ለ as ሇ), so each
glyph is read through the embedded font's own character table (`Text-source: publisher text layer, font-mapping
corrected`). Only volumes where that table resolves at least 98% of Ethiopic letters are taken. Volumes 1 to 7 embed
Power Geez and Visual Geez Unicode fonts without a character table and type some letters as Latin capitals (`A` for
አ or ዐ, `E` for እ or ዕ); each such glyph is read through the same font's own table (same font name and glyph count),
taken from its embedding in a later volume. Every Ethiopic letter the PDF's own text layer names agrees with that
table. Decisions containing letters set in a legacy, non-Unicode Ethiopic font (Geez1) are held, and the digit 0
typed as the letter ዐ is kept as printed.

## Licence

Court decisions are official texts of a legal nature and are not protected by copyright in Ethiopia (Copyright and
Neighbouring Rights Protection Proclamation No. 410/2004, Article 5(b)). Abyssinia Law is credited as the source of the
bytes, not the publisher. Lexifina's own contributions (the arrangement, commit messages and tools) are CC0 1.0.
