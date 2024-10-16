# Ethiopia: Federal Supreme Court cassation decisions in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Ethiopia's case law, which global-law reads at `ethiopia/national/caselaw/`. It is the case-law companion to [lexifina/ethiopia-law](https://github.com/lexifina/ethiopia-law).

Decisions of the Cassation Division of the Federal Supreme Court of Ethiopia, whose interpretations of law bind all federal and regional courts (Federal Courts Proclamation No. 1234/2021, Article 10(1)). One file per decision, `cassation/<year>/<file number>.md`, in Amharic as published by the Court, with YAML front matter (court, date, number, Ethiopian date, volume, url, source); one commit per decision, in the order the decisions were given, dated 12:00 Africa/Addis_Ababa on the day decided (Gregorian), with the Ethiopian calendar date in the `Ethiopian-date` trailer.

Currently: 2,007 decisions from 2004-04-07 to 2024-10-16 (79.5% of the 2,525 decisions the Court has published in its Federal Cassation Decision Series volumes and as single decisions); 489 held back.

Family, child and sexual-offence cases are left out (any decision whose opening text names marriage, divorce, matrimonial property, maintenance, adoption, paternity, guardianship, a child or minor, or a sexual offence), as are decisions whose text layer cannot be read as Ethiopic.

## Source and text

The Court's own PDFs from its Digital Law Library (<https://www.fsc.gov.et/Digital-Law-Library/Publications/Federal-Cassation-Decision-Series> and <https://www.fsc.gov.et/Digital-Law-Library/Judgments/Cassation-Decisions>); the decisions first published here (before 8 December 2026) were read from the copies of the same volumes kept by Abyssinia Law (<https://abyssinialaw.com/decisions/federal-supreme-court-cassation-decisions>), and a volume the Court's site does not carry is read from that copy, marked as a secondary copy. The text is the PDFs' own text layer; no OCR is used. The PDFs map some Ethiopic glyphs to the neighbouring character (ፍ shown as ፌ, ለ as ሇ), so each glyph is read through the embedded font's own character table (`Text-source: publisher text layer, font-mapping corrected`). Volumes 1 to 7 also type some letters as Latin key codes (`A` drawn as አ or ዐ, `E` as እ or ዕ, depending on the font) in single-byte Power Geez / Visual Geez fonts; each such byte is read through that font's own glyph table (byte to glyph, glyph to Ethiopic code point, the table taken from the same font, same name and glyph count, embedded with a full character map in a later volume). Those decisions carry a `text_repair` note and are published only when no Latin letter is left inside an Ethiopic word and their file number is in the volume's own index; the rest are held. Each volume is cut into decisions at the file-number header that opens each decision (file number, date, bench); page numbers are dropped, the wording is unchanged.

## Licence

Court decisions are official texts of a legal nature and are not protected by copyright in Ethiopia (Copyright and Neighbouring Rights Protection Proclamation No. 410/2004, Article 5(b)). Lexifina's own contributions (the arrangement, front matter, commit messages and tools) are CC0 1.0.
