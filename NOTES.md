# Hotel Everett: sample website notes

## Business (verified facts only)
- Hotel Everett, boutique hotel, Winnsboro, South Carolina, United States
- Address: 601 S Congress Street, Winnsboro, SC 29180
- Phone: 803.801.1080
- Email: info@hoteleverett.com
- Instagram: @hoteleverett
- Built in 1861, set on 300 acres in the heart of Winnsboro. The property has evolved from private residence to inn to gathering place.
- 16 unique rooms, split between the Main House and the Carriage House
- Main House, 8 named suites, verified on the business's own rooms page:
  - Cornwallis Suite, Guest Room 1, 2 Queens. General Cornwallis established his winter headquarters nearby in the 1780s.
  - McMaster Suite, Guest Room 2, 2 Queens, fireplace. Quay Williford McMaster, the town's longest-serving mayor, led Winnsboro for 30 years; Governor Henry McMaster is a direct heir.
  - Ollever Suite, Guest Room 3, King, adjoining room with Ladd. Named for Elijah Ollever, Fairfield County's Civil War-era sheriff, who protected the county's records from Union forces.
  - Ladd Suite, Guest Room 4, 2 Queens, adjoining room with Ollever. Named for Catherine Stratton Ladd, who founded the Winnsboro Female Institute and promoted arts and literature.
  - Miller Suite, Guest Room 5, King. Named for Kelly Miller, scholar and Winnsboro native, the first Black student admitted to Johns Hopkins University and later a dean.
  - Winn Suite, Guest Room 6, King. Named for General Richard Winn, Revolutionary War hero who served in the U.S. House of Representatives.
  - Dubose Suite, Guest Room 7, 2 Queen Beds. Named for William Porcher DuBose, priest and theologian from Winnsboro.
  - McCreight Suite, Guest Room 8, King. Named for Colonel William McCreight, early settler, War of 1812 militia leader and longtime town mayor, who commissioned Winnsboro's town clock, importing its works from Alsace, France.
- Carriage House, 8 suites, verified on the business's own page: four king-bed suites and four two-queen-bed suites, each with a private bath, a living room and a fully equipped kitchen (stove, dishwasher, microwave, refrigerator). Flexible arrangements: a two-bedroom with single queen beds per room or a one-bedroom with a king bed. Continental breakfast is NOT included in Carriage House units. A minimum stay may apply for extended bookings.
- Amenities verified on the business's own site: high-speed Wi-Fi throughout, continental breakfast served daily in the solarium, walking trails, luxury bath amenities, daily housekeeping, concierge assistance for dining, attractions and local recommendations, on-site restaurant and lounge (Carlisle's), event space for intimate celebrations.
- Accessibility, verified: limited ADA compliant rooms, a ramp to the Main House, Carriage House rooms accessible by stairs only, no elevator and no ramps.
- Booking gap the sample is built around: the live site tells guests to "get in touch to book your stay", while the Book Your Stay link goes out to a third-party Cloudbeds booking page, so a guest has to choose between emailing or calling the hotel and booking through a separate system. This sample puts one booking form on the hotel's own page that sends the request straight to the hotel's inbox.
- Sources checked 2026-12-08: https://hoteleverett.com/ (home), https://www.hoteleverett.com/main-house and https://www.hoteleverett.com/carriage-house

## Archetype
F2 Editorial Magazine, from ~/workspace/brainstorm/FORMAT-LIBRARY.md. A long-form magazine: reading-width columns with full-bleed breakouts, drop caps, pull quotes, numbered sections like articles, and the rooms set as a real table. Motion is quiet: gentle line reveals, image scale on entry, no pinning, no preloader theatrics. It reads like a printed journal that happens to scroll.

## References studied (2026-12-08)
1. Hotel Bella Grande, Copenhagen, a boutique hotel studied in Winfluential's review of 21 Awwwards-recognised hotel sites: https://winfluential.co/blog/hotel-web-design-study . The study found that all 21 sites open with full-screen photography or film, never with introductory text. Took from it the full-bleed photo opening and the rule that the first screen is a photograph.
2. A Casa de Aldan, a boutique hospitality site for a historic rural hotel in Galicia, Spain: https://webflow.com/made-in-webflow/website/a-casa-de-aldan . Took from it the contemporary editorial treatment of a traditional property: calm, immersive, architecture and heritage translated into the design rather than pasted on.
3. Hotel 23, Medellin, Colombia, a Communication Arts webpick: https://www.commarts.com/webpicks/hotel-23 . Took from it the idea of drawing shapes, textures and typography from the building itself and its place, which became the magazine's numbered sections and the room stories told as short articles.
- Note: godly.website now redirects to recent.design (the gallery rebranded as Recent). The references above were used instead. Jiro was not used; it is paid.

## One big idea
A house with a story in every room. The page is an issue of a magazine about the house itself: numbered sections, drop caps, pull quotes and a real table of rooms, and every room is introduced by the person it is named for, so choosing a room feels like choosing a story.

## Palette
One palette, one accent, chosen to differ from recent samples (deep teal/sand/brass, charcoal/champagne, warm clay/cream/deep green, sage/ivory/plum, warm white/teal/coral, midnight green/brass, jade/ivory, black/warm white/signal orange, porcelain/deep plum, warm paper/ink/ultramarine, deep burgundy/cream/brass, warm paper/ink/oxblood, ink navy/warm white/buoy red, pale lilac grey/charcoal/soft rose) and from the Femab sample built the same day (warm paper, charcoal ink, mustard ochre):
- Warm ivory paper #F7F1E6 (page background)
- Espresso ink #33261E (text, dark blocks, buttons)
- Dusty slate blue accent #5E7E96 (the one accent: kickers, section numbers, pull quotes, rate column, badges)
- Soft blue tint #E4EAF0 (hover states, summary accents)
- Muted warm grey #7A6E62 (secondary text)
- 14px card radius, hairline rules, a 2px ink rule under the masthead.

## Type pairing
- Display: Cormorant Garamond, semi-bold, for the wordmark, headlines, stat numbers and pull quotes. Chosen for the old-house editorial feel; it reads as a printed journal, not a booking portal.
- Body: Source Serif 4, for article text, table text, form text and labels. A quiet text serif that keeps long reading comfortable.

## Motion
Motion floor (runs on load, no scroll or hover needed):
- Continuous timed crossfade cycle on the hero photos (16s cycle, two images alternating).
- Continuous scrolling ticker strip (32s linear infinite), content duplicated in JS for a seamless loop.
- Floating "Built 1861, 16 Rooms" badge (3.8s ease-in-out infinite).
Plus, at least three visible effects from the standard: count-up numbers (16 rooms, 300 acres, 8 Main House suites, 8 Carriage House suites), card image zoom on hover is replaced here by gentle image scale on entry via GSAP ScrollTrigger on the full-bleed breakout photos, button shine sweep plus 0.96 press, smooth FAQ opening (grid-template-rows animation).
- GSAP 3.12.5 + ScrollTrigger via jsdelivr CDN, used only for scroll reveals and the breakout photo scale. Initial animation states are set in JS only (gsap.fromTo), so content stays visible if the CDN fails. prefers-reduced-motion fully respected: CSS loops stop, the hero crossfade settles on the first image, GSAP is skipped, count-ups jump to final values, smooth scroll becomes instant.
- Finishing pass: better-ui and better-motion numerical rules applied as polish only: press scale 0.96 on every button over 150ms ease-out, enter 300ms ease-out with 12px translateY, exits 150ms, hover styles gated behind @media (hover: hover), 1px image outlines in oklch black 10 percent.

## Booking flow
Shaped to the archetype: Section 06, "Book Your Stay", is the final article of the magazine, with a dark booking block.
- Room picker (all eight named Main House suites, both Carriage House suite types, and "no preference"), guests picker, check-in and check-out date pickers (past dates blocked, check-out must be after check-in).
- Name and email (required), optional requests.
- Live summary panel that updates as the form changes: room, guests, stay dates with the number of nights calculated from the dates, rate line, booking reference.
- Route: the business's own site publishes info@hoteleverett.com and the phone number, and its booking link goes to a third-party page, so email is the route. Submitting opens the guest's email app with a booking request addressed to info@hoteleverett.com, with the full stay details, and shows the booking reference on screen in the confirmation panel.
- Booking reference format: HEV-YYMMDD-XXXX (for example HEV-261208-4821), four random digits, generated on submit.
- Phone 803.801.1080 is shown in the booking block as an "Or call" option and in the Visit section, not as the booking route.
- The rooms table has a Rate column that reads "Confirm price by email" for every room.

## Honesty notes
- No rates invented anywhere. The business's own site publishes no rates, so every room in the table says "Confirm price by email" and the FAQ explains why. The summary panel never shows a total price.
- No testimonials or reviews section: the business's site publishes no guest quotes or ratings, so none were invented. The numbers block uses only verified figures: 16 rooms, 300 acres, 8 Main House suites, 8 Carriage House suites.
- No check-in or check-out times invented: the business publishes none on the pages checked, so none are shown. The form asks for dates only.
- No staff names: no individual staff member is named anywhere, so the form offers no staff picker.
- Room stories in Section 02 repeat only the history the business's own rooms page gives for each namesake. No extra claims were added.
- The masthead line "Vol. I, No. 16, Sixteen Rooms" is a design device of the magazine format, not a claim about the business.
- Photos are generic Unsplash hotel, bedroom and dining photos, all verified returning HTTP 200 on 2026-12-08, captioned as illustrative where they stand for the business itself.
- Footer credit: "Sample website built by Villesage" as plain text, no link.
- No em dashes or en dashes anywhere in the copy.

## Sample v2 checklist
- Sticky nav with blurred background and working mobile menu: yes.
- Service filter tabs that work: not applicable to this archetype; the rooms table is the filterable view in magazine form, and the room picker in the booking form covers all ten room types. The table lists every room with beds, notes and rate.
- Working FAQ accordion (one open at a time, aria-expanded): yes.
- Booking form that composes a message: yes, email with reference and night count.
- Floating contact button: yes, email button bottom right.
- Testimonials/reviews sections: omitted deliberately, none real exist.
- Scroll animations: yes, GSAP reveals and breakout photo scale.
- Mobile menu: yes.
- Meta and OG tags: yes, plus theme color and inline SVG favicon.
- Single self-contained index.html, only external requests are Google Fonts, Unsplash images and the GSAP CDN.
