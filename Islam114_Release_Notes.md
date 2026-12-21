# Islam114 Assamese Qur’an pronunciation guide
**Project preparation and compilation by Azahar Mahmud**  
Golaghat, Assam · azaharapps@gmail.com

## Verification

The ten uploaded PDFs contain 1,329 numbered entries. The release includes **1,327 distinct verses, from 1:1 through 9:92** under the [Quran.com Juz index](https://quran.com/juz/1). There are zero missing, duplicated or out-of-order verse IDs within this scope.

| Juz | First verse | Last verse | Count |
|---:|:---|:---|---:|
| 1 | 1:1 | 2:141 | 148 |
| 2 | 2:142 | 2:252 | 111 |
| 3 | 2:253 | 3:92 | 126 |
| 4 | 3:93 | 4:23 | 131 |
| 5 | 4:24 | 4:147 | 124 |
| 6 | 4:148 | 5:81 | 110 |
| 7 | 5:82 | 6:110 | 149 |
| 8 | 6:111 | 7:87 | 142 |
| 9 | 7:88 | 8:40 | 159 |
| 10 | 8:41 | 9:92 | 127 |

- Reassigned 3:92 to Juz 3. [Juz 4 starts at 3:93](https://quran.com/juz/4).
- Kept one copy of 5:82 as the opening of [Juz 7](https://quran.com/juz/7). The two supplied copies matched.
- Reserved 9:93 for [Juz 11](https://quran.com/juz/11).
- Recovered embedded PDF text without inferred spaces, removed wrap spacing at hyphens in 72 verses, normalized Unicode, and standardized headings.
- Screened the merged text against the Islam114 Arabic dataset for signs of skipped or substituted phrases. Corrected a phrase in 4:152, an onset in 8:47, and vowel lengths in 9:62, 9:91 and 9:92. Restored required stops in 2:118, 4:171, 5:2, 5:51, 5:64 and 5:73.
- The pronunciation guide uses reader notation 1.7 for Ḥafṣ ʿan ʿĀṣim via al-Shāṭibiyyah. An independent reciter has yet to review the entire transcription.
- A [2021 app listing](https://apkpure.net/holy-quran-in-assamese/com.vjappdeveloper.HolyQuranInAssamese) mentions transliteration without identifying its script or full coverage. This edition makes no priority claim.

## Formats

- PDF is A4 with a contents page, selectable Assamese text and Juz bookmarks.
- TXT is UTF-8 with one numbered verse per logical line.
- JSON uses UTF-8 and includes edition and credit metadata alongside a verses array. Juz, surah and ayah are integers. The verse_id field is a stable surah:ayah string. The transliteration_as field contains the Assamese pronunciation text.
- CSV is UTF-8, comma-delimited with a header and CRLF line endings. Set verse_id to Text when importing into a spreadsheet to preserve values such as 1:1.
- HTML is a static Assamese reader with Juz links and verse anchors. For GitHub Pages, keep the download files next to index.html in the ZIP.
