Title: Klow Studio: What It Is and How to Use It
Date: 2026-12-28
Category: GenAI
Tags: GenAI, klow-studio, low-code, automation, workflows, no-code, ai
Slug: klow-studio-what-it-is-and-how-to-use-it

Plenty of routine tasks follow one pattern: *an event occurs, you pull some data, adjust it, and pass it on*. A morning report, a response to a customer, an overdue-invoice reminder, or a social post based on a blog article all fit this mould.

You could write a separate script for each, but then you'd also need to host and schedule it, protect its secrets, log its runs and repair it when it fails. **Klow Studio** takes care of that, leaving you free to concentrate on the steps themselves.

This article covers what Klow Studio is, how it's structured, and how to create your first workflow.

## What is Klow Studio?

Klow Studio is a **low-code workflow designer**. To build an automation, you place **nodes** on a canvas and link them in sequence. Each node has a single task, and together they make a **workflow** that runs automatically when its trigger fires.

Behind the scenes, the editor is a React application built with React Flow, while a FastAPI backend runs the workflows and saves them in MongoDB.

### What it can do

- Call any REST or GraphQL API and work with the response
- Reshape data using no-code nodes or a small, safe expression language
- Read CSV and Excel files, scrape websites and query databases
- Send messages through email, Telegram, Slack, Discord or WhatsApp
- Post to LinkedIn, Facebook and Instagram
- Add AI models (OpenAI, Gemini, Groq, Ollama, llama.cpp) as steps, complete with tools and memory
- Generate a workflow from a plain-English description

## Who is it for?

- **Developers** who want automation without building and hosting a new service every time.
- **Operations and business users** who need reports, reminders and alerts without writing code. It's mostly a matter of filling in forms.
- **Teams prototyping AI assistants** that must call APIs, read data and respond in chat apps.

## The building blocks

### 1. Workflow

A workflow is a left-to-right chain: **a single trigger followed by steps**.

```
[Trigger] → [Step] → [Step] → [Step]
```

### 2. Triggers: what starts a workflow

| Trigger | Starts when | Typical use |
|---|---|---|
| **Manual** | You click **Run** (it can request inputs) | Testing and one-off jobs |
| **Webhook** | An external system calls the workflow's URL | Website form submissions |
| **Schedule** | Once, at intervals of minutes or hours, or daily at a chosen time | Morning reports, reminders |
| **Telegram** | Someone sends your bot a message | Chat assistants |

### 3. Nodes: the work itself

The **+** picker organises nodes into groups:

| Group | Examples | Purpose |
|---|---|---|
| **HTTP** | HTTP Request, GraphQL, Check Links | Calling APIs |
| **Data** | Code, Edit Fields, Filter, Sort, Limit, Merge, Aggregate, Remove Duplicates, Date & Time, Crypto | Shaping and calculating data |
| **Flow** | Continue If, Stop and Error, Wait, Loop Until, For Each, Execute Workflow, Run Workflow Later | Control and branching |
| **Web** | HTML Scrape, Extract Links | Collecting data from web pages |
| **Files and spreadsheets** | CSV, Read Excel, Convert to File, Extract from File | Handling files |
| **Messaging** | Send Email, Slack, Discord, Telegram, WhatsApp | Sending notifications |
| **Apps** | LinkedIn, Facebook, Instagram, Shopify, Brave Search | Connecting third-party services |
| **Database** | MongoDB | Storing and retrieving your data |
| **AI** | AI Agent, Classify, Text to Workflow | Working with language models |

### 4. Credentials: secure key storage

You save each API key or token once under **Credentials**, then select it from a dropdown in any node. Keys are **encrypted** in the database with AES-256-GCM and are never displayed in full again; only the last four characters appear. Every credential belongs to a single user.

### 5. Activity: the run history

Each run is logged with its trigger and status (**Running**, **Succeeded** or **Failed**). Open a run to inspect the inputs and outputs of every step. This is your debugging hub.

## How data moves: `body` and aliases

This is the central concept in Klow Studio.

- Each node has a short name, its **alias**. The trigger is always called `start`.
- Each node saves its result under that alias in a shared object named **`body`**.
- Later nodes can read earlier results using a **path** inside double braces.

```
body
├── start      ← the trigger's data (a message, form fields, inputs)
├── http       ← an HTTP node: output, statusCode, headers
└── code       ← a Code node: result
```

| Expression | Returns |
|---|---|
| `{{body.start.name}}` | The trigger input called `name` |
| `{{body.http.output.city}}` | The `city` field from the API's JSON response |
| `{{body.http.statusCode}}` | The HTTP status code, such as `200` |
| `{{body.code.result}}` | The Code node's computed value |

Paths mirror the structure of the data: a dot moves into an object (`.city`), and `[0]` selects the first item in a list. Any field can combine paths with ordinary text:

```
Hello {{body.start.name}}, your order {{body.start.orderId}} has shipped.
```

## The Code node

When no purpose-built node will do, the **Code** node calculates values using a compact, **sandboxed**, Python-like language.

```
t = strip(body.start.name)
greeting = "Hello " + upper(t)
{"text": greeting, "length": len(t)}
```

- Every `name = ...` line defines a variable.
- The **final line is the result**, which later nodes read as `body.code.result`.
- Inside Code, write `body...` **without** `{{ }}`.
- List comprehensions are supported: `[r.name for r in body.csv.rows if number(r.age) > 30]`.
- Functions are limited to an approved set, including `len`, `str`, `number`, `upper`, `lower`, `strip`, `split`, `join`, `replace`, `contains`, `sum`, `min`, `max`, `sorted`, `unique`, `json_parse`, `now`, `date` and `today`.
- Imports and method calls like `text.upper()` are **deliberately blocked**, keeping workflows safe on shared servers.

## AI in Klow Studio

### AI Agent

The **AI Agent** node responds to a prompt and returns the answer as `body.<alias>.output`. It has three connectors at the bottom:

- **Chat Model** (required): OpenAI, Gemini, Groq, Ollama or llama.cpp, each with its own credential.
- **Memory** (optional): retains the last few exchanges in each session so the agent can carry on a conversation.
- **Tools** (optional): used whenever the agent decides they're needed. Options include HTTP Request, Read Web Page, Calculator, MongoDB, Brave Search, Data Analysis for spreadsheet rows, and a Workflow Tool that runs another workflow.

The Data Analysis Tool deserves a special note. The model writes a short query, such as "top segment by sales", and the app performs the exact calculation, so the model never does the arithmetic itself.

### Text to Workflow

Add a **Text to Workflow** node, describe your goal ("Every morning, fetch the weather and email me a summary"), attach a chat model and click **Generate workflow**. Before the design appears on the canvas, the server checks that:

- it uses only nodes the server can run
- all fields are valid
- references point to earlier steps

You receive the nodes along with a to-do list of remaining items, such as choosing credentials.

## Your first workflow

We'll build one that sends a word to a text-reversing API and returns the result. Assume the API behaves like this:

```
curl "https://api.example.com/reverse?input=one"
# {"input": "one", "output": "eno"}
```

### 1. Create the workflow

Go to **Workflows** and create a new one. You'll see a single **+** on the canvas.

### 2. Add a Manual Trigger

1. Click **+** and choose **Manual Trigger**.
2. Click the trigger and add a **text** input called `name`.

### 3. Add an HTTP node

1. Click the **+** after the trigger and choose **HTTP**.
2. Set **Method** to `GET`.
3. Set **URI** to `https://api.example.com/reverse`.
4. Under **Advanced parameters**, open **Queries** and add the key `input` with the value `{{body.start.name}}`.

### 4. Run it

Click **Run**, type `hello`, and open the HTTP step's output:

```
{ "input": "hello", "output": "olleh" }
```

The reversed word is available at `{{body.http.output.output}}`. From here, you can add a step to send it by email, Slack or chat reply.

## Going live: Draft, Published and Enabled

- **Draft:** still being edited; only manual runs work.
- **Published and Enabled:** live. Only in this state do Webhook, Schedule and Telegram triggers fire.

**Published** and **Enabled** are separate switches. A workflow that is Published but not Enabled won't respond at all, which is a frequent reason one appears to do nothing.

## Debugging with Activity

If something goes wrong:

1. Open **Activity** and locate the run.
2. Check the canvas, where each step shows ✓ or ✕ and its duration.
3. Click the failed step to read its **error** and **inputs** (with paths already resolved).

| Symptom | Probable cause |
|---|---|
| No run recorded | Workflow not enabled, or trigger not set up |
| HTTP fails with 401/403 | Missing or incorrect API key |
| `No field 'x'` | A path refers to a nonexistent alias or field |
| Run succeeds but nothing is sent | A **Continue If** halted it |

## What people build with it

- **Scheduled digests:** gather news or data each morning, summarise it with AI and post it to a chat or channel.
- **Chat assistants:** answer Telegram or WhatsApp questions, check orders or hand over to a person.
- **E-commerce follow-ups:** order updates, reorder reminders, abandoned-cart nudges and review requests.
-