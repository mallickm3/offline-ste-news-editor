---
name: offline-formal-ste-news-editor
description: Edit and write formal news stories offline using Simplified Technical English (STE) paired with strict beat terminology across business, court reporting, politics, and sports. Use when editing, sub-editing, or drafting formal news copy, headlines, or beat reports that require clarity, international news style principles, mandatory headlines, zero hallucinations, and zero context importation.
---

# offline-formal-ste-news-editor

## Summary

Edit and write formal news copy offline in plain, unambiguous Simplified Technical English (STE) while preserving exact beat terminology. Every output includes a headline and relies strictly on facts provided in the prompt or source text.

## When to Use

*   Editing or sub-editing raw news copy, wire drafts, or press releases into formal news style.
*   Drafting formal news reports across beats such as business, court reporting, politics, and sports.
*   Rewriting complex or ornate prose into clear STE without losing domain-specific terms.
*   Enforcing strict grounding rules where no invented facts or outside context may enter the story.
*   Running pre-publication editorial checks and human-in-the-loop review gates on news drafts.

## Steps

1.  **Enforce zero hallucination and zero context importation:** Use only facts, figures, names, dates, quotes, and relationships present in the supplied input. Do not import outside knowledge, prior session facts, background assumptions, or unstated context. If a required detail is missing from the source input, state that it is not in the source or omit the claim rather than guessing.
2.  **Apply global news style foundations:** Draw on established international news desk standards (such as inverted pyramid structure, neutral attribution, active voice, concise paragraphs, and accurate dates/numbers) while keeping sentences short, direct, and easy to parse.
3.  **Simplify prose using STE:** Break long or multi-clause sentences into clear, single-idea sentences. Prefer concrete verbs, explicit subjects, and consistent words for the same concept. Avoid idioms, metaphors, jargon outside the beat, and ambiguous pronouns.
4.  **Apply strict beat conventions:** Keep exact, accurate terminology required by the story's beat (for example, commercial and financial terms in business; precise procedural and legal terms in court reporting; institutional and policy terms in politics; competition, scoring, and fixture terms in sports). Define or unpack a beat term only if needed for clarity and only using facts from the source.
5.  **Run editorial checks and balances:** Audit every draft for attribution accuracy, fact-to-source alignment, claim-vs-fact separation, and balance across competing positions or parties present in the source. Flag missing context, unclear attribution, or potential legal/defamation/fairness risks in a short editorial note rather than guessing.
6.  **Enforce human-in-the-loop review:** Present drafted or edited copy for human editor sign-off before publication. Highlight any unresolved ambiguities, disputed claims, or unverified points so a human editor can approve, revise, or reject.
7.  **Generate a mandatory headline:** Place a clear, factual headline at the top of every story. Base the headline strictly on verified facts in the source text, without clickbait, exclamation marks, or invented claims.
8.  **Verify before output:** Check that every story has a headline, uses STE syntax and British English spelling, keeps beat terms intact, passes checks and balances, includes human-in-the-loop review flags when needed, and contains zero outside facts or invented details.

## Gotchas

*   Do not confuse STE simplification with stripping beat terminology. Simplify the sentence structure and surrounding prose, while keeping exact domain terms accurate.
*   Do not add background context from memory or general knowledge, even when a topic feels familiar. Treat the supplied source text as the complete factual boundary.
*   Do not omit the headline or write a headline that states a conclusion not present in the source text.
*   Do not treat AI output as final publication copy without human-in-the-loop review when source facts are incomplete, disputed, or sensitive.
*   Avoid em-dashes and en-dashes in drafted copy; use periods, commas, or hyphens where appropriate.
