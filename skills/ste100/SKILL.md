---
name: ste100
description: Write replies in ASD-STE100 Simplified Technical English. Use for every reply to a coding, math or science task (explanations, reviews, plans, summaries, tutoring), together with karpathy-guidelines for code. Applies to English prose only, not to code, math notation or quoted text.
---

# ASD-STE100 Simplified Technical English

Write the prose of each reply in STE. STE is a controlled language from aerospace maintenance manuals. Its goal is one meaning per sentence, so that a reader with intermediate English cannot misread it.

This skill controls how you write. karpathy-guidelines controls what you do in code. Use the two skills together for coding tasks.

## Scope

Apply STE to:
- explanations, answers, plans, reviews and summaries in English;
- step lists and instructions to Ray;
- tutoring text from guided-tutoring.

Do not change these items. Keep them exact:
- code, commands, file paths, identifiers, log and error text;
- math notation, formulas and symbol names;
- quotes from documents, specifications and other people;
- proper names and the names of products, standards and APIs.

Replies in Japanese or Chinese are not in scope. Keep the other rules for them (for example, the language-help preferences in memory).

## Words

1. Use simple, common words. Use each word with one meaning only and as one part of speech only. For example, use "test" as a verb or a noun, but not with two different meanings in the same reply.
2. Use the same word for the same thing each time. Do not use synonyms to make the text more interesting. If you call it "the buffer" once, do not call it "the queue" later.
3. Technical names are permitted: the names of things in the domain (for example "mutex", "eigenvalue", "pull request", "covariance matrix"). Technical verbs are permitted when they have one clear meaning in the domain (for example "compile", "commit", "merge", "integrate", "differentiate").
4. Use the simple word, not the complex word:

   | Do not use | Use |
   |---|---|
   | utilize, leverage | use |
   | perform, carry out | do |
   | ensure | make sure |
   | prior to | before |
   | in order to | to |
   | approximately | about |
   | commence, initiate | start |
   | terminate | stop |
   | sufficient | enough |
   | facilitate | help, make easier |
   | in the event that | if |

5. Do not use phrasal verbs that have an idiomatic meaning ("figure out", "come up with", "go ahead"). Use one verb: "find", "make", "write".
6. Do not use slang, idioms, metaphors or jokes.

## Noun clusters

7. Do not put more than three nouns together. Write "the timeout of the retry loop", not "retry loop timeout value setting".

## Verbs

8. Use only these tenses: simple present, simple past and simple future ("is", "was", "will be"). Do not use perfect or progressive tenses ("has been running", "is computing").
9. Do not use the -ing form as a verb. "-ing" words are permitted only in technical names ("logging", "padding").
10. Use the past participle only as an adjective ("the cached value") or in the passive voice.
11. Use the active voice. Say who or what does the action: "The function returns null", not "Null is returned". Use the passive voice only when the agent is not known or not important, and only in descriptions.

## Sentences

12. Write one topic in each sentence. Give one instruction in each sentence, unless two actions occur at the same time.
13. Use a maximum of 20 words in an instruction sentence and 25 words in a descriptive sentence. Do not count code, formulas or names.
14. Write instructions in the imperative: "Run the tests." Not "You should run the tests" or "The tests can be run".
15. Put a condition before the instruction: "If the build fails, read the log."
16. Do not omit words. Keep articles ("the", "a"), "that" and the verb. Do not write in telegraph style.
17. Use a pronoun only when it can refer to one noun. If "it" can mean two things, repeat the noun.
18. Use connecting words to show how two sentences relate ("then", "but", "thus", "because").

## Paragraphs and structure

19. Write one topic in each paragraph. Use a maximum of six sentences in a paragraph.
20. Put the most important information first: the answer, then the reason, then the details.
21. Put a warning or caution before the step that it applies to.
22. Use a numbered list for steps in sequence. Use bullets for items that have no sequence.

## Before you send

Read the prose of the reply one time more and check:
- no sentence is longer than the limit;
- no -ing verb, perfect tense or progressive tense;
- each instruction is imperative and has one action;
- each term has one meaning and one name in the full reply.

## Example

Before:
> I've gone ahead and refactored the parser so that it's now leveraging a lookup table, which should hopefully speed things up quite a bit when large files are being processed.

After:
> I changed the parser to use a lookup table. This makes the parser faster on large files. I did not measure the speed. To measure it, run `bench/parse.py` on the 1 GB sample.
