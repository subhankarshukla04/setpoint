# Setpoint

A training and food app I built for myself for a 12-week cut in summer 2026. It runs on my laptop and I open it on my phone over the same WiFi.

I built it because my elbow kept flaring up, and the fitness apps I tried gave me the same plan either way. I wanted to say "my elbow hurts today" and have the whole week change around it.

This is the first version and I've stopped working on it. The app I use now is [Notch](https://notchlog-app.vercel.app), which is a simpler gym log. I've left this one up mainly for the injury part.

## What it does

- Changes the plan around an injury. Turn on elbow, shoulder, lower back, knee or wrist and it goes through every exercise in the week, then drops it, swaps it, makes it lighter or adds a form note. Turn it off and the plan goes back.
- Shows today's workout with a warm-up made for that day, or rehab exercises if an injury is on.
- Sets calories and protein for the day. There are three phases over the 12 weeks, with more food on training days than on rest days.
- Logs sets, meals, body weight and how rested you feel. If the phone loses the connection it keeps the entries and sends them later.
- Finds the best few hours in the next week to go cycling, from the weather forecast.
- Answers questions from 28 short articles on training, food, recovery and injuries, and says which article each answer came from.

## How the injury part works

An exercise isn't matched to an injury by its name. Each one gets tagged with the kind of movement it is, like heavy grip or deep knee bend, and there are 25 of these tags. Each injury has a list of the tags that make it worse and how badly.

So with a sore elbow, a tricep extension gets swapped and a bicep curl stays, because the curl doesn't load the same spot. If two injuries are on, the stricter answer wins.

All of this is in [`programme.py`](services/knowledge-service/app/programme.py).

## Run it

You need Python 3, Node and npm. The scripts were written on a Mac.

```bash
git clone https://github.com/subhankarshukla04/setpoint.git
cd setpoint
bash infra/scripts/dev-bootstrap.sh    # first time only
bash infra/scripts/dev-up.sh
curl -X POST http://localhost:8003/reindex    # first time only, loads the articles (and downloads a small language model)
```

Then open http://localhost:3001. The start script also prints an address for your phone, which has to be on the same WiFi. To stop it, run `bash infra/scripts/dev-down.sh`.

The question-and-answer part needs an [OpenRouter](https://openrouter.ai/keys) key. Put it in `.env` as `OPENROUTER_API_KEY` and restart. Everything else works without one.

## Before you use it

- The plan is mine. The dates (4 May to 26 July 2026), exercises, calories and weather location are written into the code, so you'd change them in `programme.py` and `weather.py`. My height and weight are in the prompt in `main.py`.
- There is no login. Anyone on the same WiFi can open it, so don't put it on the internet.
- There are no automated tests.
- It isn't medical advice. The injury rules point to sources listed in `research/citations.json`, but all 283 entries there are still marked to be verified, so don't treat them as checked references.

## Where things are

| Folder | What's in it |
|---|---|
| `apps/web` | The screens, in Next.js. Separate layouts for phone and laptop. |
| `services/knowledge-service` | The Python server (FastAPI): plan, injury rules, logging, weather and answers. |
| `research/wiki` | The 28 articles, in four folders. |
| `infra/scripts` | Set up, start and stop. |

Your data stays in SQLite files on the laptop. The weather request goes out, and if you use the answer feature so does your question, along with today's logs and your weight.
