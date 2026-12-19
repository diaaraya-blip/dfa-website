# DFA website playbook

## Brand
- DFA Business Development · Diaa Abu Rayya (English name only on the site).
- Black #060706, gold #D4AF63, olive #9DB061 · Cinzel headings, Inter body. Dark in every theme.
- WhatsApp +971 58 588 5603 · diaa.raya1@outlook.com

## Rules
- Every figure has a named source; no invented stats, reviews or results.
- Asking-price indices are labelled as asking prices.
- No promised returns. A past-performance disclaimer goes in the footer.
- DFA is not RERA-licensed: the page gives market information and marketing only, with no Dubai listings or ads that need a Trakheesi permit.

## Mistakes found and fixed
- Flex items shrank and overlapped in the phone menu → `flex:none` on nav links.
- A `padding` shorthand on `.wrap` sections removed the side gutters → use `padding-block`.
- The light system theme broke the brand look → force `color-scheme: dark`.
- Cinzel headlines left a word alone on a line → shorter headline and clamp() sizes.

## Test checklist
1. Desktop at 1366 and phone at 390 screenshots, with no horizontal scroll.
2. No console errors.
3. WhatsApp links open wa.me/971585885603.
4. Each number matches its source link.

## Still open
- Official yearly totals for Umm Al Quwain.
- Diaa's portrait photo.
- Hosting on his own domain.
