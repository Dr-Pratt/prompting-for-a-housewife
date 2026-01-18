# Refrigerator Recipe Finder (Multimodal)

**Category**: Kitchen
**Difficulty**: Beginner
**Use Case**: Find recipes based on what's actually in your fridge
**Estimated Response Time**: Medium

## Description

A multimodal prompt that uses photo upload to identify ingredients in your refrigerator and suggest complete recipes. Perfect for those "what should I cook?" moments.

## The Prompt

```
I am uploading a photo of my refrigerator. Please:

1. List all visible vegetables, proteins, and key ingredients
2. Suggest 3 healthy Indian dinner recipes I can make in under 30 minutes without buying extra ingredients
3. For each recipe, provide:
   - Recipe name
   - Ingredients needed (from the fridge)
   - Brief cooking instructions (5-6 steps)
   - Nutritional highlights
   - Serving size

Preferences:
- Family of [number] people
- [Vegetarian/Non-vegetarian/Vegan]
- Spice level: [Mild/Medium/Spicy]
- Avoid: [any allergies or dislikes]
```

## Example Usage

**Input:**
```
I am uploading a photo of my refrigerator. Please:

1. List all visible vegetables, proteins, and key ingredients
2. Suggest 3 healthy Indian dinner recipes I can make in under 30 minutes without buying extra ingredients
3. For each recipe, provide recipe name, ingredients needed, brief cooking instructions, nutritional highlights, and serving size

Preferences:
- Family of 4 people
- Vegetarian
- Spice level: Medium
- Avoid: Bottle gourd (lauki)
```

**Sample Output:**
```
Visible Ingredients:
- Tomatoes (4-5)
- Capsicum (2)
- Potatoes (5-6)
- Spinach (1 bunch)
- Paneer (200g)
- Yogurt
- Onions (3-4)

Recipe 1: Palak Paneer with Jeera Aloo
Recipe 2: Stuffed Capsicum Curry
Recipe 3: Mixed Vegetable Kadhi
[Each with detailed instructions...]
```

## Tips for Best Results

- Take a clear, well-lit photo of the refrigerator shelves
- Open drawers containing vegetables for better visibility
- Mention pantry staples you have (rice, dal, spices) separately
- Specify cooking appliances available (pressure cooker, air fryer, etc.)

## Variations

### For Meal Prep Planning
```
Based on these ingredients, create a 3-day meal plan using them efficiently to minimize waste.
```

### For Kids' Lunch Boxes
```
From these ingredients, suggest 5 healthy lunch box ideas for school-going children that don't need reheating.
```

## Related Prompts

- Leftover Makeover
- Weekly Grocery List Optimizer
- Meal Prep Sunday Planner

## Tags

`multimodal` `recipe-finder` `indian-cuisine` `meal-planning` `quick-meals`

---

**Contributed by**: Prompting for a Housewife Project
**Date**: 2026-01-18
**Tested with**: Google AI Studio / Gemini (Multimodal)
