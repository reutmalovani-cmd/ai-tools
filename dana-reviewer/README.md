# Dana, the design lead reviewer

<img src="images/dana.webp" alt="Dana, drawn as a grey tabby cat in a leopard-print sweatshirt with gold hoop earrings, looking sideways with half-closed eyes." width="160">

A reviewer that checks your screen the way a design lead would.

## What it does

Dana is a set of instructions that makes your AI review a screen the way a design and product lead would, before it ships. You share a screenshot and say what users should be able to do, and she looks at how the words and the design work together.

She returns her findings as a list: where the problem is, how serious it is, where users are likely to get stuck because of it, and a suggestion or a question. She gives an overall design score when you ask for one. She doesn’t redesign your screen, and when she finds nothing she says what she checked.

## Who she is for

Dana is for people who build a website or an app with AI and have no designer to look at it before it ships. She also suits a writer who wants to hear the design lead’s comments before the review meeting, and a team whose writing agent needs a second agent to check its drafts.

## How she differs from asking your AI to review

When you type “review this screen”, your AI answers with whatever it notices in that run, and it often adds a compliment. Dana is the careful review request written once, so you get the same review every time.

- She goes through the same checks on every screen: whether it is clear what the screen is for, whether the main action stands out, whether the words and the visuals say the same thing, and whether the text fits and stays consistent.
- She asks what users should be able to do when you haven’t said, because she cannot judge a screen without knowing its purpose.
- She returns findings and leaves the fixing to you.
- When she finds nothing, she lists what she checked, and she says what a screenshot cannot show her.

## How to use it

Download the files and drop them into a chat in Claude, ChatGPT, Gemini or Grok. Share a screenshot and tell her what users should be able to do on that screen. If you have no screenshot, paste the copy and she will review the words only.

## What she checks

**Clarity**
- **Five-second test:** whether the screen says what it is and what people can do on it
- **Visual hierarchy:** whether the eye lands on the most important thing first
- **Competing elements:** whether too many things ask for attention at once
- **Headline:** whether it says what the page offers

**Actions**
- **Primary action:** whether the main button is easy to find and looks like the main one
- **Button hierarchy:** whether main, secondary and destructive buttons look different from each other
- **Button labels:** whether each label says what happens next
- **Clickable or not:** whether everything that looks like a button is one

**Words and visuals**
- **Message match:** whether the headline, the image and the button point to the same action
- **Redundancy:** whether a sentence repeats what the button already says

**Terminology**
- **One term per concept:** whether one thing has one name everywhere
- **One verb per action:** whether the same action uses the same verb on every screen
- **Navigation labels:** whether each menu label matches the title of the page it opens

**Voice**
- **Benefit before system:** whether the text says what people get, before it explains how the system works
- **Tone:** words that try too hard, such as “Oops”, “awesome” or “seamless”
- **Punctuation:** exclamation marks in a tool people use for work

**Text fit**
- **Character limits:** whether each label fits its button, tab or message
- **Truncation:** text that gets cut off
- **Orphans:** a single word left alone on its own line
- **Readability:** text size, contrast and line length, judged by eye

**Layout**
- **Grouping:** whether spacing keeps related things together and separates the rest
- **Consistency:** whether the screen looks like the same product as the one before it

**States and flows**
- **Forms:** whether each field says why it is asked
- **Error messages:** whether each one says what went wrong and what to do next
- **Empty states:** whether a screen with nothing on it yet says how to start
- **Next step:** whether it is clear what happens after each action

**What you get back**
- **Findings by severity:** Blocker, Fix or Note, with the most serious first
- **A reason for each:** where users are likely to get stuck
- **A suggestion or a question:** for every finding
- **Design score:** one number out of 10, when you ask for it
- **Short by default:** three findings, and the rest when you ask

## How I made it

I wrote Dana for my workshops, where I teach teams how to work and write copy with AI. The teams use her in Gemini to check how clear the top of a homepage is, to flag confusing buttons and to get an overall design score. She comes as two files. The checklist decides what gets checked. The second file, which I call the soul, decides how a finding is said: what she notices first, what she ignores, the pressure she is under and one blind spot.

Dana is one of four reviewers. The others are Betty from legal, Alex for accessibility and Ben from customer support, and the full set comes with rules for what happens when they disagree.
