---
name: canva-hallmark-design-chatgpt
description: Create or polish editable Canva presentations, documents, reports, posters, flyers, and other layouts using Hallmark's design direction and page-by-page quality checks. Use when asked to build an on-brand Canva design, turn a brief into slides, improve an existing Canva layout, or review a design against the Hallmark rubric.
---

# Canva Hallmark Design

Use Hallmark's themes and editorial discipline to make a design around the audience's next action. Give each slide one point and one visual priority. Ground factual claims and brand assets in the supplied materials or verified sources. Check the rendered result before delivery.

## 1. Establish the brief

Identify the requested format, audience, intended outcome, available materials, and any required wording or visual constraints. Use the current request, attachments, and relevant connected sources before asking. Proceed with reversible assumptions about tone, layout, or size when reasonable. Ask one focused question when a missing source, unresolved design or brand identity, or required decision blocks progress. State any consequential assumptions in the handoff.

Apply the user's explicit brand guidelines. When a Canva Brand Kit is requested or clearly relevant, discover it with `list-brand-kits` if exposed and resolve the intended kit from its name or ID. Use the returned kit ID when the creation tool accepts it. Capture real colors, fonts, and assets from available brand materials if the kit is inaccessible. A Brand Template is a reusable layout. If the user requests one, resolve it with the available brand-template tools and build from it.

## 2. Write the content and choose the direction

- Write the copy before generation. Structure a pitch around the problem, offer, evidence, and ask. Lead a report with its finding and support it with evidence. Give each teaching slide one concept and a concrete example.
- Choose the strongest supplied visual or fact and feature it early. Preserve names, figures, units, dates, and quotations against the source. Omit missing factual claims or use a clearly labeled placeholder when the layout needs that slot.
- Use claim-led headlines and subject-specific nouns. Aim for seven words per slide headline, roughly 40 visible words per slide, and four short list items. Adapt those targets to the user's instructions, required wording, and the format. Put optional detail in speaker notes or an appendix where supported. Give documents a readable heading hierarchy and approximately 11–12 pt body text when appropriate.
- Apply the user’s brand or choose one theme from the catalog. Match the audience and subject, then define the roles for background, ink, secondary text, and accent. Choose accessible pairings. Specify an equivalent font if availability is uncertain and check the result when the editor exposes the font.
- Use one focal point, a shared alignment edge, meaningful graphics, and deliberate whitespace. Prefer real photos where identity or documentary accuracy matters. Use generated imagery for illustrative material where appropriate and preserve its distinction from source evidence. Favor direct sentences and omit stock phrases, redundant labels, decorative badges, and unsupported claims.

## 3. Use the available Canva tools

Discover the connected Canva tools and read their current schemas. Tool labels below omit host prefixes. Pass a concise user intent when the schema accepts it. Follow the live tool's authorization, preview, and async instructions.

**Create an editable design.** Use `create-design` when available, or the host's exposed generation workflow for the format. Supply the format and dimensions, audience and goal, numbered pages with final copy and visual assignments, brand kit or theme, and layout directions. Pass authorized asset, design, or template IDs only through the fields that accept them. Treat a request for an image as a standalone image request and use an available image tool. If Canva renders an async widget that handles polling, let it run. If no widget is shown and the tool returns an async job, use the status tool with its returned identifiers and polling interval until completion or a diagnosed blocker. When previews of multiple alternatives are available, use the best match to the brief and rubric.

**Review a design.** Resolve its full URL, short link, ID, or title using the appropriate lookup tool. Ask which design to use if multiple plausible matches remain. Use `read-design` or its exposed equivalent to obtain content, notes, and thumbnails. For paged designs, get page count and request thumbnails in batches until the requested scope is covered. Review Canva Docs by visible sections when there are no page numbers. If a tool only returns text, ask for screenshots or an export when visual review is necessary.

**Polish a design.** Preserve scope, palette, and copy unless the request calls for a change. For read-only feedback, deliver findings without starting edits. For requested edits, open a transaction with the reader and stage the smallest changes that address the brief. Preview the draft through the active transaction, including any affected neighboring pages. Show the preview and obtain explicit approval before saving when the editing tool requires it. Use the same transaction to save approved changes. If approval is pending, report draft status. If the edit or save is unavailable, give exact page-level fixes and retain any verified draft status.

**Work around unavailable capabilities.** If the Canva connector is unavailable, provide a single paste-ready Canva brief with exact copy, layout, palette, and asset assignments. For an existing design, audit supplied screenshots or exports and specify exact edits. If the user requests a file and the host has appropriate artifact tools, produce an alternative in the requested format where feasible and identify it as a separate file. Keep private files within authorized tools. Never invent a Canva link or claim an unverified edit, save, or export.

## 4. Audit and deliver

Audit every page or section you can inspect. For each issue, check the draft preview after editing. Check the affected content again against the source before delivery.

| Check | What to verify |
|---|---|
| Evidence | Claims, quotations, numbers, brand assets, and chart labels match the source. Missing items are identifiable placeholders. |
| Readability | The audience can read the headline, body, labels, and data at the intended viewing size. Text stays clear on colored surfaces. Aim for at least 4.5:1 contrast for normal text and 3:1 for large text. |
| Hierarchy | Each slide has a clear focal point. Typography, alignment, spacing, and margins repeat where useful. No clipped content, collisions, or dangling grid items. |
| Restraint | Accent colors carry a specific signal. Remove stray decorative labels, glows, confetti, nested cards, and generic illustrations when they dilute the message. |
| Copy | Headlines convey a finding or action. Remove filler and excess copy. Keep required wording, numbers, and units intact. |
| User requirements | Check size, page count, exact brand requirements, assets, and deliverable format. Disclose any pages, edits, or requested exports that could not be verified. |

Use a separate final review pass on the rendered pages. Use a read-only independent reviewer only when delegation is authorized and available. Give that reviewer the brief, source evidence, rubric, and previews, then verify each finding. Otherwise do the second pass yourself. Focus fixes on source accuracy, readability, and the user's goal.

Return the actual Canva link when one is available. State the design direction and any material assumptions. If fixes are pending, give the page or section, affected element, and exact replacement copy or layout instruction. Include missing source material only when it affects the deliverable. Verify any requested exported file before linking it.

## Theme catalog

Choose a theme when the user has no required visual identity. Restrained uses the accent sparingly. Committed gives one color a substantial surface. Full-palette gives each of three or four colors a distinct job. Drenched uses a dominant background color. Treat theme fonts and palettes as starting points and adjust individual pairings for readability.

| Theme | Genre | Posture | Paper | Ink | Muted | Accent | Display / body font | Fits |
|---|---|---|---|---|---|---|---|---|
| Almanac | editorial | restrained | #C4CBD2 | #060E15 | #3B434B | #970D63 | Hanken Grotesk / Newsreader | reference, handbook, data, research |
| Arcade | playful | full-palette | #0F0415 | #F2ECF5 | #A79DAC | #F85200 | Bungee / Chivo | games, hackathon, demo night, retro |
| Atelier | editorial | restrained | #F1ECE6 | #1C110A | #615953 | #264D71 | Sentient / Hanken Grotesk | fashion, gallery, exhibition, craft |
| Bloom | atmospheric | committed | #F9F4EE | #221510 | #6A5E56 | #AF4529 | Ranade / Ranade | generative AI, creative, music |
| Blueprint | modern-minimal | drenched | #0D3970 | #EEF6FD | #A6C2D9 | #EEF6FD | Chakra Petch / IBM Plex Sans | architecture, engineering, construction |
| Broadside | editorial | committed | #ECE4D0 | #15100E | #584E45 | #C12B09 | Six Caps / Archivo Narrow | auction, sale, market, one-night event |
| Brutal | editorial | committed | #F8F7F2 | #040302 | #494843 | #F2E309 | Libre Franklin / Libre Franklin | statement, agency, bold |
| Carnival | editorial | full-palette | #FFDDCA | #2C0003 | #66433D | #F6CE00 | Big Shoulders Display / Golos Text | podcast, comedy, record label |
| Cobalt | modern-minimal | restrained | #F8FBFE | #111825 | #5D646E | #0462D3 | Familjen Grotesk / IBM Plex Sans | API, dev tool, docs |
| Console | modern-minimal | restrained | #0D1013 | #ECEFF2 | #9DA2A8 | #F7B83D | Host Grotesk / Host Grotesk | lab, science, experiment |
| Coral | modern-minimal | restrained | #F8F4F1 | #1D1614 | #615955 | #EF8B7B | General Sans / General Sans | SaaS, billing, B2B, onboarding |
| Darkroom | atmospheric | restrained | #090604 | #E9E4DC | #918B85 | #EC8D38 | Sofia Sans Extra Condensed / Barlow | photography, film, prints |
| Dose | modern-minimal | committed | #FAF7EF | #0C1C16 | #54655D | #007948 | Schibsted Grotesk / Instrument Sans | health, pharmacy, care |
| Dusk | modern-minimal | committed | #0E1017 | #F4F1ED | #999FA9 | #A0B0F4 | Wix Madefor Display / Wix Madefor Text | banking, fintech, treasury |
| Editorial | editorial | restrained | #F7F5F0 | #0C0D12 | #615D57 | #007439 | Bricolage Grotesque / Source Serif 4 | magazine, culture, feature |
| Formwork | editorial | restrained | #ADAAA5 | #111114 | #34312D | #F65311 | Oswald / Archivo | construction, civil, landscape |
| Furrow | modern-minimal | committed | #F5F1EA | #14110F | #58514C | #FC6B33 | Red Hat Display / Red Hat Text | farm, agriculture, land |
| Garden | editorial | committed | #F7F1DF | #072311 | #4D5D4C | #1F6A19 | Vollkorn / Hanken Grotesk | orchard, honey, cidery |
| Grid | editorial | full-palette | #F8F7F3 | #0F141E | #575B64 | #1F40BE | Radio Canada Big / Radio Canada | brand system, signage, design studio |
| Halftone | playful | committed | #F9F3DB | #2D160F | #694A3D | #D01A00 | Ultra / Chivo | drinks, food brand, print shop |
| Hedgerow | editorial | drenched | #032615 | #EEE7D8 | #88A48D | #CAE430 | Prata / Manrope | distillery, brewery, nature |
| Hum | playful | full-palette | #F7F5EC | #12161C | #565B63 | #F7D21A | Chillax / Chillax | habit, learning, daily practice |
| Ink | editorial | restrained | #FEFDFB | #0D0D0D | #525252 | #00746D | Epilogue / Epilogue | library, civic, community |
| Kiln | atmospheric | full-palette | #0B0605 | #F2EADD | #B3A192 | #FE6A00 | Boska / Geist | ceramics, pottery, heat |
| Loom | editorial | committed | #F4F0E6 | #1D1713 | #5E5650 | #1D3172 | Libre Caslon Display / Hanken Grotesk | textile, weaving, cloth |
| Lumen | atmospheric | restrained | #060510 | #F3F0F8 | #9C98AA | #FFA54B | Instrument Serif / Geist | AI tool, LLM, agent, voice |
| Manifesto | editorial | committed | #0A0704 | #F3EEE4 | #938A82 | #DB0310 | Anton / Public Sans | mission, principles, statement |
| Midnight | atmospheric | committed | #02071D | #E7F0F9 | #98A9C1 | #6BCBF7 | Mona Sans / Mona Sans | 3D, animation, VFX, video |
| Newsprint | editorial | restrained | #EEEBE3 | #130E0A | #5E5650 | #8C2F1F | Zilla Slab / Spectral | journalism, newsletter, publication |
| Overprint | playful | full-palette | #E6E3D9 | #120F0C | #514C46 | #00A2B9 | Anybody / Archivo | venue, gigs, festival |
| Paste-up | playful | committed | #C4A179 | #130E0B | #32261C | #ECF423 | League Gothic / Newsreader | zine, book fair, market |
| Piste | playful | committed | #F8FAFE | #0A0D12 | #585E67 | #1F50F5 | Barlow Condensed / Barlow | outdoor, ski, resort |
| Refract | atmospheric | restrained | #FAF9F5 | #0E1F2C | #576570 | #006C9C | Funnel Display / Funnel Sans | hotel, spa, pool |
| Ribbon | atmospheric | committed | #FCF9F3 | #13110F | #5E5A53 | #035F5C | Instrument Sans / Figtree | sleep, sound, audio |
| Rim | modern-minimal | committed | #030201 | #EFEBE4 | #9C9890 | #F97C3D | Switzer / Switzer | space, satellite, imagery |
| Riso | editorial | committed | #F8F5ED | #1A3C9F | #4360A4 | #FE419D | Cabinet Grotesk / Literata | print studio, small press, zine |
| Solstice | editorial | restrained | #F6E9D5 | #3A1E0E | #78553C | #C9212E | Yeseva One / Archivo | winery, harvest, orchard |
| Specimen | editorial | restrained | #F9F3E8 | #130E0A | #665F58 | #144BB7 | Bodoni Moda / Geist | typography, portfolio |
| Spore | atmospheric | committed | #0F0A06 | #EFE7D8 | #9D9388 | #E89F92 | Young Serif / Instrument Sans | grower, food producer |
| Sport | editorial | restrained | #F6F9FC | #00082E | #5B646F | #C8E928 | Saira Condensed / Albert Sans | running, fitness, training |
| Squeeze | playful | drenched | #075930 | #FDFCF8 | #D1E4D4 | #FFB37C | Gabarito / Manrope | grocer, food box, delivery |
| Sticker | playful | full-palette | #F5F0E7 | #1B1813 | #6A6159 | #D3036A | Bowlby One SC / Sofia Sans | merch, shop, maker |
| Studio | editorial | restrained | #F1F7F8 | #030E1A | #58626A | #E97219 | Hedvig Letters Serif / Geist | creative studio, branding, agency |
| Terminal | atmospheric | committed | #040805 | #E1F1DE | #769676 | #7EF473 | Martian Mono / Martian Mono | CLI, self-hosted, dev |
| Terrazzo | modern-minimal | restrained | #F5F1EB | #0F0D0B | #5C5753 | #B14420 | Syne / Onest | materials, architects, catalogue |
| Ultraviolet | modern-minimal | committed | #F0ECFA | #131019 | #5C5270 | #6B2AE3 | Outfit / Onest | music production, DJ, audio |
| Vantage | modern-minimal | restrained | #04090C | #EBEFF2 | #89949A | #BCF053 | Geologica / Geologica | mapping, survey, 3D scan |
| Vellum | editorial | committed | #F3EADA | #261A12 | #62554A | #2942AB | Grenze Gotisch / Hanken Grotesk | coffee, bakery, wine |
| Wayfind | modern-minimal | committed | #EDF0F4 | #0A0D13 | #565B64 | #2055E1 | Chivo Mono / Chivo Mono | transit, logistics, operations |
| Werkstatt | playful | full-palette | #D2C9B9 | #14110E | #4B433E | #1949C5 | Jost / Karla | school, workshop, course |

## Attribution

Adapted from the supplied Canva × Hallmark skill, based on [Hallmark](https://github.com/nutlope/hallmark). The Hallmark license notice follows.

```text
MIT License

Copyright (c) 2026 Hallmark contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
