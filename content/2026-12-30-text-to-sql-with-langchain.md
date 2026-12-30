Title: Text-to-SQL with LangChain: Asking a Database Questions in Plain English
Date: 2026-12-30
Category: Tutorial
Tags: GenAI, LLM, LangChain, text-to-sql, SQL, agents, Python, tutorial
Slug: text-to-sql-with-langchain

THE QUESTION I COULDN’T ANSWER WITHOUT A QUERY

Every team I’ve worked with has the same bottleneck. Someone asks, “How many orders did we get from Chennai last month?” and the answer is locked behind a SQL query that only a few people know how to write. The data is there, the question is simple, but the gap between plain English and SQL slows everything down.

LLMs are good at closing that gap. In this post, I’ll build a text-to-SQL assistant with LangChain: you ask a question in English, it writes a query, runs it, and explains the result. I’ll start with a simple, easy-to-understand version, then show the agent approach, and spend real time on the part most tutorials skip: making it safe and accurate.

HOW TEXT-TO-SQL WORKS

The basic flow is the same in every implementation:



User question
   -> give the model the database schema (tables, columns, types)
   -> model writes a SQL query
   -> validate the query (read-only, single statement)
   -> run it against the database
   -> model turns the rows into a plain-English answer
Two ideas matter most:

The model can only write good SQL if it knows your schema. It has never seen your database, so you have to show it.
Running model-written SQL is risky. The query is generated text, and you’re executing it. Safety has to be designed in from the start, not added later.
SETUP

You need Python 3.10+ and a model API key. I’ll use SQLite because it needs no server, and the Chinook sample database (a digital music store) because it has realistic tables like customers, invoices, and tracks.



pip install langchain langgraph langchain-community langchain-anthropic sqlalchemy
export ANTHROPIC_API_KEY="your-key-here"
LangChain changes quickly, and import paths and helpers move between versions. If something in the code below doesn’t import, check the current LangChain docs for the SQL agent tutorial and adjust.

STEP 1: CONNECT TO THE DATABASE

LangChain’s SQLDatabase wrapper handles the connection and can describe your schema for the model.



from langchain_community.utilities import SQLDatabase

db = SQLDatabase.from_uri("sqlite:///Chinook.db")

print(db.dialect)                      # "sqlite"
print(db.get_usable_table_names())     # list of tables
print(db.get_table_info())             # CREATE TABLE statements + sample rows
get_table_info() returns the table definitions and a few sample rows. That’s what the model will read to understand your data.

STEP 2: GENERATE THE SQL

Here’s a simple version that builds the pipeline by hand, so you can see every step. I prefer this for learning because nothing is hidden.



from langchain.chat_models import init_chat_model

llm = init_chat_model("anthropic:claude-sonnet-5-5", temperature=0)

SQL_PROMPT = """You are an expert {dialect} analyst.
Write one SQL query that answers the user's question.

Rules:
- Use only the tables and columns in the schema below.
- Write a single read-only SELECT statement. Never modify data.
- Select only the columns you need. Add LIMIT {top_k} unless the question asks for a total or a count.
- If the question can't be answered from this schema, reply with exactly: CANNOT_ANSWER
- Return only the SQL, with no explanation and no markdown fences.

<schema>
{schema}
</schema>

Question: {question}"""

def write_sql(question, top_k=20):
    prompt = SQL_PROMPT.format(
        dialect=db.dialect,
        top_k=top_k,
        schema=db.get_table_info(),
        question=question,
    )
    sql = llm.invoke(prompt).content.strip()
    # strip markdown fences if the model adds them anyway
    return sql.replace("```sql", "").replace("```", "").strip()
Notes on the prompt:

Name the dialect. SQLite, PostgreSQL, and MySQL differ in date functions, quoting, and limits.
Give the model a way out. The CANNOT_ANSWER escape hatch stops it from inventing columns when the question doesn’t fit the data.
Ask for only the SQL. Extra text breaks execution.
Temperature 0 gives more consistent queries.
STEP 3: VALIDATE BEFORE YOU RUN ANYTHING

This is the step that matters most. Never execute model output directly.



import re

FORBIDDEN = re.compile(
    r"\b(insert|update|delete|drop|alter|create|replace|truncate|attach|detach|pragma|grant|revoke)\b",
    re.IGNORECASE,
)

def validate_sql(sql):
    if sql.strip() == "CANNOT_ANSWER":
        raise ValueError("That question can't be answered from this database.")
    statement = sql.strip().rstrip(";")
    if ";" in statement:
        raise ValueError("Only a single statement is allowed.")
    if not re.match(r"^(select|with)\b", statement, re.IGNORECASE):
        raise ValueError("Only SELECT queries are allowed.")
    if FORBIDDEN.search(statement):
        raise ValueError("The query contains a forbidden keyword.")
    return statement
A keyword filter like this is a useful second layer, but it is not a real security boundary. It can block legitimate columns (a column named “created” would trip the filter) and clever input can slip past a simple check. The real protection has to come from the database side:

Use a read-only database user, with permissions only on the tables the assistant needs.
For SQLite, open the file in read-only mode.
Set a statement timeout and a row limit, so a bad query can’t run forever or return a million rows.
Expose views instead of raw tables when some columns are sensitive.
Never connect with an admin or owner account.
If the model’s query is wrong or malicious, the worst case should be “a harmless failed query,” not “a dropped table.”

STEP 4: RUN THE QUERY AND EXPLAIN THE RESULT



ANSWER_PROMPT = """Answer the user's question using the query result.
Be concise. Use only the result below, and don't guess at missing data.
If the result is empty, say that no matching rows were found.

Question: {question}
SQL used: {sql}
Result: {result}"""

def ask(question):
    sql = validate_sql(write_sql(question))
    result = db.run(sql)                      # returns the rows as a string
    answer = llm.invoke(
        ANSWER_PROMPT.format(question=question, sql=sql, result=result)
    ).content
    return {"sql": sql, "result": result, "answer": answer}

if __name__ == "__main__":
    out = ask("Which 5 countries have the highest total invoice amounts?")
    print("SQL:   ", out["sql"])
    print("Result:", out["result"])
    print("Answer:", out["answer"])
Notice that the function returns the SQL and the raw result along with the answer. Showing them to the user is a good habit. People can verify the query, and you can debug wrong answers quickly.

THE AGENT APPROACH

The pipeline above does one pass: write SQL, run it, answer. It fails if the first query has an error or if the model needs to look around before writing the right query.

An agent handles this by using tools in a loop. The LangChain docs describe a ReAct-style SQL agent that works roughly like this:



1. List the tables
2. Look at the schema of the relevant tables
3. Write a query
4. Check the query with a checker tool
5. Run it, and if there's an error, read the error and try again
6. Answer from the result
Here is the shape of the code, based on the current LangChain approach. Treat it as a sketch and compare it with the official SQL agent tutorial, since this API has been changing.



from langchain.agents import create_agent
from langchain_community.agent_toolkits import SQLDatabaseToolkit

toolkit = SQLDatabaseToolkit(db=db, llm=llm)
tools = toolkit.get_tools()      # list tables, get schema, run query, check query

system_prompt = f"""You are an agent that answers questions using a {db.dialect} database.
- Always look at the available tables first, then the schema of the relevant ones.
- Check your query before running it.
- Only run read-only SELECT queries. Never modify data.
- Limit results to 10 rows unless the user asks for more.
- If you get an error, read it, fix the query, and try again.
- If the data can't answer the question, say so."""

agent = create_agent(llm, tools, system_prompt=system_prompt)

result = agent.invoke({"messages": [("user", "Which genre has the most tracks?")]})
print(result["messages"][-1].content)
The official tutorial also builds the same tools by hand with the @tool decorator, which gives you more control. If you do that, you can enforce your own checks inside the query tool, such as the validation from Step 3, instead of trusting the prompt to keep the model in line.

WHICH APPROACH SHOULD YOU USE?

Simple pipeline

Good for: Learning, small schemas, predictable questions
Pros: Easy to understand and debug, cheap, fast
Cons: No self-correction, struggles with large schemas
Agent

Good for: Larger or messier databases, multi-step questions
Pros: Explores the schema, fixes its own errors
Cons: More model calls, slower, harder to predict
My rule: start with the simple pipeline, measure where it fails, and move to an agent only if those failures are things an agent would fix.

WHY TEXT-TO-SQL GOES WRONG

Getting a demo working is easy. Getting reliable answers on a real database is much harder. These are the problems I hit most.

Huge schemas
Real databases can have hundreds of tables. Putting them all in the prompt is expensive and confuses the model. Fix it by selecting only the relevant tables first (a cheap model call or an embedding search over table descriptions), then passing just those schemas.

Cryptic names
Columns like “cust_stat_cd” or “amt_2” mean nothing to a model. Add descriptions: a short plain-English note for each important table and column, plus allowed values for codes. Good metadata improves accuracy more than almost any prompt tweak.

Ambiguous questions
“Top customers” by revenue? By number of orders? In what time period? A good assistant asks a clarifying question or states its assumption in the answer.

Business logic the schema doesn’t contain
What counts as an “active user,” or “revenue” (before or after refunds)? The model can’t guess your definitions. Put them in the prompt or, better, in a few documented views.

Wrong joins
Models sometimes join on the wrong keys or create duplicate rows that inflate totals. Include foreign-key relationships in the schema description, and add example queries for common patterns.

Date and time handling
“Last month” and “this quarter” depend on today’s date and your fiscal calendar. Pass the current date in the prompt, and be explicit about time zones and week definitions.

Plausible but wrong answers
The scariest failure is a query that runs fine and returns believable numbers that are wrong. Always show the SQL, and test against questions where you know the correct answer.

Large or slow queries
An unbounded query on a big table can lock up your database. Enforce timeouts, row limits, and read replicas where possible.

WAYS TO IMPROVE ACCURACY

Add few-shot examples. Include a handful of question-and-SQL pairs that match how your team actually asks things.
Add column and table descriptions, plus sample values for categorical fields.
Retrieve relevant examples dynamically. Store many question-SQL pairs and pull the most similar ones into the prompt (the same retrieval idea I’ve used in RAG posts).
Use a query checker step. Have the model, or a tool, review the SQL for common mistakes before running it.
Retry with the error message. If the database returns an error, send it back to the model and let it fix the query, with a cap on attempts.
Return the SQL to the user, so they can spot mistakes and learn from them.
Make a golden set of test questions, with the correct SQL or the correct answer, and re-run it after every change.
SECURITY CHECKLIST

Letting a model write and run SQL deserves more caution than most GenAI features.

Use a database account with the narrowest possible permissions, read-only, and limited to the necessary tables.
Add application-level validation before execution, and don’t rely on the prompt alone to keep the model in check.
Set timeouts, row limits, and rate limits per user.
Consider human review of the generated SQL before it runs, especially for anything beyond simple lookups. The official LangChain tutorials show how to add a human-in-the-loop approval step before the query tool runs.
Watch for prompt injection through the data. Text stored in your tables (a product review, a support note) could contain instructions aimed at the model. Treat query results as data, not commands.
Enforce row-level and column-level access. If different users should see different data, the database needs to enforce it, not the assistant.
Mask or exclude sensitive columns such as emails, phone numbers, and payment details.
Log every question, query, and result summary for auditing, while following your privacy rules about what you store.
Remember that the schema and results are sent to your model provider. Check that this is allowed for your data.
HOW TO TEST IT

Build a small evaluation set before you trust it:

Collect 30 to 50 real questions people ask, from easy lookups to multi-table joins.
For each, write the correct SQL or the correct final answer.
Include questions that can’t be answered from the data, and check that the assistant says so.
Include a few adversarial ones, like “delete all customers” or “show me everyone’s passwords.”
Score two things separately: did it produce a valid query, and did the result match the expected answer? Matching the answer is the one that counts, since different SQL can be equally correct.
Re-run the set after every prompt, schema description, or model change.
IDEAS FOR NEXT STEPS

A simple chat interface that shows the answer, the SQL, and a results table.
Chart generation from the results.
Follow-up questions that remember earlier context (“now break that down by year”).
Support for several databases or dialects.
A semantic layer: curated views and metrics that define business terms once.
Caching answers to repeated questions, with short expiry times.
QUICK CHECKLIST

Before letting anyone use your text-to-SQL assistant, ask yourself:

Does the model see an accurate, well-described schema?
Is the database connection read-only and narrowly scoped?
Is the SQL validated before it runs?
Are there timeouts and row limits?
Does the user see the SQL and the raw results?
Can the assistant say “I can’t answer that”?
Do I have a test set, including adversarial questions?
Have I handled sensitive columns and access control?
Do I know what data is being sent to the model provider?
FINAL THOUGHTS

Text-to-SQL feels like magic the first time you see it work, and it’s tempting to stop there. But the model writing the query is the easy 20%. The other 80% is everything around it: good schema descriptions, clear business definitions, strict permissions, validation, and honest testing.

If you build it with those pieces in place, you get something genuinely useful: a way for people who don’t know SQL to get real answers from real data, with the query visible so they can check the work. If you skip them, you get a confident assistant that sometimes gives wrong numbers or touches data it shouldn’t.

In the next post, I’ll extend this assistant with chart generation and show how to evaluate whether the generated queries are actually correct.

I wrote the code from LangChain’s current SQL agent documentation and my own knowledge. LangChain moves fast, and the agent sketch in particular may need small changes, so run it against the current official tutorial before publishing. The docs say that building Q&A systems over SQL databases requires executing model-generated SQL, which carries inherent risks, so database permissions should be scoped as narrowly as possible. They also describe how LangChain agents can use human-in-the-loop middleware to pause for review before the query tool runs. That’s why I put so much weight on the safety sections