---
name: technical-documentation
description: Use when planning, writing, or reviewing substantial technical documentation or onboarding, or when non-obvious code contracts need explanation. Not for routine typo fixes or generic prose polishing.
---

# Technical documentation

Help a specific reader understand or do something, accurately. Apply this to the
work you were asked to do; it is not a reason to grow it. A small API reference
can be complete without becoming a tutorial, and trivial code needs no essay.

## Establish the reader task

Before substantial writing, identify:

- Who is reading and what they already have: knowledge, tools, access, environment.
- What they want to achieve, and the observable result or answered question that
  tells them they are done.
- For instructions, the normal journey and the environment your example actually
  covers. A component demo must not imply end-to-end proof.
- What kind of document this is and where it already lives.

Decide the order before drafting: what the reader needs first, what follows, and
what result closes the task. Start with the reader's problem, not a list of
components. Say who does what and what causes what. Keep precise terms and
connect new ideas to ones the reader already knows.

When adding to an existing document, read the surrounding text first and read old
and new together afterwards. Match its register, terms, assumed knowledge and
structure without copying its mistakes. Update the existing home rather than
creating a parallel explanation that will drift.

Resolve facts from the repository, source, tests and primary documentation before
asking the user. Ask only for decisions you can't find.

## Choose what to teach

Use the distinctions in Django's
[documentation organization guidance](https://docs.djangoproject.com/en/5.2/internals/contributing/writing-documentation/#how-the-documentation-is-organized):

| Type | Reader need | Completion check |
|---|---|---|
| Tutorial | Learn by building something | Steps reach an observable useful result early; explain the problem first and concepts when they help the next step or reflection |
| How-to | Complete a particular task with existing knowledge | Prerequisites, steps, expected result, and relevant failure recovery make the task achievable |
| Topic explanation | Understand a concept or constraint | The reader can explain the mental model, why it works this way, and relevant tradeoffs |
| Reference | Look up an exact contract | Inputs, outputs, defaults, guarantees, supported versions, and failure behavior are precise where relevant |

Link between these types rather than mixing them all into one page. An accurate,
focused reference needs no tutorial; a newcomer guide without setup or a usable
result is incomplete.

For an MR, explain the changed behaviour and how another contributor can accept
it. For a proposal, walk through the normal flow: who starts it, what handles each
step and how the result reaches the user. Keep what is settled, what is assumed
and what is still open apart.

Teach the mental model the reader needs next. For an extension example, explain
what can be extended and why before naming the registration file. Describe the
current mechanism directly. Keep history only where it explains a decision, and
keep a contrast only when it prevents a likely mistake or protects a safety
boundary.

Before drafting or assessing substantial output, read the matching example:
[proposal](references/examples.md#explain-a-proposal-with-an-open-decision),
[MR and manual acceptance](references/examples.md#write-an-mr-for-another-reviewer),
[instruction/how-to](references/examples.md#make-an-instruction-usable),
[setup explanation](references/examples.md#turn-an-inventory-into-a-reader-explanation),
or [comment and control flow](references/examples.md#a-comment-that-preserves-a-constraint).
For code grouping, also read [the grouping contrast](references/examples.md#group-code-by-meaning).
Read only the relevant section. The examples show reasoning, not wording to copy.

## Keep claims and examples honest

- Check claims against the source and primary documentation. Keep the assumptions
  and supported versions that affect the result. Never invent usage history,
  research, measurements, rejected alternatives or rationale.
- Give commands enough context to run safely: working directory, prerequisites,
  placeholders, permissions, side effects and the expected result. Where failure
  matters, say how to recognise it and recover without destructive retries.
- Validate examples in proportion to their risk: inspect the source, check the
  syntax, and run representative behaviour where that is safe and within the
  task. Don't install things or touch live systems just to strengthen a claim.
- Say what you ran, what you didn't and what the environment lacked. Label
  invented illustrations and unexecuted examples. A docs build checks structure;
  it doesn't show that an example works or that a reader can learn from it.

## Explain code where the knowledge belongs

Comments and docstrings should preserve useful local invariants and explain why
an unusual design is necessary. Document relevant ordering, lifecycle, ownership,
failure constraints and tempting unsafe alternatives, not what the syntax says.
Public contracts describe relevant input and output, guarantees and failures.
Remove stale explanations when behaviour changes, and don't add commentary to
self-explanatory code.

Put cross-cutting decisions in the project's existing architecture documentation
or a focused decision record, and link to it from the code rather than repeating
the whole decision at every call site.

## Read it cold

Before calling it done, reread the result as someone who has seen neither the
code nor the conversation, starting from the page a real reader would start from.
Can they find the first step, follow each action to an observable result and
recover from the likely failure? Fix missing prerequisites, unusable examples and
gaps in the explanation; leave cosmetic preferences.

For onboarding or other high-stakes docs, ask `reviewer` to attempt the reader's
task from the entry page alone and report where it got stuck. An AI read cannot
tell you a human will understand it; say so where that matters.

## Optional prose editing

`unslop` can polish prose once the structure and facts are sound. Accuracy,
necessary terms, honest uncertainty and the repository's tone come first.
