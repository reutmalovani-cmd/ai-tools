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

## What she can catch

**First impressions**
- A page that doesn't say what it is within five seconds
- A headline that sounds nice and tells you nothing
- Too many things shouting for attention at once
- The most important thing on the screen not standing out

**Buttons and links**
- A main button that is hard to find
- Two buttons that look equally important, so people don't know which to press
- A button that doesn't say what happens when you press it, such as "Click here" or "Submit"
- Something that looks like a button and isn't one
- A "delete" or "cancel" button that looks the same as a harmless one

**Words and pictures that disagree**
- A headline that promises one thing and a button that offers another
- An image that has nothing to do with the text next to it
- A sentence that repeats what the button already says

**Names and wording**
- One thing called by three different names
- The same action with a different verb on every screen
- A menu label that doesn't match the title of the page it opens
- A sentence that explains how the system works when people only need to know what they get
- Words that try too hard, such as "Oops", "awesome" or "seamless"
- Exclamation marks in a tool people use for work

**Text that doesn't fit**
- A label that is too long for its button and gets cut off
- A single word left alone on its own line
- A pop-up message that runs to three lines when it should be one
- Text that looks too small or too faint to read comfortably

**Layout**
- Things that belong together sitting far apart
- Unrelated things sitting so close that they look connected
- A screen that feels like it belongs to a different product from the one before it

**Places where people get stuck**
- A form that asks for something and doesn't say why
- An error message that says what went wrong and not what to do next
- A screen with nothing on it yet, and no hint about how to start
- A step where people have to guess what happens next

**What she tells you about her own limits**
- What a screenshot can't show her, such as what happens after a click or how the page looks on a phone
- That anything about text size and contrast is judged by eye
- That her score is her own judgment and says nothing about real users

## How I made it

I wrote Dana for my workshops, where I teach teams how to work and write copy with AI. The teams use her in Gemini to check how clear the top of a homepage is, to flag confusing buttons and to get an overall design score. She comes as two files. The checklist decides what gets checked. The second file, which I call the soul, decides how a finding is said: what she notices first, what she ignores, the pressure she is under and one blind spot.

Dana is one of four reviewers. The others are Betty from legal, Alex for accessibility and Ben from customer support, and the full set comes with rules for what happens when they disagree.
