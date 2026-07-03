# borko.dev — Critical Review

Audience assumed: freelance/contract clients evaluating whether to hire, and
hiring managers screening for Salesforce contract roles. Both are skimming,
both are comparing you against other candidates/vendors open in other tabs.
This review is blunt on purpose — every finding below is something a real
visitor could plausibly hit.

Scope: Home, Work, About, Contact, plus the components/config that feed them.
No code was changed.

---

## Read this part first: the 4 things that actually matter most

1. **The contact form doesn't work.** `action="https://formspree.io/f/YOUR_FORM_ID"` — a real visitor who fills it out and hits Send gets an error. This is your primary conversion path and it's dead. (Technical & UX #1)
2. **The whole site's canonical/OG/sitemap URLs point at `borko.dev.com`, not `borko.dev`.** `astro.config.mjs` has a typo'd `site` value. Every canonical tag, every social share preview, and your sitemap reference the wrong domain. (Technical & UX #2)
3. **`robots.txt` still points search engines at `astrodeck.dev`'s sitemap**, and a `/blog` full of AstroDeck-template joke posts ("Bigfoot Becomes Instagram Influencer," "Zombie Gets Promoted to Middle Management") is live, crawlable, and in your sitemap. Anyone poking around your site can land on it. (Technical & UX #3–4)
4. **The hero subhead just got vaguer, not sharper.** The most recent edit removed the one thing that made the top of the page differentiated — the named integration partners (Zuora, Plaid, Stripe, SAP) — and replaced it with "development, admin work, and building solutions," which is the kind of phrase that could sit on any Salesforce dev's site. This directly undercuts the "does the CI/CD/integrations angle read as prominent" question you asked me to check. (Positioning #1, Copy Quality #1)

Everything else is ranked below by section.

---

## 1. Copy quality

### Critical

**"Building solutions" is now load-bearing, and it's the emptiest phrase on the site.**
It appears three times, verbatim or near-verbatim, across three different surfaces:
- Hero subhead: *"7+ years of expertise across development, admin work, and building solutions..."*
- Home meta description: *"...7+ years across development, admin work, and building solutions for companies..."*
- `BaseLayout.astro` fallback description: *"...7+ years across development, admin work, and building solutions..."*

"Building solutions" says nothing a reader couldn't already assume. It's the
copywriting equivalent of a stock photo. The version this replaced —
*"7+ years on Apex, LWC, and Flow — connecting Salesforce to the systems
businesses actually run on (Zuora, Plaid, Stripe, SAP)"* — was more specific
and did more differentiation work in one line than the current three
combined. **Fix:** put the named integrations (or at least the CI/CD angle)
back into the hero subhead specifically. Meta descriptions can stay generic;
the thing 100% of visitors actually read shouldn't be.

### Should-fix

**The Services section has a repeated rhetorical crutch.** 4 of 5 blurbs use
the identical "not X, it's/but Y" contrast structure:
- "tested, documented, and **not held together with workarounds**"
- "with proper error handling, **not just a happy-path demo**"
- "used where they genuinely save time, **not bolted on for the sake of it**"
- "Deployment becomes a non-event **instead of a risk**"

Read individually each is fine. Read as a set (which is exactly how this
section is consumed — five cards, scanned in sequence) it reads formulaic,
like they were all written in the same 10-minute pass without checking
what came before. **Fix:** rewrite at least two of these with a different
sentence shape — lead with the outcome, or a specific example, instead of
the negation.

**Footer tagline is pure filler.** *"Salesforce Engineer building custom
solutions and driving business growth."* "Driving business growth" is
resume-filler language — it's the kind of phrase that signals nothing was
actually thought about. Every other section on the site has been sharpened
this session except this one. **Fix:** either cut it (the logo + nav is
enough) or replace with something concrete — even "Salesforce Engineer.
Integrations, CI/CD, and org health." would out-perform the current line.

**About page title tag is inconsistent with the rest of the site.**
`<title>About | borko.dev</title>` — no role, no keyword. Home/Work/Contact
all lead with "Salesforce Engineer." About is the odd one out, and it's
arguably the page most likely to get shared directly (a recruiter forwarding
a link to a colleague). **Fix:** `"About — Salesforce Engineer"` or similar.

### Nice-to-have

- "Where I spend most of my time, and where I can be the most useful to
  you." (Services subtitle) is soft — doesn't cost anything to tighten, e.g.
  "What clients actually hire me for."
- The word "quietly" (Org Health blurb: *"quietly costing you money or
  waiting to break"*) is doing a lot of unearned work — nice phrase, but it's
  the only place on the site with this kind of flourish; slightly
  inconsistent register against the plainer sentences around it. Minor.

---

## 2. Case studies

### Should-fix

**None of the four case studies has a single hard number.** You explicitly
asked "do the results prove impact, or are they hand-wavy" — they're
qualitative-good, not quantified-good. Compare the actual result lines:

- Plaid: *"...as soon as the results came back clean — no waiting on manual
  compliance approval."* — process claim, no volume/time figure.
- Zuora: *"...pull up a client's subscription details in seconds instead of
  scrambling..."* — "in seconds" is the only quasi-metric across all four
  case studies.
- CI/CD: *"...from unreliable...to full org validation on every release..."*
  — the strongest of the four because the mechanism (partial vs. full
  validation) is concrete, but still no number.
- SAP: *"...giving both sides a consistent, shared view of the customer."*
  — the weakest result; this sentence could be pasted into literally any
  ERP↔CRM case study on any consultant's site. It's the most generic
  paragraph in Work.

**Fix:** even rough, directional numbers beat none — "cut approval turnaround
from ~2 days to same-day," "one team of 4 stopped filing Zuora tickets
entirely," "reduced deployment incidents by X." If you don't have exact
figures, an order-of-magnitude estimate is still more convincing than prose
with no numbers at all, and every case study here currently has zero.

**SAP problem/solution reads more like a project summary than a story.**
The other three case studies name a specific mechanism (a unique Plaid link
through an Experience Cloud site; a custom LWC component in Service Cloud;
a GitLab pipeline with merge-request review). SAP's solution paragraph
stays at the "worked on a large-scale integration...my focus was account
sync" level — true and honest about scope, but noticeably less concrete than
its neighbors. It's fine that your role was narrower here; say what you
actually built (what did account-sync mapping involve — field mapping?
matching logic? conflict resolution?).

### Nice-to-have / verify

- No `[RESULT — ...]` placeholders remain — all four case studies have real
  result copy now. Good, that's fixed.
- Tech-stack tags read as accurate, not padded — each list is 5–8 items and
  maps clearly to what's described in the solution text. No objection here.
- Double-check the SAP tag "Salesforce" — every other card's tags are
  specific technologies/products; a bare "Salesforce" tag is redundant given
  the whole page is Salesforce case studies, and slightly lowers the
  information density of that tag row versus the other three cards.

---

## 3. Positioning & clarity

### Critical

**The CI/CD/integrations differentiator is present but not prominent above
the fold**, and got less prominent in the last edit (see top of doc). Right
now, someone who reads only the hero headline + subhead — which is most
visitors — walks away knowing you're "a Salesforce Engineer who builds
solutions," which is indistinguishable from thousands of other Salesforce
profiles. The actual differentiator (real integration partners, CI/CD
pipelines, org-health work) is one scroll down, in Services/TechStack. That's
too late for a hiring manager who's scanning 15 tabs.

**Fix:** the hero doesn't need a rewrite, it needs one of the dropped
specifics restored — either back in the subhead, or as a short eyebrow line
above the headline. `Hero.astro` already has an unused `badge` prop built
for exactly this (`{badge && (...)}` at line 120) — it's currently never
passed from any page, so it's a zero-new-code way to add something like
"Salesforce Engineer · Integrations & CI/CD" right above the big headline.

### Should-fix

**No literal "Salesforce Engineer" text appears anywhere in the visible hero
section.** It's in the `<title>` tag (invisible to the visitor) and in
Certifications badges (below the fold), but the hero itself only implies the
role through "Salesforce solutions." Combined with the missing badge/eyebrow
line above, a very fast skim of just the fold could plausibly miss "what
this person's job title is" for a beat longer than it should.

### Nice-to-have

- Once the differentiator is restored up top, the rest of the page order
  (Certifications → Services → TechStack → Integrations → CTA) does a
  reasonable job of layering proof underneath it. No structural complaint
  here beyond the missing social proof noted below.

---

## 4. Structure & flow

### Should-fix

**Zero social proof anywhere on the site.** No client quotes, no logos, no
"who I've worked with," nothing. For a site whose stated audience includes
clients deciding whether to hire a contractor, this is a real gap —
testimonials are one of the highest-converting elements on a freelance site,
full stop. There's already an unused `Testimonials.astro` component in the
codebase (currently only wired into the AstroDeck demo pages) — if you have
even one or two client quotes, that's a near-zero-effort addition. If you
genuinely don't have any yet, that's fine, but it's worth being intentional
about the gap rather than silently missing it.

**Certifications and Expertise/TechStack sections have no real heading
element** — both use a plain `<span>` for their label ("Certifications",
"Expertise & technologies") instead of an `<h2>`/`<h3>`. Visually this is
invisible, but it means these two trust-signal sections don't show up if
someone (or a screen reader) navigates the page by heading outline. Minor
structurally, but easy to fix and it's exactly the kind of section that
*should* be discoverable that way.

### Nice-to-have

- The homepage CTA section has `id="contact"` (`index.astro`) with nothing
  on the page linking to `/#contact` — harmless, but dead weight.
- Page order itself is sound. Nothing is buried that shouldn't be, once the
  above fixes land.

---

## 5. Technical & UX

### Critical

**Contact form is non-functional.** `contact.astro` line 64:
`action="https://formspree.io/f/YOUR_FORM_ID"`. This is the single highest-
impact fix on this entire list — it's your primary CTA's actual mechanism,
and it currently cannot succeed. Also worth adding: there's no client-side
success/error state at all right now, so even once the form ID is real, a
visitor gets bounced to Formspree's default page with no on-site
confirmation. Lower priority than the ID itself, but worth doing at the same
time.

**Site domain is wrong everywhere.** `astro.config.mjs`: `site:
'https://borko.dev.com'` (should be `https://borko.dev`). This flows into
every canonical URL, every OpenGraph/Twitter card URL, and the sitemap.
Verified in the actual build output: `<link rel="canonical"
href="https://borko.dev.com/">`. If `borko.dev.com` isn't a domain you own,
this actively damages SEO and breaks link-preview cards when the site is
shared on LinkedIn/Slack/Twitter.

**`robots.txt` points at the wrong site's sitemap.** It still reads
`Sitemap: https://astrodeck.dev/sitemap-index.xml` and the header comment
says "robots.txt for AstroDeck." Search engines respecting this file will
look for a sitemap on a domain that isn't yours, which can meaningfully slow
down or break indexing of the real site.

**Unrelated demo/placeholder content is live and publicly crawlable.**
`/blog` contains ~11 posts that are obviously AstroDeck template filler
("Bigfoot Becomes Instagram Influencer, Still Nobody Believes He's Real,"
"Zombie Gets Promoted to Middle Management, Nobody Notices the Difference,"
"Kraken Demands Better WiFi") mixed in with a few generic Astro/AstroDeck
tutorial posts. `/sections` (component showcase) and `/content` (demo
content page) and `/login` (demo login form) are also live. None of these
are linked from your nav, but nothing blocks or excludes them either —
they're in the sitemap, allowed by robots.txt, and reachable by direct URL
or a curious click. A recruiter or client who finds the blog while
Googling you will not read it as charming. **Fix:** delete the demo content,
or at minimum add `noindex` and remove from the sitemap config, before this
site is something you're actively sending people to.

### Should-fix

**Dark mode: several sections are effectively broken.** Two CSS rules use
substring attribute selectors that are too broad and clobber Tailwind's
opacity-modifier utilities in dark mode:

- `BaseLayout.astro` (inline `<style is:inline>`, ~line 90–91):
  `html.dark [class*="bg-primary"] { background-color: #0d9dda !important; }`
- `salesforce-theme.css` (~line 38–39):
  `:root [class*="bg-card"] { color: #16325c !important; }`

Both use `[class*="..."]`, a *substring* match — so `bg-primary/10`,
`bg-primary/20`, `bg-card/80`, etc. all get caught even though they're
meant to render as translucent, not solid. Verified with computed styles in
dark mode on the homepage Services cards: the icon wrapper's background and
its icon color (`currentColor`, driven by `text-primary`) both resolve to
the identical `rgb(13, 157, 218)` — background and icon are literally the
same color, so the icon disappears. The same mechanism makes the
Expertise/TechStack pills and the Integration card badges/icons hard to
read in dark mode. This affects Services, TechStack, and Integrations —
three of the six sections on the homepage. I flagged this earlier in this
session and it's still unresolved; noting it here so it's documented in one
place along with everything else.

**Geist Mono is loaded on every real page for zero benefit.** It's
`@font-face`'d and preloaded in `globals.css`/`FontPreload.astro`, but the
only place `font-mono` is actually used in the codebase is the unrelated
`/content` demo page. On Home/Work/About/Contact it's dead weight — a
~58KB font file fetched (preloaded, even — high priority) that never
renders a single character.

**Mobile breakpoints weren't visually verified in this pass.** Everything
above was checked at a standard desktop width. The hero headline in
particular is a long sentence (27 words) at a still-large mobile type size —
worth a manual check that it doesn't push the CTA buttons and availability
line uncomfortably far down the fold on a phone.

### Nice-to-have

- Theme toggle button has `aria-label="Toggle theme"` but no `aria-pressed`
  state — minor, most screen reader users will still understand it from
  context, but it's a small accessibility polish item.
- Heading hierarchy elsewhere is clean (verified on all four pages, no
  skipped levels once the Certifications/TechStack heading gap above is
  fixed).
- Focus states are consistent and present (`focus-visible:ring-2` pattern
  used throughout) — no complaint here.
- Skip-to-content link is implemented correctly in `BaseLayout.astro` — good
  practice, already in place.

---

## What's actually working

Kept short on purpose since you asked for critique, not reassurance, but
worth naming so it doesn't get undone chasing the above:

- The Plaid, Zuora, and CI/CD case studies each name a specific, credible
  mechanism (Experience Cloud link flow, a purpose-built LWC, a GitLab
  pipeline with MR review) — that's the right level of detail, just needs
  numbers layered on top.
- The site now has a distinct visual identity (Space Grotesk display type,
  amber accent, monogram) instead of reading as a generic template — that
  problem from earlier in this project is solved.
- Certifications, location, and availability are all present and easy to
  find — the trust-signal basics are covered once the dark-mode and
  heading-tag issues above are fixed.

---

## Priority order if you fix things in one pass

1. Contact form `YOUR_FORM_ID` (Technical, Critical)
2. `astro.config.mjs` site domain typo (Technical, Critical)
3. `robots.txt` sitemap URL + demo content (`/blog`, `/sections`,
   `/content`, `/login`) noindex or removal (Technical, Critical)
4. Hero subhead — restore a concrete differentiator (Copy/Positioning,
   Critical)
5. Dark-mode `[class*="bg-primary"]` / `[class*="bg-card"]` selector fix
   (Technical, Should-fix but high visibility)
6. Add at least directional numbers to case study results (Case Studies,
   Should-fix)
7. Everything else in this doc, roughly in the order it appears.
