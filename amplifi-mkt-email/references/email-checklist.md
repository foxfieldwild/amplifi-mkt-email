# Pre-send checklist

Run this before delivering any Amplifi email. Every item must pass.

## Brand

- [ ] Magenta (`#F005A2`) used only for the CTA and at most one or two emphasis moments. Not decorative.
- [ ] High contrast everywhere: dark text on light, white text on dark footer.
- [ ] Logo present in header (dark variant on light) and footer (white variant on dark).
- [ ] Colors match the palette in `brand-standards.md`. No off-brand colors.

## Writing (house style)

- [ ] Zero em dashes (—), en dashes (–), or `--`. Hyphens, commas, colons, or "to" only.
- [ ] Sentence case for the subject line and every heading. No Title Case, no ALL CAPS.
- [ ] No banned marketing-speak: leverage, unlock, accelerate, transform, synergy, best-in-class, world-class, mission-critical, paradigm shift.
- [ ] Buyer-perspective: the reader is the protagonist, not Amplifi.
- [ ] No hedging filler ("I think," "perhaps," "it's worth noting that").
- [ ] Numbers: "one" spelled out, 2 and up as numerals. Ranges use "to," not dashes. Currency symbol precedes the numeral ($50K).
- [ ] Acronyms spelled out on first use.
- [ ] Passes the wince test.

## Structure and content

- [ ] Subject line present, sentence case, ~30 to 50 chars.
- [ ] Preheader present, ~40 to 90 chars, does not just repeat the subject.
- [ ] Exactly one primary CTA. Action-first, specific destination URL.
- [ ] Sign-off and tagline present.

## Technical (renders across clients)

- [ ] Table-based layout, inline styles. No div/flex/grid layout, no external CSS.
- [ ] 600px centered container.
- [ ] Web-safe font stack.
- [ ] Every image has explicit width/height and `alt` text. Email is legible with images off.
- [ ] CTA is a bulletproof button (table cell + padded link + VML for Outlook), not an image.
- [ ] No background images carrying essential content.

## Compliance and placeholders

- [ ] Footer has an unsubscribe link and a physical mailing address.
- [ ] All `{{PLACEHOLDERS}}` filled, or any remaining ones listed for the user.
- [ ] Logo URLs (`{{LOGO_URL_DARK}}`, `{{LOGO_URL_LIGHT}}`) and link URLs are real or flagged.
- [ ] Output is one complete, valid HTML document ready to paste into the ESP.

## Reminder to the user

Tell the user to send a test to themselves and check Gmail (web + mobile),
Outlook, and Apple Mail before the real send.
