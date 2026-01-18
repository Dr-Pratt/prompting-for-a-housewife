# Meal Nutrition Analyzer

**Category**: Health
**Difficulty**: Beginner
**Use Case**: Analyze nutritional value of Indian meals and get improvement suggestions
**Estimated Response Time**: Medium

## Description

Evaluates the nutritional content of typical Indian meals and provides practical suggestions for making them healthier without drastically changing taste or cooking methods.

## The Prompt

```
Analyze the nutritional value of this meal and provide health recommendations:

Meal Details:
- Meal type: [Breakfast/Lunch/Dinner/Snack]
- Items: [List all items with approximate quantities]
- Cooking method: [Fried/Boiled/Steamed/Grilled/Pressure cooked]
- For: [Family member - Adult/Child/Elderly/Pregnant woman]

Analysis Needed:
1. Nutritional breakdown (approx):
   - Calories
   - Protein
   - Carbohydrates
   - Fat
   - Fiber
   - Key vitamins/minerals

2. Health assessment:
   - What's good about this meal?
   - What's missing or excessive?
   - Is this balanced for [person type]?

3. Practical improvement suggestions:
   - Simple swaps (don't change the dish completely)
   - Additions to improve nutrition
   - Portion recommendations
   - Cooking method modifications

4. Alternative similar meal that's healthier

Keep recommendations practical for Indian cooking and easily available ingredients.
```

## Example Usage

**Input:**
```
Meal type: Lunch
Items:
- 3 rotis (whole wheat)
- 1 bowl aloo gobhi sabzi (with 2 tsp oil)
- 1 small bowl dal (toor dal)
- Rice (1 cup, white)
- Pickle (1 tsp)

Cooking: Pressure cooked dal, sabzi on tawa
For: Adult female, office-goer
```

**Sample Output:**
```
NUTRITIONAL BREAKDOWN (Approximate):

Total Calories: ~650-700 kcal
- Protein: 18g (Good!)
- Carbohydrates: 110g (High - mostly from rice + roti)
- Fat: 15g (Moderate)
- Fiber: 12g (Good!)
- Key nutrients: Iron (from dal), Vitamin C (gobhi), B-vitamins (whole wheat)

HEALTH ASSESSMENT:

✅ What's Good:
- Excellent protein from dal
- Whole wheat rotis provide fiber
- Gobhi (cauliflower) adds vitamins and antioxidants
- Balanced traditional Indian meal structure
- Pressure cooking preserves nutrients

⚠️ Areas of Concern:
- Both rice AND 3 rotis = excessive carbs for desk job
- White rice has low fiber
- Limited green vegetables
- Missing calcium sources
- Could use more protein for sustained energy

PRACTICAL IMPROVEMENTS:

Simple Swaps:
1. Replace white rice with brown rice or daliya (broken wheat)
   → Adds fiber, reduces glycemic index

2. Reduce to 2 rotis + skip rice OR 1 roti + ½ cup rice
   → Better carb balance for office work

3. Add cucumber/tomato raita instead of pickle
   → Adds probiotics, calcium, reduces sodium

Smart Additions:
- Mix grated carrots or beans into aloo gobhi
- Sprinkle roasted til (sesame) on dal for calcium
- Start with a small salad (cucumber, tomato, onion)

Cooking Modifications:
- Use spray oil or reduce to 1 tsp for sabzi
- Add a pinch of turmeric to dal for anti-inflammatory benefits

Portion Recommendations:
- Dal: Increase to 1.5 bowls (more protein)
- Sabzi: Same
- Roti: 2 instead of 3
- Rice: Skip or ½ cup only
- Add: 1 bowl salad, 1 bowl raita

HEALTHIER ALTERNATIVE MEAL (Similar taste):
- 2 multigrain rotis
- Mixed dal (toor + moong) - 1.5 bowls
- Aloo gobhi methi sabzi (add fenugreek leaves)
- Cucumber raita
- Small salad with lemon
- Brown rice (optional, ½ cup)

Estimated calories: 550-600 kcal (better for weight management)
Higher protein, more fiber, added calcium

OVERALL RATING: 7/10
Good traditional meal! With minor tweaks, can become 9/10.

BONUS TIP FOR OFFICE-GOERS:
This meal might make you sleepy at work due to high carbs. Try reducing rice and adding more dal/sabzi for sustained afternoon energy!
```

## Tips for Best Results

- Mention portion sizes (cups, bowls, pieces)
- Include cooking methods (fried vs steamed makes a difference)
- Specify who's eating (children need different nutrition than adults)
- Mention health goals if any (weight loss, diabetes management, etc.)

## Variations

### For Specific Health Conditions
```
Analyze this meal for someone with [Diabetes/PCOD/High BP/Thyroid]. Suggest modifications suitable for this condition.
```

### For Weight Management
```
This is my current dinner. Modify it to support healthy weight loss while keeping me full and energized.
```

### For Children's Meals
```
Is this lunch box meal nutritionally adequate for a [age] year old? Suggest improvements kids will actually eat.
```

## Related Prompts

- Weekly Meal Planner
- Healthy Recipe Modifier
- Kids Nutrition Guide

## Tags

`nutrition` `health` `meal-analysis` `indian-cuisine` `diet` `wellness` `balanced-meal`

---

**Contributed by**: Prompting for a Housewife Project
**Date**: 2026-01-18
**Tested with**: Google AI Studio / Gemini
