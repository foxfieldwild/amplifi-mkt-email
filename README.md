# Amplifi marketing email skill

A shareable Claude skill that turns campaign content into finished, on-brand
Amplifi HTML marketing emails: thought-leadership sends, product announcements,
and event / webinar invites. It carries Amplifi's color palette, logo rules,
email-build best practices, and house writing style.

It is designed to be called from Amplifi's **Campaign Creator** Claude project,
which supplies the topic, audience, and copy. It also works standalone.

## What's in the skill

```
amplifi-marketing-email/
├── SKILL.md                          # how Claude uses the skill (start here)
├── references/
│   ├── brand-standards.md            # colors, logo, "magenta is the singular hero"
│   ├── house-style-rules.md          # how Amplifi writes
│   ├── email-best-practices.md       # HTML email + marketing best practices
│   └── email-checklist.md            # pre-send verification list
├── templates/
│   ├── thought-leadership.html       # newsletter / point-of-view (matches the example)
│   ├── product-announcement.html     # launch / update
│   ├── event-webinar.html            # registration-driving invite
│   └── components.html               # reusable copy-paste blocks
└── examples/
    └── insurance-data-risk.html      # a fully built reference email
```

## Share it: build the zip

Colleagues install the skill by uploading a zip into their Claude instance, so
the deliverable is `amplifi-marketing-email.zip` containing the skill folder.

To rebuild it after a change:

```bash
zip -r amplifi-marketing-email.zip amplifi-marketing-email -x '*.DS_Store'
```

## Install it (for colleagues)

1. Get `amplifi-marketing-email.zip`.
2. Upload it as a skill into your Amplifi Claude project (or unzip it into your
   Claude Code skills directory, e.g. `~/.claude/skills/amplifi-marketing-email/`).
3. Ask Claude to write an Amplifi marketing email, or call it from Campaign
   Creator. The skill triggers automatically when the request is about building
   an Amplifi marketing email.

## Before the first real send: set the logo URLs

Email clients do not reliably render SVG, so the ideal logos are hosted PNGs.

- **Footer (white wordmark, dark background):** wired to Amplifi's hosted SVG,
  `https://goamplifi.com/dist/images/svgs/amplifi-logo.svg`. This renders in
  Apple Mail but is **blank in Gmail and Outlook**. Export a transparent PNG
  from that SVG and replace the URL before any broad send.
- **Header (dark wordmark, light background):** still uses the
  `{{LOGO_URL_DARK}}` placeholder. Host a dark transparent PNG and set it.

Host transparent PNGs (2x resolution for retina) on a stable HTTPS URL and
hard-code them into the templates so every send uses them automatically.

## Keeping it current

`references/brand-standards.md` and `references/house-style-rules.md` are copies
of Amplifi's canonical docs. When those change, update the copies here and
rebuild the zip so everyone's skill stays in sync.
