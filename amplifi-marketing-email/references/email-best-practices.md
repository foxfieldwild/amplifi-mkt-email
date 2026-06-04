# Email build and marketing best practices

How to build Amplifi HTML emails that render correctly across clients and perform
as marketing. Read alongside `brand-standards.md` (colors, logo) and
`house-style-rules.md` (words, tone).

## The hard constraints of HTML email

Email clients are years behind browsers. Build defensively.

- **Tables for layout, not divs.** Use nested `<table>` for structure. No flexbox, no grid, no CSS positioning. Outlook (Word rendering engine) ignores most modern CSS.
- **Inline your styles.** Put critical styles inline on each element (`style="..."`). A `<style>` block in `<head>` is a progressive enhancement only (Gmail strips much of it; Apple Mail honors it). Never rely on external stylesheets.
- **600px max content width.** The single-column body sits in a 600px centered container. Mobile collapses it to full width.
- **Single column.** Multi-column rarely survives mobile. Where you need two columns (feature rows), use a table that stacks on small screens, and accept that older Outlook may not stack.
- **Web-safe fonts only.** Amplifi has no email webfont yet, so use a system stack: `-apple-system, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`. Custom fonts do not load in Outlook/Gmail; the stack is the fallback that everyone actually sees.
- **No background images for anything important.** Outlook drops them. Use solid background colors. If you must use a background image, set a `bgcolor` fallback.
- **Set explicit width and height on images**, and always include `alt` text. Many clients block images by default, so the email must read with images off.
- **Bulletproof buttons.** Build CTAs as a styled table cell with a padded `<a>`, plus VML for Outlook (see `components.html`). Do not use an `<img>` as a button.
- **Use `&nbsp;` and tables for spacing**, or padding on cells. Margins are unreliable.

## Required structure of every Amplifi email

1. **Preheader** - hidden preview text (~90 chars) at the very top of `<body>`, before the visible content. Extends the subject; do not repeat it. Hide with inline styles (`display:none;max-height:0;overflow:hidden;`) plus trailing whitespace so the client preview does not pull body copy.
2. **Header** - light surface (`#F5F6F8` slate-50 or white), Amplifi logo. The reference layout right-aligns the logo.
3. **Hero** - the magenta headline (`#F005A2`) plus a dark subhead. One idea.
4. **Body** - short paragraphs in ink (`#10131E`) on light. At most one or two magenta highlight lines for emphasis.
5. **CTA** - one primary button or arrow-link in magenta.
6. **Sign-off** - "The Amplifi Team" plus the standing tagline ("Helping insurers build trusted data foundations" or audience-appropriate variant).
7. **Footer** - dark surface (`#10131E` ink), white logo, unsubscribe + preferences links, and physical mailing address.

## Color application (from brand-standards.md)

- Accent / CTA / one emphasis: magenta `#F005A2`, hover `#C7048A`.
- Magenta wash for soft callout backgrounds: `#FDE5F1`.
- Body text on light: ink `#10131E`. Secondary text: slate-600 `#4A4D5C`.
- Light surfaces: white `#FFFFFF`, slate-50 `#F5F6F8`. Borders/dividers: slate-100 `#E5E7EB`.
- Dark footer surface: ink `#10131E`; text on it: white, with slate-400 `#8B8E9A` for the fine print.
- **Magenta is the singular hero.** If you have used it more than twice in one email, remove one. CTA always wins; emphasis lines are optional.

## Subject line and preheader

- **Subject:** sentence case, roughly 30 to 50 characters, specific and concrete. State the value or the tension. No emojis, no ALL CAPS, no clickbait, no "Re:" tricks, no spammy words ("free," "act now," "$$$"). Front-load the meaningful words; mobile truncates.
- **Preheader:** roughly 40 to 90 characters. A second line that earns the open. Never "View in browser" or a repeat of the subject as the first thing the reader sees.

## Call to action

- **One primary CTA per email.** Competing CTAs lower clicks. Inline text links are fine, but only one button.
- Action-first, sentence case, specific: "Read the article," "Reserve your seat," "See what changed." Not "Click here," not "Submit."
- Make the button obviously tappable: minimum 44px tall touch target, generous padding, magenta fill, white text.
- The destination URL must match the promise. Use tracked links (UTM) where your ESP supports it.

## Accessibility

- Real text, not text baked into images. Images can be blocked; text always renders and is screen-reader friendly.
- Meaningful `alt` on informative images; `alt=""` (empty) on purely decorative ones.
- Sufficient contrast: ink on white and white on ink both pass. Do not put slate-400 text on white for anything that must be read.
- Logical heading order; one `<h1>` (the hero headline).
- Set `lang` on `<html>` and a sensible `role="article"` wrapper.

## Deliverability and compliance

- **Every send needs an unsubscribe link and a physical mailing address** in the footer (CAN-SPAM, and good practice for UK GDPR / PECR). The reference footer shows Marlborough House, 4A Holly Walk, Leamington Spa, CV32 4XP - confirm the current address per send.
- Keep the HTML lean; bloated or broken markup hurts inbox placement.
- Always include real text (image-only emails get filtered).
- Provide a plain-text alternative where the ESP supports it.
- "View in browser" link is optional but helpful for clients that mangle the render.

## Mobile

- Single column, 600px desktop, full width on mobile.
- Body text 16px minimum; never below 14px.
- Tap targets 44px+.
- A small `<style>` media-query block in `<head>` can adjust padding and font sizes on small screens. Treat it as enhancement: the email must already work with the inline styles alone.

## Testing before you send

You cannot fully test from here, so the build must be correct by construction.
Tell the user to send a test to themselves and check Gmail (web + app), Outlook,
and Apple Mail (iOS) before the real send. See `email-checklist.md`.
