# Etsy Growth Expert Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create and install an `etsy-growth-expert` skill that trains OpenClaw/Codex to produce complete Etsy listing packages for handmade, jewelry, gift, and small decorative products.

**Architecture:** Build one discoverable skill under `C:\Users\24569\.codex\skills\etsy-growth-expert` with focused reference files and reusable markdown templates. Keep API keys out of all files; model routing via New API remains a later phase.

**Tech Stack:** Codex skills, Markdown references, local validation with `quick_validate.py`, OpenClaw CLI for skill discovery checks.

---

## File Structure

- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\SKILL.md`
  - Main trigger and workflow for Etsy ecommerce tasks.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\references\trend-research.md`
  - Hotspot discovery process and output format.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\references\1688-product-selection.md`
  - 1688 product evaluation criteria and scoring.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\references\product-archive.md`
  - Product brief fields and archive rules.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\references\gemini-asset-generation.md`
  - Gemini prompt rules for images and videos.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\references\etsy-listing-pack.md`
  - Etsy listing package fields and copy rules.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\references\compliance-rules.md`
  - Etsy/IP/claims risk checks.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\references\review-checklist.md`
  - Final review checklist before manual upload.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\assets\product-brief-template.md`
  - Reusable product brief template.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\assets\listing-pack-template.md`
  - Reusable listing package template.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\assets\gemini-prompts-template.md`
  - Reusable Gemini prompt template.
- Create: `C:\Users\24569\.codex\skills\etsy-growth-expert\agents\openai.yaml`
  - UI metadata for the skill.
- Create: `openclaw-commerce-system\examples\star-bracelet-listing-pack.md`
  - Verification output using the existing star bracelet product context.

## Task 1: Initialize Skill Directory

**Files:**
- Create directory: `C:\Users\24569\.codex\skills\etsy-growth-expert`
- Create directories: `references`, `assets`, `agents`

- [ ] **Step 1: Create the skill skeleton**

Run:

```powershell
python C:\Users\24569\.codex\skills\.system\skill-creator\scripts\init_skill.py etsy-growth-expert --path C:\Users\24569\.codex\skills --resources references,assets --interface display_name="Etsy Growth Expert" --interface short_description="Creates Etsy product research, listing packs, and Gemini asset prompts." --interface default_prompt="Create a complete Etsy listing package for this product."
```

Expected:

```text
Created skill: C:\Users\24569\.codex\skills\etsy-growth-expert
```

- [ ] **Step 2: Verify the expected folders exist**

Run:

```powershell
Get-ChildItem -Force C:\Users\24569\.codex\skills\etsy-growth-expert
```

Expected: output includes `SKILL.md`, `references`, `assets`, and `agents`.

## Task 2: Write Core Skill Instructions

**Files:**
- Modify: `C:\Users\24569\.codex\skills\etsy-growth-expert\SKILL.md`

- [ ] **Step 1: Replace `SKILL.md` with the final skill body**

Use this content:

```markdown
---
name: etsy-growth-expert
description: Use when working on Etsy ecommerce tasks for handmade, jewelry, gift, decor, or small consumer products, including trend research, 1688 product evaluation, Gemini image/video prompts, listing packages, tags, titles, descriptions, compliance checks, and launch planning.
---

# Etsy Growth Expert

## Core Rule

Produce a complete manual Etsy listing package. Do not log in to Etsy, publish listings, claim live platform data without checking current sources, or store API keys.

## Workflow

1. Identify the task type: trend research, 1688 product review, product archive, Gemini asset prompts, listing package, or final review.
2. Load only the needed reference file:
   - Trend research: `references/trend-research.md`
   - 1688 product selection: `references/1688-product-selection.md`
   - Product archive: `references/product-archive.md`
   - Gemini images/video: `references/gemini-asset-generation.md`
   - Etsy listing package: `references/etsy-listing-pack.md`
   - Risk checks: `references/compliance-rules.md`
   - Final QA: `references/review-checklist.md`
3. Ask for missing facts when cost, material, size, supplier link, or product details are absent. Do not invent supplier data.
4. For current trends, search the web unless the user provides current screenshots or source links.
5. For Gemini prompts, preserve real product details and avoid fake brand names, protected characters, celebrity references, or misleading features.
6. Finish with a review checklist and clear next action.

## Output Standard

When producing a full listing package, include:

- Product brief.
- Etsy title.
- 13 tags.
- Category and attributes.
- Description.
- Materials, size, care, and gifting sections.
- Gemini image prompts.
- Gemini video prompt.
- Price and margin notes.
- First-week test plan.
- Compliance review.

## Safety

Never write user API keys into files. If model routing is required, tell the user to configure keys in a local `.env` file or New API admin panel.
```

- [ ] **Step 2: Check for placeholder text**

Run:

```powershell
Select-String -Path C:\Users\24569\.codex\skills\etsy-growth-expert\SKILL.md -Pattern 'TODO|TBD|PLACEHOLDER'
```

Expected: no matches.

## Task 3: Write Reference Files

**Files:**
- Create: `references\trend-research.md`
- Create: `references\1688-product-selection.md`
- Create: `references\product-archive.md`
- Create: `references\gemini-asset-generation.md`
- Create: `references\etsy-listing-pack.md`
- Create: `references\compliance-rules.md`
- Create: `references\review-checklist.md`

- [ ] **Step 1: Write `trend-research.md`**

Content:

```markdown
# Trend Research

Use this when the user asks for hot products, Etsy trends, seasonal ideas, or product directions.

## Sources To Check

- Etsy search suggestions and current marketplace patterns.
- TikTok/Pinterest visual trends.
- Google Trends for seasonal and gift keywords.
- Calendar events: Valentine's Day, Mother's Day, weddings, graduation, Halloween, Christmas, birthdays, anniversaries.

## Output

For each trend:

- Trend theme.
- Target buyer.
- Occasion.
- Product direction.
- Keywords.
- Visual style.
- 1688 sourcing notes.
- Risk notes.

## Rules

- Use current web search for live trend claims.
- Mark assumptions clearly when sources are not available.
- Favor small, shippable, giftable, customizable products.
```

- [ ] **Step 2: Write `1688-product-selection.md`**

Content:

```markdown
# 1688 Product Selection

Use this when evaluating 1688 links, screenshots, supplier products, or product ideas.

## Scorecard

Rate each item from 1 to 5:

- Visual appeal.
- Giftability.
- Customization potential.
- Shipping simplicity.
- Supplier image usefulness.
- Margin potential.
- Differentiation potential.
- IP and policy safety.

## Decision

- `Pass`: strong Etsy fit and low risk.
- `Test`: workable, but needs better images, positioning, supplier checks, or margin validation.
- `Reject`: weak margin, high IP risk, poor quality signal, hard shipping, or low Etsy fit.

## Required Facts

Ask for missing:

- Supplier price.
- Material.
- Size.
- Weight.
- MOQ.
- Shipping estimate.
- Product photos.
- Variants.

Do not invent these values.
```

- [ ] **Step 3: Write `product-archive.md`**

Content:

```markdown
# Product Archive

Use this to create a reusable product brief before writing copy or Gemini prompts.

## Required Fields

- Product name.
- Supplier URL.
- Supplier price.
- MOQ.
- Material.
- Dimensions.
- Weight.
- Colors.
- Variants.
- Target buyer.
- Gift occasions.
- Main selling points.
- Competitor links.
- Source image list.
- Notes for image generation.
- Risk notes.

## Rules

- Separate confirmed facts from assumptions.
- Keep supplier data factual and editable.
- Use the product brief as the source of truth for listing copy and Gemini prompts.
```

- [ ] **Step 4: Write `gemini-asset-generation.md`**

Content:

```markdown
# Gemini Asset Generation

Use this when creating prompts for Gemini images or short videos.

## Image Set

Create prompts for:

- Main image on clean background.
- Detail close-up.
- Scale or size reference.
- Lifestyle scene.
- Gift packaging scene.
- Materials and features image.
- Collage thumbnail.

## Video Set

Create:

- 6 to 10 second storyboard.
- Video generation prompt.
- Shot list.
- On-screen text suggestions.

## Prompt Rules

- Preserve the actual product shape, material, color, and details.
- Do not add logos, brand names, protected characters, celebrities, or false features.
- Keep images consistent with Etsy gift shopping.
- State when source photos are required before prompt quality can be trusted.
```

- [ ] **Step 5: Write `etsy-listing-pack.md`**

Content:

```markdown
# Etsy Listing Pack

Use this when generating a complete manual Etsy listing package.

## Required Output

- Product brief summary.
- Etsy title.
- 13 tags.
- Category suggestion.
- Attribute suggestions.
- Primary keywords.
- Long-tail keywords.
- Description.
- Materials section.
- Size and care section.
- Gift section.
- FAQ.
- Price recommendation.
- Ad keyword suggestions.
- First-week test plan.

## Copy Rules

- Lead with buyer intent and gift occasion.
- Include material, size, color, use case, and care details when known.
- Do not keyword-stuff the title.
- Tags should avoid unnecessary duplication.
- Description should be scannable and factual.
```

- [ ] **Step 6: Write `compliance-rules.md`**

Content:

```markdown
# Compliance Rules

Use this before finalizing product positioning, prompts, or listing copy.

## Reject Or Rewrite

- Trademarked character names, brands, teams, celebrities, or protected designs.
- Medical, spiritual, financial, or guaranteed outcome claims.
- False handmade claims when the product is sourced and only curated.
- Fake scarcity or fake personalization.
- Images that show features not included in the product.
- Supplier photos that appear stolen from another brand.

## Safer Alternatives

- Describe style instead of protected IP.
- Say "gift-ready" only if packaging supports it.
- Say "inspired by celestial style" instead of using protected names.
- Use factual materials and dimensions.
```

- [ ] **Step 7: Write `review-checklist.md`**

Content:

```markdown
# Review Checklist

Use this at the end of every full Etsy listing package.

## Final Checks

- Title is readable and not overstuffed.
- Exactly 13 tags are provided.
- Tags cover buyer, occasion, style, material, and product type.
- Description includes material, size, care, and shipping assumptions.
- Gemini prompts preserve real product details.
- No protected IP, celebrity, brand, team, or character names.
- No unsupported claims.
- Margin risk is flagged if cost data is incomplete.
- Missing supplier facts are listed.
- First-week test plan is concrete.
```

- [ ] **Step 8: Verify all references exist**

Run:

```powershell
Get-ChildItem C:\Users\24569\.codex\skills\etsy-growth-expert\references | Select-Object -ExpandProperty Name
```

Expected:

```text
1688-product-selection.md
compliance-rules.md
etsy-listing-pack.md
gemini-asset-generation.md
product-archive.md
review-checklist.md
trend-research.md
```

## Task 4: Write Templates

**Files:**
- Create: `assets\product-brief-template.md`
- Create: `assets\listing-pack-template.md`
- Create: `assets\gemini-prompts-template.md`

- [ ] **Step 1: Write `product-brief-template.md`**

Content:

```markdown
# Product Brief

## Confirmed Facts

- Product:
- Supplier URL:
- Supplier price:
- MOQ:
- Material:
- Dimensions:
- Weight:
- Colors:
- Variants:

## Positioning

- Target buyer:
- Gift occasions:
- Main selling points:
- Etsy positioning:

## Source Assets

- Source image filenames:
- Competitor links:
- Notes for Gemini:

## Risks

- IP risk:
- Margin risk:
- Shipping risk:
- Missing facts:
```

- [ ] **Step 2: Write `listing-pack-template.md`**

Content:

```markdown
# Etsy Listing Pack

## Title

## Tags

1.
2.
3.
4.
5.
6.
7.
8.
9.
10.
11.
12.
13.

## Category And Attributes

## Description

## Materials

## Size And Care

## Gift Section

## FAQ

## Price Recommendation

## Ad Keywords

## First-Week Test Plan

## Compliance Review
```

- [ ] **Step 3: Write `gemini-prompts-template.md`**

Content:

```markdown
# Gemini Prompts

## Main Image

## Detail Close-Up

## Scale Or Size Image

## Lifestyle Image

## Gift Packaging Image

## Materials And Features Image

## Collage Thumbnail

## Short Video Storyboard

## Short Video Prompt
```

- [ ] **Step 4: Verify template files exist**

Run:

```powershell
Get-ChildItem C:\Users\24569\.codex\skills\etsy-growth-expert\assets | Select-Object -ExpandProperty Name
```

Expected:

```text
gemini-prompts-template.md
listing-pack-template.md
product-brief-template.md
```

## Task 5: Validate Skill

**Files:**
- Read: `C:\Users\24569\.codex\skills\etsy-growth-expert\SKILL.md`
- Read: `C:\Users\24569\.codex\skills\etsy-growth-expert\agents\openai.yaml`

- [ ] **Step 1: Run skill validation**

Run:

```powershell
python C:\Users\24569\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\24569\.codex\skills\etsy-growth-expert
```

Expected: validation passes with no frontmatter or naming errors.

- [ ] **Step 2: Search for accidentally stored secrets**

Run:

```powershell
Select-String -Path C:\Users\24569\.codex\skills\etsy-growth-expert\* -Pattern 'sk-|AIza' -Recurse
```

Expected: no matches.

## Task 6: Create Verification Example

**Files:**
- Create: `openclaw-commerce-system\examples\star-bracelet-listing-pack.md`

- [ ] **Step 1: Create the example directory**

Run:

```powershell
New-Item -ItemType Directory -Force -Path openclaw-commerce-system\examples
```

Expected: directory exists.

- [ ] **Step 2: Generate one sample listing pack from existing workspace assets**

Use the existing star bracelet context from:

```text
etsy-star-bracelet-sample-prompt.txt
output\etsy-star-bracelet\asset-notes.txt
output\etsy-star-bracelet\01-main-clean-square.jpg
```

Write `openclaw-commerce-system\examples\star-bracelet-listing-pack.md` with these sections:

```markdown
# Star Bracelet Etsy Listing Pack

## Product Brief

## Etsy Title

## 13 Tags

## Category And Attributes

## Description

## Gemini Image Prompts

## Gemini Video Prompt

## Price And Margin Notes

## First-Week Test Plan

## Compliance Review
```

- [ ] **Step 3: Verify the example has all required sections**

Run:

```powershell
Select-String -Path openclaw-commerce-system\examples\star-bracelet-listing-pack.md -Pattern '^## '
```

Expected: output includes all ten section headings listed in Step 2.

## Task 7: Check OpenClaw Discovery

**Files:**
- Read: `C:\Users\24569\.codex\skills\etsy-growth-expert\SKILL.md`

- [ ] **Step 1: Ask OpenClaw to list skills**

Run:

```powershell
openclaw skills list
```

Expected: output includes `etsy-growth-expert`.

- [ ] **Step 2: If OpenClaw does not list the skill, inspect skill help**

Run:

```powershell
openclaw skills --help
```

Expected: command output explains the skill discovery or install path.

- [ ] **Step 3: Confirm no API keys were written**

Run:

```powershell
Select-String -Path C:\Users\24569\.codex\skills\etsy-growth-expert\* -Pattern 'sk-|AIza' -Recurse
```

Expected: no matches.

## Task 8: Commit Workspace Artifacts

**Files:**
- Add: `docs/superpowers/plans/2026-05-26-etsy-growth-expert.md`
- Add: `openclaw-commerce-system\examples\star-bracelet-listing-pack.md`

- [ ] **Step 1: Stage only workspace artifacts**

Run:

```powershell
git add -- docs/superpowers/plans/2026-05-26-etsy-growth-expert.md openclaw-commerce-system/examples/star-bracelet-listing-pack.md
```

Expected: only the plan and example listing pack are staged.

- [ ] **Step 2: Commit**

Run:

```powershell
git commit -m "Add Etsy growth expert implementation plan and example"
```

Expected: commit succeeds.

Do not commit files under `C:\Users\24569\.codex\skills` into this workspace repository.

## Self-Review

Spec coverage:

- Trend research: Task 3, `trend-research.md`.
- 1688 product selection: Task 3, `1688-product-selection.md`.
- Product archive: Task 3 and Task 4.
- Gemini assets: Task 3 and Task 4.
- Etsy listing package: Task 3 and Task 4.
- Compliance and review: Task 3.
- OpenClaw integration: Task 7.
- API key safety: Task 2, Task 5, Task 7.

Placeholder scan:

- The plan contains no `TBD`, `TODO`, or unfinished implementation sections.

Type consistency:

- Skill name is consistently `etsy-growth-expert`.
- Install path is consistently `C:\Users\24569\.codex\skills\etsy-growth-expert`.
