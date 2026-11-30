Title: From Notebook to Deployed App: Shipping a GenAI Project
Date: 2026-12-01
Category: Engineering
Tags: GenAI, LLM, deployment, FastAPI, Docker, production, MLOps, best-practices
Slug: from-notebook-to-deployed-app

## The Notebook That Worked (Only on My Laptop)

Every GenAI project I've built started the same way: a Jupyter notebook, a few cells, an API key pasted somewhere it shouldn't be, and a result that made me think, "This is amazing, let's ship it."

Then reality showed up. The notebook depended on cells run in a specific order. The API key was hardcoded. The vector index lived in a folder on my desktop. Nobody else could run it, and one failed API call crashed the whole thing.

Getting from "it works in my notebook" to "other people can use it" is a different skill from building the prototype. This post walks through the path I follow now, step by step, with a focus on what actually matters for GenAI apps.

## The Big Picture

Here's the journey in one view:

```
Notebook prototype
   -> clean up and extract the logic into modules
   -> move config and secrets out of the code
   -> wrap the logic in an API (and maybe a simple UI)
   -> add validation, error handling, and limits
   -> add tests and an evaluation set
   -> containerize
   -> deploy
   -> monitor, then iterate
```

You don't need to do everything on day one. But knowing the full path helps you avoid painting yourself into a corner.

## Step 1: Decide What "Shipping" Means

Before touching code, define the target. The right level of effort differs a lot:

- **Just for me:** A clean script or notebook may be enough.
- **A demo for friends or a portfolio:** A simple hosted app with basic limits.
- **Real users with real data:** Authentication, privacy, monitoring, testing, and a plan for failures.

Also decide what you'll measure. For example: response quality on a test set, latency, cost per request, and error rate. Without a definition of "good enough," you'll keep polishing forever.

## Step 2: Clean Up the Notebook

Notebooks are great for exploring and terrible for running in production. Start by auditing yours:

- **Hidden state.** Does it only work if cells run in a specific order? Restart the kernel and "Run All" to find out.
- **Hardcoded values.** API keys, file paths, model names, and thresholds scattered across cells.
- **Debug leftovers.** Print statements, dead experiments, and commented-out code.
- **Unclear boundaries.** Data loading,