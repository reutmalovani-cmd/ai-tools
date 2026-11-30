# Brief gap check

A prompt that finds what your brief is missing before your AI writes.

## What it does

Before your AI writes anything, the brief check reads your brief and returns the questions that have to be answered first. It separates blocking questions, which stop the writing, from questions it will answer with a stated assumption if you don’t.

It also lists every screen or message in scope and marks which of their states the brief covers, which are assumed and which are unknown.

## How to use it

Download the file and attach it to a new chat in Claude, ChatGPT or Gemini, or add it to a Project, a custom GPT or a Gem. Paste your brief and ask for the gap report.

## How I made it

Most rework comes from writing on an incomplete brief. In this file a gap becomes a question or a clearly labelled assumption, and guessing is not allowed. A question about how the system behaves always blocks the writing, because copy that describes behaviour nobody confirmed is a defect.

The brief check is the first of six knowledge files my writing agents work from. The other five tell the AI what each kind of product text has to contain.
