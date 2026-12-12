# Summary of Findings

## What I did

1. Chose 4 of my annotated images with different scenes: a street (9), an office (18), a waiting room (22) and a gym (26).
2. Gave each image to ChatGPT and Gemini (free versions, December 2026) with the same prompt, in a new chat each time.
3. Saved the exact answers in [raw-answers](raw-answers/).
4. Compared every answer with my own bounding-box annotations. Where I had not boxed an object, I counted it by eye on the image.
5. Scored each answer with the [rubric](rubric.md) and wrote a justification for each image in [evaluations](evaluations/).

## Results

| Image | ChatGPT | Gemini | Winner |
|-------|:---:|:---:|:------:|
| 9, street with a bus stop | 20 | 23 | Gemini |
| 18, office meeting | 24 | 21 | ChatGPT |
| 22, hospital waiting room | 20 | 24 | Gemini |
| 26, gym | 18 | 21 | Gemini |
| **Total (out of 100)** | **82** | **89** | **Gemini** |

## Patterns I noticed

- **Both tools are good in clear scenes.** On the street, office and waiting-room images, both tools were exact or within 1 on the number of people.
- **Crowded scenes break the counts.** In the gym, ChatGPT counted 24 people and Gemini counted 12, while I count about 15 to 18. Mirror reflections make counting harder.
- **Format.** Gemini put a number on every line in all four answers. ChatGPT gave vague amounts such as "several", "numerous" or "Multiple" in three of the four answers (images 9, 22 and 26). The prompt asked for a count of each object, so this cost it marks.
- **Extra items.** ChatGPT's lists were longer and included room features such as ceiling tiles, floor tiles and air vents. Gemini stayed closer to objects and picked up small personal items such as a watch, glasses, toys and a coat.
- **Overcounting.** Gemini counted 23 sticky notes on a whiteboard where I count about 11. ChatGPT counted 7 cars and 2 bicycles on the street where I annotated 3 and 1.

## What I learned

- A fair evaluation needs a reliable reference. My annotations were complete for people but partial for other objects, so I had to count by eye in several places. For a client, I would ask for a gold-standard set first.
- Counting is where AI tools disagree most, so counts from AI should always be checked by a human.
- Following the instruction (a number on every line) matters as much as being accurate.

## Excluded image

**Image 13** (a very crowded market street) was not scored. My annotation covers only part of the scene, so it is not a fair reference. You can see this in [previews/image-13.png](previews/image-13.png). Gemini's answer for it (48 people, 14 motorcycles, 16 tricycles) looked plausible, but I did not score it.

## Limitations

- Only 4 images, 2 tools, 1 prompt and 1 evaluator. This is a portfolio exercise, not a benchmark.
- The tools were free versions tested once in December 2026. Results may differ on other versions or on another day.
- My counts by eye are estimates, especially for the treadmills in the gym image.
- The scores are my judgment, and another evaluator might score slightly differently.

## Next steps

- Score written responses (text prompts) side by side with the same rubric method.
- Re-annotate the crowded images fully, so every image has a complete reference.
