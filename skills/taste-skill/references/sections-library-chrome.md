# Section library — navigation, proof, closes, footers

Navigation, proof, close and footer recipes. Read only the recipes you use; the shared rules every recipe assumes are in `sections-library.md`. A place page follows `sections.md` section 4 wherever it differs.

# Navigation

All four share the bar in `system.md`: fixed, opaque, 72px (56 on a phone), a 1px hairline, the
same at every depth; a panel opens after 150ms of hover with a fade and a 6px drop, a click on the
word goes to its section, never `preventDefault`. system.js adds the phone sheet, Esc and
`aria-expanded`; never write a second handler.

## nav-mega

**Job and use.** The company's map one hover away: the product grouped by what the visitor wants,
each link named and explained in one grey line, the newest release in one picture card. Software
with 6 to 12 feature pages, or a company with several product lines.

**At 1440.** `header.nav` > `.wrap.nav__bar`: the logo, 4 to 6 one-word `.nav__link`s (a `.chev`
only on those that open), then `.nav__actions` with Sign in (a plain `.nav__link`, only for an app
with accounts) and the primary. A menu is the item's `.nav__menu`, full width under the bar,
holding `.wrap.grid`: two or three `.menu-col.span-3`, then one `a.menu-card.span-3` ending at x
1360 (`start-10` with two columns). A column is a `.t-label` heading over 3 or 4 links, each the
feature's name with one grey line of at most 30 characters. Small menus (Resources, Company) open
the same panel with plain columns and no card.

**At 390.** The system's sheet: rows of 56px; a word with a menu opens its links in place under
it on a tap (system.js's `.nav__expand`; it opens at once, nothing animates height), the menu
card as a plain row, the two buttons full width at the foot.

**Copy.** Bar labels: one plain word in the buyer's words. Links: the feature's name (1 to 3 words)
and what it does (3 to 7 words). Example, Ferrow (booking and notes software for physio clinics):
bar Product, Clinics, Pricing, Resources, Company; Product: Front desk (Online booking / Patients
book a free slot; Reminders / Texts before each visit) and Treatment (Patient notes / Templates for
every treatment). Card: New / Online payments / Take a deposit at booking.

**Visual.** Only the menu card: its `.panel` (160px) holding a `.stage.stage--fade-br` with one
fragment `.at-corner` (24px in) cut by the right and bottom, rewritten to the newest feature, held
still, on the lit ground plain. No icons in the columns.

**Mistakes.** A bar narrower than the `.wrap` or links wrapping; chevrons on plain links; a menu off
the grid; a second picture card; grey lines over 30 characters; vague labels ("Solutions",
"Platform").

## nav-cards

**Job and use.** Two to four distinct products shown as picture cards with a plain name and one
line; resources as plain link columns. A company with two to four products that each have a screen
or a real photograph, a studio with three service lines and real work, or a place's offer (four
photograph cards).

**At 1440.** The bar as in nav-mega. Product's `.nav__menu` holds `.wrap.grid` with three
`a.menu-card.span-4` (410 wide): a `.panel` (page CSS `.menu-card .panel { --p-h: 200px }`) with
that product's fragment `.at-corner` in a `.stage.stage--fade-br`, or its photograph filling the
panel; the title in `.t-card`, one grey line of at most 52 characters, inside the card. A place:
three span-4 cards at 384x288 (4:3), each the client's photograph, the name at 16/500 and the price
from, no fragment, ground or shadow.

**At 390.** The sheet shows each menu card as a row, its title over its line, the picture hidden.

**Copy.** Card title: the product's name or plain job; the line what it does. Example, Ferrow: Online
booking / Patients book a free slot from your website; Patient notes / Notes from your own
templates.

**Mistakes.** One seed on all three; panels of different heights; text on the panel; titles
wrapping; names that mean nothing alone ("Flow", "Pulse").

## nav-centre

**Job and use.** The quietest bar: the words in the middle of the bar, the logo on the left line,
the main action on the right line. Software and services with four or five plain words.

**At 1440.** `header.nav.nav--centre`: system.css centres the `.nav__links` group on the page axis;
the logo and actions keep the `.wrap` lines. Four or five words, never wrapping at 1024. Menus as
nav-mega's small menus.

**At 390.** The logo left, the toggle right; the system's sheet.

**Mistakes.** A group so wide it touches the logo or the button at 1024; a second row.

## nav-split

**Job and use.** A place, shop, restaurant or studio people visit: the name in the middle, three
short words on the left, the main action on the right. One word (Rooms, Menu, Classes, Shop) opens
the panel with photograph cards of what is offered.

**At 1440.** `header.nav.nav--split`: system.css puts the links in the left third, the logo (mark and
name, 28px in the display face) on the page's centre line and the actions in the right third.
Four words, the low end of `system.md` Nav's four to six, since they share the left third; at
1024 a word never wraps.
The menu word's `.nav__menu` holds `.wrap.grid` with three or four `a.menu-card.span-3` (on a place
four at 282x212, 4:3), each the client's photograph (`img.frame__img`, no effect) with the name in
`.t-card` and the price from inside the card. Actions: the primary ("Book a table") and at most one
plain word the client really has (Gift cards when it sells them), else none.

**At 390.** The logo moves left, the toggle right; the sheet (a place adds the street and the week's
hours at its foot).

**Copy.** Example, Fenn (a pottery studio in Leipzig): Classes (menu: Taster evening / from €39;
Six-week course / from €260; Open studio / €18 a day), Shop, Studio, Visit; "Gift cards", "Book a
class".

**Mistakes.** Unequal thirds pushing the logo off centre; more than four words; UI fragments in the
menu; a second row of links; a shadow on the open panel.

# Proof

Proof only from the brief: real customers, quotes, reviews, press and figures (`copy.md`). Without
it, leave proof out; never invent it.

## logo-row

**Job and use.** Real organisations that use the product, docked under the hero's content (software
and product only): only the client's real customers whose logos may be shown.

**At 1440.** The hero's docked row (`layout-v4.md`, at most 96px): `p.t-small.muted` (14px, grey,
on the left line, 24px above the row), then `.logos`, one row from x 80 to 1360: up to six logos
28px tall, each the customer's own SVG in its full colours (rule 7, `icons.md`). Still: no
marquee, light band, fade or tiles; a logo never moves (MO-57).

**At 390.** Hidden, unless the hero still ends by H - 24 - bar; then a 3-column grid.

**Copy.** The line over the row: who uses it, plain ("Clinics using Ferrow").

**Mistakes.** Logos of non-customers or invented wordmarks; a marquee; mono or dimmed marks; a boasting line; a logo
row on a service or place page.

## quote-stat

**Job and use.** A named customer the brief gives says what changed, beside one number that backs
it up. Merged into the section above when it would hold under 495px (`sections.md`).

**At 1440.** As the last block of the section above, or its own `section.section.ground-surface`.
`.grid`: `figure.quote.span-8` and a `div.stat-aside.span-3.start-10`, both from one top line. The
`blockquote` (28px, at most 40 words), then 32px under it `div.person` (a `div`, never a
`figcaption`): a 40px photograph of the person (a quote needs a face) or the company's logo, the
name over role and company. The stat: `p.t-stat` (38 at 1440, 28 at 390) and a grey line of up to eight words.

**At 390.** Quote, person, then the stat, a 1px hairline and 24px above it.

**Copy.** A before and an after, no praise words. Example form: "We used to rebuild the rota every
Sunday night. Now it takes twenty minutes on Friday." / name, role, home / "20 min", "to plan a week
of shifts".

**Visual and motion.** Still. On tech the number may be filled with the effect (`fx-stat`) only when
that is the page's one effect.

**Mistakes.** A quote the brief does not give; a stock or missing portrait; a stat that is a slogan;
a count-up.

## customer-proof-row

**Job and use.** Three named customers from the brief, one measured result each. B2B software,
studios, products sold to businesses.

**At 1440.** `.section-head.section-head--row`: the h2 left, `a.link` "All customer stories" right
on its bottom line. 48px below, three `article.card.span-4`: the customer's logo as an `img` 28px
high, or its name as `p.t-card`; 24px; the story title (one line, at most 7 words); one line;
`a.link` "Read the story"; then `.panel.panel--flush` with `stat` `.at-corner.to-edge` (`--ax: 24px;
--ay: 40px`, `data-ui-opts='{"fill":true}'`) in a `.stage.stage--fade-br`, cut by the right and
bottom, its number and change in view. A service or studio: a photograph of each customer's work
fills the panel instead.

**At 1024 to 1279.** Two cards, then the third across the row. **At 768 and 390.** One column.

**Copy.** Title: who did what. Stat: what was counted (at most 28 characters), whole numbers, the
change chip, "Before x · After y".

**Motion.** Tech: the first card's stat loops; the other two hold still.

**Mistakes.** Customers the brief does not name; a percentage as the count; a carousel; cards turned
into quote cards.

# Closes

The close is row 1 of `footer.closing` (`layout-v4.md`), on the footer's own ground, never a band of
its own. It asks for the main action once more, word for word.

## close-type

**Job and use.** One big line and one big primary button. Any kind; no picture: the button is the
picture.

**At 1440.** `.closing__cta.close--type`: the h2 (at most eight words, on the left line), an optional
`.t-small.muted` line (the trial terms, the opening hours), then `a.btn.btn--primary.btn--xl`
across the `.wrap` (88px tall, its label in the display face at 32px) on software, 640 wide and 72
tall on product and service (a slab that wide reads blunt on a clinic).

**At 390.** The button full width, 48px tall with an 18px label.

**Copy.** Example, Rotaro: "Plan next week's rota in ten minutes" / "Start free trial" / "Free for
14 days. No card needed."

**Mistakes.** A second button; the big button anywhere else on the page; a ground behind it.

## close-photo

**Job and use.** The close for a place, a product or a service: the main action beside a photograph
of the place or the product in use. Always the close on a place.

**At 1440.** `.closing__cta.close--photo`: a head row (the h2 of at most eight words, one line such
as "Open today 7:30 to 16:00", the main action), then the client's photograph down to the links,
from line to line, never used above, never with words on it. A place: the 1:1 photograph on
`span-5` and the words beside it (`sections.md`, Close).

**At 390.** The words and the full-width button, then the photograph.

**Copy.** Example, Fenn: "Book a Saturday wheel class"; "Three hours, €65, clay and firing
included."; "Book a class".

**Mistakes.** The hero's photograph again; words over the photograph; a band out to the viewport.

## close-word

**Job and use.** The h2 and the button, then the client's name set across the `.wrap` in the display
face. Software, product and service (never on a place's `colour-band`).

**At 1440.** `.closing__cta.close--word`: the h2 and the button on one head row, then the name as
one line from line to line (hand-set size per breakpoint, never scaled by transform).

**At 390.** The head stacked; the name across 342.

**Mistakes.** The name larger than the page can hold at 1024; the name repeated in a footer
wordmark.

# Footers

Row 2 of `footer.closing`: the directory on one ground and the legal row (`system.md`).

## footer-columns

**Job and use.** The quiet footer on the base ground: the company in one plain line, the sitemap,
the legal row. Software, products, services.

**At 1440.** As `starter.html`: the company block on `span-4` (the logo, then `p.footer__lede`, one
line of at most eight words in the display face at 28px), four `.footer__col.span-2` named and
ordered as the nav, each link a section of the page and Contact `#contact`; the newsletter field
(once, "Subscribe") when the page has one; then `.footer__legal`: the brand and year, Privacy, Terms
(an Imprint only when the brief gives the company's own details), the empty `.socials`, the credits
line last.

**At 390.** Columns two-up, the legal row stacked.

**Mistakes.** Columns that differ from the nav; links to pages the build does not have; drawn or
coloured social icons; effects in the footer.

## footer-dark

**Job and use.** Figma's and x.ai's footer: a dark ground, the name set large, the link columns.
Software and product (the one dark band at the end).

**At 1440.** `footer.closing.footer--dark.ground-inverse`: `.grid` with the company block on
`span-4` (the mark and the name at 48px in the display face), four `.footer__col.span-2`, the legal
row. On a dark page system.css keeps it a step darker than the page with a hairline on top.

**At 390.** The name at 30px, columns two-up.

**Mistakes.** A second dark section right above it.

## footer-visit

**Job and use.** A place's or a local firm's footer: where it is, set large, with the way there
and the hours, so a visitor needs nothing else.

**At 1440.** `footer.closing.footer--visit` as `starter.html` (`links-visit`): on `span-7`
`address.footer__address` (street and district on two lines, the district alone when the brief names no street, 32/40 on a place, 48px elsewhere, in the
display face), one line on the way there (the stop, minutes on foot) and `a.link` "Get directions"
(the OpenStreetMap search, `copy.md`; "See the area" with a district only, none with a town only); on
`span-4 start-9` "Opening hours" over `dl.hours` with
`data-tz` (system.js marks today). Then the nav row (the logo, the nav's words, Contact), the legal
row with the credits line last; then on a place the name set wide across the `.wrap` in the display
face at 400, except on `colour-band`. No button.

**At 390.** The address at 24 to 30px, the hours under it, the nav row wrapping.

**Mistakes.** Hours that differ from the visit section; today from the visitor's clock; a map in
the footer; a printed email or phone the brief does not give.

## footer-statement

**Job and use.** The close and the footer as one designed slab on the page's lit ground (sand, sky,
sage or painting): one big line, one full-width button, then the columns (Figma's close and footer).
Tech only.

**At 1440.** `footer.closing.footer--statement`: system.css insets it 8px from the window's sides
and bottom with `--r-lg` corners. The close as close-type's, 96px to the columns, the legal row.

**At 390.** Full bleed, square corners.

**Mistakes.** A second big button; an effect on it.
