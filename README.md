# Wycheproof Medical Centre, website prototype

One self-contained HTML file. No build step, no package manager, no dependencies
to install. Open `index.html` in a browser and it runs.

Built as a working prototype for the practice to review, not as a production
site. Treat it as a content and design specification that happens to be
clickable. Everything below is what a developer taking this over needs to know.

## What it is

- `index.html` is the whole site. Styles and script are inline. The only other
  files it uses are `favicon.png` and `apple-touch-icon.png`, copies of the logo
  for browser tabs, search results and phone home screens.
- Fifteen pages: home, appointments, after hours, services, medicals, our team,
  aged care, new patients, MyMedicare, practice policies, AI scribe, privacy policy, terms of use, work with
  us, contact. The AI scribe page is linked from practice policies, new
  patients and the footer rather than the main menu.
- Two webfonts from Google Fonts: Lexend for body text, Literata for headings.
  Nothing else is fetched from anywhere.
- Responsive. Verified with no horizontal overflow at 360, 390, 768 and 1024px.

## Important: this is a single-page app, and a real site should not be

Navigation is client side, using the URL hash (`#/appointments`, `#/contact`).
That was the right call for a prototype in one file. It is the wrong call for a
live clinic website, because:

- Search engines index one page, not twelve. A patient searching for
  "Wycheproof doctor after hours" should land on the after hours page.
- Hash URLs cannot be shared or linked to reliably from directories.
- Google Business Profile, healthdirect and the practice's own printed material
  will want real page URLs.

**Each `<section data-route="...">` should become its own page with its own
real URL.** The markup inside each section can be lifted across as is.

## Forms, feedback and what is still inert

1. **Appointment request and general enquiry forms.** Both post to an online
   form service (for example Formspree) that emails each submission to
   `reception@wycheproofmedicalcentre.com.au`. Set the service up with that
   address, then paste the form address it gives you into `FORM_ENDPOINT` in
   the script. While `FORM_ENDPOINT` is empty the forms send nothing and tell
   people to ring instead. The confirmation screen only shows once the service
   accepts the submission. The site promises a callback within 30 minutes
   during opening hours, so reception must watch that inbox.
2. **Feedback QR code** on the practice policies page points at the Practice
   Hub feedback form, which routes to the practice manager, principal GP and
   Practice Hub team. The button beside it opens the same link.
3. **AI scribes page** (`#/ai-scribe`) explains Heidi and VoiceBox Scribe
   side by side and includes a printable consent form with a tick box for
   each. The Print button prints the form on its own. Heidi keeps no audio and
   deletes transcripts after 30 days; VoiceBox keeps a recording for up to six
   weeks. Keep the page and the privacy policy in step if either changes.
4. **Online booking** opens the practice page on AutoMed Systems (clinic 16047).
   The Book online buttons are in the header, home page, appointments page and
   the bar at the bottom of phone screens. The request form is the backup.

## Things that are live logic, not static text

- The open or closed banner under the navigation computes from the browser
  clock against Monday to Friday, 9:00 to 17:30. Public holidays are not
  handled. See the `openpill` block in the script.
- The appointment request flow is real client side state: three steps, a
  summary panel that updates as you choose, and a confirmation screen.

## Content rules that must not be broken

- **No patient testimonials or reviews, anywhere.** Section 133 of the Health
  Practitioner Regulation National Law prohibits using testimonials to
  advertise a regulated health service. Do not add a reviews widget, a star
  rating, or quoted patient feedback. Linking out to Google reviews from the
  site counts as using them. Maximum penalty is $60,000 per offence for an
  individual.
- Practice information on the site is written to satisfy RACGP Standards
  Criterion C1.1, which requires patients can access current information about
  hours, after hours arrangements, billing, the communication policy, the
  complaints process and the range of services. Removing those pages creates an
  accreditation problem, not just a content one.
- Body typeface was chosen for legibility for an older, rural patient group.
  Do not drop the base font size below 18px.

## Still to be filled in

Anything in square brackets in the source is a real fact nobody has supplied
yet. Search the file for `class="ph"` to find them all. As at handover:

- Medical fees other than paperwork, which is $100 out of pocket
- Registrar accreditation status, supervision detail, housing and internet on
  the work with us page, and Dr Folorunsho's direct email
- Whether the busy licence renewal window really is November to January

## Facts to verify before this goes live

- The urgent care number, 03 5478 0700, has not been independently confirmed.
- The practice has changed ownership to Dr Folorunsho. Confirm the phone number,
  fax and practice name all transfer, because the entire site assumes they do.

## Licence and ownership

Written for Wycheproof Medical Centre. No third party code is included beyond
the two Google Fonts stylesheets.

## Brand (supplied by the practice, October 2026)

Logo and palette came from the practice. The logo is embedded in the page as a
base64 PNG, so there is no separate image file to lose. Tagline: **Small Mountain Big Care**.

| Colour | Hex | CSS variables |
| --- | --- | --- |
| Alpine navy | `#113567` | `--green`, `--green-dark`, `--green-tint`, `--green-line` |
| Eucalyptus green | `#6E9D81` | `--wheat`, `--wheat-dark`, `--wheat-tint`, `--wheat-pale` |
| Sky blue | `#7FCEE6` | `--sky`, `--sky-tint` |
| Soft cream | `#FCF7F1` | `--ground` |

The variable names are historical, from an earlier palette. Every colour on the
site resolves through the `:root` block at the top of the file, so changing the
values there re-themes the whole site. Emergency red (`--red`) is deliberately
outside the brand palette and should stay that way.
