# Model Comparison: Gemini vs Groq

A small experiment for the AI Engineering Bootcamp (Module 1, LLM APIs).
I asked the same 5 questions to two models and compared accuracy, speed and token usage.

## Topic
Video editing and cinematography basics (a topic I know well from my own work).
No personal data was used in any question.

## Models and settings
| Provider | Model | Temperature |
|----------|-------|-------------|
| Gemini | `gemini-3.8-flash` | 0.2 |
| Groq | `openai/gpt-oss-20b` | 0.2 |

## Test questions
1. What is the difference between aperture, shutter speed and ISO, and how does each affect a video shot?
2. What does the 180-degree shutter rule mean, and why is it used in filmmaking?
3. What is a LUT in color grading and how is it different from a preset?
4. Explain the difference between a cut, a dissolve and a match cut in editing.
5. What is the difference between a 16:9 and a 9:16 aspect ratio, and which platforms use each?

## How to run
1. `python -m venv .venv` and activate it (Windows: `.venv\Scripts\activate`)
2. `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and add your own `GEMINI_API_KEY` and `GROQ_API_KEY`
4. Open `04_assignment_model_comparison.ipynb`, select the `.venv` kernel and run all cells
5. The notebook writes `results.csv` (answer, tokens in, tokens out, latency, rating)

`.env` is in `.gitignore` and is never committed.

## Results

| Model | Correct | Partly correct | Wrong | Avg latency (s) | Avg tokens out |
|-------|---------|----------------|-------|-----------------|----------------|
| Gemini | 5 | 0 | 0 | 15.54 | 880 |
| Groq | 2 | 2 | 1 | 2.06 | 1544 |

### Why I rated the answers this way
| Q | Gemini | Groq |
|---|--------|------|
| 1. Exposure triangle | **correct**: clear, includes the 180-degree rule and why ND filters matter | **partly correct**: content is mostly right, but the answer was cut off at 2048 tokens and it wrongly says that breaking the shutter rule gives a "slow-motion" feel |
| 2. 180-degree shutter rule | **correct**: shutter = 1/(2 x fps), origin of the name, what happens if you break it | **wrong**: it explained the 180-degree *axis / continuity* rule (camera position), not the shutter rule I asked about |
| 3. LUT vs preset | **correct**: clear "fixed formula vs saved sliders" explanation | **correct**: good detail on 1D/3D LUTs and workflows |
| 4. Cut, dissolve, match cut | **correct**: accurate, with famous examples (2001, Lawrence of Arabia) | **correct**: definitions are right, examples are weaker |
| 5. 16:9 vs 9:16 | **correct**: accurate platform lists | **partly correct**: right idea, but wrong or confusing platform details (e.g. Twitter Spaces/Moments as 9:16, "TikTok Shorts (YouTube)") |

## Which model would I choose, and why?

For this topic I would choose **Gemini**.

- **Accuracy:** Gemini got all 5 answers right. Groq got 2 right, 2 partly right and 1 wrong. The wrong answer was a real mix-up between two different "180-degree rules", which would mislead a beginner.
- **Speed:** Groq is much faster (about 2 seconds vs about 15 seconds per answer), so I would pick Groq when speed matters more than perfect accuracy, for example in a quick chat or draft.
- **Tokens:** Groq used more output tokens on average (1544 vs 880). Its first answer hit the 2048 token limit and was cut off. This is probably because `gpt-oss` is a reasoning model, so part of its output tokens is thinking, and the answers were also very long.
- **Conclusion:** My questions need accurate, specific answers, so correctness matters more than speed. Gemini wins for this use. With only 5 questions this is a small test, so I will re-run it on a bigger question set later.
