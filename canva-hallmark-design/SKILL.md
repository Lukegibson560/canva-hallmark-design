---
name: canva-hallmark-design-claude
description: Use when creating or polishing a slide deck, doc, report, poster or other design in Canva with the Canva connector, so it looks designed rather than generated, using Hallmark's design rules.
---

# Canva × Hallmark

Hallmark's design rules (MIT, github.com/nutlope/hallmark), adapted for designs made with the Canva tools. Hallmark was written for web pages. This skill keeps its floor against generated-looking defaults, its themes and its copy rules, and swaps the web mechanics (CSS, linters, scripts) for Canva's tools: `create-design` to generate and `read-design` plus `edit-design` to audit and fix.

Four ideas run through all of it:
- **One idea per slide, set big.** Fullness comes from scale and pictures, never from more words.
- **A chosen look, not a default one.** Every design gets a named theme, or the user's brand kit.
- **Real material only.** Never an invented number, quote, logo or customer.
- **Audit before handing back.** Canva's generator has the same habits as every model. Read every page and fix what breaks the floor.

## 0. Tools

This skill drives Claude's Canva connector. Tool names below are the bare names; in a session they may carry a prefix (for example `mcp__Canva__create-design`). If they are deferred, load them with tool search first.

If no Canva tools are present at all, search the connector registry for Canva and suggest connecting it. If the user can't or won't connect it, still do §1–3, then hand back the outline and the filled-in design-direction brief from §4 as one paste-ready block for Canva's own AI, and give the §5 checklist so they can audit the result themselves.

## 1. Ask once

Ask in one message, unless the prompt already answers it or nobody is there to answer:

> Before I build, four things. **1. Material**, the one that matters most: what can it show? Real numbers, photos, screenshots, a named quote, logos you're allowed to use. I never invent a number, a quote or a logo. **2. Audience**: who sees it, and what do they care about? **3. Use**: the one thing it should get them to do or believe. **4. Tone**: pick an extreme (editorial, brutalist, soft, utilitarian, luxury, playful, technical, austere). "Clean and modern" is not a tone. Or say **go ahead** and I'll infer and tell you what I picked.

Any field they skip, infer it and state the inference in one line at the top of the reply. Facts are never inferred. A number, quote or logo nobody gave is simply left out.

Then call `list-brand-kits`. If the user has a brand kit and the work is for that brand, ask whether to use it. An on-brand design uses the kit's colours and fonts instead of a theme, but everything else here still applies.

## 2. Pick the direction

**Genre**, chosen silently: AI, music, video, dark or atmospheric → *atmospheric*. SaaS, B2B, developer, finance, ops → *modern-minimal*. Playful, kids, community, games, food brands → *playful*. Anything else → *editorial*.

**Theme:** pick from the table below by matching the subject to the keywords within the genre. State the pick and why in one line. Never use the same theme for two designs in a row in one conversation unless asked. If the user names a theme, use it. If they ask for "custom", design a palette of your own, but avoid the spent looks in §5.

A theme is a material, not a layout. It decides colours, type voice and how bold the colour is. It never decides what the slides say or their order.

**Posture**, the colour budget:
- **Restrained:** paper background and ink text. The accent covers under 5% of any slide: one key figure, one rule, the one series a chart argues from.
- **Committed:** one colour covers 30–60% of the surface, for example a full-bleed colour panel on section dividers. The accent stays a signal.
- **Full palette:** three or four colours, each with one job.
- **Drenched:** the background is the colour, and the text is derived from it.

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

Text on the accent colour uses the ink colour, unless the accent is dark enough that paper colour reads better. Check contrast either way: 4.5:1 for body text, 3:1 for large text. Grey text never goes on a coloured surface.

## 3. Write the content yourself first

Canva writes generic copy when it's given a thin brief, so write the outline yourself under these rules and pass it in.

**Shape.** Name the job: what the audience should do or believe at the end. Build the deck around what real decks of that kind contain (a pitch: problem, product, proof, ask; a report: the finding first, then the evidence; a lesson: one concept per slide with an example). Don't default to agenda → features → thank-you.

**Signature.** Name the one thing the audience should remember: the strongest real thing in the material, shown at its best. A product screenshot, a photo of the place, a real number set huge because it *is* the point. It goes on slide 1 or 2.

**Per slide:**
- One idea per slide.
- A headline of 7 words or fewer, stating the point, not the category. Write "Invoices that chase themselves", not "Features". Swap test: if a competitor could use the headline unchanged, rewrite it with a noun only this subject has.
- At most about 40 words of visible text per slide. Lists have at most 4 items, each a short label plus one line. Past that, use a table (at most 5 rows) or split the slide.
- Detail goes in speaker notes, not on the slide.
- Six to twelve slides for most decks. Five on a thin brief.

**Voice.** Write the owner's own nouns, real places, real numbers, verbs over adjectives. Never use "Reimagine", "game-changer", "journey", "Say goodbye to", "Whether you're X or Y", "It's not just X, it's Y", colon titles, or triads of adjectives ("fast, simple, powerful"). No em or en dashes, no exclamation marks, curly quotes, a full stop on standalone sentences and none on list items.

## 4. Generate in Canva

Use `create-design` (the legacy outline-review tools only when `create-design` is absent). Pass:
- `outline.sections`: your slides, each with `title`, `description` and `points`.
- `brand_kit_id` if the user chose one.
- `references`: the user's own assets or designs, by ID, when they gave any.
- `brief`: the subject, the audience, the job, then the design direction written out in full, because Canva can't read this skill. Template:

> Design direction: [Theme] theme, [posture] colour posture. Background [paper hex], text [ink hex], secondary text [muted hex], one accent [accent hex] used only for [the one signal: key figures / one rule / the chart series that matters]. Headings in [display font], one weight, sentence case. Body in [body font], never all caps. Left-aligned, asymmetric layouts with generous empty space. Large type, one idea per slide. No eyebrow labels above headings, no tracked small caps, no emoji or clip-art icons, no decorative dots or blobs, no gradients, no cards inside cards, no drop shadows, no stock photos of people pointing at screens. Real photos only where they show the actual subject. [Anything the user asked for.]

If a theme font isn't available in Canva, it falls back to the closest match: a grotesk to another grotesk, a serif to a serif.

For docs and reports the same rules apply. Headings state findings, paragraphs are two or three short sentences, body text is 11–12 pt, and there's one accent colour.

## 5. The floor: audit every page

When the design exists, call `read-design` with `thumbnails` for every page (and `open_transaction: true` to fix things). Look at each page. Fail any of the following:

1. **Invented facts.** A metric, testimonial, logo row, customer count or quote that the user didn't give. Delete it, or replace it with a clearly marked placeholder ("[Customer quote here]").
2. **Eyebrows and tracked caps.** A small all-caps label above a heading, or labels, tags or captions in tracked capitals. Delete it, or set it in sentence case in the body font.
3. **One accented word.** A single word in a heading set apart by italic, colour, weight or a highlight. Make the heading one weight and one colour.
4. **Middle-dot strings** ("Fast · Secure · Simple"), arrows glued to text, or decorative status dots.
5. **Spent looks.** A purple-to-blue (or purple-pink, cyan-on-dark) gradient, glows, a card inside a card, emoji used as icons, a drawn browser or phone frame, decorative blobs or confetti.
6. **Colour off budget.** The accent spread past its posture, or colours outside the theme palette.
7. **Type.** More than two font families (a third only for one job, like figures), more than three weights, or body text under 24 px on a 1920×1080 slide (under 11 pt in a doc). Headings that are centred on most slides: centred should be the exception.
8. **Too many words.** Over about 40 visible words on a slide, or a headline over 7 words. Move the excess to speaker notes.
9. **Generated voice.** Any of the banned phrases in §3, or a heading that is a category label.
10. **Layout.** Things that don't line up to a shared edge, an orphan item on the last row of a grid, uneven gaps between siblings, or a picture that's only there for mood (the deletion test: if removing it loses no fact, remove it).

Fix with `edit-design`: `replace_text` or `find_and_replace_text` for copy, `format_text` for colour, size, weight and alignment (it can't change the font family, so fonts have to be right in the brief), `recolor_element` and `update_fill` for colour and images, `delete_element` for clutter, `position_element` and `resize_element` for alignment, and `replace_speaker_notes` for moved detail. Batch all fixes for a page into one call, with `finalize: "keep_open"`.

### Second look, with fresh eyes

After your fix batch, and before showing the user anything, hand the design to a fresh subagent that hasn't seen your work, so the fixes aren't graded by the one who made them. Start it with the Agent tool (general-purpose). It can't see this skill or this conversation, so its prompt carries everything it needs:
- the design ID and the open `transaction_id`, and the instruction to read with `read-design` passing that `transaction_id` and `fields`: `thumbnails` (every page in `thumbnail_pages`), `design_content` and `presenter_notes`, so it sees your unsaved fixes;
- the chosen theme and posture, and the palette hexes and fonts they allow (or the brand kit's);
- the real material the user gave (numbers, quotes, logos, names), so it can spot anything invented;
- the ten rules above and the voice rules and banned phrases from §3, pasted in full;
- that it is read-only: it must not call `edit-design` or any other tool that changes the design, and must never commit.

Don't tell it what you already fixed. Ask it to return, page by page, every failure it finds: the rule, the element (with its locator ID when it has one) and the exact fix, or "no failures" for a clean page.

Check each finding against the thumbnails yourself. Apply the real ones in one more fix batch per page, still with `finalize: "keep_open"`; skip any that contradict what the user asked for, and say why. If no subagent tool is available, do this second pass yourself: re-read every page from scratch and check the ten rules in order, not from memory of your fixes.

Then show the user the updated thumbnails, with a short list of what was fixed, marking what the fresh-eyes review caught. Call `finalize: "commit"` only after they approve. Keep verification to a budget: one audit pass, one fix batch, one fresh-eyes review, one follow-up fix batch, and at most one confirming look.

## 6. Hand back

End with:
- one line naming the theme, posture and signature, plus any inference made in §1;
- the design link;
- the **material ask**: every placeholder you left, what belongs in it, and the one piece of real material (a photo, a real number, a named quote) that would most improve the design.

## Polishing an existing Canva design

When the user asks to improve a design they already have, skip §1–4. Read it, keep its content and its palette unless they asked for a new look, and run the §5 audit, fixes and fresh-eyes review. Name every change before committing.
