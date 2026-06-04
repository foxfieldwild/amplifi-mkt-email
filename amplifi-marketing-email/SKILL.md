---
name: amplifi-marketing-email
description: Create Amplifi-branded HTML marketing emails (newsletters, thought-leadership sends, product announcements, event and webinar invites) that render reliably across email clients. Applies Amplifi's color palette, logo usage, and house writing style. Use whenever someone asks to write, build, design, or format an Amplifi marketing email, campaign send, or email newsletter, or when the Amplifi Campaign Creator passes in copy that needs to become a finished HTML email.
---

# Amplifi marketing email builder

Turn campaign content into a finished, on-brand HTML email that renders correctly
in Gmail, Outlook, Apple Mail, and on mobile. This skill carries Amplifi's brand
colors, logo rules, email-build best practices, and writing style so the output
looks and sounds like Amplifi every time.

This skill is often invoked from Amplifi's **Campaign Creator** project, which
supplies the topic, audience, and body copy. When copy is provided, your job is
to shape it into the right template, apply house style, and produce clean HTML.
When copy is not provided, draft it first (see "If you are also writing the copy").

## Workflow

Follow these steps in order.

### 1. Gather the inputs

You need, at minimum:

- **Email type** - thought-leadership / newsletter, product announcement, or event / webinar invite. If unclear, infer from the content and state your choice.
- **Audience** - who receives this (e.g. insurance CDOs, existing clients). Shapes tone and framing.
- **Core message and body copy** - the actual content. If the Campaign Creator passed it in, use it.
- **Primary call to action** - the one action you want the reader to take, plus its destination URL.
- **Logo URLs** - hosted PNG/JPG for the dark-on-light and light-on-dark logo variants (see "Logos in email" below). Ask if not supplied; do not block on it - use the placeholders and flag them.

If a required input is missing and you cannot reasonably infer it, ask one
consolidated question rather than guessing on something that matters.

### 2. Pick the template

| Email type | Template file | Use when |
|------------|---------------|----------|
| Thought-leadership / newsletter | `templates/thought-leadership.html` | Sharing a point of view, article, or insight. Matches the reference example. One primary read-more CTA. |
| Product announcement | `templates/product-announcement.html` | Launching or updating an offering. Feature highlights plus a single CTA. |
| Event / webinar invite | `templates/event-webinar.html` | Driving registrations. Date / time / location block plus a register CTA. |

Reusable blocks (buttons, callouts, highlight lines, dividers, two-column
feature rows) live in `templates/components.html`. Pull from there rather than
reinventing markup.

### 3. Apply brand and style

Before writing any copy or markup, load the reference files:

- `references/brand-standards.md` - colors, logo usage, the "magenta is the singular hero" rule.
- `references/house-style-rules.md` - how Amplifi writes (punctuation, tone, capitalization, banned words).
- `references/email-best-practices.md` - how to build HTML that survives email clients, plus marketing best practices (subject lines, preheader, CTA, deliverability, accessibility).

The non-negotiables you will get wrong if you skip the references:

- **Magenta (`#F005A2`) is the only accent.** CTAs and one or two emphasis moments. Never decorate with it. Everything else is ink, slate, and white. If magenta is everywhere, it stops working.
- **High contrast first.** Dark text on light, light text on dark. Color sits on top of a contrast foundation, it is not a substitute for it.
- **Sentence case for every heading and subject line.** Never Title Case, never ALL CAPS.
- **No em dashes, en dashes, or `--`.** Use commas, colons, "to" for ranges, or rewrite. This is the single most common house-style miss.
- **Buyer-perspective, no marketing-speak.** Cut "leverage," "unlock," "accelerate," "world-class," "synergy," etc. The reader is the protagonist, not Amplifi.

### 4. Build the email

- Copy the chosen template and fill in every `{{PLACEHOLDER}}`.
- Keep the table-based structure and inline styles intact. Do not switch to `<div>`/fl/grid layout, do not move styles out to external CSS. Email clients need this.
- Write a subject line (max ~50 chars) and preheader (~90 chars). Both go at the top of the template.
- Use exactly one primary CTA. Secondary links are fine inline, but only one button.
- Replace `{{LOGO_URL_DARK}}` (logo for light backgrounds, e.g. header) and `{{LOGO_URL_LIGHT}}` (logo for dark backgrounds, e.g. footer) with the hosted image URLs. If you do not have them, leave the placeholders and tell the user exactly what to replace.
- Fill `{{UNSUBSCRIBE_URL}}`, `{{PREFERENCES_URL}}`, and the physical mailing address. A compliant footer is required.

### 5. Verify before delivering

Run through `references/email-checklist.md`. At minimum confirm:

- One CTA, magenta only where it belongs, sentence case throughout, zero em/en dashes.
- Every placeholder is filled or explicitly flagged.
- Subject + preheader present; alt text on every image; footer has unsubscribe and address.
- Output is a single complete HTML document the user can paste into their ESP.

Deliver the finished HTML. If any placeholders remain (typically logo or link
URLs), list them clearly so the user knows what to swap in.

## Logos in email

Email clients (Gmail, Outlook in particular) do not reliably render SVG, so the
ideal is **hosted raster images** (PNG with transparent background, or JPG),
never inline SVG. Two logo slots:

- Header (light background): the **dark** wordmark. Placeholder `{{LOGO_URL_DARK}}` - still needs a hosted URL.
- Footer (dark background): the **white** wordmark. Currently wired to Amplifi's hosted SVG: `https://goamplifi.com/dist/images/svgs/amplifi-logo.svg`.

Important caveat on the current footer logo: it is an **SVG**, which renders in
Apple Mail but shows blank in Gmail and Outlook. For any broad send, export a
transparent **PNG** from that SVG and replace the URL. The `alt="Amplifi"` text
keeps the brand legible even where the image fails.

Recommended PNG export: 2x resolution for retina (e.g. display at 110px wide,
export at 220px), transparent background, hosted on a stable HTTPS URL (the
Amplifi site or a CDN). Always set the displayed `width`/`height` and meaningful
`alt="Amplifi"`.

## If you are also writing the copy

When no body copy is supplied, draft it before building, following
`references/house-style-rules.md`. Structure for a thought-leadership send:

1. **Subject line** - sentence case, ~50 chars, specific, no clickbait, no emojis.
2. **Preheader** - ~90 chars that extend the subject, not repeat it.
3. **Headline** - the magenta hook. One sharp idea.
4. **Subhead** - one line that sharpens the tension.
5. **Body** - short paragraphs. Lead with the reader's problem, name the stakes, then the insight. Buyer-perspective throughout.
6. **One CTA** - a single clear action ("Read the article").
7. **Sign-off** - "The Amplifi Team" plus the standing tagline.

Apply the wince test: would John or Tony nod or wince reading this? If wince, rewrite.

## Files in this skill

- `SKILL.md` - this file.
- `references/brand-standards.md` - Amplifi visual identity (colors, logo).
- `references/house-style-rules.md` - Amplifi writing rules.
- `references/email-best-practices.md` - email HTML + marketing best practices.
- `references/email-checklist.md` - pre-send verification list.
- `templates/thought-leadership.html` - newsletter / point-of-view send.
- `templates/product-announcement.html` - launch / update send.
- `templates/event-webinar.html` - registration-driving send.
- `templates/components.html` - reusable, copy-paste email blocks.
- `examples/insurance-data-risk.html` - a fully filled-in reference build.
