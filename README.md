# Diagnosing a hidden multi-language localization bug in Open Design's template panel

A short writeup of how I tracked down [nexu-io/open-design#1415](https://github.com/nexu-io/open-design/issues/1415).

## What was wrong

When using Open Design with the app language set to **Simplified Chinese (简体中文)**:

- The template creation panel's tab labels were correctly translated
- The "Design system" section was correctly translated
- But the **"Target platforms"** section header + the 6 platform cards (Responsive web, Desktop web, iOS app, Android app, Tablet app, Desktop app) and their hint descriptions stayed in **English**
- The adjacent **"Companion surfaces"** section + its toggle labels also stayed in English

The reporter filed this as "Chinese localization missing." It looked like a simple translation gap.

## Why it was broken (the actual surprise)

Two completely different bugs were stacked on the same panel:

**Bug 1: Hardcoded English strings.** The platform cards in `apps/web/src/components/NewProjectPanel.tsx` had a `DESIGN_PLATFORMS` array literally hardcoded with English `label` and `hint` fields:

```ts
const DESIGN_PLATFORMS = [
  { value: 'responsive', label: 'Responsive web', hint: 'One web experience adapted for...' },
  ...
];
```

Switching the app language did nothing because there were no i18n keys to translate. **This affected every language the app supports — all 18 of them**, not just Chinese.

**Bug 2: English placeholder values in `zh-CN.ts`.** The Companion surfaces section did use i18n keys (`'newproj.surfaceOptionsLabel'`, etc.). But the values in `apps/web/src/i18n/locales/zh-CN.ts` and `zh-TW.ts` were literally English text:

```ts
'newproj.surfaceOptionsLabel': 'Companion surfaces',  // ← in zh-CN.ts!
```

Someone added the keys with English text as placeholders, intending to translate them later, and forgot.

## The structural detail that made this invisible

Open Design's i18n locale files come in two shapes:

- **`en.ts` and `zh-CN.ts`** are explicit dictionaries — every key in `Dict` must be declared, no fallback magic.
- **All 16 other locale files** (`zh-TW`, `de`, `fr`, `ja`, `ko`, `ru`, etc.) start with `...en` spread. Missing keys silently fall back to English without TypeScript noticing.

So when someone adds a new i18n key with only an English value, German / French / Japanese / etc. users see English silently (via spread), and `zh-CN.ts` users see English (because that file explicitly stored English-as-placeholder). German + French + etc. were all "broken in English" — but no error or test failure caught this.

The bug was effectively **structurally invisible**: it manifested as "Chinese localization missing" only because one user happened to be using Chinese.

## The fix

1. **Add i18n keys** for the Target platforms section (14 new keys: section label/hint + 6 cards × label/hint each) to `apps/web/src/i18n/types.ts`.
2. **Refactor `DESIGN_PLATFORMS`** to store `keyof Dict` keys instead of hardcoded strings; `PlatformPicker` uses `useT()` at render time.
3. **Add proper Chinese translations** in `zh-CN.ts` (Simplified) and `zh-TW.ts` (Traditional), and **replace the English placeholder values** for the Companion surfaces keys.

Other locales (de, fr, ja, ko, etc.) automatically get the new keys via the `...en` spread fallback — they continue to display English defaults until native speakers contribute translations in follow-up PRs.

## The verification step that found 2 wording issues

After drafting Chinese translations, I ran each one through `translate.googleapis.com` (Simplified Chinese → English) and compared back to the original English. Two issues surfaced:

- **配套页面** (literally "supporting pages") for "Companion surfaces" — but the section includes OS widgets, not just pages. Changed to **配套界面** (companion interfaces).
- **面向浏览器的产品** (literally "browser-facing product") for "Browser-first product" — the original implies *priority*, not just orientation. Changed to **浏览器优先的产品** (browser-priority product).

Standard machine reverse-translation can catch these kinds of nuance gaps before a native-speaker reviewer ever sees the PR.

## Verified

- `pnpm guard` clean
- `pnpm --filter @open-design/web typecheck` clean
- 1016 web tests pass
- Manually verified in a locally-built app with `简体中文` selected: Target platforms and Companion surfaces sections now render fully in Chinese; switching to other languages keeps the existing fallback-to-English behavior intact

## Links

- Issue: [nexu-io/open-design#1415](https://github.com/nexu-io/open-design/issues/1415)
- PR: [nexu-io/open-design#1491](https://github.com/nexu-io/open-design/pull/1491)
- Other Open Design fix write-ups:
  - [Model selection fix (#1208)](https://github.com/MrRockySL/open-design-acp-model-selection-fix)
  - [Session lifecycle fix (#1286)](https://github.com/MrRockySL/open-design-acp-session-lifecycle-fix)
  - [Model badge fix (#1413)](https://github.com/MrRockySL/open-design-model-badge-stale-fix)
