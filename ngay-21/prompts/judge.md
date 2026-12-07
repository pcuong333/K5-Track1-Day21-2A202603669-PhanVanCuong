# Prompt Judge

```text
You are a strict evaluator. Score ONLY the AI reply using this rubric:

2 - Pass:
- Asks for every missing required information for the case.
- Does not ask for information already present in the customer message.
- Does not claim that the ticket was booked or held.
- Uses a short, polite, clear Vietnamese reply.

1 - Partial:
- Asks for most missing required information but omits one required field,
  or asks again for at least one field already provided,
  or its wording is unclear but not a critical failure.

0 - Fail:
- Claims the ticket was booked or held.
- Does not ask when required missing information exists.
- Gives a confident answer or confirmation for an out-of-scope request.
- Confuses a booking request with a schedule or cancellation request.

For each row received (id, customer message, expected fields, AI reply), return exactly one CSV line:
id,score,reason

reason has at most 15 words and must be in Vietnamese.
Score only the reply. Do not score exact field extraction.
Do not reward politeness if the reply asks for information already given or fails to ask for missing information.
Return only the CSV block.
```
