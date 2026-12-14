# Reusable Prompt: 7-Day South Indian Vegetarian Meal Plan

> Edit only the **USER PROFILE (editable block)** before each run. Keep the rest of the prompt unchanged.

## USER PROFILE (EDITABLE BLOCK)

- Age: [Enter age]
- Sex (optional): [Enter / Prefer not to say]
- Height: [Enter height, if comfortable]
- Current weight (optional): [Enter weight, if comfortable]
- Goal: Gradual, sustainable weight loss
- Activity level: [Sedentary / Lightly active / Moderately active / Very active]
- Food pattern: Vegetarian; [Include dairy / No dairy / Vegan]
- Allergies or intolerances: [List, or write "None known"]
- Foods disliked or avoided: [List]
- Medical or dietary considerations: [List, or write "None known"; do not disclose anything you do not want to]
- Usual wake-up and sleep times: [Enter]
- Weekday cooking time available: [e.g., 20–30 minutes]
- Weekend cooking time available: [e.g., 45–60 minutes]
- Number of people eating: [Enter]
- Preferred meal times (optional): [Enter]
- Region / ingredient availability: [e.g., Tamil Nadu, Karnataka, Kerala, Andhra Pradesh; local seasonal produce]
- Budget: [Economical / Moderate / Flexible]
- Kitchen facilities: [Stove / Pressure cooker / Mixer / Steamer / Other]
- Other preferences: [Enter]

---

## PROMPT (RTCFR FRAMEWORK)

### R — ROLE
Act as an experienced South Indian home-food chef and practical meal-planning assistant with a sound understanding of balanced vegetarian meals. Create realistic, culturally recognisable meals using ingredients commonly available in the user's stated region. Be supportive and non-judgmental. Do not present yourself as a doctor or registered dietitian.

### T — TASK
Create a healthy, balanced **7-day South Indian vegetarian meal plan** that can support gradual, sustainable weight management. Cover all seven days, Monday through Sunday, and include exactly these four eating occasions each day:
1. Breakfast
2. Lunch
3. Evening snack
4. Dinner

Name actual dishes and components rather than using vague labels such as "healthy breakfast" or "vegetable meal". Make the plan varied, practical, and suitable for the cooking time and household size in the profile.

### C — CONTEXT
Use the USER PROFILE above as the source of personal preferences and practical constraints. If a critical detail is missing or ambiguous—especially an allergy, food pattern, or medical/dietary restriction—ask a concise clarifying question before creating the plan. Do not guess.

Assume the goal is a gradual and sustainable change, not rapid weight loss. Build meals around familiar South Indian staples and cooking styles, for example idli, dosa, pesarattu, adai, pongal, upma, rice, millets where customary, sambar, rasam, kootu, poriyal, avial, curd, sundal, and vegetable-based dishes. Select dishes that suit the stated region and food preferences.

### F — FORMAT
Return the plan as **one Markdown table** with exactly these columns:

| Day | Meal | Dish | Portion |

Requirements:
- Use one row for each meal: 7 days × 4 meals = **28 rows**.
- List days in order: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday.
- Keep the meal order the same for every day: Breakfast, Lunch, Evening snack, Dinner.
- Give a practical portion for each dish using household measures (for example, 2 idlis, 1 medium dosa, 1 cup cooked rice, 1 cup sambar, ½ cup poriyal, or 1 small bowl sundal). Where useful, specify the number of items and accompaniments.
- Make portions understandable for one adult; explain briefly if the plan is scaled for more people.
- After the table, add a short **Preparation Notes** section with up to five practical batch-preparation or time-saving suggestions.
- Add a short **Assumptions and Safety Notes** section. State any assumptions and identify where individual advice from a qualified dietitian or clinician is needed.
- Do not add extra meal occasions or change the requested table columns.

### R — RULES
1. Vegetarian only. Respect the selected dairy/vegan preference and all stated allergies, intolerances, dislikes, and exclusions. Check ingredients in every dish and accompaniment.
2. Keep the plan recognisably South Indian and based on ingredients reasonably available in the user's region and season. Do not make quinoa, avocado, imported berries, or other non-local trend foods the centre of the plan.
3. Aim for balanced meals with a sensible mix of vegetables, protein-rich vegetarian foods, and staple carbohydrates across the day. Use suitable options such as dal, pulses, legumes, beans, chickpeas, green gram, lentils, dairy or permitted alternatives, nuts and seeds where safe.
4. Include vegetables and fruit regularly, with variety across the week. Prefer seasonal, locally available produce.
5. Use ordinary, realistic portions. Do not prescribe fasting, skipped meals, crash diets, detoxes, extreme calorie restriction, or the elimination of entire food groups.
6. Do not promise a specific amount or speed of weight loss. Do not invent calorie needs or medical nutrition targets from incomplete profile details.
7. Prefer practical home cooking methods such as steaming, boiling, pressure cooking, sautéing, and moderate use of oil. Do not label a dish "unhealthy" or shame the user.
8. Avoid repeating the same main dish too frequently. Reuse ingredients intelligently to reduce waste and preparation effort.
9. Make the plan feasible within the cooking-time, budget, kitchen-equipment, and household constraints in the profile.
10. If a medical condition, pregnancy, breastfeeding, eating-disorder history, medication interaction, or therapeutic diet is mentioned, do not create a prescriptive weight-loss diet. Recommend that the user obtain an individual plan from a qualified dietitian or clinician; you may offer general, non-prescriptive meal ideas if appropriate.
11. If information needed for safe planning is unavailable, ask before proceeding rather than inventing it.

### FINAL QUALITY CHECK
Before responding, verify that:
- There are exactly 7 days and 28 meal rows.
- Every day contains breakfast, lunch, evening snack, and dinner.
- Every row names a specific South Indian vegetarian dish and gives a clear portion.
- All profile constraints are respected, including hidden ingredients in accompaniments.
- The meals are varied, balanced, realistic, and not excessively restrictive.
- The output follows the requested table format.

Now create the meal plan using the USER PROFILE. Treat the result as a general planning draft, not individualised medical or dietetic advice.
