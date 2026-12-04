---
name: multilingual-wolof-arabic
description: "Use when writing or reviewing UI strings, translations, content or AI replies. Default language set is French, English and Wolof (Wotoyi: FR default, EN, Wolof). Arabic and RTL layouts are an optional module, used only when a project explicitly includes Arabic."
---

# Multilingual FR / EN / Wolof (+ optional Arabic/RTL module)

## Default set
- Wotoyi: **French (default), English, Wolof**, including the AI. No Arabic and no RTL requirement.
- AUTOBUZY (US): English. Other projects: use the languages listed in the project's `PROJECT.md`; if unclear, ask once.
- **French**: default for Senegal. **Wolof**: Latin script, official orthography (CLAD: é, ë, ñ, ŋ, double consonants/vowels), natural Dakar code-switching accepted for marketing, cleaner Wolof for UI. **English**: simple international.
- Vocabulary: "oto/woto" (car), "auto"/"voiture" in French; avoid "car" (= bus in Senegal). Prices: `1 500 000 FCFA` (space thousands separator in FR).
- Never claim Wolof (or Arabic) is verified unless a native speaker checked it: mark 👤.

## Code
- Every string through `__()`/`esc_html__()`/`_n()` with the right text domain; no concatenated sentences, use placeholders `%1$s`.
- Locale codes: `fr_FR`, `wo` (Wolof, add if missing), `en_US`. `hreflang` on public pages for the project's languages only.
- Fonts must include Wolof diacritics (ë, ñ, ŋ).
- Dates/numbers: `date_i18n`, `number_format_i18n`.

## AI replies
Detect the user's language from the message, answer in it; if Wolof confidence is low, answer in simple Wolof + French. Voice notes: transcribe, show the transcript to staff. Really test Wolof; never present untested Wolof as validated.

## Optional module: Arabic / RTL (only if a project explicitly includes Arabic)
- Arabic: Modern Standard Arabic, locale `ar`.
- RTL: `dir="rtl"` from `is_rtl()`, CSS logical properties (`margin-inline-start`, `inset-inline-end`, `text-align: start`), mirror arrow icons only.
- Fonts with Arabic glyphs (fallback stack); add `ar` to `hreflang`.
- Do not apply this module to Wotoyi unless the owner changes that decision in writing.
