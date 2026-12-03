# ReQuisite

Public archive of ReQuisite, Chelsea Wilson's daily daily read on data, AI and people, styled to match requstudio.com and published with GitHub Pages (Jekyll).
Each ReQuisite is a Markdown file in `_posts/` named `YYYY-MM-DD-requisite.md`. The daily scheduled task adds one file per day, following the house format in `EDITORIAL.md` (length limits, story selection, voice and the email subject line). Change `EDITORIAL.md` to change how editions read; `.github/scripts/check_posts.py` enforces its limits for posts dated from 2026-12-04.

URLs once GitHub Pages is on:
- Archive of all ReQuisites: https://presadiva.github.io/requisite/
- Always the newest ReQuisite: https://presadiva.github.io/requisite/latest/
- RSS, all ReQuisites: https://presadiva.github.io/requisite/feed.xml
- RSS, newest ReQuisite only: https://presadiva.github.io/requisite/latest.xml

`hostinger-embed.html` is the card for the ReQuired Reading page (paste into a Hostinger "Embed code" element). It is not part of the site build. It reads the newest edition's title, link and Top 3 from https://presadiva.github.io/requisite/latest.json, which the site builds from the newest post.

## Email newsletter

The sign-up forms post to Buttondown (https://buttondown.com). To turn email delivery on:
1. Create a Buttondown newsletter named ReQuisite. If the username is not `requisite`, change `newsletter.username` in `_config.yml` and the two URLs in `hostinger-embed.html`.
2. Add Buttondown's RSS-to-email feature (the email subject is the post's `subject:` front matter, falling back to its title) and point it at https://presadiva.github.io/requisite/latest.xml so each new edition is emailed automatically.
   `latest.xml` only ever carries the newest weekday (Monday to Friday) edition, so the newsletter goes out on weekdays only. Weekend editions are still published on the website; Buttondown simply sees no new item on Saturday or Sunday. To email every day again, remove the weekday filter in `latest.xml`.
3. In Buttondown, pick the plainest email template so its own header and footer don't double up with ReQuisite's. Buttondown still adds its unsubscribe footer.

### How the email is designed

`latest.xml` builds the email with `_includes/email-edition.html`, styled to match requstudio.com. Each section gets its own color, icon and one-line description from `_data/requisite_sections.yml`; the icons are in `assets/img/icons/`. To check how the newest edition will look as an email, open https://presadiva.github.io/requisite/email-preview/.

The layout reads the edition's existing Markdown format, so the daily task does not need to change. It relies on: `## Section name` headings, a bulleted list under "Top 3 today", each story starting with a bold headline on its own line, and lines beginning `Why it matters:` and `Source:`. A section whose heading matches nothing in the data file appears in purple.


The daily task may add an optional "## Off the beaten path" section for credible research and reporting outside the mainstream news cycle. It has its own color, icon and description in the email (`_data/requisite_sections.yml`, `assets/img/icons/offbeat.png`) and on the site (`assets/js/brief.js`, `assets/css/brief.css`).

### Look and feel

The email and the website share one brand language taken from requstudio.com: warm paper background, ink header bar, Manrope headlines, mono numbered labels, white cards and small corner radii (6 to 8px). Sections are told apart by the full-width page background, which alternates two muted tones (#F1EEF2 and #F3F0EA), with a bold 3px ink line across the top of each section. Only the footer is dark, so dark always means the end. Each section's own colour, taken only from the requstudio.com palette, appears as accents: the 3px top line on each card, its icon tile, card tag and story number. The email masthead and section icons are images in `assets/img/` so they look the same in every mail app. Section accents are in `_data/requisite_sections.yml` (email) and the `[data-topic]` rules in `assets/css/brief.css` (site); the background alternation is in `_includes/email-edition.html` and `assets/js/brief.js`.

### Checks and safeguards

- `.github/scripts/check_posts.py` validates every post (front matter, the allowed section headings, no raw HTML, no em dashes, no empty sections). Run it locally with `python3 .github/scripts/check_posts.py`.
- `ci/build.yml.example` is a GitHub Actions workflow that runs that check, builds the site with the Pages builder, and checks the email feed. To turn it on, move it to `.github/workflows/build.yml` (GitHub's web editor can do this; the automated task cannot push workflow files).
- `future: true` in `_config.yml` makes sure a post dated 07:30 later the same day is still published when the task runs earlier in the morning.
- Sections with no news are left out of the edition. The home page archive list is paginated (10 per page, `assets/js/archive.js`).
- Section looks: `_data/requisite_sections.yml` (email) and `assets/js/brief.js` plus `assets/css/brief.css` (site). Unknown headings fall back to a neutral grey "More" look in the email.

### Daily infographic

An edition can open with a "Today in numbers" panel on the website and in the email. It is optional and comes from an `infographic` block in the post's front matter; posts without it look exactly as before. The site version is `_includes/infographic.html` (styles at the end of `assets/css/brief.css`); the email version is a table inside `_includes/email-edition.html` (no SVG, so it survives mail apps). `.github/scripts/check_posts.py` checks the block.

Every panel has the same frame: a `headline` (optional gold `highlight`), one hero `number` (8 characters or fewer) with a `label`, an optional `marked_label` pill, a picture chosen with `visual`, and up to 3 `tiles` (`number`, `label`, `section`: security, products, data, workforce, policy, environment, offbeat or other). Pick the picture that fits the day's data:

| `visual` | Use it for | Extra fields |
|---|---|---|
| `dots` | A count from 1 to 300, some of them highlighted | `dots_total`, `dots_marked` |
| `scale` | A big total shown as units | `units` (1 to 300), `unit_label` (e.g. "Each square = $1 billion"), optional `units_marked` |
| `bar` | A part of a whole | `bar_value`, `bar_max`, optional `bar_label` |
| `ring` | One standout percentage | `percent` (0 to 100), optional `ring_label` |
| `compare` | Before and after, or two things side by side (second is highlighted) | `items`: 2 of `{label, value, display}`, optional `items_label` |
| `ranking` | 2 to 5 things compared, biggest first (first is highlighted) | `items`: 2 to 5 of `{label, value, display}`, optional `items_label` |
| `countdown` | Days left until a deadline | `days` (1 to 120), `deadline_label` |
| `timeline` | A story told in dated steps (last is highlighted) | `events`: 2 to 5 of `{date, label}` |
| `none` | The number speaks for itself | none |

`value` is the plain number used to size bars; `display` is how it is written (e.g. `value: 4.649`, `display: "$4.65B"`).

```yaml
infographic:
  headline: "A run on the exchange."
  number: "$3.64B"
  label: "net outflow from Binance in under 10 hours after withdrawals resumed"
  visual: compare
  items:
    - {label: "Deposits", value: 1.01, display: "$1.01B"}
    - {label: "Withdrawals", value: 4.649, display: "$4.65B"}
  items_label: "November 1, 06:00 to 15:30 UTC"
  tiles:
    - {number: "2", label: "critical Langflow flaws, CVSS 9.8", section: security}
```

In the email every picture has a mail-safe version (bars as table cells, the timeline as rows); `dots` and `scale` show only their numbers and captions there.

Every number must come from a source linked in that day's edition. Dot positions are spread automatically and carry no meaning.

### Header and footer

The header shows only the ReQu Studio / ReQuisite brand and the Subscribe button. The site links (Latest, All ReQuisites, RSS, ReQu Studio) are in the footer (`_layouts/default.html`).
