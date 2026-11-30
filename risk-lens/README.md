# Risk Lens

A prompt that shows where your text will lose its readers.

## What it does

Risk Lens reviews any text people will read, such as a screen, an error message, an email or a customer service reply. It looks for four risks: confusion, hesitation, lost trust and too much to process at once.

Every finding quotes the exact words that cause the problem, explains the risk from the reader’s side and rates it high, medium or low. It gives a direction for the fix in one sentence, and it never rewrites your text.

## How to use it

Download the file and attach it to a new chat in Claude, ChatGPT or Gemini, then paste the text you want checked. To keep it at hand, add the file to a Claude Project, a custom GPT or a Gemini Gem.

## How I made it

Risk Lens grew out of a comment I left on a LinkedIn thread about synthetic users, where several AI instances each play a different user and react to your copy. A model that plays a user is still a model, so anything it tells you about how users feel is its own guess, phrased in their voice.

Asking the model to critique a text through risks stays honest about what it is doing. It also pulls the model out of its habit of polishing every line until it sounds nicer while the problem stays where it was. That is why the prompt forbids two things: pretending to be a user, and rewriting your text.

Every agent in my language systems works the same way. Each one is a lens with one narrow question to ask about the text, and none of them pretends to be a person.
