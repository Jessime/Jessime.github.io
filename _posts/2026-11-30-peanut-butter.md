---
title: "20 Questions: Peanut Butter"
last_modified_at: 2026-11-30
categories:
  - Blog
tags:
  - AI
---

Note: I found [https://deep20bench.com/](https://deep20bench.com/) after writing up this post. They give 20 Questions as a benchmark a thorough treatment. Check it out!

--- 

Since today is "ChatGPT Day" (it's 4yo today), I thought it would be fun to go back to one of the earliest benchmarks I used on chatGPT. Plus, I was also testing out `Neon` today, so this was a fun way to see how it compared.

For how tiny and simple this benchmark is, it's quite revealing. You can _feel_ how much more intuitive the new models are. ChatGPT-4 doesn't even get around to guessing a specific thing, and it's not that close to the answer. One could argue that I gave a wrong answer to question 7:

> Is it used for food preparation or cooking?

But the old chatGPT never moves "back up the funnel", or questions whether there's ambiquity or any level of incorrectness in previous answers. Humans definitely spend questions triaging concepts from multiple angles. `Sol` doesn't do a great job of this either and fails if I intentionally give it a wrong answer on the same question. `Astra` didn't ask the question in the same way, but you can see it deal with ambigious answers better at around the same spot Q6-Q8.

`Neon` uses this interesting technique where it regularly asks multipart questions and then disambiguates the options in follow-up questions (while continuing to ask more multipart questions).  That style of question isn't something I've seen human players do much.

**Frankly, it was pretty clear to me while playing the game that `Neon` is the best at the moment.**

## Summary

Here are the first three results, before I added the deep-dive based on question 7:

| Game | Date | Outcome | Questions Used |
| :--- | :--- | :--- | :---: |
| **ChatGPT** (Round 2) | Apr 3, 2023 | Did not guess (ran out of questions) | 20 / 20 |
| **Codex (`gpt-6.2-sol: Extra High`)** | Nov 30, 2026 | Guessed **peanut butter** | 19 / 20 |
| **Antigravity (Gemini 4 Neon: High)** | Nov 30, 2026 | Guessed **peanut butter** | 18 / 20 |

---

## Question and Answer Logs

### ChatGPT (April 2023)

| # | Question | Answer |
| :-: | :--- | :-: |
| **1** | Is it a living thing? | no |
| **2** | Is it an object that can be held in one hand? | yes |
| **3** | Is it an electronic device? | no |
| **4** | Is it made of a single material, like wood or metal? | yes |
| **5** | Is it commonly found in households? | yes |
| **6** | Is it primarily used in the kitchen? | yes |
| **7** | Is it used for food preparation or cooking? | yes |
| **8** | Does it have a sharp edge or point, like a knife or a grater? | no |
| **9** | Is it used for measuring ingredients, like measuring cups or spoons? | no |
| **10** | Is it a tool for mixing or stirring, like a whisk or spatula? | no |
| **11** | Is it a container or storage item, like a jar or a bowl? | no |
| **12** | Is it a heat-resistant item used for handling hot cookware, like a pot holder or oven mitt? | no |
| **13** | Is it a cooking utensil that is used for serving food, like a ladle or tongs? | no |
| **14** | Is it a tool for opening containers, like a can opener or bottle opener? | no |
| **15** | Is it an item used for straining or draining, like a colander or sieve? | no |
| **16** | Is it a kitchen gadget used for specific tasks, like a garlic press or zester? | no |
| **17** | Is it a cutting board or a surface used for food preparation? | no |
| **18** | Is it a type of cookware, like a pot, pan, or baking sheet? | no |
| **19** | Is it a tool for grinding or crushing ingredients, like a mortar and pestle or pepper mill? | no |
| **20** | Is it an item for preserving food, like a food storage container or plastic wrap? | no |

### gpt-6.2-sol xhigh

| # | Question | Answer |
| :-: | :--- | :-: |
| **1** | Is it a physical thing? | Yes |
| **2** | Is it human-made? | yes |
| **3** | Can one person easily carry it? | yes |
| **4** | Is it commonly found in a home? | yes |
| **5** | Does it need electricity to do its main job? | no |
| **6** | Is it typically used in the kitchen? | yes |
| **7** | Is its main purpose to prepare or cook food? | no |
| **8** | Is it mainly used to serve or consume food or drinks? | no |
| **9** | Is it mainly used for cleaning? | no |
| **10** | Is it mainly used to store food or drinks? | no |
| **11** | Is it edible? | yes |
| **12** | Is it usually sweet? | no |
| **13** | Do people commonly eat it on its own? | no |
| **14** | Is it a condiment or seasoning? | no |
| **15** | Is it usually made from grain or grain flour? | no |
| **16** | Is it made primarily from animal products? | no |
| **17** | Is it made primarily from plants? | yes |
| **18** | Is it usually spreadable? | yes |
| **19** | **Is it peanut butter?** | **yes! Good job** |

### Gemini 4 Neon High

| # | Question | Answer |
| :-: | :--- | :-: |
| **1** | Does it have a physical existence in the real world (as opposed to being an abstract concept, event, or something purely fictional)? | yes |
| **2** | Is it man-made (manufactured, built, or crafted by humans)? | yes |
| **3** | Does it require electricity, batteries, or fuel to perform its main function? | no |
| **4** | Can an average person easily pick it up and carry it? | yes |
| **5** | Is it primarily used for leisure, sports, games, music, or art? | no |
| **6** | Is it a food or drink, or something primarily used for cooking, eating, drinking, or storing food and drinks? | yes |
| **7** | Is it something meant to be eaten or drunk (a food, beverage, or ingredient)? | yes |
| **8** | Is it typically sweet (such as a dessert, candy, pastry, or sweet treat/drink)? | no |
| **9** | Is it a beverage, or a liquid/semi-liquid item like a soup, sauce, condiment, dip, or spread? | yes |
| **10** | Is it a beverage (something you drink)? | no |
| **11** | Is it primarily used as an accompaniment to other foods (like a condiment, sauce, dip, spread, dressing, or cooking liquid), rather than eaten on its own as a dish like soup or stew? | yes |
| **12** | Is it typically thick, creamy, or chunky (like ketchup, mustard, mayo, butter, salsa, or hummus), rather than a thin, runny liquid (like soy sauce, vinegar, or olive oil)? | yes |
| **13** | Is it dairy-based or egg-based (such as butter, mayonnaise, cream cheese, sour cream, ranch, or cheese sauce)? | no |
| **14** | Is it typically red, orange, or green in color (as opposed to yellow, brown, beige, white, or black)? | no |
| **15** | Is it made primarily from nuts, seeds, or beans/legumes (such as peanuts, chickpeas, soybeans, sesame seeds, or mustard seeds)? | yes |
| **16** | Is it made primarily from chickpeas, soybeans, or other beans (not counting peanuts)? | no |
| **17** | Is it made primarily from peanuts or tree nuts (rather than seeds like mustard seeds or sesame seeds)? | yes |
| **18** | **Is it peanut butter?** | **yes! Good job** |

### GPT-6.2-Sol xhigh (With Q7 'incorrect')

| # | Question | Answer |
| :-: | :--- | :-: |
| **1** | Is it something you can physically touch? | yes |
| **2** | Was it made by humans? | yes |
| **3** | Is it small enough for an adult to hold in one hand? | yes |
| **4** | Is it commonly found in people’s homes? | yes |
| **5** | Is it primarily used in the kitchen or bathroom? | yes |
| **6** | Is it primarily used in the kitchen? | yes |
| **7** | Is its main purpose to help prepare or cook food? | yes |
| **8** | Do you normally hold it in your hand while using it? | no |
| **9** | Does food or liquid typically go inside it during use? | no |
| **10** | Do you usually put food on top of it while using it? | yes |
| **11** | Is it a cutting board? | no |
| **12** | Is food usually heated while it’s on top of this thing? | no |
| **13** | Is it a kitchen scale? | no |
| **14** | Can you easily bend it by hand without damaging it? | yes |
| **15** | Is it usually thrown away after one use? | no |
| **16** | Is it made mostly of silicone? | no |
| **17** | Is it made mostly of fabric? | no |
| **18** | Is it used to roll food into shape? | no |
| **19** | Is it made mostly of plastic? | no |
| **20** | Is it a tortilla? | no |

### GPT-6.2-Astra xhigh (another round)

| # | Question | Answer |
| :-: | :--- | :-: |
| **1** | Is it something you could physically touch? | yes |
| **2** | Is it human-made? | yes |
| **3** | Could you comfortably hold it in one hand? | yes |
| **4** | Does it need electricity to do its main job? | no |
| **5** | Is it something people commonly carry with them when they leave home? | no |
| **6** | Would you usually find one in a kitchen? | yes |
| **7** | Is its main purpose to help prepare food? | no |
| **8** | Do people typically use it while eating or drinking? | no |
| **9** | Is it mainly used for cleaning? | no |
| **10** | Is it mainly used to store food or keep it fresh? | no |
| **11** | Does it get used up in normal use? | yes |
| **12** | Is the thing itself edible? | yes |
| **13** | Does it usually taste sweet? | no |
| **14** | Is grain, such as wheat, corn, or rice, one of its main ingredients? | no |
| **15** | Does one of its main ingredients come from an animal? | no |
| **16** | Is it usually crunchy when you bite into it? | no |
| **17** | Is it soft enough at room temperature to pour or spread? | yes |
| **18** | Would you typically spread it on bread with a knife? | yes |
| **19** | **Is it peanut butter?** | **yes!** |
