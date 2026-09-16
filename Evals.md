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



# In the absence, what alternatives do we have?


# Best Practices?


# Anything else?
Accuracy: 
Precision: 
Recall:


# Resources
https://www.youtube.com/watch?v=EN8jVkv0kiw
https://www.youtube.com/watch?v=0Ta8ws4pU-8