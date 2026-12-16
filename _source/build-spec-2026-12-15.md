# Atelas home page — build spec

Written 15 December 2026. This is the brief for whoever (or whatever) builds the new
Atelas home page. It carries the wording, the colours, the type and the structure. It
is meant to be handed to an AI assistant and worked from directly.

There is a visual mockup of the same page. This document is the source of truth for
wording and colour values; the mockup is the source of truth for look and spacing.

---

## 1. Brand

Everything visual comes from the Atelas deck format, not from a look invented for the
site. Do not introduce a colour outside this table.

| Role | Hex |
|---|---|
| Ink, darkest ground | `#0A2A3A` |
| Deep navy ground | `#112B3D` |
| Navy panel | `#0D3349` |
| Mid teal, primary accent | `#1E6080` |
| Muted teal, secondary | `#7FA8BE` |
| Pale blue fill | `#D6E4EE` |
| Pale cyan fill | `#D0E8F0` |
| Light grey-blue fill | `#D9E2EC` |
| Signal orange, highlights | `#E8603C` |
| Warm orange, secondary | `#E8774A` |
| Amber, highlight numbers | `#F5B842` |
| White | `#FFFFFF` |

How the two families divide the page:

- **Blue is the ground.** Dark navy for the hero and the technology band, pale blue for
  the applications band, white for team and press, deep navy for the footer.
- **Orange is the highlight.** Rules, the primary button, the press dates. Never a
  whole section, never a body paragraph.
- Orange on white fails contrast at body size (`#E8603C` on white is about 3.4:1), so
  orange is used as rules, as large bold text at 18px or more, or as a background with
  `#0A2A3A` text on top. Do not set small orange text on white.

**Type: Calibri throughout.** On the web, Carlito is the metric-compatible free
substitute and is on Google Fonts: `Carlito`, weights 400 and 700. Stack:
`Carlito, Calibri, "Segoe UI", system-ui, sans-serif`. No second typeface.

---

## 2. Logo

The source files are in Google Drive, shared drive **Technology**, folder
**"Atelas bio logo"**.

- `fulllogo_transparent_nobuffer.png` — the official lockup. It is **stacked**: mark on
  top, `ATELAS BIO` under it, then the tagline `ARTIFICIAL INTELLIGENCE. REAL BIOLOGY.`
- `icononly_transparent.png` — the mark alone, sitting on a large empty canvas. Crop to
  the artwork before use.
- `textonly.png` — the wordmark alone.
- `print_transparent.svg` / `.eps` / `.pdf` — vector versions. **Prefer the SVG on the
  web**; it will be sharper than any PNG.
- Greyscale variants of each are in the same folder.

Placement on the page:

- **Header:** a horizontal lockup, about 44px tall. The official lockup is stacked and
  far too tall for a header bar, so the header needs the mark and the wordmark set side
  by side, vertically centred, with a gap of roughly a fifth of the mark's width. The
  tagline is left off at this size because it would be unreadable.
- **Footer:** the full stacked lockup, tagline and all, about 124px tall, on the deep
  navy ground. The artwork is orange on transparent and reads well on navy.

The logo keeps its own colour values, which are a shade softer than the deck palette
(the mark samples at about `#F07458` coral and `#F0BA58` amber). That is normal for
logo artwork. Do not recolour it to match the table above, and do not recolour the
palette to match the logo.

---

## 3. Page structure

Single page, max content width 1120px, 40px side padding. Section order:

1. Header
2. Hero
3. Technology
4. Applications
5. Team
6. Press and recognition
7. Footer

### 3.1 Header

White ground, 1px `#D9E2EC` bottom border. Logo left, nav right.

Nav: `Technology` · `Applications` · `Team` · `Contact`, 16px, links in `#1E6080`,
hover `#0D3349`, no underline. These are anchors to the sections on the page.

### 3.2 Hero

Ground `#0A2A3A`, white text, 104px padding top and bottom.

Eyebrow, 13px, uppercase, letter-spacing 0.12em, colour `#7FA8BE`:

> Conditionally Activated DNA Insertion

Then a 48 × 3px rule in `#E8603C`.

H1, 68px, line-height 1.08, white, max-width 15ch:

> Precision gene insertion

Sub-paragraph, 19px, line-height 1.6, colour `#D6E4EE`, max-width 64ch:

> CADI places a multi-gene construct at a site you choose, without a double-strand break
> and without relying on the cell's repair machinery.

Two buttons, 16px bold, 14px/26px padding, 3px radius:

- Primary: ground `#E8603C`, text `#0A2A3A`, label **How it works**, anchors to Technology.
- Secondary: 1px `#7FA8BE` border, white text, label **Three applications**, anchors to
  Applications.

### 3.3 Technology

Ground `#0D3349`, white text, 88px padding top and bottom.

Eyebrow in `#E8603C`:

> The technology

H2, 34px, line-height 1.2, white, max-width 24ch:

> CADI, Conditionally Activated DNA Insertion

Lead paragraph, 18px, line-height 1.65, colour `#D6E4EE`, max-width 70ch:

> CADI is directed to a site you choose and inserts a DNA construct there. A transposase
> joins the DNA itself, so the insertion is the enzyme's own reaction rather than
> something the cell has to repair its way into.

Then six claims in a 3 × 2 grid, 36px gap. Each has a 3px `#E8603C` top rule, 20px of
padding above the heading, a 20px white heading, and a 16px `#D6E4EE` paragraph.

1. **Programmable** — Directed to any chosen target in the genome.
2. **Specific** — The construct goes where it is directed, not to the sites a vector
   happens to favour.
3. **Efficient** — Insertion is a catalytic reaction, not a rare repair event the cell
   has to carry out.
4. **No double-strand break** — The DNA is joined without cutting both strands, so no
   repair pathway is called in.
5. **Works in resting cells** — Because it does not use repair, insertion does not wait
   for the cell to divide.
6. **Scarless** — Transposase enzymatic insertion does not rely on the cell's repair
   machinery, which is what leaves a scar.

Closing line, 16px, colour `#7FA8BE`, max-width 70ch:

> One system, and the same construct can carry several genes into one site in a single
> event.

The Scarless wording is already live on atelasbio.com and is to be kept word for word.

### 3.4 Applications

Ground `#D6E4EE`, 88px padding top and bottom.

Eyebrow in `#0D3349`:

> Applications

H2, 34px, max-width 26ch:

> One technology, three places it changes the answer

Then three white cards, 1px `#D9E2EC` border, 3px radius, 28px padding, 24px apart.
Each card is two columns: a narrow left column with the name and a one-line subtitle in
`#1E6080`, and a wide right column with the paragraph and an outcome line. The outcome
line is 16px bold `#0A2A3A` with a 3px `#E8603C` left rule and 14px of left padding.

**Card 1 — Crops**
Subtitle: Stacking native traits for climate-resilient crops

> Pests and disease take up to 40% of global crop production each year, and climate
> change is moving them into new regions faster than conventional breeding can adapt.
> The resistance genes are usually already in the crop's own species, but combining them
> by crossing takes years. CADI is designed to assemble several native genes at a single
> site in one step.

Outcome: Durable multi-gene resistance in years rather than a decade of backcrossing.

**Card 2 — Data for models of biology**
Subtitle: Gain-of-function data at scale

> The public perturbation atlases that AI models of biology learn from are built on
> genes switched off or drugs applied. Almost nothing records what happens when a gene
> is added. CADI is designed to add genes at a chosen site, and Atelas aims to generate
> those datasets and release them publicly.

Outcome: A public atlas of what adding a gene does, alongside the knockdown atlases
models learn from today.

**Card 3 — Cell therapy**
Subtitle: Safer, more capable cell therapies

> Seven CAR-T products are approved in the United States, each one engineered ex vivo
> and checked before it goes back to the patient. The next generation works in vivo,
> where that check disappears: whatever the vector does in the patient is what the
> patient gets. These constructs carry more than one gene, and today's vectors either
> land at random sites or depend on repair pathways that work best in dividing cells.
> CADI is designed to insert the whole construct at one chosen locus, with the
> transposase doing the chemistry.

Outcome: A full construct at a known site, including in cells that are not dividing.

There are no "read more" links. The earlier draft had them and they went nowhere, so
they came out. Put them back only when there are real subpages behind them.

### 3.5 Team

White ground, 88px padding top and bottom. Eyebrow `Team`, H2 `Who is building it`.
Four columns, 24px gap, each a square photo, then the name at 18px bold, the role as a
13px uppercase teal eyebrow, then the bio at 15px.

Photos: the four already on the current site (`team-jeff.png`, `team-luis.png`,
`team-alfredo.png`, `team-brian.png`).

- **Jeff Graf, PhD** — Co-founder & CEO
  Entrepreneur, scientist and biotech executive, with a track record of signing deals
  and bringing new technologies to market.
- **Luis Iniesta** — Co-founder
  Synthetic biologist and protein designer, and the architect of CADI. Led
  high-throughput synthetic biology and genome editing teams at Zymergen and Aether.
- **Brian Chaikind, PhD** — Lead scientist
  More than ten years in next-generation genome editing. Developed CRISPR enzymes with
  new capabilities at Mammoth Biosciences.
- **Alfredo Quijano, PhD** — Scientific advisor
  Co-founder and CSO of Monod Bio, co-founder of Neoleukin Therapeutics. PhD from the
  Baker Lab and an expert in AI-designed controllable protein systems.

### 3.6 Press and recognition

White ground, 1px `#D9E2EC` top border, 80px padding top and bottom. Eyebrow
`Press and recognition`. Three rows separated by 1px `#D9E2EC` rules. Each row has the
date on the left in 18px bold `#E8603C`, then the entry.

In date order, oldest first:

- **March 2025** — Genetic Engineering & Biotechnology News covered CADI in "Making the
  Big Move: Techniques Evolve to Transfer Large DNA Cargos."
- **July 2026** — Activate Planetary Health Green Ticket, MBC BioLabs. Won on a pitch to
  the climate track: one year of lab space and equipment in San Carlos, California.
- **November 2026** — AI Discovery Platforms forum, MBC BioLabs, San Francisco. Poster
  and lightning talk on CADI as the write arm of the virtual cell.

The Green Ticket was July 2026, not August. That is confirmed from the award
announcement.

### 3.7 Footer

Ground `#112B3D`, text `#D6E4EE`, 56px padding top and bottom. Full stacked logo on the
left, and on the right, right-aligned:

> **Atelas Biosciences, Inc.**
> San Francisco, California

---

## 4. Rules for whoever builds this

- **Do not add figures, percentages or mechanism detail.** No on-target rates, no
  integration efficiencies, no description of how the protein is put together, no
  sequence or spacing detail, no named enzymes beyond "transposase", which is already
  public. This is deliberate: a patent application is pending and an enabling
  disclosure would cost the European filing. Adding a number to make the page feel more
  substantial would be an expensive mistake.
- **Do not name partners, collaborators or funders** who are not already named on the
  current public site.
- **Do not change the wording in section 3 without checking.** Every paragraph was
  written against specific constraints.
- Keep the claims as written. "Scarless" in particular stays.
- Keep `CADI` and `Conditionally Activated DNA Insertion` spelled as they are here.
- Nothing on the page should imply the technology is in the clinic or in a product.

---

## 5. Still open

These were not settled and are not in the spec:

- Whether the three applications get subpages of their own, or stay as cards on the home
  page. The nav is built for a single page today.
- A diagram for the technology section. There is nothing that can be shown without
  giving away mechanism, so there is no figure in this version.
- Whether to extend the team section with longer bios.
- Anything about funding, lab location or contact details beyond the footer line.
