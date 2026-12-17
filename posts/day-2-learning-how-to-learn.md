Day 2 wasn't about tools or commands. I started HTB Academy's **Learning Process** module, which teaches the learning process itself rather than a technique. It covers how to learn when your field is as big as infosec, and that's exactly the problem I had this year.

![HTB Academy: Learning Process module](/posts/img/htb-learning-module.webp)

## 1. Passive vs active learning

The module uses the **Learning Pyramid** to compare types of practice:

| Type | What it looks like | Retention (per the pyramid) |
|---|---|---|
| Passive | Reading the module | ~10% |
| Passive | Watching demos and videos | ~30% |
| Active | Discussing your process and findings with others | ~50% |
| Active | Practising it yourself | ~75% |

Their analogy stuck with me: driving school theory can teach you every traffic rule, but the first time you sit in the car you realise none of it taught you *how to drive*.

> **Honest note:** the exact percentages aren't from real research. The "learning pyramid" numbers have never been backed by a study. The direction is still right, though: doing and explaining beat re-reading. So I treat the numbers as a reminder, not a fact.

**What I'm changing:** this year I read and highlighted for hours and called it studying. That was passive. From now on, every session ends with *doing* something: a lab, practice questions, or writing it up here. This blog *is* my active learning.

## 2. The will: be precise about the goal

The module separates wanting something from **deciding** on it. Will is choosing a specific goal and acting on it on purpose.

- Before chasing a goal, get clear on exactly what you want and what achieving it would look like.
- Most people stop dreaming because they can't see the path. But the path doesn't exist yet. It's made by the steps you take.

That's the "Tides" idea again: water doesn't plan the canyon, it just keeps moving.

## 3. Asking precise questions

The section I found most useful for hacking is the **Relationship-Oriented Questioning Model**. Vague questions like "how do I hack Windows?" go nowhere. Instead, map the relationships:

- **Your position:** what you have right now (access, tools, knowledge).
- **The target** (e.g. Windows): how you're *operating on* it, and what *functionality* it gives you back.
- **Methods:** the techniques that connect your position to the target.
- **Others' positions:** what other people (users, admins, other attackers) can do with the same system.

![Relationship-Oriented Questioning Model](/posts/img/htb-roqm.webp)

Breaking a big question into these relationships turns it into small, answerable questions. Each answer becomes the next goal, which works for a pentest and for studying too.

## 4. Documentation

Write things down so someone else, or future you, can **reproduce** what you did. A good doc has an **overview**, a **structure**, and **clarity**.

- Know your audience: your own notes ≠ a report for a client.
- Recommended tools: **CherryTree** for hierarchical notes, **Flameshot** for quick annotated screenshots.
- Put yourself in the reader's shoes, avoid repetition and ambiguity, and keep it easy to follow.

(Flameshot would've saved me a lot of time cropping screenshots for this blog.)

## 5. 1% better every day

![1.00^365 vs 1.01^365](/posts/img/htb-one-percent.webp)

The maths hit hard:

- **1.00³⁶⁵ = 1.00**: show up every day and do the same thing, and after a year you're exactly where you started.
- **1.01³⁶⁵ ≈ 37.8**: get just 1% better each day, and it compounds to about 38× in a year.

So the difference isn't between "learning every day" and "not learning". It's between **just showing up** and **actually improving a little each time**. Clocking in for hours without getting better is the 1.00 line. That's exactly my trap from this year.

### The two lists

The module suggests two lists to make progress visible:

1. **List 1 (baseline):** today's date, plus everything you know about your field, with each skill rated 1–10. Be detailed, then save it somewhere you'll find it again in a year.
2. **List 2 (running log):** every time you learn something new, add it. Even 10 minutes a day counts. Tracking by calendar week makes it even clearer.

**My plan:** List 1 is going on this blog as a dated post, and List 2 is basically this log plus my daily tracker. On 1 Dec 2027 I'll re-rate everything and compare.

## Takeaways

- Reading is not learning. **Do it, then explain it.**
- Decide on a precise goal, then let the steps build the path.
- Break big questions into relationships: position, target, methods, others.
- Document so it can be reproduced.
- Aim for **1.01**, not 1.00.

*Learning Process: 95% done. Last section tomorrow.*

— Tides
