# Etsy Growth Expert Design

## Purpose

Build the first version of an OpenClaw training system that makes the agent behave like an Etsy ecommerce operator for handmade, jewelry, gift, and small decorative products.

Version 1 produces a complete Etsy listing package. It does not log in to Etsy, publish listings, or modify seller accounts.

## Scope

The first version covers:

- Trend research for Etsy-relevant product ideas.
- 1688 product selection and risk review.
- Product archive structure for supplier links, costs, images, and notes.
- Gemini prompt generation for listing images, secondary images, lifestyle images, and short video concepts.
- Etsy listing package generation.
- Compliance and quality review before manual listing.

The first version does not cover:

- Automatic Etsy login.
- Automatic listing publication.
- Direct 1688 scraping behind login walls.
- Direct Gemini API execution.
- Direct New API routing integration.
- Financial accounting or inventory sync.

## Architecture

Create a local skill named `etsy-growth-expert`.

The skill should live in the user's Codex/OpenClaw-discoverable skill area unless the user chooses a different location. The project workspace should also contain reusable templates for product briefs, listing packages, and Gemini prompts.

Recommended structure:

```text
openclaw-commerce-system/
  skills/
    etsy-growth-expert/
      SKILL.md
      references/
        trend-research.md
        1688-product-selection.md
        product-archive.md
        gemini-asset-generation.md
        etsy-listing-pack.md
        compliance-rules.md
        review-checklist.md
  templates/
    product-brief.md
    listing-pack.md
    gemini-prompts.md
```

If the skill is installed directly under the user's Codex/OpenClaw skill directory, keep the same internal `references/` layout and place templates either inside the skill's `assets/` directory or in the workspace under `openclaw-commerce-system/templates/`.

## Workflow

### 1. Trend Research

The agent identifies Etsy-relevant trends from current buyer behavior, seasonal gifting, platform patterns, and visual trend sources.

Output:

- Trend theme.
- Buyer persona.
- Occasion or use case.
- Product direction.
- Search keywords.
- Visual style notes.
- Risk notes.

### 2. 1688 Product Selection

The user provides 1688 links, screenshots, or product information. The agent evaluates each product for Etsy suitability.

Evaluation criteria:

- Unit cost and expected landed cost.
- Weight and shipping complexity.
- Visual appeal.
- Customization potential.
- Giftability.
- Supplier image quality.
- Differentiation potential.
- Trademark, copyright, and policy risk.
- Estimated margin after platform fees, ads, packaging, and shipping.

Output:

- Pass, test, or reject decision.
- Reasoning.
- Required changes before listing.
- Suggested Etsy positioning.

### 3. Product Archive

For each selected product, the agent creates a product brief that can be reused across image generation, listing writing, and review.

Fields:

- Product name.
- Supplier link.
- Supplier price.
- Minimum order quantity.
- Material.
- Size.
- Colors.
- Variants.
- Target buyer.
- Gift occasions.
- Core selling points.
- Competitor links.
- Source image checklist.
- Notes for Gemini image generation.

### 4. Gemini Asset Generation

The agent generates Gemini-ready prompts instead of directly publishing generated media.

Asset types:

- Main Etsy image.
- Detail close-up.
- Scale or size image.
- Lifestyle image.
- Gift-ready packaging image.
- Materials and feature image.
- Collage thumbnail.
- Short video storyboard.
- Short video generation prompt.

Rules:

- Preserve product shape, material, and key details.
- Do not invent misleading features.
- Avoid fake brand names, logos, celebrity references, or protected IP.
- Make generated visuals consistent with Etsy handmade or gift-oriented expectations.
- Keep prompts reusable and editable.

### 5. Etsy Listing Package

The agent produces a complete manual listing package.

Fields:

- Etsy title.
- 13 Etsy tags.
- Category suggestion.
- Attribute suggestions.
- Primary keywords.
- Long-tail keywords.
- Description.
- Materials section.
- Size and care section.
- Gift message section.
- FAQ.
- Price recommendation.
- Shipping and handling notes.
- Ad keyword suggestions.
- First-week test plan.

The package should be written for manual review and upload.

### 6. Review Checklist

Before finalizing, the agent checks:

- Trademark or character-name risk.
- Medical, financial, or unrealistic claims.
- False scarcity.
- Misleading handmade claims.
- Image/product mismatch.
- Low-margin risk.
- Shipping complexity.
- Repeated or weak Etsy tags.
- Overstuffed titles.
- Missing size, material, or care details.

## Error Handling

If current trend data is unavailable, the agent should clearly mark trend assumptions and ask for source screenshots or links.

If the 1688 product data is incomplete, the agent should request the missing fields instead of inventing supplier cost, dimensions, material, or shipping details.

If Gemini generation would create misleading media, the agent should rewrite the prompt to preserve factual product details.

If a product has IP, policy, or quality risk, the agent should flag it before writing polished listing copy.

## Testing And Verification

The first implementation should be verified with at least one realistic product scenario, ideally the existing star bracelet product already present in the workspace.

Verification should confirm that the skill can produce:

- A product brief.
- Gemini image prompts.
- Gemini video prompt.
- Etsy title.
- 13 tags.
- Full description.
- Compliance review.
- First-week test plan.

## OpenClaw Integration

Current OpenClaw status before implementation:

- OpenClaw has been updated to `2026.5.22`.
- The Telegram user `7411592432` has been added to the Telegram allow list.
- The Etsy expert skill has not yet been created.
- The skill has not yet been installed into OpenClaw/Codex skill discovery.
- New API routing has not yet been configured.

Integration steps after implementation:

1. Create and validate the `etsy-growth-expert` skill.
2. Place it in the discoverable skill directory or document the exact install path.
3. Test it from the local Codex/OpenClaw environment.
4. Confirm OpenClaw can invoke the workflow through the user's Telegram bot.
5. Add New API routing as a second phase when API keys are available.

## Phase 2

After the first skill works, add a local New API deployment for model routing:

- Docker Compose configuration.
- `.env.example`.
- Setup notes for adding multiple provider keys.
- OpenClaw model provider configuration pointing to New API.
- Failover and key rotation rules.

Do not store user API keys in the repository.
