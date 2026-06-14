---
name: article-creator
description: "Professional article writing tool for New Releases, Applications, and Market Trends. Uses Serper MCP for keyword/title research and competitor analysis, then optimizes with seo_optimizer.py. Use when user requests: write article, blog post, press release, case study, industry analysis, product launch, or content creation."
---

# Article Creator

Professional article writing tool with SEO optimization and E-E-A-T principles for three article types.

## Keywords

article writing, blog post, press release, case study, industry analysis, product launch, new release, application story, market trends, SEO content, content creation, article SEO, E-E-A-T

## Quick Start

### Step 1: Select Article Type

Choose one of three article types:
- **New Releases** - Product launch announcements
- **Applications** - Customer success stories and use cases
- **Market Trends** - Industry insights and analysis

### Step 2: Gather Input (Choose One)

User must provide **either**:
- **Title** - Specific article title
- **Keywords** - Primary and secondary keywords

If user hasn't specified, ask them to choose.

### Step 3: Research

1. Use Serper MCP to research keywords/titles
2. Find top 5-10 competitor articles
3. Analyze what they do well and what they miss

### Step 4: Write

Use appropriate template from `references/`:
- `references/new-releases.md` for New Releases
- `references/applications.md` for Applications
- `references/market-trends.md` for Market Trends

### Step 5: Optimize

```bash
python scripts/seo_optimizer.py article.md "primary keyword" "secondary,keywords,list"
```

Apply recommendations and iterate until score is above 75/100.

## E-E-A-T Writing Principles

E-E-A-T stands for **Experience, Expertise, Authoritativeness, and Trustworthiness**. These are Google's quality guidelines for evaluating content.

### 1. Experience（经验）
- Demonstrate first-hand, real-world experience with the topic
- Share personal insights and practical observations
- Include case studies or examples from actual use
- When relevant, naturally incorporate company background as part of the narrative

### 2. Expertise（专业）
- Show in-depth knowledge of the subject matter
- Use industry-specific terminology correctly
- Provide accurate technical details
- Reference best practices and standards

### 3. Authoritativeness（权威性）
- Cite authoritative sources and data
- Reference industry leaders, research papers, and credible organizations
- Include statistics and verified information
- Link to reputable external sources

### 4. Trustworthiness（可信度）
- Ensure all information is accurate and up-to-date
- Be transparent about limitations or caveats
- Provide clear, verifiable facts
- Include proper citations and sources

### When to Naturally Integrate Company Information

Only incorporate company background when it adds value to the content:
- When the article discusses industry experience or history
- When mentioning certifications adds credibility (ISO, FDA, etc.)
- When company examples naturally support the content
- When specific case studies or success stories are relevant

**Do NOT force company information** into every article. Only include when it genuinely enhances the reader's understanding or adds E-E-A-T value.

## Core Workflows

### Complete Article Creation Process

1. **Confirm Article Type**
   - Ask user to select: New Releases, Applications, or Market Trends
   - If user already specified, confirm understanding

2. **Gather Requirements**
   - Ask user to provide: Title OR Keywords (choose one)
   - If user already provided, skip this step

3. **Keyword/Title Research**
   - Use Serper MCP to search for the title/keywords
   - Gather search volume, related queries, top results

4. **Competitor Analysis**
   - Find 5-10 competing articles
   - Note what they do well
   - Identify gaps/missed opportunities

5. **Write Article**
   - Use appropriate template from references/
   - Follow structure and best practices
   - Target 1,500-2,500 words
   - Apply E-E-A-T principles naturally where relevant

6. **SEO Optimization**
   ```bash
   python scripts/seo_optimizer.py article.md "primary keyword" "secondary,keywords"
   ```
   - Apply recommendations
   - Re-run until score > 75/100
   - Show final results to user

### Article Type Selection

When user says something like:
- "Write an article about X" → Ask for article type
- "I need a case study" → Use Applications template
- "New product launch article" → Use New Releases template
- "Industry analysis on X" → Use Market Trends template

## SEO Optimization Details (from SEO Optimizer)

### Keyword Research & Strategy

**Primary Keyword Selection:**
- Focus on search intent (informational, navigational, transactional, commercial)
- Balance search volume with competition
- Consider keyword difficulty and ranking potential
- Target long-tail keywords for quick wins

**Content Optimization Formula:**
- Primary keyword: 1-2% density (natural placement)
- Include in: Title tag, H1, first paragraph, URL, meta description
- Use semantic variations and related terms
- Maintain natural readability (don't keyword stuff)

### On-Page SEO Best Practices

**Title Tag:**
- Keep under 60 characters
- Place primary keyword near the beginning
- Make compelling and click-worthy
- Unique for every page

**Meta Description:**
- 150-160 characters
- Include primary keyword
- Add call-to-action
- Compelling value proposition

**Header Structure:**
- H1: Main Page Title (Primary Keyword)
- H2: Major sections (Related Keywords)
- H3: Subsections
- Proper hierarchy (never skip H levels)

### Content Structure

```markdown
# Main Title (H1) - Primary Keyword

Brief introduction with primary keyword in first 100 words.

## What is [Topic]? (H2) - Answer core question

## Why [Topic] Matters (H2) - Value proposition

## Key Benefits (H2)

## How to [Action] (H2) - Practical guide

## Best Practices (H2)

## Conclusion
```

### Keyword Cluster Strategy (Market Trends)

For Market Trends articles, incorporate these 4 keyword clusters:
1. **Compliance & Tax** (痛点词): UK Plastic Packaging Tax, EU Compliance, Designing for Recycling
2. **Specific Solutions** (长尾词): Donburi bowls, Poke Bowl containers, Sushi party tray
3. **Eco-Materials** (技术词): Biodegradable, RPET, Bagasse, Mono-material
4. **Application Channels** (渠道词): Supermarket, Hospitality, Catering

## Key Scripts

### seo_optimizer.py

Analyzes content for SEO optimization and provides actionable recommendations.

**Usage**: `python scripts/seo_optimizer.py <file> [primary_keyword] [secondary_keywords]`

**Returns**:
- SEO score (0-100)
- Keyword density analysis
- Content structure assessment
- Meta tag suggestions
- Specific optimization recommendations

**Quality threshold**: Score should be above 75/100 before publishing

## Reference Guides

### When to Use Each Reference

**references/new-releases.md**
- Product launch announcements
- New feature releases
- Company news
- Press releases

**references/applications.md**
- Customer success stories
- Use case articles
- Problem-solution articles
- Case studies

**references/market-trends.md**
- Industry analysis
- Trend articles
- Research insights
- Compliance & regulatory guides
- Material comparison articles
- Market forecast reports

## Article Output Format

When completing an article, output in **markdown format** in the following structure:

```markdown
---
title: [Article Title]
description: [SEO description - 150-160 characters, include primary keyword]
keywords: [primary keyword, secondary keyword, long-tail keyword1, long-tail keyword2]
---

## Introduction

[Your introduction paragraph here...]

## Main Heading

[Content with **bold** and *italic* as needed]

- List item one
- List item two

| Column 1 | Column 2 |
|----------|----------|
| Data 1   | Data 2   |

---

*Footer text or citation if needed*
```

### Markdown Body Content Requirements

**IMPORTANT**: The article body content MUST be written in **pure markdown format**.

**Do:**
```markdown
## Introduction

This is a paragraph with **bold text** and *italic text*.

- List item one
- List item two

| Column 1 | Column 2 |
|----------|----------|
| Data 1   | Data 2   |
```


**Use markdown syntax:**
- Headings: `##`, `###`
- Paragraphs: Just write text with blank lines
- Lists: `-` or `1.`
- Emphasis: `**bold**`, `*italic*`
- Links: `[text](url)`
- Tables: Standard markdown table syntax
- Separator: `---`

### Full Article Structure Example

```markdown
---
title: How to Choose the Right Bento Box for Your Restaurant
description: Complete guide to selecting 5-compartment bento boxes for food service. Learn about materials, suppliers, and wholesale pricing.
keywords: bento box wholesale, 5-compartment bento, disposable food container
---

## Introduction

As a restaurant owner, selecting the right food packaging can significantly impact your operations...

## Why Bento Boxes Matter

A well-designed bento box does more than just hold food:

- **Enhances presentation** – Multiple compartments keep dishes separated
- **Maintains quality** – Proper design prevents flavor mixing

## Key Factors to Consider

### 1. Material Quality

The material determines durability and food safety:

| Material | Heat Resistance | Best For |
|----------|-----------------|----------|
| PP       | Up to 100°C     | Hot food applications |

---

*This guide is part of our commitment to helping food service professionals.*
```

### SEO Metadata (Frontmatter Only)

The frontmatter contains all SEO metadata:
- `title`: Article title
- `description`: SEO meta description (150-160 characters)
- `keywords`: Comma-separated list (primary first)

Do NOT add SEO comment blocks at the end of the article.

### SEO Description Guidelines

The `description` field must:
- Be 150-160 characters
- Include the primary keyword naturally
- Include a call-to-action or value proposition
- Be compelling and encourage click-through

### Keywords Organization

Organize keywords in this priority:
1. **Primary Keyword** (1-2 per article) - Main target
2. **Secondary Keywords** (3-5) - Related terms
3. **Long-tail Keywords** (5-10) - Specific phrases

## Best Practices

### Content Creation Process
1. Always confirm article type before starting
2. Always get title OR keywords from user
3. Research keywords using Serper MCP (identify keyword clusters)
4. Use appropriate template structure from references/
5. Apply keyword cluster strategy in writing
6. Include visual elements (tables, cards, checklists)
7. Write first draft without editing
8. Optimize for SEO
9. Proofread and fact-check
10. Iterate on SEO until score > 75

### E-E-A-T Application
- Apply E-E-A-T principles naturally throughout content
- Only include company information when it genuinely adds value
- Cite authoritative sources and data
- Ensure accuracy and transparency

### Quality Indicators
- SEO score above 75/100
- Clear value proposition
- Actionable takeaways
- Data cards with key statistics
- At least 2 comparison tables (for Market Trends)
- Action checklist included
- Proper heading structure
- Primary keyword in title and first paragraph
- Keyword density 1-2%
- At least 3 subheadings
- 3+ external links to credible sources

### Common Pitfalls to Avoid
- Skipping article type confirmation
- Writing before researching keywords
- Skipping competitor analysis
- Ignoring keyword cluster strategy
- Missing visual elements (tables, cards)
- No actionable recommendations
- Ignoring SEO optimization
- Publishing without SEO score check
- Over-optimizing (keyword stuffing)
- Missing clear CTA
- Forcing company information into unrelated content

## Language

All articles are written in **English**.

## Quick Commands

```bash
# Optimize article for SEO
python scripts/seo_optimizer.py article.md "primary keyword" "secondary,keywords,list"

# Check current SEO score
python scripts/seo_optimizer.py article.md "main keyword"
```

## Notes
- Output folder: `content/文章标题/文章标题.md`
- Do not use H1 tags. 
- Do not include specific subjects in the title.
- Do not include reference numbers such as '[1]'
- Regarding internal links, it is essential to use news links from our sitemap; for external links, it is necessary to reference links from authoritative websites，do not link to competitors' products or services