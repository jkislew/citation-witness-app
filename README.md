# CitationWitness

Web app for the [CitationSupportWitness](https://github.com/jkislew/citation-support-witness) GenLayer Intelligent Contract.

Paste a claim and its cited source URL; GenLayer validators fetch the source and reach consensus on whether it supports the claim: `SUPPORTED`, `PARTIALLY_SUPPORTED`, `CONTRADICTED`, or `UNVERIFIABLE`, with supported/missing elements and a verbatim evidence quote.

## Run

Open `index.html` (or the GitHub Pages deployment), enter the deployed contract address, claim, and source URL, then **Judge citation**. The app uses GenLayerJS (`genlayer-js`, studionet) `writeContract` / `readContract` against `judge_citation`, `get_case_count`, and `get_case`.

## Why

Research agents and reports often attach citations that say something weaker or different from the claim. CitationWitness makes that check a consensus judgement instead of a single model's opinion.
