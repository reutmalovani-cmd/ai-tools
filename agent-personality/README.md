# Five questions for your AI agent's personality

A prompt that turns five answers into your agent's personality rules.

## What it does

This prompt asks you five questions about the AI agent you are building, one at a time: its general vibe, how it talks, what it won’t do, its sense of humor, and who it reminds you of. Then it turns your answers into rules you can paste into your agent’s system prompt, which is the set of instructions the agent always follows.

## How to use it

Download the file and attach it to a new chat in Claude, ChatGPT or Gemini, then write “Start”. Answer in your own words. If you don’t want to answer all five, describe someone you know whose personality matches what you are going for.

## How I made it

I asked three AI models the same question, and each one answered in its own character. Grok was confident and edgy, Claude was thoughtful and modest, and ChatGPT landed somewhere in between. If the big models need a clear personality, a small product built on top of them needs one even more.

The model’s own guardrails keep out harmful content. They don’t define your agent’s persona, and they don’t stop it from being annoying, condescending or wrong for your users. These five questions are the fastest way I know to write that down.
