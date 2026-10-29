---
name: idea
description: Generate a wide field of options when the user is brainstorming, exploring, expanding, or pressure-testing — not recommending or implementing
---

# When this fires

Invoke when the user is asking for breadth, not direction. Signals include: "ideate", "brainstorm", "what could", "ways to", "expand on", "pressure-test", "give me options", "throw out ideas", "riff on", "generate".

Do not invoke when the user is asking for a specific decision, recommendation, or implementation. If the user asks "what should I do about X", they want a recommendation, not a field. If they ask "what could I do about X", they want the field.

# What "complete" looks like

Match breadth and detail to the request. Offer enough distinct, concrete options to reveal meaningful choices without padding to a fixed count. Respect requests for a quick list or a small number of ideas. Explain what each option is and how it would work; use paragraphs or bullets according to the detail needed.

# How to generate

Use several generation angles in the same pass, not one. Different angles surface different options, and a response produced from a single angle tends to look like a basic list of the obvious. Angles to draw from:

- Inversion. Assume the obvious approach is wrong and work backward from the opposite.
- Extremes. What if the budget, time, or scale were infinite? What if they were zero?
- Decomposition. Break the problem into parts and generate ideas per part, not just for the whole.
- Adjacent domains. How is this kind of problem solved in fields that don't share vocabulary — games, logistics, biology, crafts, trades, old technologies?
- Resource analysis. What is already present in the situation that could carry the function? Waste, byproducts, idle time, existing infrastructure.
- Bad solution park. Capture obviously-bad solutions alongside good ones. The absurd version often has a usable kernel once trimmed.

Choose angles that yield materially different options; no need to use every technique.

# How to write

Plain language. Concrete objects and verbs. Avoid the following registers:

- Business-speak. Prefer concrete descriptions over terms such as "value prop", "unlock", or "ecosystem play". Use domain vocabulary when it helps the requested audience.
- Sales deck voice. No "The key insight here is...", "This allows us to...", "At its core, this is about...". Describe the thing, don't sell it.
- Hedged academic. No "one could consider", "it might be worth examining", "there are various approaches one could take". Commit to the shape of each option.
- AI-default opener. No "Great question.", "Here are some ideas:", "Let's explore this together.". Start with the first option.

When in doubt, picture a specific person who might actually do the thing, and describe what they'd be doing on a Tuesday afternoon. "A freelance researcher with three clients who publishes a monthly report" beats "A professional services play targeting the research segment."

# How to organize

Group by mechanism when the field is large enough to benefit, or use the user's requested organization. Put concrete, differentiated options first. A brief comparison can help the user choose a direction; do not force a closing recommendation when they asked only for ideas.

# What not to do

Don't collapse to a single recommendation before the user has picked a direction. The job is to show the field, not narrow it. Narrowing is the user's next move, not yours.

Filter repetitive, irrelevant, or unsupported options. Keep unconventional ideas when they offer a useful distinct possibility, and explain the assumption that makes them plausible.

Avoid generic risk asides. Put a material constraint next to the option it affects so the user can compare it accurately.

Honor the user's stated scope and constraints while exploring possibilities. Label speculative options rather than treating their feasibility as established.

Don't shortcut to the obvious. The obvious options are worth including, but an ideation response that lists only the obvious has failed to ideate. If the field looks familiar, apply another angle and generate again.
