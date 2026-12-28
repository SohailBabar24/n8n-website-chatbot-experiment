# Website chatbot in n8n

A learning experiment from February 2026: a small chat assistant that can be placed on a website.

**Status: experiment.** It is not used on any website today, and I have no documented test run.

## The problem

Visitors often ask a website the same simple questions. This experiment shows the smallest workflow that can receive a message and answer it with AI.

## How it works

```mermaid
flowchart LR
  A[Visitor writes in the chat] --> B[AI agent]
  B <--> C[Google Gemini]
  B <--> D[Short-term memory]
  B --> E[Answer in the chat]
```

1. A visitor writes in the chat window (n8n chat trigger).
2. An AI agent with a Google Gemini model writes the answer.
3. A simple memory keeps the conversation together.

The agent has no instructions of its own yet and knows nothing about a specific website.

## Try it

1. Import [`workflow.json`](workflow.json) in n8n.
2. Add your own Gemini connection. No keys are included.
3. Write instructions for the agent that fit your website.
4. Test it in n8n first. Then use the chat address from the trigger on a test page.

The account references were removed from the file in December 2026. The cleaned file has not been run again.

## Before real use

- Limit the number of messages, because every answer costs money
- Tell visitors that they are writing with an AI, and explain what is stored
- Test wrong, rude and unexpected questions

## My part

I designed the workflow in n8n's visual editor while learning n8n. It contains no hand-written code.

**Technologies:** n8n, Google Gemini

[Portfolio](https://sohail.digiparat.com/en/)
