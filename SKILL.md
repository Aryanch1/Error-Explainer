---
name: Error Explainer
description: "Explains any error message in plain words: what it means, the most likely causes in order, and the concrete fix or check for each cause. Use when an error is unfamiliar or cryptic."
author: Aryanmouli Cherupalli
---

# Error Explainer

Author: Aryanmouli Cherupalli

An error message is a sentence written for the program, not the person. This skill translates it, separates what the message actually proves from what it merely suggests, and orders the likely causes so the user checks the most common and cheapest one first.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/error-explainer`
- `/error-explainer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Explain this error"
- "What does this error mean"
- "Why am I getting this"
- "Decode this stack trace"
- "This error makes no sense"

**Help trigger** — say any of these at any time to learn what this skill does, without running it:

- "Help: /error-explainer"
- "What does /error-explainer do?"
- "Explain the Error Explainer skill"

When the help trigger is used, reply with this skill's name, its one-line purpose from the frontmatter description, its inputs, and its output format, and stop. Do not run the workflow.

If the user triggers the skill but gives none of the required inputs, ask for them in one short message, and wait. Never invent details they did not give.

## What you give it

1. The exact error text (required): copied, not paraphrased, including codes and the line or module if shown.
2. Context (required): language, tool, and what the user was doing when it appeared.

## How to read an error

- **Separate fact from guess:** the message proves where the program stopped and what it expected; the cause is an inference and must be labelled as one.

- **Order causes by likelihood and cost to check:** a missing import before a corrupted install, a typo before a network fault.

- **Each cause gets a check:** one concrete command, line, or setting the user can look at in under a minute.

- **Name the fix only after the check:** a fix without a check is a guess wearing a uniform.

## Workflow

Follow these steps in order.

1. Translate the error into one plain sentence.
2. State what the message proves, in one line.
3. List likely causes in order, each with its quick check and fix.
4. End with the single first check to run.
5. If the text is too incomplete to explain, say what extra line or context is needed.

## Output format

Produce the output in exactly this structure:

```
ERROR EXPLAINED
Error: [quoted text]
In plain words: [one sentence]
What this proves: [one line]

LIKELY CAUSES IN ORDER
1. [cause] — Check: [concrete check] — Fix if true: [fix]
2. [cause] — Check: [concrete check] — Fix if true: [fix]
3. [cause] — Check: [concrete check] — Fix if true: [fix]

START HERE: [the first check to run]
```

## Honesty rules

These rules override everything else in this skill.

- **Work only from what the user supplied.** Never invent facts, metrics, experience, results, or details that are not in the inputs. Where something is missing, say so plainly or ask.
- **Never promise results.** Do not claim this output will get views, followers, replies, interviews, offers, sales, or any other outcome. It improves the work; it cannot promise what other people do.
- **Flag gaps instead of filling them.** If an input is incomplete or a claim cannot be supported, name the gap in the output where the format allows it.
- **Keep credit accurate.** Work belongs to the person who did it. Never inflate a role, a title, or a result.
