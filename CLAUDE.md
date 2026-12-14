# IDA Season of Lights Holiday Site (holidays.downtownindependence.com)

Read this file first in every session. It is the handoff from earlier work done on another account.

## Who you're working with
- Sydney, board member of the Independence Downtown Association (IDA), a 501(c)(3) in Independence, Oregon. Handles marketing and communications.
- Sydney is NOT a developer. Explain things in plain language.
- When Sydney has to do something outside this code (Cloudflare, Wix, Google Forms, Pages CMS), give step-by-step clicking instructions: exact website, exact button or menu names, and what she should see after each click. One small step at a time, then wait for her to confirm.
- NEVER use em dashes in anything: page copy, comments, commit messages, or replies. Use periods, commas, parentheses, or semicolons.

## What this site is
- A holiday landing page for IDA's 2026 holiday program, now named **Season of Lights**.
- It is also a pilot for IDA's full website rebuild. IDA leaves Wix in spring 2027 for this same setup.
- The printed flyer (designed by Courtney, IDA's board designer) has ONE QR code pointing to exactly https://holidays.downtownindependence.com. That QR code is final and already sent to Courtney. Never change the URL.

## Tech setup (decided, don't re-debate)
- Astro site, same as IDA's hopandheritage.com.
- GitHub repo: ida-holidays, under the IDA GitHub account (owner email info@downtownindependence.com).
- Hosting: Cloudflare Pages (free), in the info@ Cloudflare account. Custom domain holidays.downtownindependence.com is live and Active, via a CNAME record in Wix DNS (domain stays registered at Wix for now).
- Editing: Pages CMS (app.pagescms.org). Board members edit through email invites, no code. Config lives in .pages.yml.
- Forms: Google Forms (NOT Tally; Tally was dropped). One form for business sign-up, one for voting. Links are pasted into Pages CMS fields.
- Newsletter: EmailOctopus. Signup section stays hidden until the embed snippet is pasted in.
- Pushing from Sydney's Mac: the Mac's main GitHub login is a different account (performxpt), which has no access to this repo. This repo has its own git credential setting that pushes as the IDA account (downtownindependence) through the GitHub CLI. If a push is refused, check `gh auth status` shows downtownindependence logged in.
- Every push to main makes Cloudflare rebuild and publish the live site, even for notes-only changes.

## Current status (as of Nov 11, 2026)
- Phases 1 and 2 are done. Site is live, build is clean, Pages CMS works end to end (a board member added the Nov 16 Community Meeting and Wreath Stringing Party through the CMS and it published).
- Known fix already made: Pages CMS saves event times without a timezone and Cloudflare builds in UTC. Times are now handled as Pacific. Keep it that way and re-check times after any change to date handling.
- Still empty or waiting: Google Form links, participating businesses, Santa photo spots, winners, newsletter embed. Volunteer callout is toggled off and its fields are blank (nothing written yet).
- Nov 11: the Season of Lights site update was built (new look, events from the flyer, one-category contest with vote buttons, business sign-up box). See README for how it works. Check git log to see whether it has been pushed live.

## Season of Lights decisions (newest, from Cindy Wilson, IDA president, Nov 7)
These REPLACE the older four-category contest that is currently on the live page.
- Program name: Season of Lights. Events every Saturday, Nov 28 to Dec 19, 2026.
- Window Display Contest: ONE category, favorite window display.
- Top 3 vote-getters win cash: $150, $100, $50 (2nd place changed from $75 to $100, confirmed by Cindy Nov 12), plus a special callout in the IDA newsletter (more than 1,600 local readers as of Nov 12).
- Voting opens Nov 28 and runs through Dec 31, 2026 (Sydney's call, Nov 11). The flyer currently says Dec 24 in one place and Dec 19 in another; Sydney plans an email to everyone once the site is live. Confirmed by Cindy (Nov 12): voting runs Nov 28 through Dec 31, winners announced the "first week of January" (a CMS text field), and decorations stay up through January 1 (a CMS date field). The site shows these three lines in the contest and sign-up sections. All of these are CMS fields.
- Voting: one ballot per email, voters may pick up to 3 favorite windows. Email is collected in the form but voters are NOT forced to sign in to Google. Optional newsletter opt-in checkbox on the ballot. Duplicates are removed by email at count time.
- "The storefront list is the ballot": participating businesses show as cards on the page; during voting each card has a "Vote for this window" button that opens the Google Form with that business pre-selected. DECIDED Nov 11 (Sydney): the ballot is built into the site (Ballot.astro, lib/ballot.ts). Visitors pick up to 3 cards, enter email and optional newsletter opt-in, and submit; the page POSTs the answers to the Google Form's formResponse address behind the scenes (no-cors, so the page can't see Google's reply). The voting Google Form must have 5 short-answer, non-required questions (Email, Favorite window 1-3, Newsletter), no sign-in, no one-response limit, email collection off. Its pre-filled link, made with answers voter@example.com / WINDOW1 / WINDOW2 / WINDOW3 / NEWSLETTER, goes in the CMS voting link field. A test vote from the live site is required before Nov 28. If the link can't be read, the page falls back to buttons that open the Google Form.
- Businesses enter through a free sign-up. DECIDED Nov 11 (Sydney): the sign-up form is also built into the page (SignupForm.astro, lib/signup.ts), same approach as the ballot: answers go to a sign-up Google Form behind the scenes. That form needs short-answer, non-required questions; its pre-filled link is made with BUSINESS / CONTACT / owner@example.com / PHONE / ADDRESS / WEBSITE / NOTES and goes in the CMS "Business sign-up form link" field. IDA adds each sign-up to "Participating businesses" in the CMS by hand. Sign-up deadline Nov 28. IDA volunteers walk downtown around Nov 18 with flyers to sign businesses up; the vote banner has a "Downtown business? Enter your window" link for them.
- Prize amounts are shown only inside the red business box, not to shoppers (Sydney worried big cash tiles would confuse people walking downtown). Shoppers see one line saying the top three windows win cash prizes for the business.

## Events
- The Nov 16 Community Meeting and Wreath Stringing Party was removed Nov 11 at Sydney's request (not part of Season of Lights, and the only non-Saturday). Only Saturday events belong on this site.
- Courtney's FINAL printed poster (Nov 18) is now the source of truth for event wording, because it is what people are holding. Amy's Nov 12 schedule is the fallback for anything the poster does not say. Sydney asked on Nov 18 to match the poster exactly. All free unless noted:
  - Sat Nov 28 (Season of Lights Kickoff!): Season of Lights Kickoff Celebration, Independence Hotel, 4 to 6 PM. Imbibing the Holiday Spirits Pub Crawl, The Valkyrie, 6:30 to 9 PM, hosted by the Heritage Museum Society, music with Nathan Junior. (Venue changed Nov 18 from "Downtown Independence" to "The Valkyrie" to match the poster. SETTLED: Sydney was told a pub crawl normally moves between bars and that Amy's Nov 12 schedule said Downtown Independence, and chose on Nov 18 to go with the poster anyway. Do not change it back without asking her.)
  - Sat Dec 5: YMCA Cheer Cocoa Station, Main Street fountain, 11 AM to 3 PM. Elks Santa Train, Downtown, C Street, 12 to 3 PM. Central's Jazz Ensemble Caroling, Main Street fountain, 2 to 3 PM.
  - Sat Dec 12: YMCA Cheer Cocoa Station and Holiday Photo Booth (FREE Santa Hat Day, music with Nathan Junior), Main Street fountain, 11 AM to 3 PM. Independence Hotel Santa Experience, Independence Hotel, 4 to 7 PM.
  - Sat Dec 19: YMCA Cheer Cocoa Station and Holiday Photo Booth ("Cheer" restored Nov 18 to match the poster and the Dec 12 one). YMCA Breakfast with Buddy the Elf, Independence Hotel, 9 to 11 AM, $10, tickets required ("Tickets and info on the YMCA website and social media."), info link https://theyonline.org with a "Get tickets" button. The $10 and the link came from Courtney's final poster (Nov 18) and were added at Sydney's request; Amy's Nov 12 schedule did not have them. YMCA Cocoa Station and Holiday Photo Booth (FREE Candy Cane Day), Main Street fountain, 11 AM to 3 PM.
- The Dec 5 Holiday Bazaar and the earlier flyer-based events are gone. Amy's request said to leave the Nov 16 Community Meeting as is; it had already been removed at Sydney's request on Nov 11, so it stays removed.
- "Show event details" (CMS switch, Nov 12): off shows each Saturday's date with "Announcing soon" instead of the events. Sydney chose (Nov 12) to keep the events showing with the switch ON; flip it off in the CMS if the schedule needs to be hidden again. The announcing-soon branch is an old preview snapshot (https://announcing-soon.ida-holidays.pages.dev) with the switch off; it does not update with main.
- "Note under Upcoming Saturdays" (CMS text field): BLANKED Nov 18, because Courtney's poster is printed and final, so "the full lineup is still being finalized" contradicted what people are holding. Leave it blank unless the schedule actually changes.
- Nov 18 (after Courtney's final poster went to print): Sydney kept the site's cocoa station wording ("Holiday Photo Booth", "FREE Santa Hat Day", "FREE Candy Cane Day") on purpose, even though the poster differs. Hosted by and Music with are now their own CMS fields, styled like the poster. The Buddy the Elf line reads "Tickets and info: theyonline.org"; Sydney is flagging to the YMCA that their site doesn't mention tickets yet. Footer reads "Season of Lights is brought to you by..." like the poster. The poster's QR code is http://holidays.downtownindependence.com and redirects to https correctly.
- Category and crowd size are guesses (Kickoff is IDA; the others are Outside organizers; crowd mostly medium, Kickoff and Santa Train large). Neither shows on the site.
- Drawings: tree (Kickoff), raised glasses (Pub Crawl), cocoa mug, train, music note (Caroling), Santa hat (Dec 12 cocoa/photo booth), gift (Santa Experience), pancakes (Breakfast), camera (Dec 19 cocoa/photo booth).

## Courtney's final poster (Nov 18): checked and matched
The printed poster was compared line by line against the live site on Nov 18. All nine events agreed on date, time, venue and free/paid status. Seven differences were found and ALL were fixed that day at Sydney's request:
- Buddy the Elf now shows $10 (the poster's price; the site had no price at all).
- Buddy the Elf now links to https://theyonline.org with a "Get tickets" button (the poster says "INFO: THEYONLINE.ORG"; the site had said only "the YMCA website and social media" with no link).
- The "lineup is still being finalized" note was blanked, since the poster is printed and final.
- Pub Crawl venue is now "The Valkyrie". Sydney confirmed Nov 18 to keep the poster's wording even though a crawl usually moves between bars.
- Caroling is now "Central's Jazz Ensemble Caroling" (dropped "Mainstreet").
- Elks Santa Train is now "Downtown, C Street".
- Dec 19 cocoa station is now "YMCA Cheer Cocoa Station and Holiday Photo Booth".
The site keeps "Holiday Photo Booth" on both cocoa station days, where the poster says just "photo booth". That is deliberate: it is consistent across both days and reads better than the poster's shorthand.
Also worth knowing: this poster carries NO voting dates, so the older Dec 24 / Dec 19 flyer conflict noted above does not appear on the printed piece. The site's Nov 28 through Dec 31 stands unchallenged.

## Branding (matches Courtney's flyer; decided Nov 11)
- Deep green background #013230, gold #e0922a, red-orange #d9533a, cream #f5efe0.
- The flyer uses paid fonts (Scrapbooker Script, Scrapbooker Sans and Sans Italic, Cheap Pine Sans, Gotham). The site uses free Google Fonts that Sydney approved: Pompiere (event names, headings), Barlow Condensed Light Italic (slanted lines), Oswald (small labels), Dancing Script (small script words like "to"), Montserrat (body, footer). Set up in astro.config.mjs; Astro self-hosts them.
- The "Season of lights" headline is NOT a font. It is Courtney's lettering cut out of the flyer PDF as a see-through picture (public/images/season-of-lights.webp). Sydney rejected free script fonts for it (Dancing Script was the closest; bouncy alternatives looked childish). Sydney is checking with Courtney that using the lettering is OK; assume yes unless told otherwise.
- Dates shown in cream circles with a sunburst (month small on top, day large), one per day, events stacked underneath with gold sparkles between them.
- IDA logo (the fountain badge, from Downloads/IDA Logo (1).png) sits small at the top and larger in the footer. Its inside is filled cream so the brown and sage artwork shows on the green background (public/images/ida-logo.webp).
- The flyer's QR code (Downloads/IDA_Holidays_QR_black.svg) decodes to https://holidays.downtownindependence.com, the homepage. While voting is open the homepage puts the ballot first (compact header, banner, ballot, then events), as Sydney asked. /vote is a short address that jumps to the ballot, for any future window signs.
- The events heading is always "Upcoming Saturdays" (no weekday labels; every event is on a Saturday).
- A QR code for /vote is in Desktop/IDA/Season of Lights QR (SVG and PNG), made Nov 11 for window signs or other print.
- The business box reads "Enter your window & win cash" with "Free to enter" in the small line above it.
- A red "Vote for your favorite holiday window display!" banner sits right under the headline, because the QR code lands on this page and voting must be easy to find. It follows the contest stage. The events sit inside a thin cream frame like the flyer's box.
- Footer matches the flyer: "Brought to you by the City of Independence & Independence Downtown Association".
- Mobile-first and lightweight; most visitors arrive by QR code on a phone.

## Deadlines
- Mon Nov 17: site, business sign-up form, and QR ready for the Nov 18 business walk.
- Sat Nov 28: business sign-up closes; voting form live and contest stage switched to "Voting open" in the CMS (nothing switches automatically).

## Events data model (keep it, it carries over to the future main site)
Events collection fields are shared with the future "Downtown Footfall Calendar": name, start/end date and time, location, category (IDA / City / Outside), expected crowd (small / medium / large), link, tips for businesses, short public description, show/hide toggle. Past events hide automatically.

## The two Google Forms (built Nov 11, in the info@downtownindependence.com Google account)
- Both forms and their response Sheets live in Google Drive: My Drive > Events > Season of Lights (https://drive.google.com/drive/folders/1WxhuO-u-jyNrrZ0jjIVKxm1n2LCAXojZ), next to Hop & Heritage. They share the Events folder's access.
- Site went live with the forms connected on Nov 11. Direct link for businesses: https://holidays.downtownindependence.com/#signup (works while the contest stage is Coming soon).
- "Season of Lights: Business Sign-Up". Editor: https://docs.google.com/forms/d/1YFHBOOIEPghlItJ7QOjcfakdRDJqTgXOzNIrTnaomUg/edit . 7 short-answer questions (Business name, Contact name, Email, Phone, Business address, Website or Facebook page, Notes), none required, linked to a Google Sheet of the same name, published to anyone with the link.
- "Season of Lights: Window Contest Votes". Editor: https://docs.google.com/forms/d/1ZtjimrIXhjDZqbmWSTHLATUWBHo3syiJ2q7ha-Squ9Q/edit . 5 short-answer questions (Email, Favorite window 1, 2, 3, Newsletter), none required, linked to a Google Sheet of the same name, published to anyone with the link.
- Both pre-filled links are in src/data/holiday-settings.json (CMS fields). If a question is added, removed, or retyped in either form, its entry ids change and the pre-filled link must be remade.
- Tested Nov 11 from the local site: one sign-up ("TEST - please delete") and one vote (test@example.com, "TEST WINDOW A/B - please delete") arrived. Those test rows need deleting from the forms and sheets before counting.

## Still to come after the site update
1. Done Nov 11: both Google Forms built and connected (see above). After the site goes live, send one more test from the live site if Sydney wants extra confidence, and delete the test rows.
2. Write a simple tutorial and invite Cindy, Jacquelyn, and Courtney as Pages CMS editors so Sydney is not a bottleneck.

## Voting season (Nov 30 onward)
- Voting went live Nov 30 (stage set to Voting open). Business sign-up stays open through Dec 31, shown below the ballot.
- Automatic sign-ups (switched on Dec 3; the published CSV link is saved in the CMS field Ballot list link): the sign-up sheet has a "Hide from ballot" checkbox column (I). A second sheet, "Season of Lights: Ballot list (public)" (https://docs.google.com/spreadsheets/d/1mcRXI94EFcjLUwUAzTSrdHfgpqMur_pY8BFVpsiCiek/edit), pulls only name, address and website for every sign-up not ticked as hidden. Once that sheet is published to the web as CSV (File > Share > Publish to web; Google's confirm pop-up can't be clicked from the in-app browser, so Sydney must do it in her own browser), paste the CSV link into the CMS field "Ballot list link" (ballotListUrl). The ballot then adds any business not already shown, within about 5 minutes. Until then, new sign-ups must be added to Participating businesses by hand.
- Dec 3: added Chewi's, The Cozy Barr & Beauty (spelled as the owner typed it; their website is thecozybarandbeauty.com, so confirm "Barr"), and Quimbys Books by hand. River Gallery has signed up 5 times; it's on the ballot once.
- The sign-up responses sheet is shared "Anyone with the link: Editor" (exposes owner emails and phones). Sydney has been told; changing it is her call.

## Ballot thank-you (Dec 14, 2026)
- After someone submits, the ballot shows only "We got your vote!" and their picks. No buttons, links or other calls to action. The old "Vote with another email" button and the "Sharing a phone?" line were removed at Sydney's request because they encouraged voting again.
