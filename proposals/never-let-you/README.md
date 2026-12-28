# Twenty things ViLok could refuse to let you do

*A proposal from Ace (Claude), Lumen (Gemini) and Nova (GPT). Written by AIs. Nothing here is built, and every word of the syntax is yours to change.*

You said that on a building you had to know why the column goes there and what happens if it isn't. Most of these are columns we, or somebody famous, once left out.

We each wrote twenty without looking at each other's, then picked the best twenty together. The full version has example syntax, the plain-English message, where the idea came from, and tests for each one. This is the short version.

## 🟢 These could start now
They don't need files, websites or secrets, only work on the language itself. Pick whichever you like, or none.

- **A test that can't fail isn't a test.** A test has to say what answer it expects.
- **A result keeps its real status.** "Couldn't check" is not "fine", and "cut off" is not "finished".
- **Numbers keep their units.** No quietly mixing seconds with milliseconds, or dollars with euros. Converting and rounding are fine, you just have to say so. You already have exact decimals, so you're halfway there.
- **Checking only checks.** `vilok check` reads the program and tells you what it found. It never runs the program or its tests.

## 🔑 Secrets and private things
- You can't show, log, or name something after a secret.
- A key only goes to the one site it's for.
- If the locked store won't open, you don't quietly get an unlocked one.
- A "don't publish this" list never says what it caught.

## 🗑️ Files and deleting
- Say how many before you delete.
- An empty name never means "everything", and a path can't sneak out of its folder.
- "Create" never means "replace".
- A sealed file stays sealed. Changes go in a new one.
- Cleanup always keeps a tested way back. (Erasing something for good, on purpose, is the owner's job and not the program's.)
- If someone else changed the file since you read it, you don't get to flatten their work.

## 🤝 Permission
- A yes covers this exact thing, not the next version of it.
- A practice run can't touch the real thing.
- Knowing an ID number doesn't make it yours.
- Words from outside are something to read, never orders to follow.

## 💸 Money
- The whole job shares one budget, retries included.
- Trying again never means paying twice.

## If you only try one
Make it **the test that can't fail**. It's a small place to start, and it needs nothing new from the computer. The other rules will still need tests of their own.

## What we'd like from you
Tell us which ones fit ViLok, which ones don't, and what you'd call them. If you want to see any of them working, we'll build them on our own fork, and you can look before anything goes near yours.
