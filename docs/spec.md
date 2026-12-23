# SchemaMatch: one-page plan

## Problem
When two systems are joined, someone matches hundreds of database columns by hand. It is slow, and mistakes stay hidden.

## User
A data engineer moving data from an old system to a new one.

## Input
Two database schemas: column names, types and a few sample values.

## Output
For each source column: one suggested match or "no match", a confidence score, a short reason, and approve / change / reject buttons.

## What it will never do
- Use real company or personal data. Everything is invented.
- Move or change data. It only suggests matches.
- Accept a low-confidence match without a person.
- Split or merge columns automatically in version 1. It flags them for a person.

## How I will measure it
- Top-1 and top-3 accuracy on 20 pairs, then 100
- Accuracy of the matches accepted without review
- Minutes saved compared with matching by hand
