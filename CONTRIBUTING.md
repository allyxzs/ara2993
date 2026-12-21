# Contributing to ARA 2993 · Everyday Guide

Thank you for helping homes stay ready for everyday celebrations.

## Ground rules
- **Local-first:** no accounts, no tracking, no network calls for user data. Routines, lists, budgets and guest notes stay in the browser unless the user exports them.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. If you add a routine, checklist or message in one language, add it in all three in the same change.
- **Real, specific content:** prefer concrete quantities, times and steps ("15-minute reset", "two of each staple") over vague advice.
- **Accessibility:** keyboard navigation, visible focus, sufficient contrast, labels for every control, and text that works at 200% zoom.
- **Privacy:** never commit real addresses, door codes, guest health details or photos. Use fictional examples.

## Before you open a pull request
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

2. Open `index.html` locally and try the changed flow in EN, PT and ES.
3. Check `docs/guide.md` and `examples/scenarios.md` still match the behaviour.
4. Keep commits small and descriptive; one topic per commit.

## Good first contributions
- A new weekly rhythm for small apartments or shared houses, in all three languages.
- Pantry staple lists for another cuisine, with quantities for 4–6 guests.
- A recovery checklist for the morning after a party.
- Translation fixes that keep terminology consistent across README, guide and scenarios.

## Reporting problems
Describe the browser, the language selected, the steps to reproduce, and what you expected. Do not include private guest information in issues.
