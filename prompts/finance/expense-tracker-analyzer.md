# Expense Tracker & Analyzer

**Category**: Finance
**Difficulty**: Intermediate
**Use Case**: Analyze spending patterns and identify savings opportunities
**Estimated Response Time**: Detailed

## Description

Paste your last 3 months of expenses to get detailed analysis, categorization, and actionable recommendations for reducing spending.

## The Prompt

```
I am pasting my household expenses for the last 3 months. Please analyze this data and help me optimize my spending.

[Paste expense data here - can be from banking SMS, spreadsheet, or UPI transaction history]

Analysis Required:
1. Categorize all expenses into:
   - Essentials (groceries, bills, medicines, education)
   - Luxuries (dining out, entertainment, shopping)
   - Investments/Savings
   - Miscellaneous

2. Create a month-wise spending pattern:
   - Total spent each month
   - Category-wise breakdown
   - Identify spending spikes

3. Find the TOP 5 expense categories

4. Suggest 3 SPECIFIC areas where I can reduce spending by 10% next month with practical tips

5. Highlight any:
   - Recurring subscriptions I might have forgotten
   - Unusual or one-time expenses
   - Payment patterns (cash vs digital)

6. Provide a comparison table showing:
   - Current average monthly spending
   - Optimized monthly budget
   - Potential monthly savings

Present findings in clear tables and actionable bullet points.
```

## Example Usage

**Input:**
```
Month 1 (November):
- Zomato: ₹850, ₹1200, ₹450
- BigBasket: ₹3200, ₹2800
- Electricity: ₹1800
- Netflix: ₹649
- Amazon: ₹2300, ₹890, ₹4500
- Pharmacy: ₹650
- Petrol: ₹2500, ₹2500

Month 2 (December):
- Swiggy: ₹950, ₹1800, ₹650, ₹1100
- BigBasket: ₹3500, ₹3200
- Electricity: ₹2100
- Netflix: ₹649
- School fees: ₹15000
- Amazon: ₹1200, ₹3400
- Pharmacy: ₹450
- Petrol: ₹3000, ₹2800

Month 3 (January):
- Zomato: ₹600, ₹900
- BigBasket: ₹3100, ₹2900
- Electricity: ₹1900
- Netflix: ₹649
- Amazon: ₹890, ₹2100
- Pharmacy: ₹800
- Petrol: ₹2700, ₹2600
```

**Sample Output:**
```
EXPENSE ANALYSIS (Nov-Jan)

CATEGORIZATION:
Essentials (57%):
- Groceries (BigBasket): ₹18,700
- Utilities (Electricity): ₹5,800
- Healthcare (Pharmacy): ₹1,900
- Education (School): ₹15,000
- Transport (Petrol): ₹16,100

Luxuries (43%):
- Food Delivery: ₹8,500
- Streaming (Netflix): ₹1,947
- Shopping (Amazon): ₹15,280

MONTHLY COMPARISON:
November: ₹21,489
December: ₹35,399 (spike due to school fees)
January: ₹17,139

TOP 5 EXPENSE CATEGORIES:
1. Petrol/Transport: ₹16,100 (25%)
2. Groceries: ₹18,700 (29%)
3. School fees: ₹15,000 (23%)
4. Shopping: ₹15,280 (24%)
5. Food delivery: ₹8,500 (13%)

SAVINGS OPPORTUNITIES:

1. FOOD DELIVERY (Reduce by 50% = Save ₹1,400/month)
   - Current: ₹2,833/month average
   - Tip: Limit to once per week, cook simple meals on busy days
   - Try: Prep breakfast the night before to avoid morning chaos

2. AMAZON SHOPPING (Reduce by 30% = Save ₹1,500/month)
   - Current: ₹5,093/month average
   - Tip: Use wishlist, wait 48 hours before purchasing
   - Review: Do you need everything ordered?

3. PETROL (Optimize routes = Save ₹800/month)
   - Current: ₹5,367/month
   - Tip: Combine errands, carpool for school, use metro 2x/week
   - Consider: Carpooling with neighbors

SUBSCRIPTION AUDIT:
- Netflix (₹649/month): Are you using it regularly? Consider sharing family plan

POTENTIAL MONTHLY SAVINGS: ₹3,700 (15% reduction)
Optimized Monthly Budget: ₹21,000 (down from ₹24,700)
Annual Savings Potential: ₹44,400
```

## Tips for Best Results

- Include 3 months minimum for pattern detection
- Paste raw data - don't pre-categorize
- Include all payment modes (UPI, cash, card)
- Mention if any month had unusual expenses (medical emergency, festival)

## Variations

### For Specific Category Deep Dive
```
Focus only on [Food/Shopping/Transport] expenses and give detailed optimization strategies.
```

### For Comparison with Previous Quarter
```
Compare this quarter's spending with previous quarter and show trends.
```

## Related Prompts

- Monthly Budget Optimizer
- Sale Reality Check
- Zero-Based Budget Planner

## Tags

`expense-tracking` `financial-analysis` `savings` `budget-optimization` `data-analysis`

---

**Contributed by**: Prompting for a Housewife Project
**Date**: 2026-01-18
**Tested with**: Google AI Studio / Gemini
