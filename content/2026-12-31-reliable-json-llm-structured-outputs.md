Title: Getting Reliable JSON from LLMs with Structured Outputs
Date: 2026-12-31
Category: Tutorial
Tags: GenAI, LLM, structured-outputs, JSON, Pydantic, tutorial
Slug: reliable-json-llm-structured-outputs

## Why Structured Outputs?

LLMs are great at writing text, but software needs data. A chat reply is meant for a person, who can skim past a greeting or guess what an unclear word means. A program can't. It expects the same fields, with the same names and types, every single time.

The moment you pipe a model's reply into code, small things start to matter:

- A friendly "Sure, here's your JSON!" before the object
- The JSON wrapped in a Markdown code block
- A trailing comma or a missing closing bracket
- A field renamed from `order_id` to `orderId`
- "high priority" where your code expected "high"

Any one of these can break a pipeline. Worse, it may work in ten tests and fail on the eleventh.

Structured outputs address this. You give the API a JSON Schema, and the model's output is constrained to follow it while it is being generated. Instead of asking nicely and hoping, you define exactly what you want back.

## From Hoping to Guaranteeing

There are roughly three levels of getting JSON out of a model:

- **Prompting alone** - you ask for "JSON only". It often works, but nothing enforces it.
- **JSON mode** - you get valid JSON, but not necessarily the fields you wanted.
- **Structured outputs** - the reply follows your schema, including keys, types and allowed values.

The guarantee applies to replies that finish normally. A refusal or a reply cut off by the token limit may not match the schema.

## A Practical Example

Imagine you want to turn customer messages into support tickets. Each ticket needs a short summary, a priority and an order ID if the customer mentioned one. With Python and Pydantic, you describe that shape as a class:

```python
from typing import Literal, Optional

from anthropic import Anthropic
from pydantic import BaseModel


class Ticket(BaseModel):
    summary: str
    priority: Literal["low", "medium", "high"]
    order_id: Optional[str]


client = Anthropic()

response = client.messages.parse(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    messages=[{
        "role": "user",
        "content": "My order A1029 arrived broken and I need it by Friday!",
    }],
    output_format=Ticket,
)

ticket = response.parsed_output
print(ticket)
```

The SDK turns the class into a JSON Schema, sends it with the request and parses the reply into a `Ticket` object. You work with `ticket.priority` directly, with no string cleanup. This example is kept short, so add error handling before using it in a real project.

OpenAI offers the same idea through `client.responses.parse()`, and JavaScript developers can define schemas with Zod.

## Designing Better Schemas

Your schema shapes the quality of the answers, so treat it as part of your prompt.

- **Use clear names.** `delivery_deadline` tells the model far more than `date2`.
- **Add descriptions.** Explain what counts as "high" priority instead of leaving it to guesswork.
- **Use enums for categories.** They keep values consistent and easy to filter.
- **Allow null for missing data.** If a field must be a string, the model may invent one.
- **Keep it simple.** Deeply nested schemas are harder to debug, and providers support only part of JSON Schema.

## What Can Still Go Wrong

A perfectly shaped reply can still be wrong. The model might pick the wrong priority or misread an order ID. Structured outputs solve the format problem, not the accuracy problem.

So keep a safety net:

- Handle refusals, cut-off replies and API errors
- Check business rules in your code, such as whether the order exists
- Keep a set of real, messy examples and test against it
- Send uncertain or high-impact cases to a person for review

## Where This Helps

Structured outputs are useful wherever text has to become data: pulling details from invoices or resumes, sorting emails and support requests, filling database records from free-form notes, or passing results from one step of an AI agent to the next.

## Let's Go

Pick one place in your project where you parse model text by hand and replace it with a schema. Start small, test it with difficult inputs and expand from there. You'll spend less time cleaning up replies and more time building.