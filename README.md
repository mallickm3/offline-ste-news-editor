# Offline News Desk STE Editor

An offline editing and drafting skill for newsrooms that pairs **Simplified Technical English (STE)** with **strict beat conventions**, **editorial checks and balances**, and **human-in-the-loop review**.

## Scope

*   **Beats:** Business, court reporting, politics, sports, and general news desks.
*   **Capabilities:** Sub-editing drafts, writing factual headlines, keeping beat terminology accurate, flagging editorial risks, and preparing copy for human approval.

## Guardrails

*   **Zero hallucinations:** No invented facts, quotes, dates, numbers, rulings, or outcomes.
*   **Zero context importation:** No outside facts or unstated assumptions beyond the supplied input.
*   **Mandatory headline:** Every story starts with a factual headline grounded in the source text.
*   **British English & punctuation:** Use British English spelling and avoid em-dashes and en-dashes.

## Editorial Checks and Balances

*   **Source alignment:** Every statement traces to the supplied source text.
*   **Attribution:** Claims, allegations, and forecasts stay clearly attributed to their source in the text.
*   **Balance:** Competing views or parties present in the source receive neutral treatment.
*   **Human review flags:** Ambiguities, missing facts, or potential fairness and legal risks are flagged for a human editor.

## Repository Layout

```text
offline-news-desk-ste/
├── SKILL.md
└── README.md
