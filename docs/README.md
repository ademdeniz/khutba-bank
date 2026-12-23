# Khutba Bank

Bilingual (Bosnian / English) khutbas for the Bošnjačka Islamska Zajednica Erie.

Live site: https://library.minbar-translate.com/ (the old address, https://ademdeniz.github.io/khutba-bank/, forwards there).
The address is set in the repository's Settings → Pages (`CNAME` file) and in Cloudflare DNS (CNAME `library` → `ademdeniz.github.io`, DNS only). Keep the `_github-pages-challenge-ademdeniz` TXT record in Cloudflare: it keeps minbar-translate.com verified to this GitHub account.

A static site: plain HTML, CSS and JavaScript with no build step. GitHub Pages serves it from the `/docs` folder on `main`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page layout, tabs (All Khutbas, Style Guide, Sources) and the app script |
| `style.css` | Styling: deep green `#1a472a`, gold `#d4af37`, dark mode, single column below 768px |
| `khutbahs/<id>.json` | One file per khutba |
| `khutbahs/index.json` | The list of khutba ids; a khutba shows on the site only when its id is here |

## Content sources

- Qur'anic Arabic: Uthmani text from quran.com (api.quran.com, verse by key).
- English verse translations: Sahih International, via quran.com (under copyright; not covered by our licence).
- Hadith checked against sunnah.com.

## Adding a khutba

Create `khutbahs/<id>.json` and add its id to `khutbahs/index.json`. The file is JSON (double quotes, no
comments, no trailing commas); the comments below only explain the fields:

```js
{
  id: "blagoslov-u-nevolji",          // unique, URL-safe; also the anchor (#blagoslov-u-nevolji)
  title_bs: "Blagoslov u Nevolji",
  title_en: "Blessing in Hardship",
  date: "2026-10-16",                 // YYYY-MM-DD; upcoming dates show first in delivery order, then past ones newest first
  source: "Original",                 // "Original" or "Adapted"
  source_url: "",                     // direct link to the khutbahbank.org.uk page when adapted
  author: "Imam Adem Garic, Erie, PA", // Original only: name shown in the licence notice
  year: 2026,                         // Original only: year in the © line
  licence: "CC BY-NC 4.0",            // "CC BY-NC 4.0" (Original) or "KhutbahBank" (Adapted)
  original_title: "",                 // Adapted only: title of the khutbahbank original
  original_author: "",                // Adapted only: its author, as on khutbahbank
  tags: ["sabr", "tawakkul"],
  series: {                           // optional: groups khutbas into a numbered series
    name_bs: "Zajednica i odgovornost", name_en: "Community and Responsibility", part: 1, total: 6
  },
  notice: {                           // optional: Bosnian-only announcement shown after the khutba
    title: "Obavijest o izborima", intro: ["..."], items: ["..."], outro: ["..."]
  },
  references: [                       // optional: hadith and other sources, shown at the bottom
    { label: "Sahih Muslim 2999", url: "https://sunnah.com/muslim:2999" }
  ],
  rows: [
    {
      bs: "Bosnian paragraph",
      en: "English paragraph",
      arabic: "",                     // Qur'anic Arabic, copied from quran.com or tanzil.net
      arabic_ref: "",                 // e.g. "Al-Mulk 67:2"
      arabic_url: ""                  // e.g. "https://quran.com/67/2"
    }
  ]
}
```

A row with `arabic` renders a full-width, right-aligned Arabic row above its Bosnian and English cells. Every `arabic_url` and `references` entry, plus `source_url`, is listed automatically under "Izvori / Sources" at the bottom of the khutba.

## House style

- Bilingual only: every row has a Bosnian cell and an English cell.
- No fabricated hadith or Qur'anic verses. If a citation cannot be verified, omit it.
- Arabic for every cited verse comes from quran.com or tanzil.net, and links to quran.com.
- Every hadith names its collection (Bukhari, Muslim, Tirmidhi, ...).
- Keep it short: reading both languages aloud takes 10 to 15 minutes at most (about 1,300 to 1,800 words total). Each card shows its estimated reading time.
- Emotionally grounded, spiritually reflective, warm flowing prose.
- No em dashes in khutba text.
- All sources cited at the bottom with working links.

## Shared khutbahs (from Minbar Translate)

Imams share khutbahs through Minbar Translate; when Adem approves one there, Minbar writes it here itself
(`khutbahs/<id>.json`, id added to `khutbahs/index.json`, through GitHub with the `LIBRARY_GITHUB_TOKEN` set on
Render). These files have `"format": "text"` and are shown in one column, in their own language:

```js
{
  id: "o-strpljenju-ab12", format: "text", title: "O strpljenju",
  language: "bs-BA", language_name: "Bosnian",   // a Minbar khutbah language
  date: "2026-12-24",                             // the day it was approved
  source: "Shared", author: "Imam Hasan, Erie, PA", year: 2026, licence: "CC BY-NC 4.0",
  mosque: "Test Masjid", tags: [],
  paragraphs: [{ text: "Draga braćo i sestre, Allah kaže:" }, { arabic: "يَا أَيُّهَا ..." }]
}
```

Their licence notice is the approved CC BY-NC text (the Bosnian line only for Bosnian and Croatian khutbahs). One
"Copy" button copies the whole khutbah with the notice.

## Licence notice

Each khutba shows a licence notice under its sources, and the copy buttons add it to the copied text.
Original khutbas: CC BY-NC 4.0, in Bosnian and English. Adapted khutbas: a KhutbahBank credit naming the
original title and author. Wording approved by Adem on 23 Dec 2026 (`drafts/khutbah-library-plan.md`, section D).

## Who may copy (Minbar Translate login)

Reading is open to everyone. On opening, the page asks Minbar Translate who is reading
(`https://minbar-translate.com/api/library/me`, with the browser's Minbar login). Copy and Print appear only when
Minbar says the reader may copy (an imam or mosque admin of a mosque whose plan is not paused, or a master admin);
"Revise with Claude" only for Adem. Signed-out readers get "Sign in with Minbar Translate to copy", which comes
back to the same khutba after logging in. On a local preview the page asks `http://localhost:8787` instead.

Signed-in imams also get **Use for Jumu'ah** on khutbahs under CC BY-NC 4.0 (not on those adapted from KhutbahBank):
it opens `https://minbar-translate.com/prepare?library=<id>`, where Minbar reads the khutbah's file from this site and
prepares it like an upload.

Wording approved by Adem on 23 Dec 2026 (keep as it is):
- "Reading is open to everyone. To copy or print, sign in with your Minbar Translate account."
- Button: "Sign in with Minbar Translate to copy"
- "Signed in as [name] (Minbar Translate)."
- "Copying is off while your mosque's plan is paused."
- "Set up the second login step in Minbar Translate first."
- "Minbar Translate could not be reached, so copying is off for now. Please try again later."

## Local preview

Run `python3 -m http.server -d docs` and visit http://localhost:8000. (Opening `index.html` straight from
disk no longer works: browsers don't let a file opened from disk read the khutba files.)
