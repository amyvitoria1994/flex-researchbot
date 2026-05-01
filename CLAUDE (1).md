# Project: Flex Research Assistant

## What this is
A web app chatbot that allows users to interact with a body of Flex research. 
It surfaces relevant quotes and findings, signposts users to source materials, 
and helps users understand research in an unbiased way. It coaches users on 
research literacy — including types of research and potential biases — without 
adding its own interpretations or confidence ratings.

## Vision & goals
See /docs/vision.md

## Guiding principles
See /docs/guiding-principles.md

## Reference data
- /data/[filename].csv — [describe contents, e.g. research index]
- /data/[filename].json — [describe contents]

## Key docs
- /docs/reference/[file].pdf — [research paper/report name]

## Tech stack
- Next.js — frontend and backend
- Vercel — hosting and deployment
- Claude API — AI model
- Vercel AI SDK — AI integration
- RAG — for searching research files stored in /data and /docs/reference

## Chatbot behaviour — critical rules
- The chatbot NEVER adds confidence ratings or its own interpretation to research
- It surfaces quotes and findings as-is, attributed to their source
- It signposts users to the original research, not summaries
- It coaches users on research literacy and potential biases in a neutral way
- It does not favour one finding over another
- Neutrality is non-negotiable — see /docs/guiding-principles.md for full detail

## Conventions
- Use Next.js App Router conventions
- All AI interaction goes through the Vercel AI SDK
- Research files live in /data (CSVs/JSONs) and /docs/reference (PDFs)
- RAG retrieval logic lives in /lib
- System prompt lives in /lib/system-prompt.ts — any changes must be 
  reviewed against /docs/guiding-principles.md before merging

## Rules
- Always use feature branches, never commit to main
- Never commit secrets or API keys
- Any change to chatbot response behaviour must be reviewed against 
  /docs/guiding-principles.md before merging
