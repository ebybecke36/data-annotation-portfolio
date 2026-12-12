# Scoring Rubric

Used to score an AI tool's answer to the task "list every object in this image and count them". Each criterion is scored from 1 to 5, so the total is out of 25.

| Criterion | 1 | 3 | 5 |
|-----------|---|---|---|
| **Found the objects** | Missed most of the objects in the image | Found about half | Found nearly all |
| **Nothing made up** | Many objects that are not in the image | One or two | None |
| **Counts close to the truth** | Off by more than 50% | Off by about 30% | Within 10% |
| **Followed the list format** | Ignored the format | Partly followed | One line per object type, with a number on every line |
| **Easy to read** | Hard to follow | Understandable but uneven | Clear and tidy |

## How the "truth" was set

1. My own bounding-box annotation of the image (from the [image annotation project](../image-annotation/)) is the first reference.
2. My annotation does not cover every object in every image, so for items I did not box, I counted by eye on the image itself.
3. When an AI tool and my annotation disagreed, I zoomed in on the image and decided who was right.
4. Reflections in mirrors, and posters or screens showing objects, are not counted.

## Scoring rules I follow

- Score every criterion separately before choosing a winner.
- Check each count I can verify on the image.
- Do not reward length. A longer list is not a better list.
- Room features (floor tiles, ceiling tiles, windows) are not objects, so they do not earn credit and do not count against a tool unless they replace real counts.
- Write a short justification for every image, naming the specific difference that decided the scores.
