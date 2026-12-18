# Dec 11 2026, evening - open house sign-in pages: form lined up with the listing banner
- Problem: on desktop and small laptops (992px and up) the listing banner sat on the page's left edge while the sign-in form was centred, so the two did not line up. On phones and tablets the banner was 12px narrower than the form.
- Fix: per-page Head Content (Page Builder > page settings > Advanced Settings), new `<style id="cl-oh-align">` appended after the existing kiosk reset script (script untouched). Form column set to the banner's left edge and width (778px column = 748px card); below 992px the banner's 12px right padding removed; form dropdowns given the same 12px radius, border colour and 16px text as the text fields.
- Pages: 484214 /open-house-6050-bidwell, 483559 /open-house-27-matlock, 483548 /open-house-1125-ivandale. Body Custom Script not changed. No form Source, Lead Type or Tags touched; nothing submitted.
- Backups: builder localStorage keys cl_oh_head_backup_<pageId>_20261211 (Head Content before the change). Undo: delete the cl-oh-align style block.
- Checked live: banner and form edges match at 390, 768, 1024 and desktop; no sideways scroll; dropdown opens fine; sign-in pop-up looks right (nothing typed).

# Dec 10 2026, 11:00 - homepage About Pardeep card (live, commit 58f0f54)
- New description (search friendly): Mississauga real estate agent with Century 21 People's Choice Realty; sellers and buyers; areas East Credit, Heartland, Meadowvale, Streetsville, Churchill Meadows. Replaces the 'helps families' wording.
- Added the line 'Your Home Sold Guaranteed or We'll Buy It*' with '*Conditions apply. Ask Pardeep for details.'
- Awards shown as a clean list (one per line on phones): Top 1% of Century 21 agents; Double Centurion Award 2023, 2024 and 2025; Platinum Elite 2024; Top Producer, Mississauga 2024.
- Rollback: previous body in repo commit e42b00a (site-scripts/body-2026-12-10-live.txt) and CMS localStorage key cl_body_backup_20261210b.

# Dec 10 2026 morning - redesign LIVE
- Body Custom Script replaced with site-scripts/body-2026-12-10-live.txt (repo commit e42b00a). Previous live version (af, Dec 9) is the rollback: repo commit fb6e324, plus a copy in the CMS tab's localStorage key cl_body_backup_20261210a.
- Before saving, the live code outside the two redesign blocks was checked to be identical to the candidate.
- Includes everything in the Dec 9 night candidate, plus: bottom-of-page forms left as they were (Deepak OK'd), photo and step rows fill the width, sign-in pop-up "Forgot password?" in brand gold.
- Checked live in Chrome, one page at a time: /buyers, /, /home-sold-guarantee, /about (+ sign-in pop-up, nothing submitted), /streetsville, /mississauga-free-hold-detached-homes-under-1000000, /contact. No security check triggered, no sideways scrolling.

# pardeepjassi.com changes, Dec 9, 2026

## 1. Scroll fade-ins no longer hide sections
- Where: Website Settings > Custom script settings > Body Custom Script, block `cl-motion`.
- Change: `.cl-rv{opacity:0;transform:translateY(26px)}` became `.cl-rv{opacity:1;transform:none}`. Nothing else in the script changed (537,412 to 537,400 characters).
- Backup first: builder localStorage key `cl_body_backup_20261209a` (full Body script before the change).
- Checked: homepage, 7 of 7 `.cl-rv` sections visible without scrolling.
- Undo: change the rule back, or restore `cl_body_backup_20261209a`.

## 2. Homepage videos: broken video removed, new testimonials added
- Where: Page Builder > Home (page 149630) > "Featured Videos" carousel widget settings.
- Before: Uky1d9T9aEk (5943 Mersey), SO5L7pUM_9k (home value promo), OYxJ2Cuqboo (BROKEN: YouTube refuses to play or embed it), TQ46mKwoD6A (5621 Sidmouth), H-m5UurlpRQ (6837 Round Leaf Court).
- After, in order: kUfR96j2er4 (NEW: Sold in 5 days, 6318 Camgreen Circle), d0C9kIwm5hg (NEW: 1480 Britannia Rd W, Unit 125), Uky1d9T9aEk (Mersey), H-m5UurlpRQ (Round Leaf Court), TQ46mKwoD6A (Sidmouth).
- Checked: all 5 live videos answer from YouTube (200 OK); Camgreen shows first.
- Undo: put the "Before" links back in the widget settings (format https://www.youtube.com/embed/ID) and press UPDATE.

## 3. Start-up pop-up waits before opening
- Where: Body Custom Script, block `cl-hv-popup`.
- Change: it now opens after 20 seconds (was 3.5 seconds), or on a computer when the mouse leaves through the top of the window. Still homepage only, once per visitor every 7 days, and never while someone is typing in a form.
- Backup first: builder localStorage key `cl_body_backup_20261209b`. Copy of the full script before this change: body-script-2026-12-09.txt in the Mac mini's Downloads folder.
- Checked: live homepage, closed at 8 seconds, open at about 22 seconds. All 69 scripts parse.
- Undo: set DELAY back to 3500 and restore the old init lines, or paste `cl_body_backup_20261209b` back.

## Correction
The "Talk to Pardeep" box does NOT sit open over forms. It stays closed until clicked. It only looked open in my audit screenshots because of a test rule I added in my own browser tab to reveal faded content. No change was needed or made.

## Not changed yet (waiting on the plan in the mockups)
Font, colours, buttons, header, footer, homepage sections, About, neighbourhood pages, guide pages, and the Talk to Pardeep button restyle.

## Dec 9, ~11:30 AM: site-wide font and normal-case headings (live)
- Body Custom Script: Oswald replaced by Schibsted Grotesk everywhere (0 Oswald left); headings, menu, buttons no longer forced to capitals; header label now "Real Estate Team"; small script tidies "Pardeep Has the Buyers" and "Search".
- Follow-up rule: hero buttons (Book an Appointment / Buyer / Home Estimate / Seller), "View all communities", "Featured Videos" now normal case.
- Backups: localStorage cl_body_backup_20261209c (before font change) and cl_body_backup_20261209d; file Downloads/pj_body_script_20261209c.txt.
- Bidwell ad page (484663): new host card, full-width phone layout, clean house photo as video cover on desktop, headline sized to fit.

## Dec 9, ~12:45 PM: shared redesign layer (live)
- Body Custom Script: new block cl-redesign-2026 at the end. Applies to every page except the homepage and the Bidwell ad page.
- Guide/report pages: light title block, red/gold badges become plain gold labels, capital bylines become normal text, gold-bordered boxes become white tiles, long centred text left aligned, sidebar form without gold edge, button "Send me the report", form moves under the title on phones.
- Blog: light page title, cards without boxes, "Read the article ›" links, no gold bars by headings, 18 px text, neutral share buttons.
- Open house sign-in and all forms: sentence-case titles, 52-56 px fields, bright yellow switched to brand gold, photo badges get a dark backing.
- Red accent lines under headings become gold.
- Backup: cl_body_backup_20261209e (before this block).

## Afternoon, Dec 9 (shared layer updates, Body Custom Script)
- Neighbourhood guides (9 Mississauga pages): wide area photo under the title, from Wikimedia Commons with photographer and licence credit (photos in repo neighbourhoods/, credits in neighbourhoods/CREDITS.md).
- Phone fit: equal full-width buttons, roomier form cards, full-width sold-home cards, label "Working with a Realtor?".
- About: hero name readable again, pills in normal case; step cards inside dark sections no longer white-on-white.
- Small letter-spaced labels: normal tracking, no caps (names stay capitalised).
- Full-width custom pages (e.g. Client Reviews) now sit in the same centred column; white text or ghost buttons inside light title blocks turned dark.
- Listing search: calmer saved-search tip and results count.
- Backups: builder localStorage cl_body_backup_20261209i / j; every version also in repo site-scripts/body-2026-12-09g..j.txt.
- Shot-list email sent to Pardeep for future area photos and video.

## Homepage rebuild (approved mockup), Dec 9 afternoon
- New block cl-home-2026 in Body Custom Script (repo site-scripts/home2026.html, body-2026-12-09l.txt).
- Hero headline "Find the right home. / Sell for top dollar." (gold, underlined), new sub-line, two buttons (selling / buying). Old 4 hero buttons hidden.
- New: proof strip, "What brings you in today?", "Why sellers pick Pardeep", "Plain answers" guides.
- Reordered: listings + just sold, why, areas (9 Mississauga cards now with photos), reviews, about, guides, contact.
- Hidden (widgets kept in builder): Featured Services, city grid (Featured Neighbourhoods), Pardeep Has the Buyers, video carousel.
- Audit fixes: dark sidebar forms -> white cards; dark chips in title blocks; caps text; gold contrast.
- Backups: builder localStorage cl_body_backup_20261209k / l; repo copies.

## Afternoon/evening, Dec 9 (while Deepak on break)
- /buyers: buyer overview (visible title + intro + buttons, how it works in 4 steps, buyer tools, common question).
- Hotlist/guide banners: 8 ChatGPT images replaced by brand banners (repo hotlists/*.jpg), swapped by the shared layer; hidden on phones.
- Gold submit buttons on all page forms.
- Wording polish layer (copyfix): em dashes -> commas; dream home/peace of mind/navigate/in today's/hassle-free/journey/vibrant/seamless; hotlist "SUBMIT button"/"Time and Money"/"ALL homes"; caps bylines -> title case. Review quotes untouched. Display-level only (CMS text unchanged).
- Dark bands inside light title blocks keep dark background (e.g. "Want a personal search instead?").
- Pale gold text on light backgrounds -> deep gold.
- /communities: real city photos for 9 cities (repo cities/, credits listed under grid), readable labels, sentence-case "Explore homes in".
- City pages /communities/<city>: visible title + intro + wish list / call buttons.
- Full re-audit (105 pages, phone + desktop): no overflow, no broken images, no AI images; remaining flags fixed.
- Backups: builder localStorage cl_body_backup_20261209s / t; repo site-scripts/body-2026-12-09m..t.txt.

## Evening batch (live: body-2026-12-09x)
- Sell page: home value card refreshed, real MLS photo of 6318 Camgreen Circle; new seller sections (how it works, results, programs, cost FAQ).
- StreetMatch: dark split card, clearer wording, 27 Matlock Avenue photo; phone layout fixed.
- Titles added to listings, map search, all-area listings, power search, calculators, mortgage calculator and portfolio pages.
- Contact: quick routes under the form (call/text, home value, book a time); phone padding.
- Red label pills now gold; shouted words (NOT, WILL, FREE, NOW...) set in normal case.
- Exclusive lists: white list cards no longer sit in a black band; unreadable text and the blank gold button fixed.
- Hotlist and report pages: Pexels photos (hotlists/photos, see CREDITS.md) with a "What you get" panel, replacing the text banners; shown on phones too; form cards padded.
- Seller stats sized for phones; trailing "|" removed from listing cards.
- Bidwell pages: "condo fees" -> "maintenance fees" (landing hero, offer box, SEO/OG description; sign-in chip); landing video now bd2j2x8F6YM (desktop) / fWEj9MMurUM Short (phone); guarantee bar hidden on the landing page only (page head content, style#cl-oh-nostrip).
- Label pills sitting on photos now solid black with gold text (body-2026-12-09y).
- Dark text boxes with no inner padding get padding (body-2026-12-09z, live).
- Blog tables: only the header row is dark (first body row was also styled as a header). Live: body-2026-12-09z2.
- Phone audit of all 104 sitemap pages (390px): no page overflow, no broken images, no red labels left. Flags checked by hand were sliders, animated headings or a scrolling table (all intended).
- Guarantee page: centred "A defined backup plan" head, six benefit cards in an even 3 x 2 grid, repeated "Certainty" card retitled "No more what-ifs"; sign-up form no longer sits in a second white card; small red text links (e.g. the phone number) now gold. Brand hero and header untouched.
- Desktop: Pardeep's contact card stays in view while scrolling About and blog posts. Live: body-2026-12-09ab.
- Search results gallery (city pages, /listings) capped at 1380px wide and centred on very wide screens; map view unchanged. Live: body-2026-12-09ac.
- Desktop review, no change needed: Buyers, About, Book an appointment, Find my home, neighbourhood guides.
- Site-wide clean-up (live: body-2026-12-09ae):
  - Older pages that stacked several black bands now use light sections with white cards, like the new pages (dark kept only for single-stat features and photo blocks).
  - Faint small text (pale gold, light grey) on light backgrounds darkened to readable deep gold / stone.
  - Short intros under centred headings are centred; stray centred lines inside article text are left-aligned.
  - Pardeep's contact card: no longer overlaps the map, map only on /contact, card stays in view only when it fits.
  - StreetMatch: "How it works" steps under the sign-up card.
  - Blog posts: no purple text, empty lines collapsed.

## Dec 9 night: sandbox candidate (NOT live yet) - repo commit df95cbe, site-scripts/body-2026-12-10-candidate.txt
Built and checked offline against a full capture of the live site (105 pages, desktop + phone, every page loaded slowly once).
- Homepage: removed eyebrow kickers, plain section titles, stats as plain rows, one left edge on desktop/tablet/phone, reviews left-aligned, award chips as one text line, contact block fixes, hero photo is now 1200 Windbrook Grove (Winsold).
- All pages: kicker labels above headings hidden, numbered circles become "Step 1", centred headings in light sections left-aligned, narrow centred columns moved to the page's left edge, decorative gold bars removed, Title Case buttons to sentence case.
- About: stat tiles, awards, services list, facts and CTA restyled as plain rows.
- Buy/Sell: stat tiles plain, black feature card now white, Buy page gets 27 Matlock living-room photo; Sell page uses Winsold 6318 Camgreen photo; StreetMatch uses Winsold 27 Matlock photo.
- Exclusive list pages: dark circle switcher replaced by plain tabs.
- Neighbourhood pages: "More Mississauga Neighbourhoods" dark tiles replaced by photo cards (same as homepage).
- Header: "NO GIMMICKS!" red caps -> "No gimmicks." gold; phone strip one line; MENU button hidden on wide desktop. Menu panel reordered (Buy ... Contact), account box below the links. Footer: gold bars removed, columns renamed Areas / Buy and sell / Pardeep, aligned to the page grid, legal text left-aligned.
- Spacing: one gutter everywhere - 30px phone, 40px tablet, 150px content edge at 1440.
- Checks: no sideways scrolling on any captured page at 390, 768, 1024 or 1440.
- Still to do with Deepak watching: sign-in pop-up live check, back up, paste, verify.
- Winsold listing photos (no watermark) stored in repo listings-photos/ (commit 82c0f61).

## Dec 10: Market Watch page updated to November 2026 (page 482845)
- Why: the "Website Market Watch monthly update" scheduled task is no longer in the task list, so the page stayed on October after TRREB released November data on Dec 3.
- What: text-only edit of the Market Watch text widget (Page Builder 482845). October figures and wording swapped for November 2026 (TRREB Market Watch, released Dec 3, 2026). Layout, form, page settings and Body Custom Script untouched. Price bars re-scaled to the new averages (detached 100, semi 66, freehold town 67, condo town 57, condo apt 40).
- Mississauga: 408 sales, avg $932,521, median $855,000, 889 new listings, 2,067 active, SNLR trend 36.7%, 37 days, 96% SP/LP; HPI composite $853,300 (-4.4%), detached $1,230,500 (-4.7%), attached $855,700 (-4.6%), townhouse $670,100 (-7.3%), apartment $473,900 (-9.0%). GTA: 4,471 sales (-9.9%), avg $991,853 (-4.6%), 10,207 new listings (-8.4%), 35 days.
- Sources: TRREB release text and the Dec 5 Market Watch email draft (checked against the PDF); per-type days and HPI from a copy of the TRREB tables (viewhomes.ca), matching every overlapping figure. The PDF itself could not be opened from this session.
- Backup of the October widget HTML: builder localStorage cl_bak_marketwatch_20261210.

## Dec 11: listing page numbers no longer turned into "Step 1, Step 2"
- Bug (spotted by Pardeep): on /listings the pagination showed "Step 1 ... Step 5" and 364 looked different. The shared layer's numbered-circle script (turns round 1-2 digit badges into "Step N") was also catching the round pagination buttons.
- Fix: that script now skips anything inside a pagination container or nav (`e.closest('[class*="paginat"],nav')`). One-line change in redesign2026.html; nothing else in the body changed.
- New live body: site-scripts/body-2026-12-11-live.txt (body-2026-12-10-live.txt kept as the previous version / backup).

## Dec 11: email typo suggestion on every form ("Did you mean name@gmail.com?")
- Why (Pardeep): bounced emails from small typos (glmail, gmaul, gmail.ca, a stray "?") were found weeks later in the CRM. Catch them while the visitor is still on the form.
- What: new `cl-mailhint` block inside the shared layer (redesign2026.html, just before `/cl-redesign-2026`; source also in site-scripts/cl-mailhint.html). When an email field loses focus, it checks the domain against common providers and a typo list and shows one line under the field: "Did you mean name@gmail.com?". Tapping it fixes the field. It never blocks, submits or changes the form on its own. Works on every page and pop-up (event delegation), including Sell With Certainty, sign-up, contact and open house sign-in forms.
- Tested offline on 50 addresses: real CRM bounces fixed (glmail, gmaul, jgmail, gmail.ca, leading ?), and no false alarms on real domains (hotmail.fr, yahoo.co.uk, dal.ca, gegroup.ca, email.com, mac.com, telus.net).
- Style: 14px stone text, deep gold underlined suggestion (passes contrast), left-aligned under the field.
- Follow-up: the hint picks dark or light text from the background behind it (the form container is tagged dark by the layer, which made the first version near-invisible).
- New live body: site-scripts/body-2026-12-11c-live.txt (body-2026-12-11-live.txt is the backup from before this change). Undo: remove the cl-mailhint block.

## Dec 18: Deepak's visitor audit (Dec 16), items 1-4 plus one desktop item
- **1. Other brokerages' homes shown as Pardeep's (Page Builder, not the body script).** The Featured Listings widget shows Pardeep's own listings first (board agent ID 9550067), then fills empty spots with any new MLS listing. "Show listings only for specific agents" is broken (grid: shows nothing; carousel: hundreds of random listings), so:
  - Homepage (page 149630) carousel: agent filter off, Number of Listings 5 -> 2. Shows Bidwell W14159106 and Windbrook W14128040 only. New listings still flow in automatically, but only 2 fit: raise the number when Pardeep has more active listings.
  - Our Portfolio (page 149650) grid: agent filter on + additional MLS numbers "W14159106,W14128040" (the grid has no count setting). Update the MLS list when Pardeep lists or sells.
  - Reported to AgentLocator via submit_suggestion (id d22b9761-7f08-4af2-b66e-5c4d32e213f0) to fix the agent filter / add "never fill with other listings".
- **2. Off-Market Homes card unreadable on phones.** liteSections() skipped dark link cards as wide as their container (phones), leaving dark text on a black card. Dark `a` cards now always become light cards, and sibling cards in the same row get the same class (same width and corners).
- **3. Old design flashing on /communities/mississauga.** The band is inserted by cl-hoodnav on a 300ms timer, after the layer's first pass, so it was only restyled at load+600ms (~1.6-1.8s of old dark boxes). New hnCards() runs first in run(); a MutationObserver (15s) reruns the layer the moment an unstyled section.cl-hn appears; CSS keeps section.cl-hn hidden until .cl-hn-ready (fallback reveal after 2.5s). Tested at 390px: 0 frames of the old design.
- **4. "Join this list" not a button.** A `.cl-k-title span{background:none}` rule stripped its gold fill. New ctaSpans() tags short filled call-to-action spans in card links (.cl-cta): black pill, 44px tall, deep gold on hover.
- **Desktop 5. "Call or text" black on black** in the Exclusive Lists banner: dark buttons inside dark banners get a light 1px outline.
- Body script: only the cl-redesign-2026 block replaced (repo commit 7dfe305). The rest of the live body is body-2026-12-11c-live.txt plus the Just Sold task's Dec 15 "Recently sold" edit (not in the repo; the browser filter blocks exporting it). Backups: builder localStorage cl_body_backup_20261218a (before) and cl_body_backup_20261218b (between saves).
- Checked: /exclusive-lists at 390, 768, desktop; /communities/mississauga at 390 and desktop; /home-sold-guarantee, /sell, /about, /buy, /off-market-property (no sideways scroll, no low-contrast text found).

## Dec 18 (afternoon): rest of Deepak's Dec 16 visitor audit (live, layer commit e846048)
New CSS in the cl-redesign-2026 style block and a new separate script (audit18/once18) that runs on every page, the homepage included (the main layer script exits on the homepage).
- Phone: chat button pinned to the bottom corner (its dodge-and-move code is overridden on phones), 48px, slides away while scrolling down, back on scroll up. All Area Listings filters 2 per row (no "Any Pri..."). Footer: copyright, company line and links on one 30px edge, "|" dividers hidden, trailing "|" after the phone removed, links 40-44px tall; carousel dots get a larger tap area.
- Tablet: homepage listings carousel container on the 40px gutter with the headings, re-measured after layout so 2 full cards show (was 1.5 cards, arrows cut off). Header logo left-aligned on the homepage. Hero search: Min/Max price half width each (no hole). Recently sold strip: no scrollbar; round prev/next arrows when it overflows (hidden when everything fits).
- Desktop: stats row on the 1170 grid (was 24px left). Breadcrumbs start at the title edge (nested container padding removed). All Area Listings and community search results held to the 1140 content width, 3 cards per row, filter buttons sized to their text ("Any Type" no longer cut). Carousel photos scaled 6% to crop the white padding in MLS photos. Listing popup photo height limited to the window so the details and "View full listing" always show; city added after the address. 72px space under the homepage contact box.
- Listing carousels: when there are no more listings than fit on screen, looping is turned off (no repeated cards; with 2 listings the homepage showed Bidwell twice).
- Wording: "0 hours" -> "Listed today"; 0 beds / 0 baths hidden; empty "sqft" dropped; results line now "56,764+ homes for sale. To see 7,696 more, sign in or create a free account." (re-applied every 1.5s as filters change). Home value page: "What's your home worth?", button "Get my value", photo of 1125 Ivandale (Winsold). Guarantee page: stock photo with a medical mask replaced by 27 Matlock (Winsold). Our Portfolio heading "Pardeep's listings".
- Not done (needs AgentLocator or a decision): Ratehub mortgage calculator city default (set inside the page's Ratehub embed; could not read its settings through the browser filter); misspelled URL /buyers/mortage-calculator (AgentLocator has no redirect tool, renaming would break old links).
- Backup before this save: builder localStorage cl_body_backup_20261218c.
- Verified live after saving: homepage at 390/900/1440 (no sideways scroll, no repeated cards, one left edge), plus All Area Listings, Exclusive Lists, Home Sold Guarantee, Home Worth, Our Portfolio, Mississauga, About at 390 and 1440.
