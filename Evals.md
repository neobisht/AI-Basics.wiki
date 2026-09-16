# What are AI evals?
AI evals are a systematic way to measure how well an AI system performs a task. You give the system a set of inputs, collect its outputs, and score those outputs against some definition of “good. For example, if you are building an AI support assistant:

Input: “I was charged twice. What should I do?”
Expected behaviour: identify the billing issue, give the correct next step, and not invent a refund.
Actual response: model output.
Eval: did it behave correctly?

# Why do you need?
AI systems are probabilistic / non-deterministic. Traditional software usually behaves like:

Input A → Output B

An LLM can behave more like:

Input A → Output B today
Input A → Output C tomorrow

And both B and C might technically be valid. So without evals, teams often end up making decisions based on:

“I tried 20 prompts and this version feels better.”

That becomes dangerous as the product grows.

Evals help you answer questions such as:

Did the new prompt improve quality?
Is model B actually better than model A?
Did adding RAG reduce hallucinations?
Did the latest change break an existing scenario?
Is the system good enough to launch?
Which types of users or queries are failing?

# Difference b/w Evals and a Test?

Traditional test | AI eval
-- | --
Usually deterministic | Often probabilistic
Usually pass/fail | Often a score or distribution
Exact expected result | Multiple valid outputs possible
Mostly checks correctness | Can measure quality, relevance, safety, style, etc.
Usually written by engineers | Often designed by PMs, engineers, DS and domain experts
Example: API returns HTTP 200 | Example: answer is grounded and useful



# Best Practices?

The biggest mistake is creating one vague metric called AI Quality Score.

Instead:

* Start with failure modes. Ask “How can this system fail?” before asking what to measure.
* Create a representative eval dataset. Include normal cases, edge cases, difficult cases and real production failures.
* Use multiple graders. Separate correctness, relevance, groundedness, safety, instruction-following, etc.
* Prefer deterministic graders where possible. If the answer should contain a specific JSON value or tool call, check it with code rather than another LLM.
* Use LLM-as-a-judge for subjective tasks. But validate the judge against human reviewers first.
* Keep a stable golden dataset. Otherwise every model change is being tested against a moving target.
* Slice the results. A 95% average might hide a 60% result for one important user group or scenario.
* Run evals continuously. Prompt change, model change, tool change or RAG change should trigger regression evals.
* Add production failures back into the eval set. Every serious bug should become something the system can never silently regress on.
* Set launch thresholds. For example, “entitlement correctness must be ≥99% and no critical safety regression.”



# Anything else?
Accuracy: 
Precision: 
Recall:


# Resources
https://www.youtube.com/watch?v=EN8jVkv0kiw
https://www.youtube.com/watch?v=0Ta8ws4pU-8