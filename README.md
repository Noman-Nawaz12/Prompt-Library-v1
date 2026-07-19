# Prompt Library v1 — Social Media Caption Generator

**Generative AI & Prompt Engineering**
**Task:** Build Your First Reusable Prompt Library
**Use Case Chosen:** Social Media Captions

---

## 🎯 Why a Reusable Template?

Instead of writing a brand-new prompt from scratch every time you need a caption,
this library uses **one master template** with placeholders (variables). To create
a new prompt, you just swap out the bracketed variables — the structure (Role,
Context, Task, Format, Constraints) never changes. This is the same idea as
writing a function once in code and calling it with different inputs.

---

## 🧩 Master Template

See [`template/master_template.md`](template/master_template.md) for the full reusable structure.

```
Role: You are a [persona] social media caption writer for [platform].
Context: The post is about [subject/product/event], targeted at [audience].
Task: Write [number] caption option(s) that [goal — promote/engage/announce/entertain].
Format: [length], include [emoji/hashtags/CTA requirements], tone should read as [style].
Constraints: [things to avoid], [character limit if any], [must-include elements].
```

---

## 📚 5 Prompts Built From the Template

All 5 prompts use the exact same 5-part structure — only the variables change.
Full text of each prompt is in [`prompts/`](prompts/).

| # | Prompt Name | Use Case Scenario |
|---|-------------|--------------------|
| 1 | [Instagram Product Launch](prompts/prompt_1_product_launch.md) | New product announcement |
| 2 | [LinkedIn Career Milestone](prompts/prompt_2_linkedin_milestone.md) | Professional achievement post |
| 3 | [Instagram Reel — Travel](prompts/prompt_3_travel_reel.md) | Travel/lifestyle content |
| 4 | [Twitter/X Motivational Quote](prompts/prompt_4_motivational_quote.md) | Engagement/inspiration post |
| 5 | [Facebook Sale Promotion](prompts/prompt_5_sale_promotion.md) | Limited-time discount/sale |

---

## 🖥️ Outputs

Each prompt was tested in Claude. Full generated captions are saved in
[`outputs/all_outputs.md`](outputs/all_outputs.md).

---

## 💡 Reflection

Using one consistent template across 5 very different scenarios (a product
launch, a career update, travel content, a motivational post, and a sale promo)
made caption generation much faster and more consistent in tone and format than
writing each prompt from scratch. Because Role, Context, Task, Format, and
Constraints were always clearly separated, the AI rarely needed follow-up
clarification — the structure itself did the work of a good prompt. This
confirms the core lesson of prompt engineering: a well-designed reusable
template scales far better than repeatedly improvising instructions.

---

## 📁 Repo Structure

```
prompt-library-v1/
├── README.md
├── template/
│   └── master_template.md
├── prompts/
│   ├── prompt_1_product_launch.md
│   ├── prompt_2_linkedin_milestone.md
│   ├── prompt_3_travel_reel.md
│   ├── prompt_4_motivational_quote.md
│   └── prompt_5_sale_promotion.md
└── outputs/
    └── all_outputs.md
```
