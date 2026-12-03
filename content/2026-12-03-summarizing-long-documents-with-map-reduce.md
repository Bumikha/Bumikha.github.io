Title: Summarizing Long Documents with Map-Reduce Chains
Date: 2026-12-03
Category: Tutorial
Tags: GenAI, LLM, summarization, map-reduce, Python, long-context, chains, tutorial
Slug: summarizing-long-documents-with-map-reduce

## The 200-Page PDF Problem

A while ago I was handed a 200-page report and asked for a one-page summary by the next morning. I pasted the first few chapters into an LLM, got a decent summary, and then hit a wall. The document didn't fit in the prompt, and when I tried splitting it manually, the summaries of different parts contradicted each other in tone and focus.

This is a classic problem in GenAI apps: documents are longer than you can (or should) send in one request. The most common solution is the **map-reduce** pattern, borrowed from data processing. In this post, I'll explain how it works, build it in Python, and share the pitfalls I ran into.

## Why Long Documents Are Hard

Even though modern models have large context windows, "just paste everything" has real downsides:

- **Context limits.** Books, legal contracts, and research collections can still exceed the window.
- **Cost and latency.** Sending 100k+ tokens on every request is slow and expensive.
- **Lost in the middle.** Models often pay less attention to details buried deep in very long inputs, so important points get missed.
- **Hard to verify.** When one giant call produces a summary, it's difficult to trace which part of the source supported which claim.
- **No parallelism.** One huge request can't be split across workers.

Map-reduce addresses these by breaking the work into small, independent pieces and then combining the results.

## The Core Idea

Ma