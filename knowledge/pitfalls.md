# Pitfalls and fixes

Every problem hit while building Rickey's funnel (Nov 20 2026), with the fix that worked. Numbered so stage files and reviews can cite them ("see pitfall 31"). Builder mechanics are explained in `builder-quirks.md`; this list is the "what went wrong and what to do instead".

## Access, safety and the session

1. **The account might be shared with other live work.** Fix: read-only audit first (funnels, products, payment providers, workflows, courses with member counts, domains, transactions), report it, and build only prefixed new items. Hot Pursuit LLC had a live-looking "AI Avatars" funnel with real $67 sales and 10 course members.
2. **"Unused" doesn't mean "deletable".** David said the AI Avatars items were unused but not to delete them. Fix: never delete or edit other items; reading them for reference is fine.
3. **Opening the builder iframe URL directly broke the session.** `page-builder.leadconnectorhq.com/...` in its own tab showed 404/blank, then 401s, and the person had to sign in again. Fix: never open it.
4. **Session expiry looks like a broken page.** Endless spinner, `find` finds nothing, 401/403 in the console. Fix: stop, say so honestly, list done vs. left, ask the person to sign in again.
5. **Claiming "done" without checking.** Asked "have you created and verified the offer 1 page and the checkout?", the honest answer was: sales page verified; checkout started but the live URL had no order form. Fix: check the live URL (curl or the pane) before saying anything is done.
6. **Borrowing from a live funnel.** Opening the AI Avatars upsell builder to copy a button risked changing a live page, and navigating there lost unsaved work. Fix: never open another client's page builder; read their live page only (the YES settings are documented in `upsell-recipe.md`).
7. **Asking approval while the person is on the phone (Remote Control).** `AskUserQuestion` came back "Denied by user". Fix: ask in plain text with the choices spelled out, and wait for their words ("send the email ... I approve").

## Domains and funnel settings

8. **No free GHL default domain.** The funnel's Domain list only had the domain another brand used (davidhsai.com). Fix: offer three options (preview links for review only; the existing domain with prefixed paths; connect the client's own domain, recipe in `connect-a-domain.md`, where buying one is the person's purchase) and let the person choose.
9. **Generic step paths collide on a shared domain.** Defaults `/sales-page`, `/checkout`, `/upsell`, `/thank-you`. Fix: `/<offer>-page`, `/<offer>-checkout`, `/<offer>-upsell`, `/<offer>-thank-you`, and a short funnel path (`/headstart`, which serves step 1).
10. **Switching domains later.** Pages stay, but shared links break, the Meta pixel/domain must be re-verified, and an expiring domain takes the whole funnel down. Fix: switch before ads start, add URL Redirects (Settings → Domains & URL Redirects), renew or replace an expiring domain (davidhsai.com showed "expiring soon").
11. **Optimize JavaScript is on by default** and lazy-loads custom code, so Custom Code pages appear late. Fix: turn it off in funnel Settings.
12. **Funnel Settings Save leaves the page** (jumps to Steps), so the next click lands on the wrong thing. Fix: re-navigate to `/settings` before the next change.
13. **`/publishing` is blank.** The step route is `/publish`. Fix: open Publishing from Overview once, then `/publish` works.

## Products

14. **Products default to type "Physical"**, and no type selector exists (not on create, edit, or "Additional options"). Physical products bring address fields into the order form. Fix: hide every address field and confirm checkout never asks for shipping.
15. **Coordinate Save hit the Media Storage picker** after the product form's layout shifted. Fix: `find "Save"` and click the ref.
16. **Step product "Product name" is public** and prefilled with the internal "Rickey · ..." name. Typing inserted into the old value. Fix: clear it (End, Backspace ×80, Delete ×40), type the clean name.
17. **Wrong product picked** in the step product dropdown by coordinates ("AI Avatars System Upsell"). Fix: type to filter, `hover` + `Return`, screenshot before Save.
18. **Price and name didn't stick** in a fast batch. Fix: one action at a time, screenshot after each.
19. **The bump must be set in two places:** step product marked **Bump Product**, and the order form's **Order bump**. Fix: set both; the step Products table shows a "Bump" badge.
20. **Creating a priced course auto-creates a MEMBERSHIP product** with the course name. Fix: leave it; never use it in workflow filters (pitfall 52).

## Builder: structure and saving

21. **Unsaved work lost.** "Autosave off"; navigating away discards everything without a prompt. The first upsell build (code, YES, NO) vanished. Fix: page Save after every element; watch the yellow dot on Save.
22. **Code modal Save is not a page save.** Fix: modal Save, then page Save, then Publish.
23. **Elements can't be added to an empty page.** Fix: add a section first (Blank Section, or + → Sections → Full Width).
24. **Drag-and-drop never registers.** Fix: select the section/column, its +, Quick Add, click the card.
25. **The toolbar `</>` is Tracking Code**, not a Code element. Fix: Quick Add → `custom`/`code` → Code card.
26. **Section settings don't remove all padding.** Row and column still pad `10px 5px`; an inner div caps width at 1170 px. Fix: the wrapper-fix CSS in the fragment.
27. **Wrapper fix missed GHL sections** (they are `div.section-XXXX`, not `<section>`), leaving a 20 px white strip on the thank-you page. Fix: include `[class*="section-"]:has(#root)`.
28. **The wrapper fix must not be used on the checkout's left column.** It sets the column to `width:100%`, which would push the order form under it. Fix: the checkout fragment only trims phone padding (`checkout-recipe.md`).
29. **Page title empty on the live page.** Fix: `document.title='...'` in the fragment.
30. **SEO panel pops open** after the first save or a near-miss click. Fix: close it with X, then Publish.

## Builder: fields and dropdowns

31. **`cmd+a` doesn't select all** in hex, title, button text, element name, bump description, product name, Quick Add search, email source. New text got appended (lesson titles "Day 2" and "Day 3"). Fix: End (or `cmd+Down`) + Backspace ×N + Delete ×N, `zoom` empty, type, `zoom`.
32. **Batched clicks silently dropped changes** (8 eye toggles left Company, Country and City visible). Fix: one click at a time with 2 s waits, then check the preview.
33. **Company is required** in the default order form, so it can't just be hidden. Fix: click its required marker first, then the eye.
34. **Native `<select>` inside the builder** (button "link to", "Products") ignores clicks and typing. Fix: Ask AI for "link to", one `key` press of the first letter for Products (`stages/7-upsell-step.md` D).
35. **Custom dropdown keys land one off** (After purchase landed on "Choose a specific funnel step"). Fix: separate `Up`/`Down` presses from the current value, `Return`, `zoom` to read the label.
36. **Escape deselects the element** instead of closing a dropdown. Fix: re-select and scroll back.
37. **Clipboard paste doesn't reach the pane.** Fix: type; for big pages use the loader.
38. **No file picker in the pane.** Fix: on app pages a script fills the file input from a public image URL; paid files are dragged in by the person (`stages/9-course-memberships.md` 8 and F); the bump image is injected from the fragment.

## Loader and hosting

39. **Loader injected GitHub's 404 page** into the checkout's left column (Pages hadn't deployed; the loader had no `r.ok` check). Fix: guarded loader (`if(!r.ok) throw` + `.catch`), and poll Pages before checking. Rickey's sales and checkout loaders are still the unguarded version (open item).
40. **Pages cache lag** (10 to 70 s, sometimes over a minute; a check after 45 s saw the old file). Fix: poll with a cache-buster for a marker string from the change.
41. **`git push` rejected** because Pages setup added commits ("Create CNAME", "Delete CNAME"). Fix: `git fetch`, inspect `git log HEAD..origin/main`, `git pull --rebase`, push.
42. **A chained `sleep 60` is blocked** by the harness. Fix: polling loops with short sleeps.
43. **Repo privacy.** The loaders fetch from public GitHub Pages. Fix: before making the repo private, move the code and images into GHL or every page goes blank.

## Checkout and order form

44. **Phone: checkout form below the fold.** The stacked left column took the whole first screen. Fix: a separate compact phone card (`.gtc-m`, about 140 px, 180 px with its closed toggle) instead of shrinking the desktop column, plus phone padding trims. Desktop unchanged.
45. **"Select Product" table with one product** (nothing for the buyer to do). Fix: hide `.order-form__offer` and the non-total summary rows; the product radio stays checked.
46. **Default bump headline is the internal prefixed name.** Fix: replace it ("Yes! Add [Product]").
47. **Bump description squeezed into a narrow column, text centered or right-aligned.** Fix: `.order-form__bump-body{display:contents}`, description `grid-column:1/-1`, image floated inside the description, `text-align:left!important`.
48. **GHL re-renders the order form** (e.g. on ticking the bump), wiping injected nodes. Fix: idempotent enhancer + MutationObserver + a short interval.
49. **Bump custom image is upload-only.** Fix: inject it from the fragment; if someone uploads one later, remove the injection.
50. **Bump copy too long, too many numbers** (37, 29, 8 lanes, 8 viral). Fix: one pain, one number, one promise; ~130 characters; 5th-grade clear.
51. **After purchase = website URL skips the upsell.** Rickey's checkout pointed at the thank-you URL until the upsell existed. Fix: always "Go to the next funnel step", set in Stage 6 even before the upsell page is built (the funnel isn't live yet, so the empty step is harmless).

## Workflows, emails, course

52. **Filtering on the wrong product.** The course's auto-created membership product looks like the right one. Fix: filter on the catalog product the checkout step points to ("Rickey · TikTok Shop Headstart").
53. **One email can't branch on "bump bought".** Fix: one workflow and email per product.
54. **Long email HTML garbled** (dropped keystrokes, "Hey" twice). Fix: one paragraph per `type`, 1 s waits, `zoom`.
55. **Source box ignores select-all and modifiers; `form_input` can't reach it.** Fix: clear in the visual editor, reopen source.
56. **Editor strips paragraph spacing.** Fix: inline `margin` on every `<p>`.
57. **From name without From email** blocks saving. Fix: set both (or both empty only with the default sender accepted in writing).
58. **"Free" course pricing** lets anyone with the link enroll. Fix: One Time at the product's price.
59. **New lessons are drafts.** Fix: open each → description → Save and publish.
60. **Course module dropdown ignored clicks.** Fix: `hover` the option → `Return`.
61. **Placeholder links in live emails** (`https://WHATSAPP-LINK-GOES-HERE`). Any buyer now gets a broken link. Fix: list as an open item; fill before real traffic.
62. **Upsell bought but nothing delivers it.** Fix: build its course, workflow and email before the page goes live (Rickey's: Nov 23).

## Upsell page

63. **YES button left at its default** ("Open popup"): YES sells nothing, and it looks fine. It was live like that on Rickey's page. Fix: Stage 7 D, and trust only the checker's `YES sells` line.
64. **A check that only looks can be fooled.** The old `check_funnel.mjs` passed the broken YES. It now decodes the page data and reads the action and the product.
65. **Image overflow on phones** (`scrollWidth` 778 vs 393): `#gtu .shot{max-width:760px}` beat `#gtu img{max-width:100%}`. Fix: `width:100%` plus the max-width.
66. **Flex bullet split** (a `<b>` became its own flex item). Fix: wrap each `li`'s content in one `<span>`.
67. **Squashed circles** on phones: `flex:0 0 44px` in a column layout sets height, not width. Fix: `flex:none;width:44px;height:44px`.
68. **Buttons touching the screen edge.** The planned `.gtu-btns` wrapper didn't exist in GHL markup. Fix: `:has()` padding on `.c-button` / `.c-custom-code`.
69. **Button texts changed later** break the text-based tagging. Fix: keep "YES!" and "No thanks" at the start.
70. **The builder URL bar showed `/upsell-page`** while the live page answered at `/headstart-upsell`. Fix: trust the step Overview URL; confirm in the Publishing tab.

## Team access

71. **Admin is the default role and includes billing.** Fix: ask which role (Admin minus Billing, Full Admin, or User) before saving. David chose Full Admin.
72. **Last name is required** and may be unknown. Fix: ask, or use a placeholder (the org name was used) and report it for a later fix in Settings → Users.
73. **Duplicates.** Fix: search Settings → Users for the person before "+ Add user".
74. **Password.** Leave it empty (Advanced settings) so the invitee sets their own from GHL's invite email. Never type one.
75. **Claude can't see whether the invite email went out.** Fix: ask the invitee. (It did go out; the teammate set a password and entered the login code.)
76. **"Error while bootstrapping the session"** after a successful login (dashboard stuck on "Loading fresh data... Initializing..."). The user existed inside the sub-account as "Account - admin", so it was not a missing location access. Workaround used (owner approved): the teammate signed in with "Continue with Google" as the account owner. Better next steps, not yet tried: private window or another browser with extensions off, clear site data for app.gohighlevel.com and leadconnectorhq.com, the agency's white-label login domain if any, GHL support. Prefer fixing the teammate's own login over sharing the owner's login.
77. **Emailing the teammate.** Fix: draft as a reply in their own access-request thread, show it, send only after an explicit yes; cc only if approved.

## Testing and go-live

78. **A funnel that looks finished isn't proven.** Delivery can be proven on test contacts without buying (Stage 12 B2); the checkout, bump, one-click charge and triggers only with two test orders by the person (Stage 12 C).
79. **Test mode.** The funnel's own switch is funnel Settings → Payments & checkout → Payment mode. Never the account-wide one. **Forgetting to switch back means nobody can buy:** write the mode in the record; the checker prints a NOTE, and fails with `--live`.
80. **Shared Stripe account.** The new offer's money lands in the same Stripe account and card-statement name as the other project. Fix: decide it in Stage 1 (Money and identity) before building: accept in writing with a product Statement Descriptor, or a separate sub-account with the client's Stripe.
81. **Going live without sign-off.** Fix: real traffic only after the required sign-off (TJ for his projects).
82. **Placeholder offer values** (upsell stack $297/$47/$47/$37 were made up). Fix: flag them for the client to approve.

## Tooling

83. **Pane viewport changes** (resize, Remote Control, end of turn) invalidate coordinates. Fix: fresh screenshot before every coordinate click.
84. **Remote Control call rewritten by a hook.** Fix: re-send with exactly the provided input, alone.
85. **`claude rc` doesn't apply** in the desktop app. Fix: use the session's set-remote-control tool.
86. **Swift/PDFKit renderer failed** (SDK vs compiler mismatch) when reading the course deck. Fix: `pypdf` (+ Pillow) in a venv; for image-only decks, extract each page's largest image into a contact sheet.

## Added after the blind review (gaps the Rickey build didn't hit, or hit without noticing)

87. **Workflows cross-fire on a shared account.** A published workflow whose product filter didn't save fires on the other client's real orders; the other client's broad triggers (Order submitted with no filter, Contact created, a tag) fire on yours. Fix: read every Published workflow's trigger in Stage 0 and flag broad ones; zoom your own trigger card before every Publish; 0 enrolled until your own test contacts.
88. **Paid files on public Pages.** Guessable URLs in a browsable public repo. Fix: paid files in the course lesson (dragged in by the person); only free files on Pages.
89. **Rickey's content shipped on a new client's pages.** Adapted fragments kept Rickey's names, prices, links and comments. Fix: the Stage 2 Rickey-content grep must print nothing (or only approved lines).
90. **A fixed key count picks the wrong domain.** `Down Down Enter` worked for Rickey's list only. Fix: screenshot the list, count the confirmed domain's position, zoom and compare after choosing (`builder-quirks.md` D3).
91. **Buyers see another client's brand.** On a shared account the default sender, the card-statement name and the portal belong to whoever set them up. Fix: the Stage 1 Money and identity block, decided in writing before building.

## Added Nov 23 and 24 (finishing and testing Rickey's funnel)

92. **GHL's own emails reach your buyers.** Account-wide course emails carried another client's brand ("Welcome to the AI Avatars System!!"), and each new course's Welcome Badge sends "🎉 Welcome to …!". Fix: Stage 10 D2 and Stage 9 step 9b, then prove it with a fresh test contact.
93. **The bump given to everyone.** One course or one email for all would do it. Fix: one course, one workflow, one email per product; the main email never names the add-ons; check a main-only test contact sees one course.
94. **Paid PDFs made public to upload them.** Removing them later doesn't undo it. Fix: the person drags them in.
95. **A sender GHL isn't authorised for** shows "sent" and may never be seen. Fix: GHL's shared address with the founder's name for now, a dedicated sending domain at launch, and a person looking in Inbox, Promotions and Spam.
96. **"Delivered" in GHL isn't the inbox,** and the Gmail connector can't see Spam.
97. **Sign-in links expire after 24 hours.** Fix: say so in the email, and give the portal link and "Forgot password" as the second way in.
98. **Two products with one name.** The course's auto-created product sits next to the prefixed catalog product in every list. Fix: pick the prefixed one, zoom.
99. **Spinner on YES** for 7 to 10 s looks broken to a tester. Fix: tell them; wait before checking.
100. **YES text at 16px** because GHL's inner class wins. Fix: the `.main-heading-button` override in the fragment.
101. **Opening the wrong account.** The pane's Gmail was signed in as someone else. Fix: check whose account it is before reading; leave at once and say so.
102. **Costs from testing.** Ask AI and emails can be billed by HighLevel. Fix: mention it.
103. **Platform changes.** GHL moves classic courses and the classic portal on Dec 1 2026. Fix: recheck access and login after it.
104. **Saying "everything is ready"** when it's built but not proven. Fix: three lists: proven, built but unproven, not done.
105. **Blank "Open my course" link on a real purchase.** On Dec 7 the first real test order's email had an empty `{{membership_contact.login_url}}`: the link pointed to `""`. The email ran right after "Grant course access", before GHL had made the new buyer's login. Hand-added test contacts didn't show it. Fix: a **Wait 2 minutes** step ("Wait for the sign-in link") between the grant and the email in every delivery workflow, then prove it with a real test order to a brand-new address.
106. **Domain typed into the pages.** When the Rickey funnel moved from davidhsai.com to gametapehq.com (Dec 11), the upsell's "No thanks" link, typed in the builder with the full old address, led to a 404 at once: a funnel has one domain, and the old one stops serving it. Fix: links between steps never carry a domain (`/headstart-checkout`, not `https://…/headstart-checkout`), in the fragments and in the builder. After a switch, search every live page for the old domain, then click NO.
