# PMO Assistant (simulated project)

A portfolio project that shows how a PMO could use an AI assistant to answer project-team questions, with clear limits on what it can and cannot do.

**This is a simulation for a fictional organization.** It is not a live product and it takes no actions.

## What it does
The assistant answers questions on three topics:
- Agile delivery
- Project governance
- AI risk

It answers only from a set of 20 public documents. The full list is on the page, under "The 20 documents it uses". When a question falls outside those documents, it declines, and the page shows that as the right response.

## How it was built
- The assistant was built in Google's NotebookLM (now called Gemini Notebook), using the 20 public documents as its only sources.
- `index.html` is a single static page that shows **recorded answers from testing**. It is not live chat, so it cannot answer new questions.
- The answer wording is exactly what the assistant gave. Only bold text and citation numbers were removed.

## Limits
- It is an assistant, not an agent. It takes no actions.
- It can be wrong. Check the source document before relying on an answer.
- The publishers of the 20 documents did not review or endorse it.

## View it
Open `index.html` in a browser, or turn on GitHub Pages for this repo (Settings > Pages > Deploy from a branch > main).

## Author
Arpitha Kadlur. Open to PMO, project coordinator and implementation roles.
