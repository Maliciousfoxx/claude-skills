---
name: gid-product-add
description: Add product ideas to the GIDDI + Pika Vibe Notion Product Database. Use this skill whenever someone says "add product", "new product idea", "add to product DB", "product idea for GID", "add to GID DB", or wants to create a new product entry in the Notion Product DB. Also triggers when scraping competitor products and wanting to log them as ideas.
---

# GID Product Add

Add new product ideas to the GIDDI + Pika Vibe Notion Product Database.

## Database Details

- Database ID: 222f2cd2-1ca4-813b-ab50-ee65afb423ed
- Data Source ID: 222f2cd2-1ca4-8157-a3cc-000baf45f802
- Template ID: 290f2cd2-1ca4-8039-b83d-f6e08ae37919

## Required Fields

- Name (Title): Clear product name
- Status: Always set to Idea - General for new ideas

## Recommended Fields

- Mini Description: 1-2 sentences. Note source if from competitor research.
- Tags: Use existing tags only (vibrator, prostate massager, cock ring, lube, etc.)
- Material(s): Key materials if known
- Length/Width: Dimensions if known

## Rules

- Never set Variant Price to a competitor price - that field is for GIDDI pricing only
- Always use existing Tags - never create new ones without asking
- Mini Description should note source: Inspired by [Competitor]. [Description].
- For batch adds, show the list first and confirm before creating

## Single Product Flow

1. Confirm product name and details
2. Create page in Notion with Status: Idea - General
3. Fill Mini Description, Tags, price if available
4. Confirm creation

## Batch Flow (from competitor research)

1. Present product list for review
2. Confirm which to add
3. Create each with Status: Idea - General and source noted
4. Confirm all created
