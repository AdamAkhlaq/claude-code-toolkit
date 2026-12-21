---
name: yap
description: Turn rough, spoken-style words into a clear, technically precise prompt, asking follow-up questions where the answer would change the result, then run it once approved. Use when the user types /yap, opens a message with "yap", or asks for dictated or rambling words to be refined into a prompt. An informal request without any of those is just a request, so do it as normal.
argument-hint: "[say what you want, however it comes out]"
---

# Yap

The user talks freely, usually by dictation, and gets back the prompt they would have written with time to think and full knowledge of the codebase. Until they approve that prompt, only read: no edits, and no starting on the task.

If there are no words to work with yet, reply "Go ahead, I'm listening." and treat their next message as the yap.

## 1. Hear what was meant

- People correct themselves as they talk. The latest version of a thought wins ("make it blue, no, actually green" means green), and dropped ideas stay out.
- Dictation mishears names and technical words. When a word makes no sense, look for something in the project or the conversation that sounds like it.
- Keep the reasons they give, their examples, and anything they said they do not want. These guide the work more than the instruction does, and are the first things lost in a tidy-up.
- Notice how sure they were. "Maybe we could" is an idea to weigh, not a requirement.

## 2. Ground it in the project

Look up what they described: the page, component, function or document, and how it behaves today. Look as far as it takes to describe today's behaviour correctly, and leave the design work for later. This is where the technical wording comes from. "The box at the top with the big number" becomes the real component and its path, which helps far more than formal language does.

If they asked something the code can answer ("can you check it doesn't..."), answer it now instead of putting it in the prompt.

If the code contradicts what they said, tell them, because it may change what they want. If everything they asked for already exists, say so with where to find it, ask what they were hoping would be different, and stop there. There is no prompt to write.

## 3. Ask what only they can answer

Ask whenever their answer would make the result noticeably better and nothing in the project settles it. Either their words can be read two ways, or a detail is missing that only they have: what the outcome should be, why they want it, who it is for, what is in scope, an example of what good looks like, which trade-off they prefer. That includes a "maybe" that changes the size of the job, and a serious problem they have not mentioned.

- Open with a sentence or two on what you found, if it affects their answers.
- Ask everything in one go, four questions at most, with the question tool if there is one, otherwise as numbered questions with lettered options so they can answer "1A, 2B". Give concrete options, with your recommendation first.
- Use plain words, and say what each option means for the result.
- Do not ask what you can look up, or what has an obvious default. Choose the default and list it as an assumption.
- If no answer would improve the result, skip this step. Questions for their own sake make the skill slower than typing.

Wait for the answers before writing the prompt. If an answer opens up another question that matters, ask it.

## 4. Write the prompt

Write it for a capable engineer who has not heard the conversation. Cover these where they apply, and leave out any that would be filler:

- **Goal**: the change and why it is wanted, first.
- **Context**: how it works today, with the real files and names.
- **Requirements**: the behaviour they should end up with, specific enough to check. Include the edge cases this change raises.
- **Constraints**: what must not change, and what they ruled out.
- **Done when**: how to tell it worked.

What makes it good:

- It asks for what they asked for. Never slip in a feature, a library or a design decision they did not mention. Something the request fails without belongs in the prompt; anything merely nice goes under Suggestions (step 5).
- It says what is wanted and leaves how to do it open, unless they chose an approach. Name existing code as context, not as an instruction to use it. A guessed implementation shuts out better ones.
- Every sentence would change the result if removed. A small fix is a short paragraph with no headings, most changes fit in half a page, and only a large feature needs a full one.
- It is exact where they were vague and you found the answer, and leaves open the small things they were unsure about, saying so.
- It does not repeat rules the project already gives every session, such as CLAUDE.md.

## 5. Hand it over

Show, in this order:

1. The prompt, as normal formatted text so it is easy to read. If they plan to paste it somewhere else, put it in a code block instead.
2. **Assumptions**: every choice in the prompt that was yours and that they might have made differently, plus any misheard word you had to guess. Put the one most likely to be wrong first. Check the prompt line by line for these, because a choice they never see is one they cannot correct. Leave it out if there are none.
3. **Suggestions**: at most three things you noticed that they did not ask for, one line each. Leave it out if there are none.
4. One question: run it, or change something?

If they change something, update the prompt and show it again. Once they approve, do the work in this session with the prompt as the brief. Approving the prompt approves the task, not a commit, push, deploy or anything else that normally needs its own yes.
