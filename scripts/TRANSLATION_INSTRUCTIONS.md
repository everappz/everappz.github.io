# Translation Instructions for Content MD Files

## File Structure

Hugo uses filename-based translations:
- `_index.md` — English (default)
- `_index.es.md` — Spanish
- `_index.fr.md` — French
- etc.

Files go in the SAME folder as the English original.

## Supported Languages (32)

ar, ca, cs, da, de, el, es, fi, fr, he, hi, hr, hu, id, it, ja, ko, ms, nl, no, pl, pt, ro, ru, sk, sv, th, tr, uk, vi, zh-cn, zh-tw

## Core Rules (apply to every translation)

1. **Every paragraph is translated in full, with nothing shortened.** Every section, paragraph, list item, table row and column, FAQ entry and image card of the English post appears in the translation. Never summarize, merge or skip text. The translation has the same number of headings, tables, list items and FAQ blocks as the English file.
2. **The HTML, icons and shortcodes stay unchanged.** Copy every HTML tag (`<div>`, `<img>`, `<span>`, `<br>`), its attributes (`src`, `style`, `width`, `height`, `class`), image and icon paths, and every shortcode with its parameters exactly as in English. Translate only visible text: shortcode text parameters listed below (`title=`, `subtitle=`, FAQ titles), image `alt` words (the app name inside them stays), and the text between tags.
3. **App, service and format names stay in English.** Product and app names (Evervideo, Evermusic, Flacbox, Infuse, VLC, Plex, Jellyfin and others), cloud and service names (iCloud Drive, Google Drive, Dropbox, OneDrive, MEGA, pCloud), Apple and Google terms (AirPlay, CarPlay, Chromecast, Apple TV; Picture in Picture uses the app's label for the language), protocols (SMB, WebDAV, DLNA, FTP, HLS, RTSP) and file formats and codecs (MKV, MP4, HEVC, FLAC, DTS, M3U, SRT) are never translated.
4. **App labels use the wording from the app's own translation files.** When a post names a screen, tab, button, setting or menu path, such as "Connect > Online links > Add link", use the app's exact label for the language from `scripts/ui_translations.json` or the app's `Localizable.strings` (see App UI Menu Items below). Keep the `>` path format and the bold. Never invent or "improve" a label.

## What to Translate

Each translated file is an EXACT copy of the English original with ONLY these text strings translated:

### Frontmatter
- `title:` — translate the value
- `description:` — translate the value
- `keywords:` — translate all keyword values for local SEO
- `tags:` — translate all tag values for local SEO
- `features:` — translate the feature descriptions
- `aliases:` — **REMOVE entirely** from translated files (do not keep, do not translate). Aliases in translations cause duplicate route conflicts in Hugo.
- DO NOT translate: `date`, `lastmod`, `draft`, `layout`, `headless`, `appStoreUrl`, `appStoreId`, `screenshots`, `readingTime`, or any other technical frontmatter fields (copy their values unchanged)

### Body Text
- Hero badge `<span>` text (e.g., "14 Million Downloads")
- Hero subtitle text inside `<strong>` tags
- Hero paragraph bullet points (the text, not the `•` bullets)
- Feature card `title="..."` and `subtitle=`...`` values
- Section headline text (inside `{{< ls-section-headline >}}...{{< /ls-section-headline >}}`)
- Product card `tag="..."` and `subtitle="..."` values
- Info paragraph text (inside `{{< ls-info-paragraph >}}...{{< /ls-info-paragraph >}}`)
- FAQ detail `title="..."` values and FAQ content text
- Guide card `title="..."` and `subtitle="..."` values
- Subscribe/contact paragraph text (keep markdown links intact)
- Form `placeholder="..."` values
- Button visible text (e.g., `>Subscribe</button>`)
- Markdown headings (`## Heading Text`)
- Markdown paragraphs and list items

### What to Keep in Markdown Links
When translating text with markdown links like:
```
By subscribing, you agree to our [Privacy Policy](/legal/privacy-policy) and accept the [Terms and Conditions](/legal/terms-and-conditions/).
```
- Translate the visible text: "By subscribing...", "Privacy Policy", "Terms and Conditions"
- Keep the URL paths unchanged: `/legal/privacy-policy`, `/legal/terms-and-conditions/`

## Numbers vs. Unit Words (IMPORTANT)

Keep the numerals and the technical symbol units, but DO translate the spelled-out words around them. A common mistake is treating a whole phrase like "30 seconds" as a fixed value and leaving it in English — only the number is fixed, the word "seconds" must be localized.

**Keep unchanged (numerals + symbol units):**
- Digits: `30`, `500`, `120`, `10`, `8`
- Symbol/abbreviated units: `kHz`, `Hz`, `dB`, `ms`, `bit` (as in `24-bit`), `×` (as in `0.02×–3.00×`), `LUFS`, `±`
- Standard/spec names: `EBU R128`, `ITU BS.775-1`, `iOS 11`, `DSD64`

**Translate the surrounding words:**
- "30 seconds" → `30 secondes` (fr), `30 Sekunden` (de), `30秒` (ja), `30 de secunde` (ro)
- "500 presets" → `500 presetów` (pl), `500 プリセット` (ja)
- "1 to 7 channels" → translate "to" and "channels"
- "±60 semitones" → keep `±60`, translate "semitones"
- "10-band equalizer" → keep `10`, translate "band equalizer" naturally per language

Rule of thumb: if a human would read a word aloud in their own language, translate it. If it's a digit or a symbol/abbreviation, keep it.

## Writing Style (matches the English source)

The English posts follow a specific readability style. Preserve it in every translation:

1. **No em dashes (`—`) in prose.** Do not use the em dash inside paragraphs or sentences. The em dash is allowed ONLY inside bulleted list items that use the `- **Term** — description` pattern (translate the Term and the description, keep the ` — ` separator). Do not "invent" em dashes in translation even if the target language typically uses them for asides — rephrase with commas, parentheses, or a period.
2. **Bold only in list items, never in paragraphs.** Bold (`**...**`) may appear only on the leading term of a list item. Do not add bold to words inside running paragraphs. The one exception is a lead-in label at the very start of a paragraph, such as `**TL;DR:**` / `**Short answer:**` — translate the label text (`**Resumen:**`, `**Kurzfassung:**`, `**要点:**`) and keep it bold, but add no other in-paragraph bold.
3. **Keep the list/paragraph structure identical to English.** If English used a bulleted list, keep a bulleted list; if it used a numbered list, keep numbers. Don't merge lists into paragraphs or vice versa.

## What NOT to Translate or Modify

### Never Change
- ALL `{{< ls-rawhtml >}}...{{< /ls-rawhtml >}}` blocks (CSS, JavaScript)
- ALL `<style>...</style>` and `<script>...</script>` blocks
- Shortcode names: `hextra/feature-card`, `hextra/hero-badge`, `hextra/section-headline`, `card`, `cards`, `lottie`, `force-dark`, `appstore-reviews`, `social-cards`, `author-byline`, `figure`, `app-details`, `app-store-badges`, etc.
- The dynamic app card `{{< ls-app-details product="..." >}}` (or `{{< ls-app-details ids="..." >}}`) — keep it exactly as-is; it fetches live App Store data and has no translatable text
- Shortcode parameter NAMES: `title=`, `subtitle=`, `icon=`, `style=`, `link=`, `image=`, `method=`, `options=`, `imageStyle=`, `lottie=`, `lottieWidth=`, `apps=`, `stars=`, `cols=`, `border=`
- Product names: EVERAPPZ, Evervideo, Evermusic, Flacbox, Evertag, Everdisk
- CSS classes (anything with `hx:`, `hextra-`, etc.)
- HTML structure: `<div>`, `<span>`, `<br>`, `<a>` tags and their attributes
- HTML entities in layout: `&nbsp;`, `<br class="hx:sm:block hx:hidden" />`
- URLs: all `href`, `link`, `src` values
- Icon names: `icon="code"`, `icon="shield-check"`, etc.
- Image paths and processing options
- Form `action=` URL, `method=`, `name=`, `class=`, `id=` attributes
- The honeypot div (`position: absolute; width: 0; height: 0; overflow: hidden;`)

### App UI Menu Items (IMPORTANT)

When the post references app menu items (e.g., **Settings**, **Connections**, **Music Library**, **Audio Player**, **Local Files**, **Equalizer**, **More actions**, etc.), use the official translated UI strings from the app's localization files.

**Localization files location:** `/Users/artem/Documents/Projects/myproject/MyApp/Localization/all/{lang}.lproj/Localizable.strings`

**Pre-extracted reference:** `scripts/ui_translations.json` — the app's exact labels (about 370 UI terms: screens, tabs, buttons, settings, settings paths and compound labels such as "Delete from library" or "Save playback queue") for all 32 languages, copied from the app's `Localizable.strings`. Use this file first. Never invent or "improve" a label: if a term is missing, take it from the app's localization file and add it here with the app's exact value.

**Everdisk is a separate app:** its labels are not in this table. For Everdisk posts (`everdisk` paths and the `how-to-set-up-*-server-on-iphone-ipad-*` howtos), take labels from Everdisk's `AirDrive/AirDrive/Localizable.xcstrings` (website `pt` = `pt` there too, `no` = `nb`, `zh-cn` = `zh-Hans`, `zh-tw` = `zh-Hant`).

**Names the app never translates:** audio effect names, effect slider/parameter names and all preset names (equalizer, volume normalization Light/Standard/Strong/Night, effect and DSP presets) are plain English strings in the app, e.g. Compressor, Reverb, Threshold, Wet mix, Delay time, Classic Wah. When a post names one of them as a control or preset, keep the English name (a short gloss in parentheses is fine). Labels the app does translate stay translated: "Audio effects", "Volume normalization", "Equalizer", "Preamplifier", "Manual", "Auto", "Sample rate", "Time", "Speed" and the playback engine names Standard/Universal/Sound FX. Picture-in-Picture uses the app's label for the language.

**Address style (same as the apps, which follow Apple per locale):** informal in `de` (du), `es` (tú), `it` (tu), `nl` (je), `sv`/`da`/`no` (du), `fi` (sinä), `pl` (ty), `zh-cn`/`zh-tw` (你); formal or polite everywhere else: `fr` vous, `pt` European formal third person, `ca` vós, `cs`/`sk` vy, `hr` vi, `hu` Ön, `ro` dumneavoastră, `ru`/`uk` вы/ви, `el` εσείς, `tr` siz, `id`/`ms` Anda, `hi` आप, `ar` polite MSA, `he` gender-neutral plural, `ja` です/ます, `ko` polite 해요/합니다, `th` คุณ with polite requests, `vi` bạn with polite requests. Use the same form on every page of a language and never mix the two forms in one page.

**Complete translations:** a translation must cover the whole English post: every section, step, list item, table, FAQ entry and image card. Don't shorten or summarize.

**No em-dashes (—, Chinese/Japanese ——, or a spaced en-dash " – " used as a dash) anywhere on the site**, in English posts and every translation: use a period, comma, colon or parentheses instead, as natural in the language (Russian/Ukrainian copula sentences are rephrased or use a colon). List items are written `- **Label**: description` (zh/ja `：`, fr ` :`). Hyphens in words and number ranges are fine.

**Regional standard:** write each language as used in its main country, like the app: `es` = Spain (not Latin America), `fr` = France (not Canada), `pt` = Portugal (European Portuguese: ficheiro, ecrã, utilizador, definições, transferir, partilhar, "a reproduzir"; never Brazilian arquivo, tela, usuário, configurações, baixar, compartilhar or gerunds), `zh-tw` = Taiwan, `zh-cn` = mainland China.

**Language folder mapping:**
- Most languages use their code directly: `es.lproj`, `fr.lproj`, `de.lproj`, etc.
- Exceptions: `no` → `nb.lproj`, `zh-cn` → `zh-Hans.lproj`, `zh-tw` → `zh-Hant.lproj` (`pt` → `pt.lproj`, which is European Portuguese)

**How to use:** When you encounter a UI term like **Settings > Audio Player > General** in the English post, look up "Settings", "Audio Player", and "General" in the localization reference and replace with their translated equivalents. If a term is not found in the localization files, translate it naturally.

### Special Cases
- `EVERAPPZ` headline — keep as-is (brand name)
- App Store review shortcode — keep as-is (reviews are in original language)
- `press-carousel` shortcode — keep as-is
- `social-cards` shortcode — keep as-is
- `lottie` animations — keep as-is

### Page Bundle Images (IMPORTANT)
Hugo page bundles are language-scoped. Images stored alongside `_index.md` (e.g., `heroimage/`, `screenshots/`) are only served for the English page. Translated pages cannot access them via relative paths.

**Rule:** Move images from the page bundle to `static/` and use absolute paths in BOTH the English source and all translations:
1. Move `content/<section>/<page>/image.png` → `static/<section>/<page>/image.png`
2. Update the English `_index.md` to use the absolute path: `![](/section/page/image.png)`
3. All translated `_index.XX.md` files use the same absolute path

This applies to:
- Markdown images: `![](image.png)` → `![](/section/page/image.png)`
- Shortcode `image="./..."` parameters → `image="/section/page/..."`
- Any `image="./..."` in shortcodes like `hextra/hero-container`, `hextra/hero-badge`, `card`, etc.

**Example (blog post):**
- Move: `content/blog/my-post/diagram.png` → `static/blog/my-post/diagram.png`
- English & all translations use: `![](/blog/my-post/diagram.png)`

For product pages with `heroimage/` and `screenshots/` subdirectories:
- Move: `content/products/evermusic/heroimage/` → `static/products/evermusic/heroimage/`
- English & all translations use: `image="/products/evermusic/heroimage/hero_1200.png"`

## Character Encoding Rules

- ALWAYS use proper UTF-8 characters, NEVER HTML entities
- Correct: `à`, `é`, `ñ`, `ü`, `ö`
- Wrong: `&agrave;`, `&eacute;`, `&ntilde;`, `&uuml;`, `&ouml;`
- Exception: `&nbsp;` in layout HTML is OK (it's intentional for spacing)

## Quoting Rules (CRITICAL)

Hugo shortcode parameters and YAML frontmatter use ASCII double quotes `"` as delimiters. **Never place unescaped ASCII double quotes inside these values.** This causes Hugo build errors like `got positional parameter ... Cannot mix named and positional parameters`.

### In shortcode parameters (`title="..."`, `subtitle="..."`, `alt="..."`, `caption="..."`)
- **NEVER** use ASCII double quotes `"` inside the value
- Use single quotes `'`, angle brackets `«»`, corner brackets `「」`, or rephrase to avoid inner quotes
- Wrong: `title="My SanDisk shows "busy" error"`
- Correct: `title="My SanDisk shows 'busy' error"`
- Correct (CJK): `title="我的SanDisk显示「忙碌」错误"`
- Correct (Cyrillic): `title="Мой SanDisk показывает ошибку «занят»"`

### In YAML frontmatter (`title: "..."`, `description: "..."`)
- Same rule: **no ASCII double quotes inside the value**
- Wrong: `title: "How to fix "error" on iPhone"`
- Correct: `title: "How to fix 'error' on iPhone"`

### In keywords and tags arrays
- Each value is already wrapped in `["..."]` — no inner double quotes allowed
- Wrong: `keywords: ["fix "busy" error"]`
- Correct: `keywords: ["fix busy error"]`

## Example: Feature Card Translation

English:
```
{{< ls-glass-feature-card
    title="Built for You. Improved by You."
    subtitle=`We read all reviews and use your feedback to improve every update.`
    icon="code"
    style="background: radial-gradient(circle at 50% 80%, rgba(99,102,241,0.15), transparent);"
>}}
```

Spanish:
```
{{< ls-glass-feature-card
    title="Hecho para ti. Mejorado por ti."
    subtitle=`Leemos todas las reseñas y usamos tus comentarios para mejorar cada actualización.`
    icon="code"
    style="background: radial-gradient(circle at 50% 80%, rgba(99,102,241,0.15), transparent);"
>}}
```

Only `title` and `subtitle` VALUES changed. Everything else identical.

## Example: Hero Subtitle Translation

English:
```
{{< hextra/hero-subtitle >}}
<strong>Discover our apps that boost productivity,&nbsp;<br class="hx:sm:block hx:hidden" />and make daily tasks easier and more enjoyable.</strong>
{{< /hextra/hero-subtitle >}}
```

German:
```
{{< hextra/hero-subtitle >}}
<strong>Entdecken Sie unsere Apps, die die Produktivität steigern&nbsp;<br class="hx:sm:block hx:hidden" />und den Alltag einfacher und angenehmer machen.</strong>
{{< /hextra/hero-subtitle >}}
```

The `<strong>`, `&nbsp;`, `<br class="...">` tags stay exactly in place.

## Validation After Translation

1. Check YAML validity:
   - i18n files: `ruby -ryaml -e 'YAML.load_file("i18n/XX.yaml")'`
   - Content frontmatter (Ruby 3.1+ rejects an unquoted `date:` unless `Date` is permitted):
     `ruby -rdate -ryaml -e 'YAML.load(File.read(ARGV[0]).split(/^---$/)[1], permitted_classes: [Date])' content/path/_index.XX.md`
2. Build site: `hugo --quiet`
3. Check for HTML entities: `grep -oh '&[a-z]\{2,\};' content/_index.XX.md | grep -v 'nbsp\|amp'`
4. Check for broken shortcodes: `grep -rl 'HAHAHUGOSHORTCODE' public/`

## Current i18n Architecture

- `i18n/*.yaml` — 32 files, 60 keys each (theme UI + site-specific)
- `layouts/partials/custom/footer.html` — uses `{{ T "key" }}` for footer/cookie/legal strings
- `layouts/_shortcodes/social-cards.html` — reusable social media cards
- Content files use standard Hugo shortcodes with inline text (no i18n shortcodes in content)
- The `{{< t >}}` and `{{< tp >}}` shortcodes were REMOVED — they don't work reliably in Hugo (can't nest inside other shortcodes, break in headings)


Skip: `content/auth/` (skip entirely)
